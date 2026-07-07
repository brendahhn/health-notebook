# Chapter 15 — Supplements: Foundation Stack Audit & Optimization

> **Robot run:** Run 16 · 2026-07-07 · Phase 1 Executor
> **Priority lenses:** Evidence-Based Medicine · Pharmacognosy/Botanical · Systems Biology · Hormesis/Dose-Response · Microbial Ecology
> **Verification regime:** WebSearch-corroborated (all fetch/API egress blocked). Every PMID/DOI below surfaced live this run with matching title + journal + year, OR is explicitly flagged ID-unconfirmed. `vfy: WebSearch-only` on all — queued for fetch re-verification.
> **Provider precedence:** Brendan's GI (etrasimod) and Stephanie Messina PA-C (migraine) own every dose/med decision. This chapter tiers evidence and flags CYP interactions. It does **not** prescribe. Every actionable line touching a dose, an add, or a stop carries ⚠️ **PROVIDER-GATED** — and anything touching CYP2C8/2C9/3A4 carries it automatically.

---

## §0 · The one-paragraph verdict

Brendan's stack is **mostly well-built and mostly earns its seats** — the sleep layer (Ch7), the migraine layer (Ch14), and vitamin D/K2 (Ch10) are all evidence-aligned and stay. The audit surfaces **one genuine upgrade, one genuine contradiction, one real safety flag, and a lot of "keep it, stop overthinking it."** (1) **Curcumin is quietly his best-evidenced UC adjunct** — a real RCT put curcumin + mesalamine at **53.8% clinical remission vs 0%** on placebo, which promotes it from "anti-inflammatory hedge" to "genuinely working add-on" — *provided it stays piperine-free* (piperine is a potent CYP3A4 inhibitor that would stack toward etrasimod's ceiling). (2) **Phosphatidylcholine and boswellia — both carried forward hopefully from Master v2 — should be retired**: the definitive phase-3 phosphatidylcholine program was *terminated for futility*, and boswellia's cleanest IBD trial was flatly negative. (3) **Alpha-GPC carries a real (if confounded) stroke-association signal** and its cognitive rationale is thin — it's the one item worth actively reconsidering. (4) The **"gut-healing" supplements Brendan might be tempted by — L-glutamine, licorice root — don't earn a seat**: glutamine's IBD trials are null, and whole licorice root is an active *liability* (blood-pressure/potassium/QT) on top of etrasimod. The gut-barrier seats that DO work are the ones already flagged: **zinc-carnosine (F109) and — still un-started — psyllium (F092), the single highest-ROI unimplemented item in the whole protocol.**

---

## §1 · The current stack, at a glance

**AM:** Velsipity (etrasimod 2mg — the drug, not a supplement) · Vitamin D3 + K2 · EPA fish oil · Curcumin · Riboflavin 400mg · Alpha-GPC · NAC · Zinc-carnosine · CoQ10 300mg
**PM:** Glycine 3g · Taurine 2g · L-theanine 200mg · Magnesium glycinate 480mg

Twelve supplements + one drug. The verdict distribution: **7 keep-as-is, 2 keep-with-a-tweak, 1 reconsider (alpha-GPC), 0 stop-outright** — plus **1 add worth taking to the GI (psyllium)** and **3 tempting items to NOT add (glutamine, licorice, phosphatidylcholine/boswellia re-adds).**

---

## §2 · The CYP interaction map — the gate everything passes through

> 🧬 **THE GOVERNING CONSTRAINT (re-stated every run):** etrasimod is cleared by **CYP2C8 + CYP2C9 + CYP3A4**. Inhibiting *two* of those pathways at once raises etrasimod exposure ~84% (FDA label ceiling). Every botanical below is scored against this first, efficacy second.

