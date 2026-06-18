# Chapter 3 — Heart, HRV & Autonomic Health

> **Brendan Health System · Master Protocol v2 aesthetic**
> Researched 2026-06-18 · Phase 1 Executor run · Priority lenses: **EBM · Quantified-Self · PNI · Longevity · Systems Biology**
> Verification regime this run: **WebSearch-corroborated** (egress allowlist blocks all fetch/API — every PMID below was surfaced live this run with matching title/journal; flagged `vfy:WebSearch-only` and queued for fetch re-verification). Evidence tiers: **S** (multiple strong RCTs/MA, causal) · **A** (strong observational or single good MA) · **B** (mechanism + limited human data) · **C** (plausible mechanism, thin/indirect) · **Experimental**.

---

## 0 · The one-paragraph version (read this even if you read nothing else)

Your HRV of **28 (RMSSD)** and RHR of **56** are not the emergency the number makes them feel like — and here's the twist most people miss: **a low resting heart rate should *inflate* RMSSD, not depress it.** RMSSD is mathematically tied to how slow your heart beats (longer gaps between beats = more room for variability). So the fact that you have a *low* heart rate AND a *low* HRV means the low number is **real signal, not a bradycardia artifact** — but a big chunk of it is plausibly **the drug**, because the best-studied S1P modulator (fingolimod) shifts the autonomic balance toward sympathetic *and lowers HRV over months, especially in men*. You started tracking *after* Velsipity with no clean baseline, so you literally cannot know your pre-drug tone. **Verdict: stop optimizing the absolute number. Optimize the *trend* and your *response* to interventions.** The two interventions with the best evidence to move it — and they happen to be the two that hit your actual upstream problem (the CRH→stress axis) — are **slow-paced breathing (~6 breaths/min)** and **aerobic exercise**. taVNS, which you're doing, has the *weakest* evidence of the three for moving the specific number you track. And the single highest-value reframe in this whole chapter: **your Oura HRV trend may be an early-warning radar for UC flares up to 7 weeks out** — that's the Moneyball play.

---

## 1 · Decoding your numbers: HRV 28, RHR 56, "long slow strong pumps"

### 1.1 What HRV actually is (the mechanism, with the analogy)

Your heart is **not** a metronome. A healthy heart speeds up a touch on every in-breath and slows on every out-breath (respiratory sinus arrhythmia). That beat-to-beat jitter is **HRV**, and **RMSSD** (the metric Oura reports) is the cleanest index of the *parasympathetic / vagal* brake on your heart.

> 🧠 **Analogy:** Think of two hands on the steering wheel. The **sympathetic** hand pushes the accelerator (fight-or-flight); the **parasympathetic/vagal** hand rides the brake (rest-and-digest). HRV is a measure of *how lively the brake hand is.* High HRV = a responsive, well-rested brake that can react instantly. Low HRV = a stiff brake, either because the accelerator is pinned down (stress, poor fitness) or because something is dampening the brake's wiring (a drug, age, illness).

**HRV is a genuine biomarker, not wellness theater.** In the Framingham cohort (736 elderly, free of CHD), reduced HRV independently predicted cardiac events and mortality over follow-up `[A]` *(Tsuji, Circulation 1996, PMID 8941112)*. Depressed HRV predicts outcomes across dozens of populations. So the metric deserves respect — **but the absolute value across *different people on different drugs* is treacherous**, for the reason in 1.2.

### 1.2 The confound nobody told you about: RMSSD is glued to heart rate `[A]`

> ⚠️ **THE KEY INSIGHT OF THIS CHAPTER.** RMSSD has a **strong, non-linear *inverse* relationship with mean heart rate.** Slower heart → longer R-R intervals → mechanically *more* room for beat-to-beat variation → *higher* RMSSD, independent of any change in actual vagal tone. *(de Geus, Psychophysiology 2019 — "Should HRV be corrected for heart rate?")* `[A]`

Now apply it to you:

| Your reading | What it "should" do to RMSSD | What's actually happening |
|---|---|---|
| RHR **56** (low, drug-lowered) | Push RMSSD **UP** | Yet your RMSSD is **low (28)** |

