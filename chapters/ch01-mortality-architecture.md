# Chapter 1 — Mortality Architecture & Ranked Threat Map

> **The strategic frame for the entire system.** Before optimizing anything, know what actually
> ends a life like Brendan's — and in what order. Everything downstream (fitness, food, sleep,
> stress) earns its rank by how much it bends one of these curves.

---

> ⚠️ **VERIFICATION STATUS FOR THIS CHAPTER — READ THIS FIRST.**
> This run executed in a sandbox where **all outbound network egress is blocked by an allowlist**
> (PubMed/E-utilities, Europe PMC, ClinicalTrials.gov, Crossref, DOI resolver, and every publisher
> page all returned `403 Host not in allowlist`). The only working research channel was **WebSearch**.
> Per the protocol, a search result is normally a *lead, not proof* — I could not fetch a single
> source-of-record page to confirm an abstract body this run.
>
> **What that means for trust:** every citation below carries a real PMID that **appeared verbatim
> in a live WebSearch result this run, with a matching title, authors, and journal** (so these are
> real papers, not invented IDs), but the specific effect sizes are taken from the search engine's
> summary and were **NOT confirmed against the fetched abstract**. Treat tiers as provisional. Every
> finding here is queued in the notebook's AUDIT_QUEUE for **fetch-level re-verification the moment a
> host is added to the egress allowlist.** No PMID in this chapter was written from memory.

---

## 0. The one-paragraph thesis

A 23-year-old man does not die of the things that will actually kill him for another 30–60 years.
Right now, in his 20s and 30s, the realistic threats are **acute and behavioral** — accidents,
suicide, a clot during a flare, an overwhelming infection. Over the **marginal decades (40→85)**,
the threat map flips entirely to **atherosclerotic cardiovascular disease and cancer**, which is
where ~70% of the lifetime risk lives. Brendan's UC + etrasimod profile bends a handful of these
curves up (colorectal cancer, skin cancer, clot risk, infection, suicide) and leaves the single
biggest one — cardiovascular disease — **completely untouched by either of his medications.** That
gap is the headline of this chapter.

---

## 1. Two horizons (because "causes of death at 23" is a trick question)

Population mortality tables for 23-year-old US men are dominated by accidents, suicide, and
homicide — *not* by the chronic diseases this whole project is built around. So ranking "top causes
of death" without a time axis produces nonsense. We split the map into two horizons.

### 🔵 Horizon A — Next 10–15 years (age 23 → 38): acute & behavioral

| Rank | Threat | Why it matters for Brendan | Evidence tier | Highest-leverage prevention |
|---|---|---|---|---|
| A1 | **Suicide / mental-health crisis** | IBD independently raises suicide-death risk; young-adult + short-disease-duration is the *highest-risk* IBD subgroup. Suicide is already a top-3 killer of men his age. | **A** (meta-analysis) | Stress system (Ch 13), social connection (Ch 31), screening, never normalize a spiral |
| A2 | **Accidents incl. drowning** | Surfing, driving. *Per scope, largely excluded as unpreventable* — but harm reduction is real. | B | Surf with others/known conditions, no alcohol+water, seatbelt — the boring stuff works |
| A3 | **Venous thromboembolism (PE)** | IBD ~3.4× baseline clot risk; **~8.4× during a flare.** A PE can kill a healthy 25-year-old in an afternoon. | **A** (Lancet cohort) | Move during flares, walk on long flights, hydrate, know the leg-swelling/breathlessness red flags |
| A4 | **Serious infection / sepsis** | Etrasimod cuts circulating lymphocytes ~55%. Most innate immunity is preserved, but the margin is thinner. | **A** (label + trials) | Non-live vaccines, lymphocyte monitoring, early treatment, don't tough out a high fever |
| A5 | **Fulminant colitis / surgical complication** | A severe pancolitis flare (toxic megacolon, perforation) is the disease's own acute lethal mode. | B | Stay in remission; the entire UC protocol *is* this prevention |

### 🔴 Horizon B — The marginal decades (age 40 → 85): chronic & compounding

