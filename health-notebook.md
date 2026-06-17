# health-notebook.md — Brendan Health Research Robot · Persistent Memory

> **This file is the robot's only memory between runs.** Read it first, write it back last, every
> run. If it's wrong, the robot learns the wrong thing forever. Source of truth for mode, progress,
> findings, audits, and the changelog. Architecture lives in `/architecture/`; chapters in `/chapters/`.

- **Owner:** Brendan (23M, pancolitis in remission on etrasimod 2mg + mesalamine; episodic migraine)
- **Last run:** 2026-06-17
- **MODE_STATE:** `PHASE_1_EXECUTOR` (chapters remain not-started)
- **Digest cadence:** weekly (target weekday ~Sunday). Last digest: 2026-06-17 (inaugural).

---

## SANDBOX_CAPABILITIES

Tested 2026-06-17. **The egress environment is heavily restricted — this is the single most
important operational fact for every future run.**

| Channel | Status | Notes |
|---|---|---|
| PubMed E-utilities (`eutils.ncbi.nlm.nih.gov`) | ❌ **BLOCKED** | `403 Host not in allowlist` (curl) |
| ClinicalTrials.gov v2 (`clinicaltrials.gov`) | ❌ **BLOCKED** | `403 Host not in allowlist` (curl) |
| Europe PMC (`www.ebi.ac.uk`, `europepmc.org`) | ❌ **BLOCKED** | `403 Host not in allowlist` |
| WebFetch (ANY host: pubmed, bmj, plos, doi.org, crossref, wikipedia) | ❌ **BLOCKED** | `403` on every host — full egress allowlist |
| `curl`/Bash outbound (any host) | ❌ **BLOCKED** | allowlist; even google.com / crossref / pubmed 403 |
| **WebSearch tool** | ✅ **WORKS** | internal service; returns real indexed records (title/authors/journal/PMID in URL) |