**This matters enormously.** If your low heart rate were quietly inflating your HRV, we'd worry the "28" was hiding even worse tone. The opposite is true: your slow heart is working *against* the low number, and it's *still* low. That tells us the 28 is **not a measurement artifact** — there is a real reduction in vagally-mediated variability. The question is *why*, and the answer splits into "the drug" and "you."

### 1.3 "Long, slow, strong pumps" — the EKG description

That phrase describes **sinus bradycardia with good stroke volume** — a slow, forceful, regular beat. In a 23-year-old this is usually a *good* thing (athletic hearts do it). In your case it is **partly pharmacological** (see §2). It is not the same as HRV: you can have a low, strong, regular beat (good pump mechanics) *and* a stiff vagal brake (low HRV) at the same time. They're measuring different things — pump output vs. autonomic flexibility.

---

## 2 · How much of your low HRV is etrasimod vs. *you*? (Your headline question)

**Honest answer up front: it cannot be cleanly separated, because you have no pre-Velsipity baseline.** But we can bound it with mechanism and the S1P-modulator literature.

### 2.1 The mechanism of the slow heart `[B]`

S1P modulators (etrasimod, fingolimod, ozanimod) bind sphingosine-1-phosphate receptors. **S1PR3 agonism opens G-protein-gated inwardly-rectifying potassium channels (GIRK / I_KACh) in your pacemaker cells — the *exact same channel acetylcholine opens when your vagus nerve fires.*** *(narrative review PMC9685213; mechanism papers on fingolimod)* `[B]`

> 🧠 **Analogy:** The drug picks the same lock the vagus nerve uses. Pharmacologically, it's a **vagus-nerve impersonator** at the pacemaker — a "vagomimetic" effect. That's why your heart slowed down on it.

### 2.2 The time-course twist — this is the part that reframes your number `[B]`

The fingolimod autonomic literature (best-studied S1P modulator) shows a **two-phase story**:

| Phase | Effect on autonomic balance | Effect on HRV |
|---|---|---|
| **First dose / first day** | ↑ Parasympathetic (vagomimetic) | RMSSD, pNN50, HF **rise**; LF/HF falls |
| **~3 months → 1 year of daily dosing** | **Shift toward *sympathetic* predominance, especially in men** | HRV parameters **LOWER than baseline** |

*(Effect of fingolimod on cardiac autonomic regulation, PMID 26362903; sequence-of-alterations PMC6931564)* `[B]`

> 💡 **What this means for you:** You are ~1.5 years into daily dosing. If etrasimod behaves like fingolimod, **a meaningful slice of your "28" is the drug pushing your autonomic balance sympathetic-ward — not a verdict on your intrinsic tone.** Translation: *your real, drug-free autonomic fitness is probably better than the number suggests.* That's reassuring.

### 2.3 The honest caveat that keeps this at tier B, not A

**Etrasimod is NOT fingolimod.** Etrasimod is more receptor-selective (S1P1/4/5, largely *sparing* S1PR3), which is *why* its first-dose bradycardia is milder and **ELEVATE required no dose titration** — patients started straight at 2 mg `[B-label]`. Because S1PR3 is the cardiac-mischief receptor, etrasimod's chronic autonomic footprint *may be smaller* than fingolimod's. **There is no published etrasimod-specific HRV dataset.** So:

> 📋 **Confidence calibration:** "Some of your low HRV is the drug" = **plausible, mechanism-supported extrapolation (tier B)**, NOT proven for etrasimod. We're reasoning from its receptor cousin. Don't over-claim it to Ella as fact — say *"the drug is part of it, the literature on similar drugs suggests so, but we can't measure exactly how much."*

### 2.4 What's left for "you" to own