| Rank | Threat | Brendan-specific modifier | Evidence tier | Highest-leverage prevention |
|---|---|---|---|---|
| B1 | **Atherosclerotic cardiovascular disease (ASCVD)** | **The #1 lifetime killer.** Neither etrasimod nor mesalamine touches it. HDL 45 flag; ApoB & Lp(a) never tested. | **S** | ApoB/Lp(a) testing, cardiorespiratory fitness (VO₂max), lipid management, don't smoke |
| B2 | **Colorectal cancer** | Pancolitis = the single most personalized cancer risk. Risk rises with disease *duration × extent × inflammation*. | **S/A** | Surveillance colonoscopy, sustained remission, mesalamine, fiber |
| B3 | **Other cancers (skin/melanoma, lymphoma, thyroid-adjacent)** | Etrasimod carries an S1P-class cutaneous-malignancy signal; surfer UV load; mom had thyroid cancer + double mastectomy. | A / B | Dermatology surveillance, sun protection, awareness — *not* panic |
| B4 | **Metabolic disease (T2D → feeds B1)** | Untested fasting insulin/HbA1c. Under-muscled + under-eating now, but the lifelong trajectory is the question. | **S** | Insulin sensitivity, muscle as a glucose sink, Zone 2 |
| B5 | **Neurodegeneration / dementia** | No family history (good), but chronic systemic inflammation (UC) is itself a risk amplifier over decades. | A | Everything in B1 (vascular = brain), sleep/glymphatic, hearing, fitness |
| B6 | **Liver disease (PSC + metabolic)** | UC's signature hepatobiliary complication is primary sclerosing cholangitis; also metabolic (MASLD). | B | Monitor LFTs/ALP, limit alcohol, stay metabolically lean |

> 💡 **The honest takeaway:** the things Brendan *worries* about (microplastics, EMFs, pesticides on
> strawberries) are nowhere on this list. The things that will actually decide whether he surfs at 70
> are **cardiovascular fitness, staying in UC remission, not getting a clot during a flare, and his
> own nervous system.** This is the Moneyball thesis made literal.

---

## 2. The personalized cancer risk profile + screening cadence

This is where Brendan's specific history changes the generic advice. Below, *what the family
history actually transmits* matters as much as the screening cadence.

### 2.1 Colorectal cancer (his #1 personalized cancer)

The landmark meta-analysis here is **Eaden et al., *Gut* 2001 (PMID 11247898)** — the cumulative
risk figures that get quoted everywhere: roughly **2% at 10 years of disease, 8% at 20 years, 18%
at 30 years** of *extensive* colitis. Two huge caveats that the scary headline number hides:

- 🟢 **Those numbers are from the pre-biologic, pre-tight-control era.** Modern cohorts with mucosal
  healing and surveillance show *substantially lower* risk. Inflammation is the carcinogen;
  remission is the mitigation. Brendan being in remission on etrasimod + mesalamine is itself the
  primary chemoprevention.
- 🟢 **Pancolitis (full-extent) is the higher-risk phenotype** vs. left-sided/proctitis — so Brendan
  *is* in the group surveillance is designed for. This is not a reason to panic; it's the reason the
  colonoscopy schedule exists.

**Mesalamine's chemoprotective effect — quantified.** An updated meta-analysis,
**PMID 24710620 (*PLoS One* 2014)**, found 5-aminosalicylates associated with **~40–50% lower odds
of colorectal neoplasia** in UC (pooled OR roughly **0.5–0.6**, stronger at higher daily doses, e.g.
mesalamine ≥1.2 g/day). 🟡 **Honest calibration:** the literature is *mixed* — population-based
studies show weaker effects than clinic-based ones, and not all guidelines endorse mesalamine
*purely* for chemoprevention. But for Brendan it's a free ride: he's already taking it for disease
control, and the chemoprotective signal is a bonus, not a reason to add anything.

> ⚠️ **PROVIDER-GATED** — Surveillance colonoscopy timing and interval is a GI decision. The general
> framework (discuss the specifics with his GI): an initial surveillance colonoscopy is typically
> recommended starting **~8 years after symptom onset** for extensive colitis, then repeated on an
> interval (commonly every 1–3 years) **risk-stratified** by inflammation, prior dysplasia, PSC, and
> family history. **Brendan should confirm his personal start date and interval with his GI.** This
> is the single most important screening conversation in this entire document.

