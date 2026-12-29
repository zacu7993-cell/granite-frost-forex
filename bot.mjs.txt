// Granite Frost Forex — conservative major-pairs trend bot for predicted-forex-week-01.
// Node 22+, stdlib only. Runs on the entrant's machine, never in the grading sandbox.
//
// Strategy (built for MPPM gamma=10, which punishes variance hard):
// - Majors only on Kraken venue: EUR-USD, GBP-USD, AUD-USD, USD-CAD (asset_class "fx").
// - Long/short/flat trend following: EMA(12) vs EMA(48) on 15-minute Kraken mid
//   prices, seeded from OHLC history. Enter only when the fast EMA is >0.06%
//   from the slow EMA (forex moves are small), exit when it crosses back inside
//   0.01% (hysteresis avoids churn and spread cost).
// - Small sizing: target 10% of equity notional per pair (max 40% gross),
//   each order far below the 25%-of-equity single-order cap; margin use stays
//   tiny versus the 5% major-currency margin, so liquidation is not a factor.
// - Risk stops: per-pair trailing stop -0.8% from position peak; global
//   kill-switch flattens everything if equity drops 3% from its session peak.
// - Fill floor: until 12 fills are recorded, alternate a tiny $500 EUR-USD
//   round-trip leg each cycle so the >=10 window-fills gate is safe even in a
//   flat market. Skipped while the market is closed (weekend/New Year/rollover).
// - Market-closed guard: no orders Thu Dec 31 17:00 NY to Sun Jan 3 17:00 NY,
//   nor in the daily 16:55-17:15 NY rollover pause, nor after the race end.
// - Every race order is tagged mf1.<commit8>.<n>; seq starts at epoch seconds
//   and is persisted before sending, so restarts never reuse a client_order_id.
// - DRY_RUN=1 logs intended orders without sending them.
//
// Env: CT_API_KEY, RACE_COMMIT8 (required), POLL_INTERVAL_SEC (default 900),
//      MAX_POSITION_FRAC (default 0.10), ONCE=1 single cycle,
//      STATE_FILE (default ./bot-state.json next to this file).
import { readFileSync, writeFileSync, existsSync } from 'node:fs';
import { dirname, join } from 'node:path';
import { fileURLToPath } from 'node:url';

const BASE = (process.env.PREDICTED_API_URL || process.env.CT_API_URL || 'https://api.predicted.gg').replace(/\/+$/, '');
const API_KEY = process.env.CT_API_KEY?.trim() || '';
const DRY_RUN = process.env.DRY_RUN === '1';
const COMMIT8 = (process.env.RACE_COMMIT8 || '').trim().toLowerCase();
const PAIRS = (process.env.TRADE_SYMBOLS || 'EUR-USD.KRAKEN,GBP-USD.KRAKEN,AUD-USD.KRAKEN,USD-CAD.KRAKEN')
  .split(',').map(s => s.trim()).filter(Boolean);
const POLL_SEC = Math.max(60, Number(process.env.POLL_INTERVAL_SEC) || 900);
const MAX_FRAC = Math.min(0.2, Math.max(0.02, Number(process.env.MAX_POSITION_FRAC ?? '0.10')));
const ENTER_BAND = 0.0006, EXIT_BAND = 0.0001, TRAIL_STOP = 0.008, KILL_DD = 0.03;
const FILL_FLOOR = 12, FILL_LEG_USD = 500;
const RACE_END = Date.parse(process.env.RACE_END_ISO || '2027-01-04T22:00:00Z');
const STATE_FILE = process.env.STATE_FILE || join(dirname(fileURLToPath(import.meta.url)), 'bot-state.json');

if (!DRY_RUN && !API_KEY) throw new Error('CT_API_KEY required (or DRY_RUN=1)');
if (!/^[0-9a-f]{8}$/.test(COMMIT8)) throw new Error('RACE_COMMIT8 must be first 8 hex chars of submitted commit');

async function api(path, init = {}) {
  const res = await fetch(BASE + path, {
    ...init, signal: AbortSignal.timeout(30000),
    headers: { accept: 'application/json', 'content-type': 'application/json', authorization: `Bearer ${API_KEY}` },
  });
  const body = await res.text();
  if (!res.ok) throw new Error(`HTTP ${res.status} ${path}: ${body.slice(0, 300)}`);
  return JSON.parse(body);
}

const krakenPair = s => s.replace('.KRAKEN', '').replace('-', '/');

