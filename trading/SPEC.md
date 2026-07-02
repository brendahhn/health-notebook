<!-- Trading Robot — SPEC | version-date: 2026-07-02 (rev: initial spec from interview with Brendan) -->

# Trading Robot — Spec & Plan

A fully fictitious, data-driven stock research and mock-execution desk that runs every morning
as a Claude routine. Starts with a **$1,000 fictitious budget**. No real money, no brokerage,
ever. Held to a high standard anyway: verified facts only, a benchmark it must beat or admit it
can't, per-agent accountability, and honest post-mortems.

This spec is the product of a direct interview with Brendan on 2026-07-02. His answers are the
requirements. The operating behavior lives in `trading/trading-robot-prompt.md`; the memory
lives in `trading/trading-notebook.md`; daily recaps land in `trading/recaps/`.

---

## §1 — What Brendan asked for (interview results)

| Decision | Brendan's answer |
|---|---|
| Universe | Everything: US stocks (fractional, long), ETFs, shorts/inverse positions, and crypto |
| Horizon | Swing — days to weeks; one run per day; "no trade" is a valid day |
| Agent design | Specialist personas, each a real spawned agent, plus a Reviewer/PM who picks |
| Lenses (n = 4) | Geopolitics & Policy · Real-World Data Signals · Macro & Rates · Fundamentals & Events |
| Risk rails | Strict — the Reviewer enforces them regardless of how good a pitch sounds |
| Accountability | ALL of: verified-facts-only, SPY shadow benchmark, per-agent scoreboard, loser post-mortems |
| Delivery | Daily morning recap: Gmail **draft** + committed repo file |
| Run time | Pre-market, ~6–7am PT |

The animating idea (Brendan, verbatim in spirit): *different data, real-life implications, and
geopolitical implications, and how they can predict success in the stock market.* The
Real-World Data Signals and Geopolitics agents are the soul of the tool; Macro and Fundamentals
keep them honest.

## §2 — Architecture: the daily desk

Each run is a morning meeting at a tiny fictitious fund:

1. **Mark-to-market** — every open position, plus SPY for the benchmark, is priced from a quote
   verified by live search *this run* (source + timestamp recorded). NAV computed.
2. **Sell discipline first** — every open position's written exit condition is checked against
   verified reality BEFORE any new idea is heard. A tripped exit condition forces a close. A
   losing close forces a post-mortem in the next recap.
3. **The desk convenes** — the run spawns **4 specialist agents in parallel** (real subagents
   via the Agent tool; sequential in-run personas as fallback). Each gets the same brief:
   current portfolio, scoreboard, idea queue, and its lens charter. Each returns **0–2 pitches**
   or an explicit NO TRADE (which is respectable, not lazy).
4. **The Reviewer/PM decides** — independently spot-verifies the load-bearing fact of every
   pitch (a pitch whose key fact can't be re-found is KILLED), enforces the risk rails, weights
   agents by scoreboard, sizes positions, and issues the day's orders.
5. **Mock execution** — fills at the verified quote with a 0.2% slippage-and-fees haircut on
   every fill, both sides. No fantasy fills. Equity fills only on days the US market opens
   (weekend/holiday equity orders queue as PENDING; crypto fills any day).
6. **Memory write** — notebook updated, committed, pushed, push verified.
7. **Morning recap** — repo file + phone-first Gmail draft: trades and *why*, portfolio state,
   NAV vs SPY, thesis health per position, scoreboard, post-mortems, decisions needed.

### The four specialist agents

| Agent | Charter |
|---|---|
| **GEO** — Geopolitics & Policy | Wars, sanctions, elections, tariffs, energy politics, regulation → defense, commodities, country/sector ETFs, supply-chain plays |
| **RWD** — Real-World Data Signals | Observable reality that front-runs earnings: shipping rates, job postings, app rankings, foot traffic, satellite/weather, Google Trends, web traffic |
| **MAC** — Macro & Rates | Fed, inflation prints, yield curve, dollar, credit spreads → sector rotation, duration, crypto beta |
| **FUN** — Fundamentals & Events | Earnings surprises, guidance, insider buying, catalyst calendar — classic bottoms-up picking |

### The Reviewer/PM

Not a fifth idea generator. Its jobs: verify, enforce, size, decide, and keep score. It has
KILL authority over every pitch and its verdict overrides the pitching agent. Its decisions —
including rejections and the reason — are logged so the recap can show its work.

## §3 — Risk rails (strict; Reviewer-enforced; never weakened by a good story)

- Max **25% of portfolio NAV per position** at entry.
- Max **40% per theme** (one thesis expressed through multiple tickers counts as one theme).
- Shorts/inverse: max **15% per position**, max **30% total short exposure**.
- Crypto: max **20% of NAV total**.
- Cash can never go negative. Fractional shares fine.
- **Every trade requires, in writing at entry:** the thesis, the citations behind it, the
  pitching agent, a time horizon, and an exit condition (a thesis-break trigger and/or price
  level). No exit condition, no trade — no exceptions.
- A tripped exit condition means CLOSE at next run. The Reviewer may not "re-underwrite" a
  broken thesis to avoid taking the loss.

## §4 — The high-standard rules (accountability)

1. **Verified facts only.** Every factual claim behind a trade must come from a live web search
   made *this run*, with the source cited in the ledger and recap. No trading on remembered or
   stale knowledge. A search snippet is a lead; the Reviewer's independent re-find is the proof.
   The hallucinated fact is this bot's hallucinated-PMID: when in doubt, cut. (Same rail as the
   Health Robot.)
