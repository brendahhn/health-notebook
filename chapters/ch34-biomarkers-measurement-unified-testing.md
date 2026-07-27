# Chapter 34 — Biomarkers, Measurement & the Unified Testing Framework

> **Master Protocol v2 aesthetic.** This is the synthesis chapter the whole project has been
> pointing at: every biomarker, wearable signal, and screening test mentioned across Ch1–33,
> pulled into ONE ordered framework — what to test, why, how often, where, and what "better"
> looks like over 6 months / 1 year / 5 years. Verified new findings this run: **F515–F521**.
> Everything else is cross-referenced to its origin chapter, not re-derived.
>
> ⚠️ **PROVIDER-GATING (read first):** ordering, interpreting, and acting on labs is a clinician's
> job. This chapter designs the *menu* and explains the *why* so Brendan walks into GI / Haven /
> a physical able to ask for the right things and read the results. It prescribes nothing.
> Anything that would change a dose, med, or supplement carries ⚠️.

---

## §0 — THE ONE-SCREEN VERDICT

**Measurement is not the goal; it's the feedback loop that tells you whether the rest of the
system is working.** Brendan is 23 and asymptomatic-in-remission — the failure mode here is
*over-testing into anxiety and false positives*, not under-testing. The prompt's own hierarchy
applies: **remove noise before you add markers.**

Three tiers decide everything:

1. **🟢 THE CORE (do these — high signal, cheap, actionable):** fecal calprotectin, a
   comprehensive metabolic + CBC panel, **ApoB (F012)**, **Lp(a) once for life (F008)**,
   **fasting insulin/HOMA-IR (F015)**, hs-CRP (read against gut inflammation — F517),
   **omega-3 index (F516)**, vitamin D, ferritin **read against inflammation (F520)**, a full
   thyroid + testosterone panel once as a baseline (Ch19), and the **free wearable/physical-exam
   markers he isn't collecting**: HRR (F028), grip (F049), 10-s balance (F053), VO₂max estimate.
2. **🟡 THE CONDITIONAL (order only when a symptom or a positive screen justifies it):** SIBO
   breath test (F503/F504), serum PFAS (F438), RBC magnesium if he wants to verify his 480 mg
   (F519), DEXA (steroid-month gated, F408), semen analysis (only near trying-to-conceive, Ch20).
3. **🔴 THE SKIP (marketed, low-yield for a healthy 23yo):** **Galleri/MCED liquid biopsy
   (F515)**, DTC microbiome tests — GI-MAP/Viome **(F512)**, provoked heavy-metal urine panels
   **(F440)**, DUTCH/adrenal-fatigue panels **(F303)**, coronary calcium scan at 23 **(F029)**,
   continuous "biological age" clocks as anything but entertainment.

> 🥇 **The single highest-value testing move he is NOT making: fecal calprotectin on a schedule.**
> It is the one validated, non-invasive readout of the exact thing his meds are managing (F512,
> F514). Everything glamorous — liquid biopsy, microbiome kits — is downstream noise next to it.

---

## §1 — THE MASTER TESTING TABLE (organized by frequency)

Legend: **Tier** = evidence/priority. **∅** = he has never tested it. Provider orders/interprets all.

### 🩸 ONE-TIME BASELINE (measure once; rarely/never repeat unless flagged)