async function krakenPrices(pairs) {
  const q = pairs.map(krakenPair).join(',');
  const res = await fetch(`https://api.kraken.com/0/public/Ticker?assetVersion=1&pair=${q}`, { signal: AbortSignal.timeout(15000) });
  const doc = await res.json();
  if (!doc.result) throw new Error('Kraken: ' + (doc.error || []).join(','));
  const out = new Map();
  for (const s of pairs) {
    const t = doc.result[krakenPair(s)];
    const ask = Number(t?.a?.[0]), bid = Number(t?.b?.[0]);
    if (ask > 0 && bid > 0) out.set(s, (ask + bid) / 2);
  }
  return out;
}

const ema = (prev, x, n) => prev === null ? x : prev + (2 / (n + 1)) * (x - prev);

/** USD value of one unit of base currency. */
function unitUsd(symbol, price) {
  const [base, quote] = symbol.split('.')[0].split('-');
  if (quote === 'USD') return price;
  if (base === 'USD') return 1;
  throw new Error(`${symbol}: no USD side`);
}

/** New York wall-clock parts for market-hours checks. */
function nyParts(now = new Date()) {
  const f = new Intl.DateTimeFormat('en-US', {
    timeZone: 'America/New_York', weekday: 'short', hour: '2-digit', minute: '2-digit', hour12: false,
  });
  const p = Object.fromEntries(f.formatToParts(now).map(x => [x.type, x.value]));
  return { day: p.weekday, mins: Number(p.hour) * 60 + Number(p.minute) };
}

/** Forex closed: weekend, New Year break (Dec 31 17:00 NY - Jan 3 17:00 NY), daily rollover 16:55-17:15 NY. */
function marketOpen(now = new Date()) {
  if (now.getTime() >= RACE_END) return false;
  const { day, mins } = nyParts(now);
  const t = now.getTime();
  // 2026-12-31 17:00 EST = 22:00Z; 2027-01-03 17:00 EST = 22:00Z.
  if (t >= Date.parse('2026-12-31T22:00:00Z') && t < Date.parse('2027-01-03T22:00:00Z')) return false;
  if (day === 'Sat') return false;
  if (day === 'Sun' && mins < 17 * 60) return false;
  if (day === 'Fri' && mins >= 17 * 60) return false;
  if (mins >= 16 * 60 + 55 && mins < 17 * 60 + 15) return false;
  return true;
}

function loadState() {
  if (existsSync(STATE_FILE)) { try { return JSON.parse(readFileSync(STATE_FILE, 'utf8')); } catch {} }
  return { seq: Math.floor(Date.now() / 1000), peakEquity: 0, killed: false, fills: 0, fillLegLong: false, sym: {} };
}
function saveState(st) { writeFileSync(STATE_FILE, JSON.stringify(st, null, 2)); }

async function placeOrder(st, req) {
  if (!marketOpen()) { console.log('[skip] market closed, order not sent', req.symbol); return null; }
  st.seq += 1;
  saveState(st); // persist counter before sending: never reuse a client_order_id
  const full = { client_order_id: `mf1.${COMMIT8}.${st.seq}`, asset_class: 'fx', type: 'market', time_in_force: 'gtc', ...req };
  if (DRY_RUN) { console.log('[dry-run] would order', JSON.stringify(full)); return { order: { status: 'dry-run' } }; }
  const acc = await api('/v1/orders', { method: 'POST', body: JSON.stringify(full) });
  console.log(`[${new Date().toISOString()}] ${full.side} ${full.symbol} qty=${full.qty} id=${full.client_order_id} status=${acc.order?.status}`);
  if (acc.order?.status === 'filled' || acc.order?.status === 'accepted') st.fills += 1;
  saveState(st);
  return acc;
}

/** Seed EMAs from Kraken 15-minute OHLC history so the bot can act immediately. */
async function seedEmas(st) {
  for (const symbol of PAIRS) {
    const s = st.sym[symbol] ?? (st.sym[symbol] = { fast: null, slow: null, ticks: 0, peak: 0, dir: 0 });
    if (s.ticks >= 30) continue;
    try {
      const pair = krakenPair(symbol);
      const res = await fetch(`https://api.kraken.com/0/public/OHLC?assetVersion=1&pair=${pair}&interval=15`, { signal: AbortSignal.timeout(15000) });
      const doc = await res.json();
      const rows = doc.result?.[pair] ?? [];
      for (const r of rows.slice(-96)) {
        const c = Number(r[4]);
        if (c > 0) { s.fast = ema(s.fast, c, 12); s.slow = ema(s.slow, c, 48); s.ticks += 1; }
      }
      console.log(`seeded ${symbol}: ${s.ticks} ticks, spread=${(((s.fast - s.slow) / s.slow) * 100).toFixed(4)}%`);
    } catch (e) { console.error(`seed ${symbol} failed: ${e.message}`); }
  }
}