After the drug, the modifiable contributors to a low RMSSD that fit *your* profile precisely:
- **Low cardiorespiratory fitness** — no dedicated Zone 2, vagal tone tracks aerobic fitness (§4.2). *Biggest lever.*
- **Acute stress + the scroll loop** — your documented stress pattern (pharmacy logistics + Ella intensity + coworker friction → spiral, then phone). Sympathetic drive 3.5–4 hrs/day of IG/TikTok is not autonomically neutral.
- **Heat-fragmented sleep** — you wake 1–2×/night from heat; HRV is measured overnight and is exquisitely sleep-quality-sensitive (Ch7 territory).
- **No alcohol-free confound issues** (good — you drink ~1×/month).

---

## 3 · The goal is NOT "lowest RHR" — it's autonomic *balance* (and a safe floor)

You said you want to push RHR lower "but not to dangerous levels." Right instinct, wrong target. Here's the reframe:

> 🎯 **Reframe: "lowest number" → "most responsive system."** A heart that sits at 56 and can *drop fast after exercise* (§5) and *swing with your breath* (HRV) is healthier than one parked at 48 with a stiff, unresponsive autonomic system. Chase **responsiveness**, not a low static digit.

### 3.1 The safe floor on a bradycardic drug `[B-label]`

Etrasimod is **already lowering your HR pharmacologically.** Stacking aggressive HR-lowering behaviors on top is where "lower is better" stops being true.

- **First-dose data:** 33% of ELEVATE patients had a nadir HR <60 within 4 hrs of dose 1; the effect was dose-dependent and transient *(EMA Velsipity EPAR; ECCO P476 conduction-abnormalities abstract)* `[B-label]`.
- **Label trigger for monitoring:** resting HR <50, or pre-existing AV block / recent MI → 4-hr first-dose cardiac monitoring. You cleared initiation fine.
- **Practical floor:** there is **no evidence you should try to drive resting HR into the 40s on this drug.** A medicated resting HR in the **mid-50s is fine and expected.** If you ever see sustained resting HR **<50, lightheadedness, or "skipped/fluttering" beats → that's a GI/cardiology conversation, not a flex.**

> ⚠️ **PROVIDER-GATED** — Any deliberate attempt to further lower resting HR, or new symptoms of slow/irregular heartbeat on etrasimod, should be discussed with your GI team. Research only; the drug's bradycardic + AV-conduction effect changes the risk math. Do not self-experiment toward a lower number.

---

## 4 · What actually raises HRV — ranked by evidence (your "do this" tier list)

This is the section to act on. Ranked by **evidence quality × fit to your CRH/stress problem (Moneyball)**, not by hype.

### 🥇 TIER 1 — DO THESE (strong evidence, hits your upstream problem)

**① Slow-paced breathing / HRV biofeedback (~6 breaths/min, "resonance frequency")** `[A]`
- **Evidence:** Meta-analysis of 24 RCTs / 484 participants: HRV biofeedback cut stress & anxiety with **Hedges' g ≈ 0.83** (a *large* effect) *(Goessl, Psychological Medicine 2017, PMID 28478782)*.
- **Mechanism:** Breathing at ~6/min hits the cardiorespiratory **resonance frequency (~0.1 Hz)** where heart rate and breathing synchronize, driving large blood-pressure oscillations that train the **baroreflex** over time — literally exercising the vagal brake.
- **Your fit:** You already do **4-7-8 and cyclic sighing.** Both are in the right family. 4-7-8 is ~4–5 breaths/min (even slower — fine). **Cyclic sighing (double-inhale + long exhale) beat other breathwork for mood/physiology in head-to-head work and is the single most time-efficient pick.** This is *the* lever for the CRH→mast-cell→gut axis — the #1 thing neither etrasimod nor mesalamine touches.
- **Dose:** 5 min/day, daily. Anchor it to an existing habit (your pre-sleep breathwork slot, or post-scroll as a circuit-breaker).
- **How you'll know it's working (QS):** see §6 — track the *morning-after* HRV trend, not the session.