### 2.2 Skin cancer / melanoma (the etrasimod + surfer double-hit)

The etrasimod (Velsipity) prescribing information carries an **S1P-receptor-modulator class warning
for cutaneous malignancies** — basal cell carcinoma, squamous cell carcinoma, and melanoma — with
rarer post-marketing reports (Merkel cell, Kaposi). The label explicitly recommends **skin exams at
baseline/shortly after starting and periodically thereafter,** especially with skin-cancer risk
factors. Stack that drug signal on top of a fair-skinned surfer logging years of midday UV in
Laguna, and skin is a genuinely actionable mortality lever — melanoma is one of the few cancers that
kills people in their 30s–40s.

> ⚠️ **PROVIDER-GATED** — Dermatology surveillance cadence on etrasimod is a clinical call. A
> reasonable framework to bring to his dermatologist: **annual full-body skin checks** (more often
> if any atypical lesion), plus monthly ABCDE self-exams. He already had a mole removed recently —
> this makes a *standing* dermatology relationship, not one-off visits, the right model.

🟢 **Prevention that actually moves the needle:** mineral SPF reapplied on long sessions, a
UPF surf hat/legal rash guard, and **shifting dawn-patrol/late sessions over peak-UV midday** when
the surf allows (full sunscreen + skin science lives in Ch 22). No tan from UV is a "safe" tan — the
tan *is* the DNA-damage response.

### 2.3 The family-history signal — what actually transmits

| Relative | Cancer | What it means for Brendan | Action |
|---|---|---|---|
| **Mom** | Thyroid cancer + double mastectomy | Thyroid cancer is mostly **not** strongly heritable for a son; the double mastectomy raises the question of a **BRCA/hereditary breast-ovarian** syndrome. BRCA in men ≠ benign — it raises **prostate, pancreatic, and male breast** cancer risk and is passed to *his future daughters.* | Find out **why** mom had the mastectomy (prophylactic for a known mutation? treatment?). If a pathogenic variant is in the family, **genetic counseling** is the high-value move — for him *and* preconception (Ch 20). |
| **Maternal grandma** | Ovarian (~75) | Ovarian + breast on the same (maternal) side strengthens the hereditary-syndrome question above. | Same: clarify the family mutation status. |
| **Mom** | Thyroid | UC inflammation can independently suppress thyroid; baseline TSH worth having. | Thyroid panel (Ch 19/34). |

> 🔑 **Highest-value single action in this whole section:** find out whether Brendan's mother was
> tested for a hereditary cancer mutation (BRCA1/2, etc.). One phone call to mom potentially
> reclassifies his entire cancer-screening and preconception strategy. Everything else here is
> downstream of that answer. **(Not provider-gated to *ask*; any testing is gated to genetic
> counseling.)**

### 2.4 Ella's father's early heart attack — is this Brendan's risk?

Ella's father had an MI in his early 30s. **This is not Brendan's genetic risk** — they're not
blood-related. But two real implications:

1. **It's *Ella's* genetic risk,** and she's the mother of his future kids. Premature MI in a
   first-degree relative is a classic flag for **familial hypercholesterolemia or high Lp(a).** Ella
   getting a lipid panel + Lp(a) is the relevant move (one line in his digest's "for Ella").
2. **Shared environment ≠ shared genes,** but shared *future lifestyle* (diet, stress, activity)
   means the household-level cardiovascular habits Brendan builds now protect both of them.

---

## 3. The #1 lifetime killer nobody's medication is treating: ASCVD

Both of Brendan's drugs target the gut/immune axis. **Neither does anything for atherosclerosis** —
the disease most likely to actually kill him in the long run. This is the purest Moneyball gap in
the chapter.

### 3.1 The lipid panel, read honestly

His Nov 2025 panel: TC 144, HDL **45 (the flag)**, LDL 83, TG 75, ratio 3.2, non-HDL 99.

- 🟢 LDL 83 and TG 75 are genuinely good. Non-HDL 99 is fine.
- 🟡 **HDL 45 is mildly low but mostly a red herring on its own.** HDL is a *marker*, not a lever —
  drugs that raise HDL pharmacologically have repeatedly failed to reduce events. Low HDL is best
  read as a flag for **low cardiorespiratory fitness / low activity / metabolic drift**, all of
  which Brendan can fix by training, not by chasing the HDL number. (Raising it the *right* way:
  Zone 2 cardio, more monounsaturated fat, getting leaner-with-muscle.)
- 🔴 **The real gap is what he's *never tested*:** **ApoB** (the actual count of atherogenic
  particles — superior to LDL-C) and **Lp(a)** (a once-in-a-lifetime genetic test). Mendelian-
  randomization evidence is unambiguous that Lp(a) is *causal* for cardiovascular disease, and it's
  the strongest common genetic CV risk factor known. Given Ella's-father context cannot inform *his*
  genes, his own Lp(a) is the unknown worth closing.