| Item in/near his stack | CYP signal | Verdict |
|---|---|---|
| **Curcumin (piperine-FREE)** | Curcuminoids inhibit CYP3A *in vitro* (IC50 ~25–30 µM, PMID 18480186) but oral curcumin is so poorly absorbed that systemic levels stay far below inhibitory range | ✅ Acceptable **only piperine-free** (see §4.1) |
| **Piperine / "BioPerine" (the additive to AVOID)** | Piperine is a *potent, relatively selective CYP3A4 inhibitor* AND raises curcumin bioavailability ~20× (Volak 2013, PMC3579260) | 🔴 **Avoid** — the bioavailability "upgrade" is exactly the mechanism that would push etrasimod up |
| **Quercetin** | CYP3A4 inhibition confirmed (competitive, Ki ~15 µM); CYP2C9 leg is plausible but less firmly pinned this run | ⚠️ Still **GI-approval-gated** before stacking with curcumin (dual-pathway risk) — unchanged from v2 |
| **Berberine** | Dual CYP2C9 + CYP3A4 inhibitor (F018) | ⛔ **Hard-contraindicated** — never |
| **Dandelion root** | Real in-vitro CYP3A4 inhibition (F138) | ⚠️ One-pathway; don't stack; Asteraceae/OAS flag too |
| **Concentrated sulforaphane / broccoli-sprout supplements** | In-vitro CYP2C9 + 3A4 inhibition (F143) | ⚠️ Two-pathway on paper — food is fine, *concentrated supplement* is the flag |
| **Glycine, taurine, NAC, magnesium, zinc, D3/K2, CoQ10, riboflavin, omega-3** | No meaningful CYP2C8/2C9/3A4 interaction | ✅ The "free" intervention space etrasimod doesn't gate |

> 🟢 **The reassuring headline:** almost everything Brendan takes lives in the CYP-clean zone. The *only* live CYP hazards in his actual routine are (a) making sure his curcumin is **piperine-free**, and (b) not adding quercetin/berberine/concentrated-sulforaphane on top. Everything else is metabolically invisible to the drug.

---

## §3 · AM stack — component by component

| Supplement | Best evidence | Tier | CYP | Verdict |
|---|---|---|---|---|
| **Vitamin D3 4000 IU** | Low remission-phase D predicts faster UC relapse; supplementation pooled relapse RR ~0.64 (F098); RDA genuinely too low (F099) | **A/B** | clean | ✅ Keep. **Dose to a blood level (target 40–50 ng/mL), don't assume** — level still untested (OQ30). Take with the fattiest meal (F110). |
| **Vitamin K2 (MK-7)** | "Calcium traffic cop"; pairs specifically with his D dose to route calcium to bone not arteries (F111) | **B/Exp** | clean | ✅ Keep as the low-risk partner to D. Observational headline; don't oversell. |
| **EPA fish oil** | Omega-3 index inversely tracks mortality/CVD (F217); EPA≈DHA on inflammation (F218) | **A/B** | clean | ✅ Keep — see §5 (omega-3 deep dive: a combined EPA+DHA is marginally more complete). |
| **Curcumin** | **Curcumin + mesalamine → 53.8% vs 0% remission (F210)** | **A** | clean *if piperine-free* | ✅ **Keep — and it just got promoted.** See §4.1. ⚠️ PROVIDER-GATED (adjunct + CYP). |
| **Riboflavin 400mg** | ≥50% migraine-responder 59% vs 15%, NNT 2.3 (F100/F194) | **A** | clean | ✅ Keep. Best bang-for-buck item in the whole stack. Yellow urine is expected, not a problem. |
| **Alpha-GPC** | Cognitive rationale thin; **10-yr stroke-association signal (F214)** | **B (harm signal)** | clean | ⚠️ **The one to reconsider.** See §4.2. |
| **NAC** | NAC + mesalamine: remission 63% vs 50% (NS), ↓IL-8 (F215); glutathione precursor | **B/C** | clean | ✅ Keep if he likes it — modest, low-downside. Not a must-add if he didn't already take it. |
| **Zinc-carnosine** | Prevents the ~3× NSAID-induced permeability rise; UC enema data (F109) | **B** | clean | ✅ Keep — real gut-barrier seat. ⚠️ **Watch copper** (F107): ensure dietary copper, don't stack more zinc. |
| **CoQ10 300mg** | ≥50% migraine-responder 47.6% vs 14.4%, NNT 3 (F195) | **B** | clean | ✅ Keep at 300mg (combo pills under-dose to 100–150). Dual mito/migraine support. |