| Marker | Why (chapter) | Target / read | Note |
|---|---|---|---|
| **Lp(a)** ∅ | Causal, genetic, lifelong ASCVD risk (F008) | <75 nmol/L (<30 mg/dL) | Genetically fixed → **one test settles it forever.** If high, it raises the ApoB target, doesn't change today's actions at 23. Ella's family (premature MI, F029) is the higher-priority carrier. |
| **Testosterone (total + free), DHEA-S** ∅ | IBD→low-T gap (F292); baseline before any "T-boosting" (Ch19) | free T mid-range | One clean baseline now = the reference for any future dip; remission is the lever, not a booster (F296). |
| **TSH + fT4 + fT3 (± TPO-Ab)** ∅ | Maternal thyroid-cancer history (Ch19); rule out euthyroid drift | TSH ~1–2.5 | Family history is papillary-subtype-dependent (F310/F311) — screening question, not a panic. |
| **Homocysteine** ∅ | Vascular + cognitive risk, B-vitamin status (Ch18) | <9 µmol/L | Cheap; if high, methylation/B12-folate fix is trivial. |
| **Genetic UC panel** | — | **SKIP** (F496) | 241 loci, tiny effects, no action follows; family history gives 95% of the info free. |

### 🩸 QUARTERLY → SEMI-ANNUAL (the UC/inflammation loop)

| Marker | Why (chapter) | Target / read | Cadence |
|---|---|---|---|
| **Fecal calprotectin** 🥇 | The one validated gut-inflammation readout (F512/F514); rises before symptoms | <50 µg/g remission; 50–150 grey; >150–250 = re-flag GI | **q3–4 mo** in remission; sooner if symptoms. **The keystone test.** |
| **CBC w/ differential + ALC** | Etrasimod ~55% lymphocyte drop is expected & reversible (F471); watch *trend* not absolute | ALC dip normal; no link to infection <0.5 (F472) | q3–6 mo w/ GI (already partly ordered) |
| **hs-CRP** ∅ | CV inflammation (F517) **— but confounded by gut inflammation in UC** | <1 low / 1–3 avg / >3 high CV risk | q6 mo; interpret **beside calprotectin** — a flare raises CRP for gut reasons, not heart reasons |
| **CMP** (incl. **LFTs: ALP/GGT/ALT**) | PSC tail screen (F514); mesalamine/kidney monitoring | ALP/GGT persistently normal | q6 mo; **persistent ALP/GGT rise = PSC flag → GI ⚠️** |
| **Ferritin + iron + TIBC/transferrin sat** | IBD iron loss; **ferritin is an acute-phase reactant (F520)** | ID if ferritin <30 (no inflammation) **or <100 with inflammation** + TSat <20% | q6 mo; **do NOT trust the lab's generic <15–30 flag during active disease** ⚠️ |

### 🩸 ANNUAL (the longevity + metabolic panel)

| Marker | Why (chapter) | Target / read | Note |
|---|---|---|---|
| **ApoB** ∅ | Best single atherogenic marker, beats LDL-C (F012) | <80 mg/dL (optimal <60 long-horizon) | **The #1 lipid test he's missing.** Etrasimod nudges lipids ~2–5% (F017) → another reason to trend it. |
| **Fasting insulin + HOMA-IR** ∅ | Earliest metabolic warning, years before glucose (F015) | insulin <5–6 µIU/mL; HOMA-IR <1.5 | His TG/HDL 1.67 already reassures (F014) — insulin confirms. |
| **HbA1c + fasting glucose** ∅ | Standard glycemic screen | A1c <5.4% | A1c lags insulin; read together, not alone. |
| **Full lipid panel** | Trend on etrasimod (F017); HDL is a marker not a lever (F013) | non-HDL <100; **don't chase HDL** | His HDL 45 is fine — "raise HDL" is the wrong goal (F013). |
| **Omega-3 index** ∅ | He takes EPA but has never confirmed it works (F516) | **>8% optimal; 4–8% intermediate; <4% high-risk** | The one supplement he already pays for that he can't confirm is landing. |
| **Vitamin D (25-OH)** | Dual UC-relapse + immune lever (F478); migraine stack | 40–60 ng/mL | On 4000 IU already; confirm he's in range, not chasing higher. |
| **B12 + folate** | Energy, methylation, homocysteine input | mid-upper range | Cheap add to the annual draw. |
| **Cystatin C** ∅ | Cleaner kidney marker than creatinine **for a lifter** (F518) | eGFR-cys normal | Creatinine is inflated by muscle mass → cystatin C avoids a false "kidney" scare as he gains muscle. |
| **Uric acid** | Metabolic/renal; fructose & purine load | <6 mg/dL | One-line add. |
| **RBC magnesium** (conditional) | Serum Mg misses intracellular status (F519) | RBC Mg mid-range | Order **if** he wants to verify the 480 mg glycinate is landing ⚠️ (his dose is provider-managed, F463). |