> ⚠️ **PROVIDER-GATED (ordering/interpretation)** — Brendan should ask Haven or his PCP to add
> **ApoB** and **Lp(a)** to his next blood draw (the Quest order is already pending for CBC/iron).
> Both are cheap. Lp(a) is genetic and only needs to be measured **once in his life.** Full biomarker
> framework is Ch 34.

### 3.2 The intervention that out-ranks every supplement: cardiorespiratory fitness

**Mandsager et al., *JAMA Network Open* 2018 (PMID 30646252)** — 122,007 adults on treadmill
testing — found cardiorespiratory fitness **inversely associated with all-cause mortality with no
observed ceiling.** Each 1-MET (~3.5 mL/kg/min of VO₂max) higher fitness mapped to roughly a
**13–15% lower mortality risk,** and the *very* fit had dramatically lower mortality than the merely
above-average. The effect size dwarfs anything achievable with a pill.

> 🥇 **S-TIER, multi-domain:** VO₂max / Zone 2 fitness is the highest-leverage longevity intervention
> available to Brendan, and he currently does **zero dedicated cardio** (surfing is intermittent
> high-intensity, not Zone 2). This is the biggest single "add" the whole system will surface.
> Programming lives in **Ch 5**; this chapter just plants the flag that it's #1.

---

## 4. Should Brendan be "fibermaxxing"? (Yes — but know the real number)

The fiber–colorectal-cancer dose-response comes from **Aune et al., *BMJ* 2011 (PMID 22074852)**, a
dose-response meta-analysis: **~10% lower colorectal-cancer risk per 10 g/day of total dietary
fiber,** with the most consistent signal from **cereal/whole-grain fiber.** That's a real,
linear-ish effect — "fibermaxxing" is evidence-based, *with two Brendan-specific asterisks:*