**② Aerobic exercise / Zone 2** `[A]` — *dual-dividend, compounding*
- **Evidence:** Meta-analysis of 16 RCTs / 623 healthy adults: exercise training raised **RMSSD with SMD ≈ 0.84** plus SDNN and HF power *(PMID 39015867)*. Benefit shown up to age ~68 → it compounds for decades.
- **Your fit:** You have **no dedicated Zone 2** right now. This is the biggest *structural* HRV gap you have, and it's the same intervention as Ch2's #1 cardiovascular lever and Ch5's whole program. **One action fixes three chapters.**
- ⚠️ **Etrasimod note:** because the drug lowers your HR, **do NOT set Zone 2 by a %-max-HR formula** — it will mislead you. Use talk-test / RPE / nasal-breathing (full programming → Ch5). *(carried from Ch2 cross-link)*

### 🥈 TIER 2 — WORTH DOING (good evidence, supporting role)

**③ Sleep quality** `[A]` — overnight HRV *is* a sleep-quality readout; fixing your heat-driven awakenings (Ch7) will move the number directly. Dual-dividend with UC and migraines.

**④ Consistency / not chasing the daily number** `[QS]` — single-night HRV is noisy (alcohol, late meal, hard session, illness, even measurement position all swing it). The **7-day rolling average** is the signal.

### 🥉 TIER 3 — KEEP, BUT KNOW THE EVIDENCE IS THINNER

**⑤ taVNS (transcutaneous auricular vagus nerve stimulation)** `[C/B]` — **honest pushback.**
- A 2025 randomized crossover (78 healthy adults, multiple frequency/pulse-width protocols) found taVNS **acutely raised SDNN but did NOT significantly raise RMSSD** — i.e., it did *not* move the specific vagally-mediated index your Oura reports *(Biomedicines 2025, PMC11940630)*.
- **Translation:** taVNS is safe and may nudge *overall* HRV, but the evidence that it durably raises *your tracked RMSSD number* is weak and mixed. It is **not** a substitute for breathing + exercise.
- **Verdict:** fine to keep if you enjoy it; **don't expect it to be the thing that moves your Oura trend, and don't prioritize it over Tier 1.**

> ❌ **Belief check:** "I do cyclic sighing, 4-7-8, AND taVNS, so my vagal tone should be high." The first two have strong evidence; taVNS for *your* metric does not. Three interventions ≠ three times the effect when one of them barely moves the needle. Concentrate effort on the breathing + build the aerobic base.

---

## 5 · Heart Rate Recovery (HRR) — the free longevity metric you're not using `[A]`

You track resting HR and HRV. **You're missing the cheapest, most predictive cardiac-autonomic test there is, and you can do it with no equipment.**

- **What it is:** how many beats per minute your HR *drops in the first 60 seconds* after you stop hard exercise. The drop is **vagal reactivation** — the brake hand grabbing the wheel back.
- **The evidence `[A]`:** In 2,428 adults, an HRR of **≤12 bpm at 1 minute roughly *doubled* mortality risk**, independent of fitness and imaging *(Cole, NEJM 1999;341:1351–57)*. An abnormal HR *profile* during/after exercise also predicts sudden death *(Jouven, NEJM 2005, NEJMoa043012)*. A later pooled analysis (>40,000) tied poor HRR to ~68% higher all-cause mortality.
- **Targets (rule of thumb):** **>12 bpm = pass; >20 bpm at 1 min = good; >50 bpm at 2 min = excellent.**

> 🛠️ **Do-it-yourself protocol (this week):** After a hard effort (last surf paddle sprint, a Zone 2 finisher, or a flight of stairs at pace), note your HR, **stand/walk easy for 60 s, note it again.** Subtract. Track monthly. It's a direct readout of the *responsiveness* you actually care about — and unlike RMSSD it's **far less contaminated by the drug** because it measures a dynamic *change*, not a static level.

> ⚠️ Etrasimod caveat: the drug lowers your *baseline* HR, which can modestly compress the absolute recovery numbers. Track *your* trend over months, not against population tables.

---

## 6 · The Quantified-Self playbook: how to actually use your Oura (so the number serves you, not the reverse)

> 🧭 **Core principle:** Your absolute HRV is contaminated (drug + no baseline). Your **trend and your reactivity are clean.** Build the whole practice around trend and reactivity.

**The 4 things to track and what each tells you:**