### 🔬 NON-BLOOD, SCHEDULED (imaging, scopes, exams, free self-tests)

| Test | Why (chapter) | Cadence | Note |
|---|---|---|---|
| **Surveillance colonoscopy** | UC colorectal-cancer surveillance (F002/F003) | **Begins ~8 yr after UC diagnosis**, then risk-stratified **q1–3 yr**; **annual from diagnosis if PSC** (F514) ⚠️ | GI sets the exact clock off his diagnosis date + extent (pancolitis = higher tier). **Anchor this to his real dx year.** |
| **Dermatology skin check** | Etrasimod cutaneous-malignancy class warning (F009) | **q6–12 mo** ⚠️ | Already doing ~annually; q6 mo is defensible on the label. |
| **Dilated eye exam + macular-edema check** | Etrasimod macular-edema risk (F355); UV/pterygium (F400) | Baseline on-drug + periodic ⚠️ | Ask specifically about macular OCT given the drug. |
| **ENT / surfer's-ear (exostosis) baseline** | 70–80% lifetime near-certainty, irreversible (F055/F401) | Baseline now | His dad's bilateral surgery is the preview; vented plugs are the fix. |
| **DEXA (bone density)** (conditional) | Peak-bone-mass window closing ~26 (F406); UC erodes bone (F405) | **Gated on cumulative steroid months (F408)** ⚠️ | Not routine at 23 unless steroid exposure crosses the guideline threshold — GI decides. |
| **Blood pressure** | Midlife-BP→dementia window (F267) | Every visit | Already "good every time." |
| **VO₂max estimate** ∅ | #1 modifiable longevity metric (F040) | Baseline + q6–12 mo | Submaximal via Oura/watch/Cooper now; CPET optional. |
| **HRR (heart-rate recovery)** ∅ | Free, drug-resistant longevity metric (F028) | Monthly, from a workout | ≤12 bpm@1min = flag; >20 good. He isn't measuring it. |
| **Grip strength** ∅ | Mortality marker (F049) | Quarterly | $20 dynamometer; paddling already builds it. |
| **10-second single-leg balance** ∅ | Composite integration marker (F053) | Quarterly | Free; surfing already trains it. |

---

## §2 — 🔴 THE GALLERI / LIQUID-BIOPSY QUESTION (new finding F515)

Brendan asked directly whether GRAIL's **Galleri multi-cancer early-detection (MCED)** blood test
is worth it. **Honest answer for a 23-year-old: no — not now, and it's not close.**

> **F515 (Tier B — real test, wrong patient):** Galleri detects a shared cancer "signal"
> (methylated cell-free DNA) across many cancers. In **PATHFINDER** (Schrag et al., *Lancet* 2023;
> 402:1251–1260 — 6,662 adults **aged ≥50**), specificity was **99.5%** and positive predictive
> value **~43%**. It is **NOT FDA-approved, NOT USPSTF-recommended**, validated only in
> **older / elevated-risk** populations, and costs **~$949 out of pocket**.

**Why it fails for him specifically — the math, not the marketing:**
- **Base rates destroy PPV in the young.** PPV depends on how common cancer is in the tested group.
  At ≥50, cancer is common enough that a positive means something (~43% real). At 23, cancer is
  rare enough that even a 99.5%-specific test produces **mostly false positives** — each of which
  triggers anxiety + a cascade of scans/biopsies (real harm, real cost).