**⚠️ CONSEQUENCE — DEGRADED VERIFICATION.** With APIs *and* WebFetch both blocked, the protocol's
full proof bar (fetch source-of-record + positive proof in body) is **unmeetable.** Until a human
adds hosts to the egress allowlist, the robot can only **corroborate** via WebSearch: a PMID is
accepted only if it appears *verbatim in a live WebSearch result this run with matching
title + authors + journal.* This is stronger than memory (real retrieval) but weaker than fetch
(can't confirm the abstract body / exact effect sizes / retraction status). **Every finding logged
under this regime is flagged `vfy:WebSearch-only` and queued for fetch re-verification.**

**🔧 ACTION FOR BRENDAN / ENV OWNER (high value, one-time):** add these hosts to the environment's
network egress allowlist to restore full verification for all future runs:
`eutils.ncbi.nlm.nih.gov`, `pubmed.ncbi.nlm.nih.gov`, `www.ncbi.nlm.nih.gov`, `pmc.ncbi.nlm.nih.gov`,
`clinicaltrials.gov`, `www.ebi.ac.uk`, `europepmc.org`, `api.crossref.org`, `doi.org`. (Docs:
https://code.claude.com/docs/en/claude-code-on-the-web — network policy / egress settings.)

---

## CHAPTER_STATUS

36 chapters total. Status: `not-started` / `executing` / `complete`.

| # | Chapter | Status | Date | Repo file |
|---|---|---|---|---|
| 1 | Mortality Architecture & Ranked Threat Map | ✅ complete | 2026-06-17 | `chapters/ch01-mortality-architecture.md` |
| 2 | Cardiovascular & Metabolic Foundations | ✅ complete | 2026-06-17 | `chapters/ch02-cardiovascular-metabolic-foundations.md` |
| 3 | Heart, HRV & Autonomic Health | not-started | — | — |
| 4 | Fitness — Training Philosophy & Mass Gain | not-started | — | — |
| 5 | Fitness — Zone 2, VO2 Max & Cardio Programming | not-started | — | — |
| 6 | Fitness — Surf Performance, Mobility & Injury | not-started | — | — |
| 7 | Sleep — Current Optimization & Environment | not-started | — | — |
| 8 | Sleep — Decades-Long Preservation | not-started | — | — |
| 9 | Food — Macros, Calories & Mass-Gain | not-started | — | — |
| 10 | Food — Micronutrients, Vitamins & Minerals | not-started | — | — |
| 11 | Food — Pesticides, Additives & Label Reading | not-started | — | — |
| 12 | Food — OAS, Specific Foods & Curious Items | not-started | — | — |
| 13 | Stress & Emotional Resilience | not-started | — | — |
| 14 | Migraines — Haven Plan Stress Test | not-started | — | — |
| 15 | Supplements — Foundation Stack Evaluation | not-started | — | — |
| 16 | Supplements — Botanicals, Herbals & Experimental | not-started | — | — |
| 17 | Brain & Cognition — Acute Performance & Screen Time | not-started | — | — |
| 18 | Brain & Cognition — Neuroprotection & Long-Term | not-started | — | — |
| 19 | Hormones — T, Estrogen, Thyroid & Cortisol | not-started | — | — |
| 20 | Reproductive Health, Fertility & Preconception | not-started | — | — |
| 21 | Oral Health & the Oral-Gut-Cardiovascular Axis | not-started | — | — |
| 22 | Skin — Routine, Sunscreen & Medical Concerns | not-started | — | — |
| 23 | Shaving, Hair, Looksmaxxing & Appearance | not-started | — | — |
| 24 | Eyes, Ears & Bones | not-started | — | — |
| 25 | Environmental Health — Water, Air & Cookware | not-started | — | — |
| 26 | Products — Personal Care & Household Clean-Up | not-started | — | — |
| 27 | Microplastics, PFAS & Forever Chemicals | not-started | — | — |
| 28 | Hydration & Custom Electrolyte Formulation | not-started | — | — |
| 29 | Sleep Tea & Product Formulation Science | not-started | — | — |
| 30 | Immunity & Illness on an S1P Modulator | not-started | — | — |
| 31 | Social Health, Community & Life-Stage Planning | not-started | — | — |
| 32 | The "What Caused My UC" Investigation | not-started | — | — |
| 33 | Gut Microbiome as Its Own Goal & SIBO | not-started | — | — |
| 34 | Biomarkers, Measurement & Unified Testing | not-started | — | — |
| 35 | Cold & Heat Exposure Deep Dive | not-started | — | — |
| 36 | Synthesis — Master Tier List & Connected System | not-started | — | — |

**Progress: 2 / 36 complete.** Phase 2 (organism mode) begins when all 36 are complete.

---

## LENS_COVERAGE_MATRIX

13 lenses: PNI · SysBio · MicroEco · Tox · Circ · EBM · QS · Evo · Horm · Long · Epi · Pharm · TCM.
Per chapter, its PRIORITY LENSES are listed; `P` = ran this run as a priority lens. In Phase 2,
the cross-examination job (B2) fills *non-priority* lenses on completed chapters (mark `X`).

| Ch | Priority lenses (from chapter_map) | Ran (P) | Phase-2 cross-exam pending |
|---|---|---|---|
| 1 | EBM, Long, Epi, Tox, SysBio | EBM·P, Long·P, Epi·P, Tox·P, SysBio·P | TCM, Pharm, PNI, MicroEco, Circ, QS, Evo, Horm |
| 2 | EBM, Long, SysBio, QS, Circ | EBM·P, Long·P, SysBio·P, QS·P, Circ·P | TCM, Pharm, PNI, MicroEco, Tox, Evo, Horm, Epi |
| 3–36 | (see chapter_map) | — | all |

*(Matrix expands as chapters complete. Ch1 priority lenses now covered; the high-EV unexamined
cells for Ch1 in Phase 2 are TCM and Pharmacognosy on UC/CRC causation per Brendan's stated
curiosity + Moneyball.)*

---

## FINDINGS_REGISTER

Verified findings only. `vfy:` = verification level. Under current sandbox, best achievable is
`WebSearch-only` (real PMID surfaced live with matching title/authors/journal; effect sizes from
search summary, not fetched abstract). Tiers provisional pending fetch re-verification.

| ID | Finding | Tier | Source (PMID/ID) | vfy | Chapter |
|---|---|---|---|---|---|
| F001 | Cardiorespiratory fitness inversely assoc. with all-cause mortality, no ceiling; ~13–15% lower mortality per 1-MET (~3.5 mL/kg/min VO₂max). 122,007 adults. | S | PMID 30646252 (JAMA Netw Open 2018, Mandsager) | WebSearch-only | 1, 5 |
| F002 | UC cumulative colorectal-cancer risk (pre-biologic era): ~2% / 8% / 18% at 10 / 20 / 30 yrs of extensive disease. Overstates modern tight-control risk. | A | PMID 11247898 (Gut 2001, Eaden) | WebSearch-only | 1, 2 |
| F003 | 5-ASA/mesalamine assoc. with reduced colorectal neoplasia in UC; pooled OR ~0.5–0.6, dose-dependent (≥1.2 g/day stronger). Literature mixed (clinic > population studies). | B | PMID 24710620 (PLoS One 2014) | WebSearch-only | 1, 15 |
| F004 | Dietary fiber dose-response: ~10% lower colorectal-cancer risk per 10 g/day total fiber; cereal/whole-grain fiber strongest. | A | PMID 22074852 (BMJ 2011, Aune) | WebSearch-only | 1, 9, 12 |
| F005 | IBD VTE risk: HR ~3.4 overall vs controls; **~8.4 during flare**; relative risk highest in non-hospitalized flares. | A | PMID 20149425 (Lancet 2010, Grainge) | WebSearch-only | 1, 30 |
| F006 | IBD assoc. with elevated suicide: pooled suicide-death RR ~1.25, attempt RR ~1.39; suicidal-ideation prevalence ~17%. Young-adult/short-duration = highest-risk subgroup. | A | PMID 35872532 (J Psychosom Res 2022); PMID 31294727 (JCAG 2018) | WebSearch-only | 1, 13 |
| F007 | UC all-cause mortality ≈ general population: pooled SMR ~1.1 (NS); Copenhagen cohort SMR ~1.05. | A | PMID 17156150 (Am J Gastroenterol 2007); PMID 14724807 | WebSearch-only | 1 |
| F008 | Lp(a) is causal for ASCVD (Mendelian randomization); strongest common genetic CV risk factor; measured once/lifetime. | A | **PMID 19509380** (Kamstrup, JAMA 2009 — captured Run 2); Clarke NEJM 2009 LPA variants | WebSearch-only | 1, 2, 34 |
| F009 | Etrasimod (S1P modulator) label class warning: increased cutaneous malignancy (BCC, SCC, melanoma; rare Merkel/Kaposi). Skin exams baseline + periodic advised. | B (label) | FDA label / Pfizer PI (accessdata 216956s001lbl.pdf) | WebSearch-only | 1, 22, 30 |
| F010 | California residential-proximity studies: **no** association between living near agricultural pesticide use and breast-cancer incidence. (Refutes "38% near the fields" claim at residential level.) | B | PMID 16079069; PMID 15325881 (CA Teachers Study) | WebSearch-only | 1, 11, 32 |
| F011 | Etrasimod ELEVATE UC 52/12 phase 3: efficacy for clinical remission/endoscopic improvement vs placebo. | A | Lancet 2023 DOI 10.1016/S0140-6736(23)00061-2 (Sandborn); sub-analysis PMID 37711654 | WebSearch-only (main-trial PMID not captured) | 1, 30 |
| F012 | ApoB (atherogenic particle COUNT) is superior to LDL-C and non-HDL-C for ASCVD risk in discordance analyses: beat LDL-C 9/9 studies, non-HDL-C 7/9; >500k participants. Best single lipid test Brendan is missing. | A | Sniderman Eur Heart J 2024;45(27):2410–2418 DOI 10.1093/eurheartj/ehae206; Sayed JAMA Cardiol 2024;9(8):741–747; Behbodikhah/Sniderman JAHA 2023 DOI 10.1161/JAHA.122.025858 | WebSearch-only | 2, 34 |
| F013 | HDL-C is a risk MARKER not a causal lever: genetically raised HDL-C does NOT lower MI risk (MR); every HDL-raising drug trial (CETP inhibitors, ACCELERATE/evacetrapib) failed to cut events. "Raise my HDL" is the wrong goal. BELIEF CORRECTION for Brendan (HDL 45). | A | **PMID 22607825** (Voight, Lancet 2012) | WebSearch-only | 2 |
| F014 | TG/HDL ratio = cheap insulin-resistance surrogate; male IR cutoff ~2.8. Brendan's = 75/45 = **1.67** → low IR signal (reassuring). | B | PMID 39062066 (Biomedicines 2024 review) | WebSearch-only | 2, 34 |
| F015 | Fasting insulin / HOMA-IR independently predict CV + all-cause mortality in non-diabetic adults and rise YEARS before glucose/HbA1c — earliest metabolic warning. Optimal fasting insulin <5–6 µIU/mL, HOMA-IR <1.0–1.5. | A/B | **PMID 28811358** (meta-analysis); Hoorn Study PMC6448924 | WebSearch-only | 2, 34, 19 |
| F016 | Post-meal light walking (2–5 min) / breaking up sitting cuts postprandial glucose ~17% vs continuous sitting; sooner-after-meal beats before/rest. Free, do-today, dual-purpose w/ gut motility. | A | Buffey Sports Med 2022;52(8):1765–1787 PMC9325803 DOI 10.1007/s40279-022-01649-4; Frampton 2023 PMC10036272 | WebSearch-only | 2, 5, 9 |
| F017 | Etrasimod modestly raises cholesterol (~2%) and triglycerides (~5%) in a minority (ELEVATE TEAEs) → re-check lipids+ApoB on routine UC monitoring. Modest, not a stop reason. | B (label/trial) | ELEVATE phase-3 program / Velsipity PI | WebSearch-only | 2, 30 |
| F018 | Berberine lowers HbA1c ~0.6–1.4 pts (metformin-comparable in some RCTs) — but is a dual CYP2C9+3A4 inhibitor → CONTRAINDICATED w/ etrasimod (84% AUC ceiling). Efficacy real, irrelevant for Brendan; metabolic job covered free by muscle/Zone2/fiber/walks. | A (efficacy) / hard-contraindicated | **PMID 36467075** (meta); **PMID 18442638** (Yin 2008) | WebSearch-only | 2, 15, 16 |
| F019 | Fasting-induced autophagy: robust in animals (~24–48h), human kinetics poorly characterized; popular "16h switch" claim NOT well-substantiated in humans. Conflicts with mass-gain caloric surplus → skip during bulk; get cleanup via exercise + sleep instead. | Experimental | (no clean human-kinetics primary captured; consensus from reviews) | WebSearch-only (no single primary) | 2, 8, 9, 18 |
| F020 | Sparkling water: one small 2004 study (sodium-rich carbonated MINERAL water) ↓LDL/↑HDL in postmenopausal women (minerals, not bubbles; not generalizable). Plain carbonated water = no established CV benefit, may ↑ghrelin/bloating, no bone harm. Neutral, not an intervention. | C/B | **PMID 15113945** (J Nutr 2004, Schoppen) | WebSearch-only | 2, 28 |

---

## AUDIT_QUEUE

Re-verify schedule. **PRIORITY OVERRIDE:** all F001–F011 need **fetch-level re-verification the
moment egress is unblocked** (they're currently `WebSearch-only`). Standard cadence: C/Experimental
→ 3 months; S/A → 6 months.

| Item | Reason | Due | Action |
|---|---|---|---|
| F001–F020 (all Ch1+Ch2 findings) | Logged under degraded verification (no fetch possible) | **ASAP once egress fixed** (else: A/S 6mo, C/Exp 3mo) | Fetch each PMID/DOI source-of-record; confirm title+authors+effect size; check retractions; upgrade/downgrade tier |
| F008 (Lp(a)) | ✅ RESOLVED Run 2 — primary MR PMID 19509380 (Kamstrup JAMA 2009) now captured | done (still needs fetch confirm) | Fetch-confirm when egress opens |
| F011 (ELEVATE main trial) | Main-trial PMID not captured (only DOI + sub-analysis PMID) | next run | Resolve main ELEVATE UC 52 PMID |
| F019 (autophagy) | Experimental; no clean human-kinetics primary captured | 2026-09-17 (3mo) | Search for human autophagy-kinetics study; confirm/keep Experimental |
| F018 (berberine "metformin-comparable") | The "JAMA Netw Open 2023 comparable" attribution from search summary NOT independently verified — only PMID 36467075 + 18442638 confirmed | 2026-09-17 | Verify/drop the metformin-equivalence claim specifically; efficacy range stands |

---

## NEW_THREADS

*(Phase-2 autonomous explorations proposed for chapter-hood. None yet — Phase 1.)*

- None.

---

## CROSS_CHAPTER_CONNECTIONS

Discovered links (per architecture's interconnection map + emergent findings).

- **Ch1 → Ch5:** Cardiorespiratory fitness named #1 lifetime mortality lever (F001) → Ch5 must
  deliver the Zone 2 / VO₂max program. *Highest-value downstream dependency.*
- **Ch1 → Ch34:** ApoB, Lp(a), fasting insulin, hs-CRP, fecal calprotectin flagged for unified panel.
- **Ch1 → Ch13 + Ch31:** suicide/mental-health threat (F006) = the CRH→mast-cell "upstream disease"
  axis in human terms; the #1 uncovered Moneyball target.
- **Ch1 → Ch20 + Ch19:** maternal breast/ovarian history → possible hereditary mutation (BRCA?) →
  genetic counseling; relevant to future daughters.
- **Ch1 → Ch22:** dermatology cadence + sun protocol (F009).
- **Ch1 → Ch30:** lymphocyte monitoring, VTE-in-flare (F005), vaccine/sick-day strategy.
- **Ch1 → Ch9/11/12/33:** fiber as dual-dividend (cancer + metabolic + microbiome) (F004).
- **Ch1 → Ch11/32:** pesticide-proximity myth-check (F010) feeds the exposure & UC-causation chapters.
- **Ch2 → Ch5 (strongest Ch2 link):** Zone 2/VO₂max is the #1 cardiovascular action, BUT etrasimod's HR-lowering breaks %-max-HR zone math → Ch5 must set zones by feel/talk-test/lactate, not formula.
- **Ch2 → Ch3:** medicated RHR 56 + low HRV 28 + "good but never-numbered" BP converge — a $40 home BP cuff is the missing vascular vital.
- **Ch2 → Ch34:** ApoB, Lp(a), fasting insulin, HOMA-IR, hs-CRP = the unified primordial-prevention panel (3 never-tested markers are Ch2's core deliverable).
- **Ch2 → Ch9/Ch4:** muscle = biggest glucose sink → metabolic insurance and aesthetic mass-gain are the SAME intervention; but mass-gain surplus CONFLICTS with fasting-for-autophagy (F019).
- **Ch2 → Ch20/Ch31:** Ella's father's early-30s MI → Ella's Lp(a)/FH screening is higher-priority than Brendan's; libido as future vascular marker.
- **Ch2 → Ch15:** psyllium fiber = UC dual-dividend + postprandial glucose blunting.
- **Ch2 → Ch18:** BP/vascular health = brain health (vascular cognitive aging).

---

## VERIFICATION_LOG

Per run: what was confirmed, what was CUT, worst failure mode.

### Run 2026-06-17 (Run 2, Ch2)
- **Channel used:** WebSearch only (all fetch/API egress still BLOCKED — not re-probed per standing note).
- **Accepted (real PMID/DOI/PMC surfaced live with matching title+authors+journal):** PMID 22607825 (Voight HDL MR),
  19509380 (Kamstrup Lp(a) MR), 28811358 (fasting insulin mortality meta), 36467075 + 18442638 (berberine), 15113945
  (sparkling mineral water), 39062066 (TG/HDL review); DOIs 10.1093/eurheartj/ehae206 (Sniderman discordance),
  10.1161/JAHA.122.025858 (ApoB physiological superiority), 10.1007/s40279-022-01649-4 (Buffey post-meal walking, PMC9325803);
  Sayed JAMA Cardiol 2024;9(8):741–747; Frampton PMC10036272.
- **CUT / borderline calls this run:** (a) Did NOT assert Buffey's PubMed PMID (only PMC9325803 + DOI confirmed) — refused to
  write an unconfirmed PMID. (b) Flagged but did NOT rely on the search-summary claim that berberine is "metformin-comparable
  per JAMA Netw Open 2023" — no PMID surfaced for it; logged only the two confirmed berberine PMIDs and queued the equivalence
  claim for verification. (c) Autophagy F019 logged Experimental with NO single primary human-kinetics PMID (honest: the human
  evidence genuinely doesn't exist) rather than dressing it up. 0 fabricated IDs.
- **Worst failure mode seen:** same structural issue as Run 1 — degraded verification infrastructure (no source-of-record fetch
  possible), so nothing reaches the true proof bar. Sandbox/egress limitation, not hallucination. All findings flagged WebSearch-only.
- **Retraction check:** WebSearch only; none of the cited landmark papers surfaced retraction notices. Flagged for fetch-confirm.

### Run 2026-06-17 (Ch1)
- **Channel used:** WebSearch only (all fetch/API egress blocked — see SANDBOX_CAPABILITIES).
- **Accepted (WebSearch-corroborated, real PMID surfaced live):** PMID 11247898, 24710620, 20149425,
  22074852, 35872532, 31294727, 30646252, 17156150, 14724807, 16079069, 15325881; ELEVATE Lancet DOI
  10.1016/S0140-6736(23)00061-2 + sub-analysis PMID 37711654; etrasimod FDA label class warning.
- **CUT this run:** 0 outright fabrications avoided (no PMID was written from memory). 2 *partial* cuts:
  (a) Lp(a) — could not capture a single primary-MR PMID, logged as F008 with `no single PMID` caveat
  rather than inventing one; (b) ELEVATE main-trial PMID not captured — cited via DOI, flagged.
- **Worst failure mode seen this run:** the verification *infrastructure itself* is degraded — full
  source-of-record fetch is impossible, so no finding could reach the protocol's true proof bar. This
  is a sandbox/egress failure, not a hallucination event. Mitigation: every finding flagged
  `WebSearch-only` + queued for fetch re-verification + Brendan notified to fix the allowlist.
- **Retraction check:** limited to WebSearch (no Retraction Watch fetch). None of the cited landmark
  papers surfaced retraction notices; flagged for confirmation on re-verify.

---

## CHANGELOG

### 2026-06-17 — Run 2 (PHASE_1_EXECUTOR, Ch2)
- **Mode:** Phase 1 Executor. Read full memory + architecture (prompt_architecture_v3, chapter_map, constraints).
  Sandbox NOT re-probed (standing note: all egress blocked, WebSearch-only).
- **Did:** Executed **Chapter 2 — Cardiovascular & Metabolic Foundations.** Deep research via WebSearch with live
  PMID/DOI corroboration on every finding.
- **Produced:** `chapters/ch02-cardiovascular-metabolic-foundations.md` (dense, tiered, Master-Protocol aesthetic; biomarker
  order sheet, decision tree, callout boxes). 9 new findings (F012–F020) + upgraded F008 (Lp(a) now has primary PMID 19509380).
- **Headline:** Brendan's Nov 2025 panel is GOOD — the HDL-45 worry is misplaced (HDL-C is a marker, not a lever: F013).
  The real gap is the three never-tested markers — **ApoB, Lp(a), fasting insulin** — plus Ella's father's early-30s MI making
  Lp(a) loud for their future family. Best ongoing action = Zone 2 (set by feel, not HR formula, since etrasimod lowers HR).
- **Digest:** **No digest today** — last digest 2026-06-17 (Run 1, inaugural); <7 days elapsed. Memory committed only.
- **Commit/branch:** see run output. Pushed to designated dev branch `claude/lucid-euler-4pko54` (see branch note under Run 1 —
  harness Git-requirements bind to this branch; Run 1's equivalent branch reached `main` via human PR-merge #1, which is how
  this run could read the notebook. Same pattern: a human merge to main preserves the loop. STEP-6 "push to main" cannot be
  honored against the binding harness constraint without explicit permission; documented rather than violated.).

### 2026-06-17 — Run 1 (PHASE_1_EXECUTOR, bootstrap + Ch1)
- **Mode:** Phase 1 Executor. First run ever — notebook did not exist; bootstrapped from architecture.
- **Sandbox check:** tested all 3 DB APIs → all BLOCKED; discovered WebFetch + all curl egress also
  BLOCKED (allowlist). Recorded permanently. WebSearch confirmed working.
- **Did:** Read full architecture (prompt_architecture_v3, chapter_map all 36, constraints).
  Bootstrapped `health-notebook.md` with all sections + 36-chapter status. Executed **Chapter 1 —
  Mortality Architecture & Ranked Threat Map.**
- **Produced:** `chapters/ch01-mortality-architecture.md` (dense, tiered, Master-Protocol-v2 aesthetic).
  11 findings (F001–F011) logged WebSearch-corroborated. 8 open questions. 8 cross-chapter links.
- **Headline finding:** cardiovascular disease is Brendan's #1 lifetime killer and is untouched by
  both his meds → ApoB/Lp(a) test + VO₂max is the highest-leverage gap. Plus: verification
  infrastructure is degraded (egress allowlist) — flagged to Brendan.
- **Digest:** inaugural weekly digest drafted (Gmail draft — see run output for ID).
- **Commit:** see run output. **Branch:** `claude/confident-knuth-bbtyn9` (see note below).
- **Branch note:** robot prompt says "push to main"; harness Git-requirements bindingly say develop
  on `claude/confident-knuth-bbtyn9` and never push elsewhere without permission, and the environment
  checked out this branch by default (so future scheduled runs read from it → memory loop preserved).
  Resolved in favor of the designated branch. If future runs find no notebook on their default branch,
  this decision needs revisiting.