| Metric | What it reads | How to use it |
|---|---|---|
| **HRV 7-day rolling avg** | Cumulative autonomic load | Your real baseline. Watch the *direction*, ignore single nights. |
| **HRV night-to-night drop** | Acute stressor (alcohol, late meal, hard session, **illness/flare brewing**) | A sudden multi-day dip with no obvious cause = §7 alarm. |
| **RHR overnight trend** | Recovery + early illness | Rising RHR + falling HRV together = your body is fighting something. |
| **HRR (manual, monthly)** | Vagal reactivity / fitness | The drug-resistant fitness readout. Should rise as Zone 2 builds. |

**Run one clean n=1 experiment (your wheelhouse):** Do **5 min/day of cyclic sighing for 3 weeks**, change nothing else, and compare your 7-day HRV average before vs. after. If it rises and your subjective stress drops, you've *personally validated* the Tier-1 evidence. If it doesn't move but you feel calmer, the subjective win still counts (HRV is one readout, not the scoreboard).

---

## 7 · 🧬 THE MONEYBALL PLAY: your Oura HRV as a UC-flare early-warning radar `[A]`

This is the highest-value finding in the chapter and it connects directly to your #1 uncovered therapeutic target.

- **The study `[A]`:** The IBD Forecast Study (Hirten et al., Mount Sinai; **309 IBD patients, 36 states**) found that **circadian patterns of HRV differ significantly between flare and remission, and that HRV, resting HR, steps, and oxygenation were significantly altered up to *7 weeks before* both inflammatory and symptomatic flares** — using ordinary consumer wearables (Apple Watch, Fitbit, **Oura**) *(Gastroenterology 2025, PMID 39826619)*.

> 💡 **Why this is huge for you specifically:**
> - You already wear an Oura 24/7. You already have the instrument.
> - Your disease is **stress-triggered** ("hard talks with Ella → stomach drops and aches for days"). The CRH→mast-cell→gut-permeability cascade is an *autonomic* event before it's a symptomatic one — and **HRV is the autonomic readout.** The wearable is watching the exact pathway neither of your meds covers.
> - This converts your "annoying low HRV number" into a **defensive sensor**: a sustained, unexplained multi-week downward drift in your HRV trend (especially with rising RHR) is a *prompt to tighten the controllables* (sleep, stress tools, psyllium, check-in with GI) **weeks before** symptoms — when intervention is cheapest.

> ⚠️ **PROVIDER-GATED / interpretation guardrail:** This is a **signal, not a diagnosis.** Do NOT change medication or self-treat based on an Oura dip. The play is: *trend down for 2–3+ weeks with no lifestyle explanation → escalate your stress/sleep tools and mention it to your GI team* (and consider it alongside an objective marker like fecal calprotectin, Ch34). It is an early-warning prompt to *act on the controllables and get checked*, full stop.

**This single finding reframes the whole chapter:** the goal of tracking HRV isn't a vanity score — it's **running a continuous, passive surveillance system on your upstream disease.**

---

## 8 · Cardiac screening: Ella's father's early-30s heart attack

You asked what his MI means for *you*. The honest, slightly counterintuitive answer:

> 🔑 **It's far more *Ella's* screening flag than yours — but it changes your *shared* environment.**

- **Genetics:** A first-degree relative (parent) with **premature** MI roughly **doubles the odds of having coronary calcium (OR ≈ 1.94 for CAC>0)** and is a recognized "risk-enhancing" factor *(AHA/ACC family-history literature; CAC consortium data)* `[A/B]`. **That risk flows to Ella, who shares his genes — not to you.** Her father's early event makes **her** Lp(a) + ApoB + (later) CAC screening a genuine priority. This is the most important takeaway: *the research that protects your future family here is mostly Ella's panel.*
- **Your shared environment:** What you *do* share is a household, diet, and stress climate when you live together. The lever you control is the lifestyle you build *together*.
- **For you personally:** your own cardiac flag comes from **your** Ch2 findings (ApoB, Lp(a) — the once-in-a-lifetime test; modern risk assessment combines Lp(a) + ApoB + CAC when family history is strong). Ella's dad doesn't add to *your* genetic risk, but it's the reason to make the lipid-particle panel a *couple* project.