- **Early-stage sensitivity is the weak spot.** MCED sensitivity is heavily **stage-dependent** —
  it is at its worst for the early, curable-stage cancers you'd actually want to catch. A negative
  is *not* an all-clear.
- **His real cancer priorities are already covered and specific:** the **derm skin check (F009)**
  for the etrasimod cutaneous-malignancy warning, and the **UC surveillance colonoscopy (F002)** —
  both far higher-yield for his actual risk profile than a shotgun blood test.

**Verdict:** 🔴 SKIP at 23. Revisit ~age 45–50 if MCED tech has FDA approval + outcome data by then.
*(GRAIL's 2025 "PATHFINDER 2" press release claims a 7-fold detection bump — but it's a press
release, not peer-reviewed, and still an over-50 population. Doesn't move the verdict.)*

---

## §3 — 🏪 WHERE TO ORDER & WHAT IT COSTS (new finding F521)

> **F521 (Tier B / commercial, 2025–26 pricing — audit-queued for drift):** the market splits into
> **à-la-carte direct labs** (cheapest for a targeted panel) and **subscription platforms**
> (convenience + interpretation, priced per-marker). **Function Health ≈ $365/yr** (2 draws,
> **100+ biomarkers**, Quest-run, clinician notes). **InsideTracker ≈ $738/yr** effective
> (membership + Ultimate, **~54 biomarkers**). Both draw at **Quest**. Self-pay marketplaces
> (Ownyourlabs, Ulta Lab Tests, Jason Health, Marek/Quest consumer) let you buy individual tests
> à la carte with no membership.

| Service | Model | Rough cost | Best for | Watch-out |
|---|---|---|---|---|
| **Provider order (GI / Haven / PCP)** | Insurance | Often **$0–copay** | Calprotectin, CBC, CMP, ferritin, vit D — the medically-indicated core | Insurance may deny "optimization" markers (ApoB, insulin, omega-3) → pay cash for those |
| **À la carte (Ownyourlabs / Ulta / Jason)** 🥇 bang-for-buck | Pay per test | ApoB ~$15–30, Lp(a) ~$20, insulin ~$10, omega-3 index ~$50–75 | **A targeted panel of exactly the markers he's missing** | You self-order + self-interpret (bring results to provider) |
| **Function Health** best all-in-one | Annual sub | **~$365/yr** | Broad annual sweep + trend dashboard + clinician notes, 2 draws | 100 markers includes noise; don't act on every yellow flag |
| **InsideTracker** | Sub + test | **~$738/yr** | Athlete-flavored recs, integrates wearables | Fewer markers per dollar than Function |

**Recommended structure for Brendan (research-only):**
1. **Provider-ordered core** (calprotectin, CBC, CMP/LFT, ferritin, vit D) — through GI/Haven, likely covered.
2. **One à-la-carte "missing markers" panel** once a year — ApoB, Lp(a) *(once)*, fasting insulin,
   HbA1c, omega-3 index, homocysteine, testosterone/thyroid *(baseline once)*, cystatin C, uric acid.
   Cheapest path, ~**$150–250 cash/yr** after the one-time markers drop off.
3. **Function Health** *only if* he'd rather pay ~$365 for a done-for-you dashboard than assemble
   the à-la-carte panel himself. It's convenience, not better data.

> 💡 **Bang-for-buck engineer's estimate:** the provider-core + à-la-carte panel delivers ~95% of
> the decision-relevant information of a $738 InsideTracker year for **roughly a third the cost**.
> Subscriptions buy convenience and a dashboard, not signal.

---

## §4 — 📟 OURA ON ETRASIMOD: SIGNAL vs DRUG EFFECT

The medication shifts his baselines, so raw Oura numbers mislead unless read correctly.

| Oura metric | What etrasimod does to it | How to read it |
|---|---|---|
| **RHR ~56** | Etrasimod is **bradycardic** (S1PR-mediated, vagomimetic mechanism, F022) → his RHR is **drug-lowered**, not purely "elite fitness." | Don't over-credit it as fitness; watch **trend** and **night-time nadir shape**. |
| **HRV / RMSSD ~28** | S1P modulators show a **two-phase autonomic effect**: chronic use shifts toward sympathetic predominance + **lower HRV, esp. in men (F021)**. A meaningful slice of the "low 28" is **plausibly drug-related** — his true tone is likely better than the number. **But** the low RHR should mechanically *inflate* RMSSD, and it doesn't (F023) → some of it is real reduced vagal variability, not an artifact. | **Trend, never absolute.** Compare Brendan-to-Brendan across weeks, not Brendan-to-population. Rising 7-day trend = the win. |
| **HRV as early-warning** 🧬 | Independent of the drug: **wearable HRV shifts up to 7 weeks before IBD flares (F024)**. | This is the Moneyball payoff — his ring is a **passive flare radar** on the CRH→permeability axis. Signal, not diagnosis. |
| **Temperature deviation** | Etrasimod does **not** meaningfully move core temp; skin-temp deviation stays a valid **illness/inflammation** proxy. | A sustained temp rise + HRV drop + RHR rise = the classic "getting sick / brewing flare" triad — act on the *cluster*, not one metric. |

**Rule of thumb:** on this drug, **absolute numbers lie; multi-day trends and metric *clusters*
tell the truth.** One bad night is noise; a 7–14 day drift in HRV + RHR + temp together is signal.

---

## §5 — 🧮 THE CUSTOM SLEEP SCORE (v2 refinement)

v2 proposed a weighted formula. Refinement given the chapters:
- **Weight what actually predicts his outcomes:** total sleep is near-optimal at 7.5 h and the
  aging-clock data say chasing 8+ h isn't clearly better (F061) → **stop over-weighting duration.**
- **Up-weight *continuity* and *timing regularity*** — awakenings (his #1 problem is heat-driven,
  F059) and a stable schedule matter more for his UC/HRV than raw hours.
- **Proposed weights:** Efficiency/continuity **35%**, timing regularity **25%**, HRV-during-sleep
  trend **20%**, duration (band 7–8 h, penalize both tails) **15%**, resting HR nadir **5%**.
- **Best n=1 experiment (OQ18):** fix the bedroom (fan + airflow + mask), then watch whether
  awakenings fall and the 7-day HRV trend rises within ~4 weeks. That single change likely moves
  the score more than any supplement.

---

## §6 — 🚨 THE EARLY-WARNING DASHBOARD (stress-tested + expanded)

The point: catch a flare / metabolic drift / overtraining **before symptoms**. Read as a *cluster*.

| Domain | Green | 🟡 Watch | 🔴 Act (→ provider ⚠️) |
|---|---|---|---|
| **Gut (UC)** | Calprotectin <50; normal BMs | Calprotectin 50–150; HRV 7-day trend ↓ + temp ↑ (F024); soft stool creep | Calprotectin >150–250; blood/mucus; urgency → **GI** |
| **Autonomic/stress** | HRV trend stable/↑ | 3–5 day HRV ↓ + RHR ↑ cluster | Sustained 2-wk drift + symptom → stress-axis intervention (F025 breathing) |
| **Metabolic** | ApoB <80, insulin <6, A1c <5.4 | ApoB creeping, insulin 6–9 | ApoB >100 or insulin >12 → diet/Zone-2 + provider |
| **Overtraining** | Sleep/HRV/mood steady | RHR ↑ + HRV ↓ + poor sleep + heavy legs | Add deload; if T/energy tanks, baseline hormones (Ch19) |
| **Liver (PSC tail)** | ALP/GGT normal | Single mild ALP bump | **Persistent** ALP/GGT rise → **GI** (F514) ⚠️ |
| **Skin** | No new/changing lesions | New spot, monitor-photo | Changing lesion → **derm** (F009) ⚠️ |
| **Iron** | Ferritin OK for inflammation state | Ferritin 30–100 + fatigue | ID confirmed (F520) → provider iron plan ⚠️ |

---

## §7 — 🗓️ THE PERSONAL HEALTH CALENDAR (anchored to today, 2026-07-27)

*(Answers the Brain's linked calendar task. Dates are targets; providers set the exact clinical clock.)*

**Daily (Oura + free):** morning readiness glance (trend, not number), post-meal walk (F016),
1–2 breathing sets (F025).
**Weekly:** log HRR from one workout (F028); Sunday review of 7-day HRV/RHR/temp trend.
**Monthly:** grip + 10-s balance self-test (F049/F053); check screen-time + sleep-continuity trend.
**Quarterly (next ~2026-10):** **fecal calprotectin** + CBC w/ GI; VO₂max estimate re-check if in a Zone-2 block.
**Semi-annual (~2026-10 & 2027-04):** CMP/LFT, ferritin, hs-CRP w/ GI; **derm skin check** (~q6–12 mo).
**Annual (~2027 birthday, late Aug):** the "missing-markers" à-la-carte panel — ApoB, fasting
insulin/HOMA-IR, HbA1c, omega-3 index, cystatin C, uric acid, vit D re-check; **eye exam** (macular).
**One-time, do this year:** **Lp(a)**, **baseline testosterone + thyroid**, **homocysteine**,
**ENT surfer's-ear baseline**.
**Milestone (GI-anchored):** surveillance colonoscopy clock — **8 years post-diagnosis** (or annual
if PSC) → confirm his diagnosis year with GI and put the date on the calendar now (F002/F514) ⚠️.

**Training cycles (from Ch4/5):** run a modest lean-bulk (+200–350 cal) in ~3–6 mo blocks toward
180 lb (F035); VO₂max test at the start and end of any dedicated Zone-2/4×4 block (F040/F041);
plyometric micro-dosing 2×/wk in-season (F054). Deload when the overtraining cluster lights up.

---

## §8 — 📈 WHAT "IMPROVEMENT" LOOKS LIKE (6 mo / 1 yr / 5 yr)

| Horizon | UC/gut | Metabolic/CV | Fitness/longevity | Autonomic |
|---|---|---|---|---|
| **6 months** | Calprotectin stable <50; iron read correctly (F520) | ApoB baselined <80; insulin <6 confirmed | VO₂max estimate baselined + HRR logged | 7-day HRV trend *stable or rising* (Brendan-to-Brendan) |
| **1 year** | Zero symptomatic flares; calprotectin trend flat; surveillance clock set | omega-3 index >8%; ApoB trending down; A1c <5.4 | VO₂max ↑ measurably after a Zone-2 block; grip/balance top-quartile | HRV trend up; RHR nadir stable; flare-radar never triggered unnoticed |
| **5 years** | Long remission; bone banked before 26 (F406); no PSC signal | ApoB durably <70–80; Lp(a) known & filed; no metabolic drift | VO₂max defended into "Excellent"; still surfing hard | Resilient autonomic trend independent of drug baseline |

**The meta-metric:** not any single number, but whether the *trends* move the right way and the
*early-warning cluster* stays quiet. Health is the trendline, not the snapshot.

---

## §9 — LENS CONFLICTS & HONEST CALIBRATION

- **QS vs "rigidity is stress" (Part 5):** more data can become its own anxiety generator. The
  framework is deliberately tiered so he tests the **core** and consciously **skips the marketed
  noise** — measurement should lower stress (a flare radar), never raise it.
- **EBM vs commercial optimization culture:** Function/InsideTracker sell dashboards; the *data*
  is the same Quest blood. The evidence-based move is a **targeted** panel of markers that change
  a decision, not a 100-marker sweep chased for its own sake.
- **Confidence:** F515 (Galleri-skip), F520 (ferritin-in-inflammation), F518 (cystatin C) rest on
  strong guideline/trial evidence. F519 (RBC-Mg) is review-level (B). F521 (service pricing) is
  commercial and time-sensitive → audit-queued. All new IDs are WebSearch-corroborated, not
  fetch-verified (sandbox unchanged).

---

## KEY FINDINGS SUMMARY

1. **🥇 Fecal calprotectin on a quarterly schedule is the highest-value test he isn't running** —
   a validated, non-invasive readout of the exact process his meds manage (F512/F514). It beats
   every glamorous test in the space.
2. **F515 — Galleri/MCED liquid biopsy: SKIP at 23.** Validated only ≥50 (PATHFINDER, *Lancet*
   2023), not FDA/USPSTF-endorsed, ~$949; base rates make it mostly false positives in the young.
   His real cancer priorities (derm skin check F009, UC colonoscopy F002) are specific and covered.
3. **F520 — ferritin is an acute-phase reactant: read it against inflammation.** In active UC,
   iron deficiency is compatible with ferritin up to <100 (+ TSat <20%), not the lab's generic <30
   (ECCO/Dignass) ⚠️. Prevents missed iron deficiency behind a "normal" flag.
4. **F516 — omega-3 index >8% is the target;** he takes EPA but has never confirmed it's landing
   (>6.8% vs <4.2% = 34% lower all-cause mortality, Framingham/Harris). The cheapest "is my
   supplement working?" test he can buy.
5. **F517 — hs-CRP <1/1–3/>3 for CV risk, BUT confounded by gut inflammation in UC.** Interpret
   beside calprotectin; a flare raises CRP for gut reasons, not heart reasons.
6. **F518 — cystatin C is the cleaner kidney marker for a lifter** (creatinine is inflated by
   muscle mass) — avoids a false kidney scare as he gains mass.
7. **F519 — RBC magnesium, not serum, to verify his 480 mg** (serum misses intracellular
   deficiency) ⚠️ — conditional, only if he wants confirmation.
8. **F521 — testing economics:** provider-core + one à-la-carte "missing-markers" panel delivers
   ~95% of a $738 InsideTracker year for ~⅓ the cost. Function Health (~$365) buys a dashboard,
   not better data.
9. **Oura on etrasimod: trends and clusters, never absolute numbers.** RHR is drug-lowered (F022),
   HRV is partly drug-suppressed (F021) but still a real flare radar 7 wks out (F024); read RHR +
   HRV + temp as a cluster.
10. **The free markers he ignores are longevity gold:** HRR (F028), grip (F049), 10-s balance
    (F053), VO₂max estimate (F040) — no lab, no cost, strong mortality signal.
11. **Set the colonoscopy clock now:** surveillance begins ~8 yr post-diagnosis (annual if PSC,
    F514) — anchor it to his real diagnosis year with GI ⚠️.

**Cross-chapter connections:** this chapter is the convergence point — it operationalizes Ch1
(ApoB/Lp(a)/insulin/calprotectin), Ch2 (lipids/HOMA-IR), Ch3 (HRV/HRR interpretation), Ch5
(VO₂max), Ch19 (hormone baseline), Ch24 (DEXA/eye/ENT), Ch30 (ALC/CBC), and Ch33 (calprotectin
> DTC microbiome tests, LFT/PSC screen). **Open questions:** exact UC diagnosis year (sets the
colonoscopy clock); whether fixing the bedroom moves the HRV trend (OQ18); his actual VO₂max/HRR
baselines (OQ3/OQ12).

**Provider-gating:** everything here is research-only. ⚠️ specifically flags: colonoscopy timing,
DEXA (steroid-gated), macular-edema check, RBC-Mg/any Mg-dose change, iron-deficiency
interpretation, LFT/PSC interpretation, derm cadence. **Nothing in this chapter touches
CYP2C8/2C9/3A4.**