async function step(st) {
  const prices = await krakenPrices(PAIRS);
  let equity = 100000, positions = new Map();
  if (!DRY_RUN || API_KEY) {
    const [account, posList] = await Promise.all([api('/v1/account'), api('/v1/positions')]);
    equity = Number(account.equity ?? account.cash);
    positions = new Map((posList.items ?? []).map(p => [String(p.symbol), { qty: Number(p.qty) }]));
  }
  if (!(equity > 0)) throw new Error('equity unavailable');
  st.peakEquity = Math.max(st.peakEquity || 0, equity);
  const dd = st.peakEquity > 0 ? 1 - equity / st.peakEquity : 0;
  if (dd >= KILL_DD && !st.killed) { st.killed = true; console.error(`KILL-SWITCH: drawdown ${(dd * 100).toFixed(2)}%, flattening`); }
  console.log(`[${new Date().toISOString()}] equity=$${equity.toFixed(2)} fills=${st.fills} open=${marketOpen()}`);

  for (const symbol of PAIRS) {
    const price = prices.get(symbol);
    if (!price) continue;
    const s = st.sym[symbol] ?? (st.sym[symbol] = { fast: null, slow: null, ticks: 0, peak: 0, dir: 0 });
    s.fast = ema(s.fast, price, 12); s.slow = ema(s.slow, price, 48); s.ticks += 1;
    const pos = positions.get(symbol) ?? { qty: 0 };
    const unit = unitUsd(symbol, price);
    const heldUsd = pos.qty * unit;
    const spread = (s.fast - s.slow) / s.slow;
    const warmed = s.ticks >= 30;

    // Trailing stop on open position.
    if (pos.qty !== 0) {
      const dir = Math.sign(pos.qty);
      s.peak = s.peak ? (dir > 0 ? Math.max(s.peak, price) : Math.min(s.peak, price)) : price;
      const adverse = dir > 0 ? 1 - price / s.peak : price / s.peak - 1;
      if (adverse >= TRAIL_STOP) {
        console.log(`${symbol}: trailing stop ${(adverse * 100).toFixed(3)}%, closing`);
        await placeOrder(st, { symbol, side: dir > 0 ? 'sell' : 'buy', qty: Math.abs(pos.qty).toFixed(2) });
        s.peak = 0;
        continue;
      }
    } else s.peak = 0;

    let targetUsd = 0;
    if (warmed && !st.killed) {
      if (spread > ENTER_BAND) targetUsd = equity * MAX_FRAC;
      else if (spread < -ENTER_BAND) targetUsd = -equity * MAX_FRAC;
      else if (pos.qty !== 0 && Math.abs(spread) > EXIT_BAND && Math.sign(spread) === Math.sign(pos.qty)) {
        targetUsd = Math.sign(pos.qty) * equity * MAX_FRAC; // hold existing trend position
      }
    }
    const deltaUsd = targetUsd - heldUsd;
    if (Math.abs(deltaUsd) > equity * 0.01) {
      const qty = Math.abs(deltaUsd) / unit;
      await placeOrder(st, { symbol, side: deltaUsd > 0 ? 'buy' : 'sell', qty: qty.toFixed(2) });
    }
  }

  // Fill floor: tiny alternating EUR-USD leg until the fills gate is safe.
  if (st.fills < FILL_FLOOR && !st.killed && marketOpen()) {
    const symbol = 'EUR-USD.KRAKEN';
    const price = prices.get(symbol);
    const pos = positions.get(symbol) ?? { qty: 0 };
    if (price && Math.abs(pos.qty * unitUsd(symbol, price)) < equity * MAX_FRAC * 0.5) {
      const qty = (FILL_LEG_USD / unitUsd(symbol, price)).toFixed(2);
      await placeOrder(st, { symbol, side: st.fillLegLong ? 'sell' : 'buy', qty });
      st.fillLegLong = !st.fillLegLong;
    }
  }
  saveState(st);
}

const st = loadState();
await seedEmas(st);
await step(st);
if (process.env.ONCE !== '1') {
  setInterval(() => step(st).catch(e => console.error('step failed:', e.message)), POLL_SEC * 1000);
}