> 📋 **Action (research-only, take to providers):**
> - **Ella:** her father's premature MI → discuss Lp(a) (once) + ApoB with her PCP; CAC is a *future* (30s+) tool, not now.
> - **You:** the Ch2 panel stands — ApoB + Lp(a). CAC is not indicated at 23.
> ⚠️ **PROVIDER-GATED** — screening decisions belong to your/Ella's clinicians.

---

## 9 · Cold exposure & the bradycardic-drug caveat `[C]`

V2 already covers cold for UC. The autonomic-specific addition:

- **"Autonomic conflict" `[C]`:** Sudden cold-water immersion fires **two opposite reflexes at once** — cold-shock *tachycardia* (sympathetic) + diving-reflex *bradycardia* (parasympathetic, triggered by cold on the face/breath-hold). The simultaneous co-activation can trigger arrhythmia in vulnerable people *(Shattock & Tipton, J Physiol 2012, PMID 22547634)*.
- **Your overlay:** etrasimod adds a **baseline bradycardia + slowed AV conduction**, i.e., it's already pushing on the *parasympathetic/AV* side of that conflict. There is **no etrasimod-specific cold-water data**, so this is mechanistic caution, not demonstrated risk.

> ⚠️ **PROVIDER-GATED, low-confidence, but worth knowing:** This is **not** about surfing in a wetsuit (gradual entry, body insulated — low concern; surfing never phases out). It *is* a yellow flag on the **cold-plunge / ice-bath trend** and on hard unhabituated **face-first cold immersion / duck-dives into very cold water without acclimation.** If you ever add deliberate cold plunges: habituate gradually, never alone, don't combine with breath-holds, and run it past your GI/cardiology given the drug. The cold-shock response *habituates* with repeated graded exposure, which is the safe on-ramp.

---

## 10 · Quick-reference card

```
HEART / HRV / AUTONOMIC — BRENDAN CHEAT SHEET
─────────────────────────────────────────────
YOUR NUMBERS      RHR 56 (med) · RMSSD ~28 · no pre-drug baseline
READ IT AS        Trend & reactivity = signal. Absolute value = contaminated.
WHY LOW           ~part drug (S1P sympathetic shift, men, chronic) + part
                  fitness/stress/heat-sleep. NOT a bradycardia artifact.
GOAL              Responsiveness, NOT lowest digit. Mid-50s RHR is fine.

MOVE THE NEEDLE   🥇 Cyclic sighing / slow breath ~6/min, 5 min daily (g≈0.83)
                  🥇 Zone 2 aerobic base (RMSSD SMD≈0.84) — set by FEEL not %HR
                  🥈 Fix heat-fragmented sleep (Ch7)
                  🥉 taVNS — keep if you like it, weak for RMSSD, don't prioritize

NEW METRIC        Heart Rate Recovery: HR drop in 60s after hard effort.
                  >12 pass · >20 good · >50 @2min excellent. Track monthly.

MONEYBALL         Oura HRV trend = UC-flare early radar (alters up to 7 wks pre-flare).
                  Sustained multi-week dip → tighten controllables + tell GI.
                  ⚠️ Signal not diagnosis. Never change meds off a wearable.

SAFETY            ⚠️ Don't chase RHR into 40s on etrasimod. RHR<50 / dizzy /
                  flutter = GI/cardiology. Cold plunges = provider-gate.

ELLA              Her dad's early-30s MI = HER Lp(a)/ApoB flag (genes), not yours.
                  Your cardiac panel = Ch2 (ApoB, Lp(a)). Build lifestyle together.
```

---

## KEY FINDINGS SUMMARY — Chapter 3