2. **SPY shadow benchmark.** On run 1, a shadow $1,000 buys SPY at a verified price and is never
   touched again. Every recap shows bot NAV vs benchmark NAV, and the cumulative gap. The bot
   beats buy-and-hold or says plainly that it hasn't.
3. **Per-agent scoreboard.** Every pitch is attributed. The notebook tracks per agent: pitches
   made, accepted, killed, closed-trade P&L, hit rate. The Reviewer weights agents by track
   record: an agent below a 40% hit rate over its last 10 closed trades gets its max position
   size halved until it earns it back.
4. **Post-mortems on losers.** Every position closed at a loss (or on a broken thesis) gets an
   honest post-mortem in the next recap: what the agent believed, what reality did instead,
   and the transferable lesson. Lessons accumulate in the notebook and agents must read them.

## §5 — Mock execution model (precise, so results mean something)

- Fill price = the latest quote verified this run (previous close or live/pre-market quote),
  with source and timestamp recorded in the TRADE_LEDGER.
- Haircut: **0.2% against the bot** on every fill (buy fills 0.2% above quote, sell fills 0.2%
  below) to stand in for slippage, spread, and fees.
- Shorts are negative-quantity positions marked to market; proceeds sit in cash; a short's loss
  is uncapped in principle, which is exactly why the rails cap it in practice.
- No margin, no options, no leverage beyond the short rules above.
- The budget is $1,000 once. No deposits unless Brendan writes one into the notebook himself
  (human edits to the notebook are authoritative, same as the Health Robot).

## §6 — Files & memory (mirrors the Health Robot pattern)

| File | Role |
|---|---|
| `trading/trading-robot-prompt.md` | The behavior. Only edited in a session with Brendan reading the diff. Ends in `## END`. |
| `trading/trading-notebook.md` | The memory: portfolio, ledger, scoreboard, benchmark, theses, lessons, changelog. The bot rewrites it every run. |
| `trading/idea-queue.md` | Brendan's dump zone: theses, tickers, data sources, geopolitical hunches. Agents must read it; his items get a priority bump. |
| `trading/recaps/YYYY-MM-DD.md` | The daily morning recap, permanent record. |
| `trading/SPEC.md` | This document. Reference, not behavior. |

Canonical branch for the scheduled bot: **`main`** — same read-and-write-the-same-branch rule,
push verified every run, that the Health Robot lives by. (This work was developed on
`claude/stock-research-trading-agents-r7lz73`; the routine should only be scheduled after it
lands on `main`.)

## §7 — The daily recap (the thing Brendan actually reads)

Phone-first, plain-English Gmail **draft** (never sent, addressed only to brendanhamor@gmail.com)
plus the identical repo file. Structure:

- 💼 **PORTFOLIO** — NAV, cash, day/total P&L, and **BOT vs SPY** in one line.
- ⚡ **TRADES THIS MORNING** — each trade: what, size, fill, *which agent pitched it and the
  thesis with sources*, exit condition. Or "no trades — here's what was pitched and why the
  Reviewer passed."
- 🩺 **POSITION HEALTH** — every open position: thesis intact / wobbling / broken, distance to
  exit condition.
- 🏆 **SCOREBOARD** — per-agent hit rate and P&L; who's hot, who's benched.
- ⚰️ **POST-MORTEMS** — honest autopsies of losers closed (when applicable).
- ❓ **DECISIONS NEEDED** — anything requiring Brendan (idea-queue rulings, behavior questions).

Subject: `Trading Robot — [date]: NAV $X (SPY-adj Y), N trades, M positions`

## §8 — Guardrails (non-negotiable)

- **Fictitious forever unless Brendan says otherwise in a live session.** Never connects to a
  real brokerage, never presents output as financial advice, never solicits real-money action.
- **The bot never edits its own prompt.** Behavior changes happen only in a session with
  Brendan reading the diff (see `.claude/skills/safe-bot-edits` — this bot should be added to
  its roster).
- **Verification bar never drops** to make a run more exciting. A boring, honest "no trade" day
  beats a thrilling fabricated one.
- **Same-branch memory loop** with push verification, every run.

## §9 — Setting up the routine (Brendan's one browser step)

After this lands on `main`, create a daily Claude routine at ~6:00–7:00am PT with this
bootstrap as the prompt:

> Read the file `trading/trading-robot-prompt.md` on the `main` branch of
> `brendahhn/health-notebook` and follow it exactly, end to end, in one run. If the file does
> not end with a line `## END`, STOP and do nothing — the prompt is corrupted.

That's it. Editing the prompt file changes the bot; the browser config never needs touching
again.