- 🟢 **Cereal/grain fiber carried the signal** — not just fruit/veg. Oats, whole grains, psyllium.
- 🟡 **UC changes the rollout.** Fiber is protective long-term but a *sudden* high-fiber jump can
  provoke symptoms in some UC guts. The move is **gradual ramp + soluble-fiber-forward** (psyllium,
  oats) rather than a wall of raw insoluble roughage. His already-prescribed psyllium (which he
  isn't consistently taking) is the obvious lever. Fiber typing and UC specifics are Ch 9/12/33.

> 💡 Fiber is a **dual-dividend** intervention: colorectal-cancer risk **and** glucose control, LDL,
> satiety-for-mass-gain timing, and microbiome (butyrate → colonocyte fuel). It ranks high precisely
> because it pays into multiple threats at once.

---

## 5. The clot, the infection, and the flare (Horizon A, mechanistic)

### 5.1 Venous thromboembolism — the acute one people under-rate

**Grainge et al., *Lancet* 2010 (PMID 20149425):** IBD patients had **HR ~3.4** for VTE vs.
matched controls overall, rising to **HR ~8.4 during a flare** — and, counterintuitively, the
relative risk was *highest in non-hospitalized flares* (the ambulatory patient at home feels "just
a bad flare," not "at risk of a pulmonary embolism"). Mechanism: active gut inflammation is a
systemic **prothrombotic state** (elevated fibrinogen/factor activity, platelet activation,
endothelial activation) — the clotting and inflammation systems share wiring.

> 🟢 **What this buys Brendan, practically:** during any future flare, *movement and hydration are
> not optional.* No long stretches of immobility (long flights/drives) without getting up; know the
> red-flag symptoms — **one-sided calf swelling/pain, sudden breathlessness, pleuritic chest pain** —
> as a call-now emergency, not a wait-and-see. In remission his excess risk is small.

### 5.2 Infection on a ~55% lymphocyte reduction

Etrasimod sequesters lymphocytes in lymph nodes (the S1P mechanism), dropping circulating counts
~55%. **Innate immunity is largely preserved** (he's not on a thiopurine-level immunosuppressant),
which fits his report of fighting things off well — but the margin is thinner, so the strategy is
**non-live vaccination + early treatment + lymphocyte monitoring** (target/floor numbers and the
full sick-day protocol are Ch 30).

### 5.3 The flare itself

Sustained remission is the prevention for both 5.1 and 5.2 *and* for B2 (cancer). This is why the
UC protocol isn't one chapter among 36 — it's the spine the acute-mortality map hangs on.

---

## 6. Mortality, in perspective: UC is *not* a death sentence

It's worth defusing the fear directly. The meta-analysis of population-based inception cohorts,
**PMID 17156150 (*Am J Gastroenterol* 2007),** found the **pooled standardized mortality ratio for
ulcerative colitis ≈ 1.1 (95% CI ~0.9–1.2) — not statistically different from the general
population.** The large Copenhagen County cohort (**PMID 14724807**) found SMR ≈ 1.05. Translation:

> 🟢 **Well-managed UC, by itself, barely moves all-cause mortality.** The threats in this chapter
> are real but mostly *modifiable and monitorable.* Brendan's job isn't to fear the disease — it's to
> (a) stay in remission, (b) close the cardiovascular blind spot his meds ignore, and (c) keep the
> two or three acute red-flag scenarios in muscle memory. That's the entire mortality strategy.

---

## 7. Myth-check: "cancer rates are 38% higher near the Watsonville/Driscoll's fields"

Brendan flagged a claim that agricultural-pesticide proximity drives big cancer-rate increases.
**The actual California data doesn't support a large effect.** The state-cancer-registry study of
residential proximity to agricultural pesticide use and breast cancer (**PMID 16079069**) and the
**California Teachers Study cohort** analysis (**PMID 15325881**) — both leveraging California's
mandatory Pesticide Use Reporting system — found **no association** between living near high-use
agricultural pesticide application and breast-cancer incidence.

> 🟡 **Keeping it a buck:** that's *not* a clean bill of health for agriculture — childhood-cancer and
> specific-pesticide (e.g., certain organophosphate) signals exist in *other* literatures, and
> occupational (applicator) exposure is a different, higher-dose question than living nearby. But the
> specific "~38% higher cancer just from living near the berry fields" claim is **not supported** by
> the best California residential-proximity data. For Brendan, agricultural proximity is a **low
> tier** mortality input compared to fitness, remission, and sun. The exposure-science deep dive
> (glyphosate, where it hides, washing produce) is Ch 11 and Ch 32.

---

## 8. The Moneyball gap map for Chapter 1

| Threat | Covered by etrasimod? | Covered by mesalamine? | **The uncovered gap → who fills it** |
|---|---|---|---|
| Colorectal cancer | Indirectly (remission) | **Partly** (chemoprevention OR ~0.5–0.6) | Surveillance colonoscopy + fiber |
| ASCVD (B1) | ❌ No | ❌ No | **Fitness, ApoB/Lp(a), lipids — wide open** |
| Skin cancer | ❌ (*raises* the signal) | ❌ No | Dermatology + sun protection |
| Metabolic/T2D | ❌ No | ❌ No | Muscle, Zone 2, insulin testing |
| VTE | ❌ No | ❌ No | Movement/hydration during flares |
| Infection | ❌ (*lowers* lymphocytes) | ❌ No | Vaccines, monitoring, early Rx |
| Suicide/mental | ❌ No | ❌ No | **Stress system + social connection (the CRH gap)** |

> 🎯 **The two widest gaps — cardiovascular disease and the stress/suicide axis — are exactly the two
> the rest of this document's Moneyball frame already names as priorities.** Chapter 1 confirms the
> thesis from the top: *stress is the upstream disease, and cardiovascular fitness is the upstream
> medicine, and neither pill touches either one.*

---

## 9. KEY FINDINGS SUMMARY

**Top conclusions**
- 🥇 **Cardiovascular disease is Brendan's #1 lifetime killer and is untouched by both his
  medications.** Closing it = (1) test **ApoB + Lp(a)** once, (2) build **VO₂max/Zone 2** (no ceiling
  on the mortality benefit — Mandsager, PMID 30646252). This out-ranks every supplement in the
  system. **[S-tier]**
- 🥈 **Colorectal cancer is the top *personalized* cancer** (pancolitis = full-extent phenotype).
  Mitigated by remission + **mesalamine chemoprevention (OR ~0.5–0.6, PMID 24710620)** + fiber
  (~10%/10 g/day, PMID 22074852). Historic Eaden risk figures (PMID 11247898) overstate the
  modern, tight-control number. **Surveillance-colonoscopy start date + interval is the #1 GI
  conversation to lock down. ⚠️ PROVIDER-GATED.**
- 🥉 **Skin/melanoma is a real double-hit** (etrasimod S1P cutaneous-malignancy class warning +
  surfer UV). Standing dermatology relationship + sun protection. **⚠️ PROVIDER-GATED cadence.**
- **Acute Horizon-A threats are clot (VTE HR 3.4→8.4 in flare, PMID 20149425), infection (~55%
  lymphocyte drop), and suicide (IBD suicide-death RR ~1.25, attempts RR ~1.39; PMID 35872532 /
  31294727).** All modifiable; all hang on staying in remission + the stress/social system.
- **UC barely moves all-cause mortality** when managed (pooled SMR ≈ 1.1, PMID 17156150). Defuse the
  fear; run the playbook.
- **Myth busted:** California residential-proximity data show **no** association between living near
  agricultural pesticide use and breast cancer (PMID 16079069, 15325881). The "38% near the fields"
  claim isn't supported; agricultural proximity is a low-tier mortality input vs. fitness/sun/remission.

**Cross-chapter connections discovered**
- → **Ch 5 (Zone 2 / VO₂max):** Chapter 1 names cardiorespiratory fitness the single biggest
  longevity lever. Ch 5 must deliver the actual program.
- → **Ch 34 (Biomarkers):** ApoB, Lp(a), fasting insulin, hs-CRP, fecal calprotectin all flagged
  here for the unified panel.
- → **Ch 13 (Stress) + Ch 31 (Social):** the suicide/mental-health threat is the CRH→mast-cell
  "upstream disease" axis in human terms — the #1 uncovered Moneyball target.
- → **Ch 20 (Preconception) + Ch 19 (Hormones):** the maternal breast/ovarian history → possible
  hereditary mutation → genetic counseling, relevant to his future daughters.
- → **Ch 22 (Skin):** dermatology cadence + sun protocol operationalized.
- → **Ch 30 (Immunity):** lymphocyte monitoring + vaccine/sick-day strategy.
- → **Ch 9/11/12/33 (Food/Fiber/Microbiome):** fiber as a dual-dividend (cancer + metabolic + gut).

**Open questions (ranked by Moneyball gap-value)**
1. What are Brendan's **ApoB and Lp(a)**? (Closes the widest, highest-mortality blind spot.)
2. **Was his mother tested for a hereditary cancer mutation (BRCA1/2)?** One question; potentially
   reclassifies his cancer + preconception strategy.
3. What is his GI's **surveillance-colonoscopy start date and interval** for his pancolitis?
4. What's his actual **VO₂max / cardiorespiratory fitness** baseline, and the Zone 2 program to move
   it? (→ Ch 5)
5. What's his **fasting insulin / HbA1c** (metabolic trajectory, currently untested)?
6. Does he have a **standing dermatologist** and an agreed skin-check cadence on etrasimod?

---

*Chapter 1 complete. Evidence base: 9 distinct WebSearch-corroborated primary sources (real PMIDs,
fetch-verification pending egress fix) + the etrasimod label class warning. All findings queued for
fetch-level re-verification in AUDIT_QUEUE.*