**Top conclusions**
1. **Your low HRV is real signal but heavily contaminated.** RMSSD is inversely tied to heart rate, so your low RHR should *inflate* RMSSD — the fact it's still low means it's not an artifact `[A]`, but the S1P-modulator literature (fingolimod: chronic sympathetic shift, lower HRV, esp. men, PMID 26362903) means **a meaningful slice is plausibly the drug `[B]`** — so your true autonomic tone is likely better than "28" implies. Etrasimod-specific data don't exist; this is a mechanism-based extrapolation, not proof.
2. **Goal = autonomic responsiveness, not lowest RHR.** Mid-50s medicated RHR is fine; deliberately chasing lower on a bradycardic + AV-slowing drug is provider-gated and unsupported.
3. **Evidence-ranked HRV levers:** slow breathing ~6/min (Goessl MA, g≈0.83, PMID 28478782) `[A]` and aerobic/Zone 2 (RMSSD SMD≈0.84, PMID 39015867) `[A]` are tier 1 and both hit the CRH/stress axis; **taVNS raised SDNN but not RMSSD in RCT — weakest for the metric he tracks** `[C/B]` (honest pushback on his current practice).
4. **Heart Rate Recovery is a free, drug-resistant longevity metric he isn't using** — HRR ≤12 bpm/min ≈ doubled mortality (Cole NEJM 1999) `[A]`. Self-measurable.
5. **🧬 MONEYBALL HEADLINE:** Hirten 2025 IBD Forecast (309 pts, PMID 39826619) — wearable HRV shifts up to **7 weeks before UC flares.** His Oura becomes a passive early-warning sensor on the exact CRH→mast-cell→permeability axis neither med covers. Signal, not diagnosis (provider-gated).
6. **Ella's father's early MI is primarily Ella's screening flag (genetic), not Brendan's** `[A/B]` — parental premature MI ~doubles odds of coronary calcium (OR≈1.94). Brendan's cardiac panel remains the Ch2 ApoB/Lp(a) play.
7. **Cold-water "autonomic conflict"** (Shattock/Tipton 2012) + etrasimod's baseline bradycardia = a provider-gated yellow flag on cold-plunge trends (not wetsuit surfing) `[C]`.

**Cross-chapter connections**
- **Ch3 → Ch5 (strongest):** the #1 structural HRV lever *is* the Zone 2 program; set zones by feel/talk-test, not %-max-HR (etrasimod confound). One intervention, three chapters (Ch2/3/5).
- **Ch3 → Ch13 + Ch33 + Ch30 (Moneyball spine):** HRV is the *autonomic readout of the CRH→mast-cell→gut cascade*; cyclic sighing is the shared tool; the Oura flare-radar operationalizes the upstream-disease frame.
- **Ch3 → Ch7:** overnight HRV is a sleep-quality readout; fixing heat-fragmented sleep raises the number directly.
- **Ch3 → Ch2 + Ch34:** HRR, RHR-trend, and HRV join ApoB/Lp(a)/calprotectin in the unified dashboard; HRV-dip + RHR-rise as a composite early-warning pair.
- **Ch3 → Ch20/Ch31:** Ella's paternal cardiac history → her preconception/cardiac screening (Lp(a)/ApoB) is a couple-level project.
- **Ch3 → Ch35:** cold-exposure deep dive must carry the autonomic-conflict + bradycardic-drug caveat.

**Open questions (ranked by Moneyball gap-value)**
1. Is there ANY etrasimod-specific (vs fingolimod) HRV/autonomic dataset? (Would upgrade §2 from extrapolation to direct.) — *high value, audit when egress opens.*
2. Does breaking the screen-scroll loop measurably raise his 7-day HRV? (Testable n=1; ties Ch13/Ch17.)
3. What's his actual HRR number and does it improve with a Zone 2 block? (Ch5 baseline test.)
4. Can a personalized resonance-frequency (~4.5–7/min) be found for him to maximize the breathing dividend?
5. Sleep-corrected: how much of the 28 is heat-fragmented sleep vs. tonic autonomic state? (Ch7 experiment.)

---
*Verification note: all PMIDs/DOIs above surfaced live via WebSearch this run with matching titles/journals; none showed retraction notices in WebSearch. Flagged `vfy:WebSearch-only` and queued in AUDIT_QUEUE for fetch-level re-verification when the egress allowlist is opened. No PMID was written from memory; 0 fabricated identifiers.*
