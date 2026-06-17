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
| 2 | Cardiovascular & Metabolic Foundations | not-started | — | — |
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

**Progress: 1 / 36 complete.** Phase 2 (organism mode) begins when all 36 are complete.

---

## LENS_COVERAGE_MATRIX

13 lenses: PNI · SysBio · MicroEco · Tox · Circ · EBM · QS · Evo · Horm · Long · Epi · Pharm · TCM.
Per chapter, its PRIORITY LENSES are listed; `P` = ran this run as a priority lens. In Phase 2,
the cross-examination job (B2) fills *non-priority* lenses on completed chapters (mark `X`).

| Ch | Priority lenses (from chapter_map) | Ran (P) | Phase-2 cross-exam pending |
|---|---|---|---|
| 1 | EBM, Long, Epi, Tox, SysBio | EBM·P, Long·P, Epi·P, Tox·P, SysBio·P | TCM, Pharm, PNI, MicroEco, Circ, QS, Evo, Horm |
| 2–36 | (see chapter_map) | — | all |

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
| F008 | Lp(a) is causal for ASCVD (Mendelian randomization); strongest common genetic CV risk factor; measured once/lifetime. | A | (AHA scientific statement + MR literature; specific PMID not captured this run) | WebSearch-only (no single PMID) | 1, 2, 34 |
| F009 | Etrasimod (S1P modulator) label class warning: increased cutaneous malignancy (BCC, SCC, melanoma; rare Merkel/Kaposi). Skin exams baseline + periodic advised. | B (label) | FDA label / Pfizer PI (accessdata 216956s001lbl.pdf) | WebSearch-only | 1, 22, 30 |
| F010 | California residential-proximity studies: **no** association between living near agricultural pesticide use and breast-cancer incidence. (Refutes "38% near the fields" claim at residential level.) | B | PMID 16079069; PMID 15325881 (CA Teachers Study) | WebSearch-only | 1, 11, 32 |
| F011 | Etrasimod ELEVATE UC 52/12 phase 3: efficacy for clinical remission/endoscopic improvement vs placebo. | A | Lancet 2023 DOI 10.1016/S0140-6736(23)00061-2 (Sandborn); sub-analysis PMID 37711654 | WebSearch-only (main-trial PMID not captured) | 1, 30 |

---

## AUDIT_QUEUE

Re-verify schedule. **PRIORITY OVERRIDE:** all F001–F011 need **fetch-level re-verification the
moment egress is unblocked** (they're currently `WebSearch-only`). Standard cadence: C/Experimental
→ 3 months; S/A → 6 months.

| Item | Reason | Due | Action |
|---|---|---|---|
| F001–F011 (all Ch1 findings) | Logged under degraded verification (no fetch possible) | **ASAP once egress fixed** (else 2026-09-17) | Fetch each PMID/DOI source-of-record; confirm title+authors+effect size; check retractions; upgrade/downgrade tier |
| F008 (Lp(a)) | No single PMID captured; cited via AHA statement + MR body | next run | Resolve a specific primary MR PMID (e.g., causal Lp(a) MR) via WebSearch/fetch |
| F011 (ELEVATE main trial) | Main-trial PMID not captured (only DOI + sub-analysis PMID) | next run | Resolve main ELEVATE UC 52 PMID |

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

---

## VERIFICATION_LOG

Per run: what was confirmed, what was CUT, worst failure mode.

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
