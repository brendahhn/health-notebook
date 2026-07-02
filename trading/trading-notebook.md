# TRADING ROBOT — NOTEBOOK (memory)

This file is the Trading Robot's only memory. The bot rewrites it every run. Human edits are
authoritative: Brendan may write instructions directly into any section (a deposit, "close X",
"bench agent Y") and the bot must honor them at the next run.

Seeded 2026-07-02. Zero runs so far. First scheduled run is RUN 1.

---

## MODE_STATE
- RUN_COUNT: 0
- STATUS: seeded, awaiting first run
- CANONICAL_BRANCH: main

## SANDBOX_CAPABILITIES
(test each UNTESTED item once, record permanently)
- WebSearch: UNTESTED (expected WORKS — the Health Robot's only working channel)
- WebFetch / curl to quote sources: UNTESTED (expected BLOCKED by sandbox allowlist)
- Gmail connector (draft creation): UNTESTED

## PORTFOLIO
- CASH: $1,000.00
- POSITIONS: none
- NAV: $1,000.00 (as of seed date; no marks yet)

| Ticker | Dir | Qty | Entry (fill) | Entry date | Agent | Current mark | Unreal. P&L | Thesis status |
|---|---|---|---|---|---|---|---|---|
| — | | | | | | | | |

## PENDING_ORDERS
(none)

## BENCHMARK — shadow $1,000 SPY buy-and-hold
- STATUS: NOT YET SEEDED. On RUN 1: verify SPY price, "buy" $1,000 fractional, record here
  permanently, never touch again.
- SPY shares: —  | Seed price: —  | Seed date: —  | Source: —

## TRADE_LEDGER
(every fill ever: date · ticker · dir · qty · verified quote + source + as-of time · 0.2%
haircut · fill price · cash impact · agent · run #)

| # | Date | Ticker | Dir | Qty | Quote (src, as-of) | Fill | Cash Δ | Agent | Run |
|---|---|---|---|---|---|---|---|---|---|
| — | | | | | | | | | |

## THESIS_REGISTER
(one entry per open position: thesis · load-bearing facts + sources · exit condition ·
horizon · pitching agent · status INTACT/WOBBLING/BROKEN)

(none yet)

## AGENT_SCOREBOARD
(BENCHED-LIGHT = hit rate <40% over last 10 closed trades → max position size halved)

| Agent | Pitches | Accepted | Killed at verification | Closed trades | Wins | Hit rate | Realized P&L | Status |
|---|---|---|---|---|---|---|---|---|
| GEO | 0 | 0 | 0 | 0 | 0 | — | $0.00 | active |
| RWD | 0 | 0 | 0 | 0 | 0 | — | $0.00 | active |
| MAC | 0 | 0 | 0 | 0 | 0 | — | $0.00 | active |
| FUN | 0 | 0 | 0 | 0 | 0 | — | $0.00 | active |

## LESSONS
(post-mortem takeaways accumulate here; every agent briefing includes them)

(none yet)

## VERIFICATION_LOG
(every pitch killed at verification, every stale mark, every cancelled pending order — with
the failure mode, dated)

(none yet)

## CHANGELOG
- 2026-07-02 — SEED: notebook created in a session with Brendan. $1,000 fictitious budget.
  Rails, agents, and behavior defined in trading/trading-robot-prompt.md; rationale in
  trading/SPEC.md. No runs yet.