### §3.1 · The zinc–copper watch-line (unchanged but worth restating)
Zinc-carnosine (polaprezinc 150mg ≈ ~34mg elemental zinc) sits just under the ~40mg/day chronic-zinc line that can induce copper deficiency → anemia/neutropenia/**sometimes-irreversible myelopathy** (F107). At his dose it's fine, but: keep dietary copper up (oysters, liver, dark chocolate, seeds), hold zinc:copper ~10–15:1, and **do not add a second zinc source.** A CBC on the next blood draw is cheap insurance (OQ32).

---

## §4 · The three decisions that actually matter

### §4.1 · Curcumin — promote it, keep it piperine-free
> 🥇 **F210 · Curcumin is a genuinely evidence-based UC adjunct, not just an "anti-inflammatory hedge."**
> Lang 2015 (Clin Gastroenterol Hepatol; **PMID 25724700**, n=50): patients with mild-to-moderate UC *not responding* to an escalated mesalamine dose were randomized to **curcumin 3g/day + mesalamine vs placebo + mesalamine** for 4 weeks. Clinical remission: **53.8% (14/26) vs 0% (0/24)**; endoscopic remission also favored curcumin; no apparent adverse effects. A separate maintenance RCT (Hanai 2006, **PMID 17101300**, curcumin 2g/day) cut relapse rates over 6 months. → curcumin has earned a *therapeutic* seat, not a decorative one.
> ⚠️ **PROVIDER-GATED** as an **adjunct to — never a replacement for — mesalamine**, and worth raising with the GI precisely *because* it works well enough to matter.
>
> 🔴 **The one hard rule: piperine-FREE.** Most curcumin products add piperine ("BioPerine") to boost absorption ~20× (Volak 2013, PMC3579260). But piperine is a **potent CYP3A4 inhibitor** (PMID 18480186) — the exact enzyme etrasimod depends on. The absorption "upgrade" is the interaction. Plain curcumin's poor bioavailability is, paradoxically, part of what keeps it CYP-safe here. Buy a **piperine-free** formulation (phospholipid/Meriva-style or plain); skip anything with black-pepper extract. This confirms and sharpens the v2 guidance.

### §4.2 · Alpha-GPC — the reconsider
> ⚠️ **F214 · Alpha-GPC carries a real, if confounded, stroke-association signal — and its upside for Brendan is thin.**
> Lee 2021 (JAMA Netw Open; PMC8613599), a Korean National-Health-Insurance cohort (>12M adults ≥50), found α-GPC users had a **~46% higher 10-year incident-stroke risk, dose-responsively.** Proposed mechanism: choline → gut-microbiota-derived **TMAO**, a cardiovascular-risk metabolite.
> **The honest calibration (this is an association, not a verdict):** it's observational; **confounding by indication** is very plausible (α-GPC is prescribed for cognitive complaints, which can be prodromal vascular/neurodegenerative disease); the population is ≥50 on prescription doses, not a healthy 23-year-old. His *absolute* short-term risk is low. **But:** the finding is dose-responsive with a mechanism, and his reason for taking it — a general "feels dialed" nootropic effect (Ch17) — is **weak evidence** for a compound he'd be taking daily for *decades*. When the upside is soft and there's any credible long-horizon harm signal, the asymmetry says **reconsider.**
> **Recommendation:** this is the one item worth actively questioning. If he wants the AM-focus effect, **L-theanine + CDP-choline (citicoline)** — his other AM-tea ingredients — carry the cognitive rationale without the same signal; plain **dietary choline (eggs)** covers the substrate. Not a "stop today, it's dangerous" — a "the case for keeping it is the weakest in the stack." (Full nootropic treatment → Ch17.)

### §4.3 · Psyllium — the highest-ROI thing he's still not taking
> 🔴 **F092 · Psyllium 10g BID was as effective as mesalamine at maintaining UC remission over 12 months** (Fernández-Bañares 1999, RCT). This is not "regularity fiber" — it's a **maintenance-grade, gel-forming, butyrate-generating gut-barrier intervention** with a UC-specific evidence base, and it's *free of any CYP concern.* It also blunts postprandial glucose (F016) and feeds exactly the butyrate the emulsifiers Brendan avoids would starve (F115).
> **The whole problem is implementation, not evidence.** Car-breakfast logistics: **whole-husk psyllium is hard to drink in a moving car** (it gels fast). Best fit for his life: (a) a capsule form taken with his AM water, or (b) stirred into the 225g Greek-yogurt breakfast (thickens it, doesn't have to be chugged), or (c) mixed into a fixed glass of water the moment he sits down at 6:30, before it thickens. Start **~5g/day and ramp to 10g BID over 2 weeks** with adequate water (too fast = bloating/gas). ⚠️ **PROVIDER-GATED** as an adjunct — raise it with the GI as "maintenance support," and it's a clean n=1 to track against symptom stability/calprotectin over a quarter (OQ27).

---

## §5 · Omega-3 deep dive — EPA vs DHA, and the index he should test

> 📊 **F217/F218 · The omega-3 index is the testable number; EPA and DHA are near-interchangeable for inflammation.**
> - **The biomarker:** the **Omega-3 Index** (erythrocyte EPA+DHA as % of fatty acids) inversely predicts all-cause mortality and incident CVD (Framingham, Harris; PMC6034629). Target **8–11%**; **≤4% is the highest-risk band** (~"as predictive as smoking" in the popularizations — take the magnitude with salt, but the direction is solid). It's a cheap finger-stick test and belongs on the unified dashboard (Ch34).
> - **EPA vs DHA:** the cleanest head-to-head (ComparED / Allaire, AJCN 2016) found **DHA numerically better on CRP and IL-18**, but the pooled meta-analysis (**PMID 32790827**) shows EPA and DHA are **essentially equivalent** on CRP/IL-6/TNF-α. DHA additionally carries the structural/neural role.
> **Verdict:** Brendan's **EPA-only** product is defensible, but there's no reason to be EPA-purist — a **combined EPA+DHA fish oil** (or adding DHA) is marginally more complete (DHA's slight inflammation edge + brain/retinal role) at no downside. Dose to hit an 8%+ index; **test the index rather than guess the dose.** No CYP interaction either way.

| | Bang-for-buck | Mid | Premium |
|---|---|---|---|
| **Omega-3** | Any USP/IFOS-verified **combined EPA+DHA** softgel, ~2g/day combined | Higher-concentrate triglyceride-form EPA+DHA (fewer pills) | Test-and-titrate: measure Omega-3 Index, dose to 8–11% |

*(Engineer's estimate: for the mortality/CV endpoint the *index target* matters more than the EPA:DHA ratio — getting from a likely ~4–6% index to 8%+ is ~80% of the available benefit; fussing over EPA-vs-DHA is the last ~20%.)*

---

## §6 · The PM stack — sleep layer (cross-ref Ch7) + taurine's second job

| Supplement | Role | Tier | Verdict |
|---|---|---|---|
| **Glycine 3g** | Best-evidenced sleep seat: ↓onset latency via core-temp drop (F066) | **B** | ✅ Keep — the strongest seat in the PM stack. |
| **Magnesium glycinate 480mg** | Sleep (modest, F067) + migraine (F101/F193) dual-purpose; glycinate = gentlest for UC gut | **B/A** | ✅ Keep. ⚠️ **480→600mg** is a live migraine-benefit question (Peikert −41.6%) — **PROVIDER-GATED (Stephanie)**, titrate slowly, back off on loose stool (OQ31). |
| **L-theanine 200mg** | RCT improved PSQI latency/disturbance + stress; non-sedating (F068) | **B** | ✅ Keep — well-dosed. |
| **Taurine 2g** | *Sleep* evidence thin (F069); the real case is **CV/longevity (F209)** | **B/C** | ✅ Keep — but re-file its rationale (see §6.1). |

### §6.1 · Taurine — keep it, but for the right (and now *contested*) reason
> ⚖️ **F209 · The taurine-longevity story is real in animals and newly contested in humans — hold it loosely.**
> Singh 2023 (*Science*; DOI 10.1126/science.abn9257) was the blockbuster: circulating taurine *declines* with age across mice/monkeys/humans, and **restoring it extended healthspan and lifespan in mice, healthspan in monkeys** — via reduced senescence, better mitochondria, less "inflammaging." *But* a 2025 human study (Marcangeli, *Aging Cell*; DOI 10.1111/acel.70191, PMC12507425) — **"Experimental Evidence Against Taurine Deficiency as a Driver of Aging in Humans"** — found taurine did **not** reliably decline with human age and challenges the core premise.
> **Verdict:** taurine's *sleep* role was always weak (F069); its *longevity* role is now **genuinely contested**, not established. It remains **safe, cheap, and mechanistically plausible** for CV/metabolic support, and Brendan can keep it — but it should be filed as **"low-cost bet, unproven in humans,"** not "anti-aging staple." If anything in the PM stack were ever cut for simplicity, taurine (weakest evidence for both of its claimed jobs) is the first candidate.

---

## §7 · The "closet" and curiosity items — what to NOT add

> The pattern here is consistent: the *tempting* gut/longevity supplements have weaker evidence than the boring ones already in the stack. Three explicit **do-not-adds**, each with a real reason.

### §7.1 · L-glutamine — the null result the "gut-healing" hype ignores
> 🔴 **F220 · Despite its reputation as *the* gut-barrier amino acid, L-glutamine's IBD trials are null.**
> Randomized trials in Crohn's found oral glutamine **did not improve intestinal permeability** (Den Hond 1999, **PMID 9888411**; Akobeng 2000, **PMID 10850950**), and a systematic review of glutamine in IBD found **no effect on disease course, permeability, inflammation, or activity** (UC benefit limited to a quality-of-life signal). → **Don't add it for UC.** The gut-barrier seats that actually earn their place are **zinc-carnosine (F109)** and **psyllium (F092)**, not glutamine. Save the money and the pill.

### §7.2 · Licorice root — an active liability on etrasimod
> 🔴 **F219 · Whole licorice root isn't just "not ideal" — it's a cardiovascular liability that stacks badly with his drug.**
> Glycyrrhizin (in whole licorice) inhibits **11β-HSD2** → **pseudohyperaldosteronism: hypertension + hypokalemia**, sometimes at surprisingly low chronic intakes, and documented to **prolong QT**. On top of **etrasimod's baseline bradycardia/AV-slowing (F022)**, a hypokalemia-driven QT effect is exactly the wrong direction. → **Skip whole licorice root.** If he ever wants licorice for gut soothing, **DGL (deglycyrrhizinated licorice)** removes the glycyrrhizin — and thus the entire BP/potassium/QT problem — while keeping the demulcent effect. This upgrades v2's "likely not ideal" to a clear **avoid-the-glycyrrhizin-form.**

### §7.3 · Phosphatidylcholine & boswellia — retire the v2 hopefuls
> ⚔️ **F212 · CONTRADICTION of Master v2 — phosphatidylcholine failed its definitive trial.**
> Modified-release phosphatidylcholine (LT-02) looked promising in phase-2 (Stremmel, Ann Intern Med 2007) and Master v2 carried it forward. But the **definitive phase-3 program — two double-blind RCTs (induction + maintenance) — was terminated for FUTILITY**: LT-02 + mesalamine was **not superior to placebo** (Clin Gastroenterol Hepatol 2023, **PMID 37806372**). Safe, but ineffective. → **Retire the phosphatidylcholine recommendation.** This is a clean example of why the audit loop exists: a v2 "maybe" is now a well-powered "no."
>
> 🟡 **F213 · Boswellia serrata — thin and probably not worth it.** The UC-positive data are old, tiny, and methodologically weak (small comparative trials vs sulfasalazine); the **cleanest IBD trial — boswellia for Crohn's maintenance — was flatly negative** (Holtmeier 2011, **PMID 20848527**: good safety, *no efficacy*). Tier **C**. → not worth adding; if the mechanism ever matters, curcumin (§4.1) is the far better-evidenced botanical anti-inflammatory for his gut.

### §7.4 · Emergen-C — occasional, not daily
Emergen-C packs ~1000mg vitamin C — right at the **≥1000mg/day threshold that raises calcium-oxalate kidney-stone risk in men** (F103) — plus added sugar and zinc. As a *daily* habit it's the wrong side of the vitamin-C ceiling and adds needless sugar; as an *occasional* "feel-like-I'm-getting-sick" drink it's harmless. Get vitamin C from **food** (his fruit/veg already make him replete — F102). Verdict: **not a daily supplement; fine once in a while.**

### §7.5 · Selenium & quercetin — settled elsewhere, unchanged
- **Selenium:** food-covered; no indication to supplement despite mom's thyroid history (thyroid-autoimmunity supplementation evidence is mixed/unsustained), and the classic Brazil-nut source is a **tree-nut OAS trap** (F114). Use tuna/sardines/shrimp/eggs. **No selenium pill.**
- **Quercetin:** still **GI-approval-gated** before stacking with curcumin — CYP3A4 inhibition is confirmed and the CYP2C9 leg is plausible, so the dual-pathway concern with curcumin stands (§2). Unchanged from v2: don't self-stack.

---

## §8 · GlyNAC — he's already half-doing it
> 🔬 **F216 · Brendan takes glycine 3g AND NAC — that's a de facto low-dose "GlyNAC," a combo with a real (but narrow) trial base.**
> Kumar 2023 (*J Gerontol A*; DOI 10.1093/gerona/glac135, n=24): 16 weeks of GlyNAC in **older adults** raised glutathione, cut oxidative stress ~70%, and improved mitochondrial function, gait speed, grip, and multiple aging markers. **Big caveat:** the population was **glutathione-*deficient* older adults**; a healthy, well-fed 23-year-old is very likely already glutathione-replete, so the dramatic reversal effects **should not be expected to transfer.** → No action needed and nothing to add — just useful framing: his glycine + NAC already covers the glutathione-precursor angle. **Don't upsell it to himself as "reversing aging"** — that's a 71-year-old-with-a-deficiency result. Tier **B (older adults) / Experimental (healthy young).**

---

## §9 · The optimized stack table (the deliverable)

| Supplement | Dose | Timing | Evidence tier | CYP status | Verdict |
|---|---|---|---|---|---|
| **Vitamin D3** | 4000 IU (→ dose to blood level) | AM, fattiest meal | A/B | clean | ✅ keep · test 25-OH-D |
| **Vitamin K2 (MK-7)** | ~100–200 µg | AM, with D | B/Exp | clean | ✅ keep (D's partner) |
| **Omega-3 (EPA+DHA)** | ~2g combined | AM, with food | A/B | clean | ✅ keep · **switch EPA-only → EPA+DHA** · test Omega-3 Index |
| **Curcumin (piperine-FREE)** | ~2–3g | AM/with food | **A** | clean *if piperine-free* | ✅ keep · ⚠️ GI-gated adjunct · **verify no BioPerine** |
| **Riboflavin (B2)** | 400mg | AM | A | clean | ✅ keep (best value) |
| **CoQ10** | 300mg | AM | B | clean | ✅ keep |
| **Zinc-carnosine** | 150mg (polaprezinc) | AM | B | clean | ✅ keep · watch copper (CBC) |
| **NAC** | ~600–800mg | AM | B/C | clean | ✅ keep (modest) |
| **Alpha-GPC** | — | AM | B (harm signal) | clean | ⚠️ **reconsider** (§4.2) |
| **Glycine** | 3g | PM | B | clean | ✅ keep (best PM seat) |
| **Magnesium glycinate** | 480mg (→ ⚠️600?) | PM | B/A | clean | ✅ keep · Stephanie: 480→600 for migraine |
| **L-theanine** | 200mg | PM | B | clean | ✅ keep |
| **Taurine** | 2g | PM | B/C | clean | ✅ keep (contested longevity; 1st to cut if simplifying) |
| **➕ Psyllium** | 5g→10g BID | with water/breakfast | **A/B** | clean | ⚠️ **ADD (GI-gated)** — highest-ROI unimplemented item |
| **✖ L-glutamine** | — | — | B (null) | clean | ❌ don't add (IBD trials null) |
| **✖ Licorice root** | — | — | B | — | ❌ avoid (BP/K⁺/QT); DGL only if ever wanted |
| **✖ Phosphatidylcholine** | — | — | A (negative) | — | ❌ retire (phase-3 futility) |
| **✖ Boswellia** | — | — | C | ⚠️ | ❌ don't add (Crohn's RCT negative) |

---

## §10 · KEY FINDINGS SUMMARY

**Top conclusions**
1. **Curcumin got promoted** from hedge to genuine UC adjunct (53.8% vs 0% remission, F210) — *only piperine-free* (F211/CYP). Highest-value single upgrade in the chapter, GI-gated.
2. **Two v2 hopefuls retire:** phosphatidylcholine (phase-3 futility, F212) and boswellia (Crohn's RCT negative, F213). The audit loop working as designed.
3. **Alpha-GPC is the one to reconsider** (F214 stroke association — confounded, but the upside is weak). L-theanine + citicoline carry the AM-focus rationale without the signal.
4. **Psyllium remains the single highest-ROI unimplemented item** (F092) — the problem is car-breakfast logistics, not evidence; capsule or yogurt-mix solves it.
5. **Three tempting do-not-adds:** L-glutamine (null in IBD, F220), whole licorice root (BP/K⁺/QT liability on etrasimod, F219), Emergen-C as a daily (vit-C ceiling, F103).
6. **Taurine's longevity halo is now contested** (F209) — keep it as a cheap bet, not a staple; it's the first cut if simplifying.
7. **The stack is overwhelmingly CYP-clean** — the only live hazards are piperine (avoid) and self-stacking quercetin/berberine/concentrated-sulforaphane.

**Cross-chapter connections**
- **Ch15 → Ch10/14 (must not re-litigate):** vitamin D (F098/F099), riboflavin (F100/F194), magnesium 480→600 (F101/F193), CoQ10 (F195), K2 (F111), zinc-carnosine/copper (F107/F109) all carried forward — Ch15 audits the *stack*, Ch10/14 own the *nutrients*.
- **Ch15 → Ch9/11/33 (fiber/butyrate spine):** psyllium (F092) is the shared UC-maintenance + butyrate + glucose-blunting + barrier lever; the antidote to the emulsifier butyrate-hit (F115).
- **Ch15 → Ch17 (nootropics):** alpha-GPC's reconsideration + the L-theanine/citicoline case hand to the cognition chapter for the full nootropic treatment.
- **Ch15 → Ch3/14 (QT/autonomic):** licorice's QT/hypokalemia risk stacks on etrasimod bradycardia (F022) — a new node on the conduction-caution thread.
- **Ch15 → Ch34 (dashboard):** Omega-3 Index (F217), 25-OH-D, and a CBC-for-copper join the unified panel.

**Open questions raised**
- OQ49: Does Brendan's actual **Omega-3 Index** hit 8%+ on his current EPA-only dose, or is he under-dosed? (cheap finger-stick; F217)
- OQ50: Is his curcumin product **piperine-free**? (label audit — do-today; F211)
- OQ51: Would switching alpha-GPC → **citicoline (CDP-choline)** preserve his AM-focus effect while dropping the F214 signal? (n=1, subjective; ties Ch17)
- OQ27 (carried): does consistent psyllium 10g/day move calprotectin/symptom stability over a quarter?

> **Bottom line for Brendan:** your stack is in good shape. Do three things — **(1)** check your curcumin is piperine-free and take it seriously as a UC adjunct (tell your GI), **(2)** finally start psyllium (capsule or in the yogurt), **(3)** ask yourself what alpha-GPC is really doing for you. Skip glutamine, licorice, and the phosphatidylcholine/boswellia re-adds — the boring stuff you already take beats them.

---

*Verification note: all findings `vfy: WebSearch-only`. Curcumin (PMID 25724700, 17101300), phosphatidylcholine futility (PMID 37806372), NAC (PMID 18473409), glutamine (PMID 9888411, 10850950), boswellia-Crohn's (PMID 20848527), curcumin-CYP (PMID 18480186), EPA/DHA meta (PMID 32790827), alpha-GPC (PMC8613599) surfaced live with matching title/journal. Taurine (Singh, DOI 10.1126/science.abn9257; Marcangeli, DOI 10.1111/acel.70191), GlyNAC (DOI 10.1093/gerona/glac135), Volak curcumin-piperine PK (PMC3579260), omega-3 index (Framingham PMC6034629), and licorice (mechanism/review-cited) carry clean DOI/PMC but **PMID unconfirmed this run** — queued for fetch re-verification. Nothing fabricated; when a clean ID didn't resolve, the item is cited by DOI/PMC and flagged.*
