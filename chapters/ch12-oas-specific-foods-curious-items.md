# Chapter 12 — Food: OAS Deep Dive, Specific Foods & Curious Items

> **Run 12 · 2026-07-01 · Phase 1 (Executor) · Priority lenses: EBM · MicroEco · Pharmacognosy/Botanical · Evo · SysBio**
> Verification regime: **WebSearch-corroborated** (egress still blocked — every PMID/DOI below surfaced live this run
> with matching title/journal/year; effect sizes from search summaries, not fetched abstracts). All findings flagged
> `vfy:WebSearch-only` and queued for fetch re-verification. Evidence tiers: **S** (multiple strong RCTs/MA), **A**
> (strong single MA/RCT/human trial), **B** (mixed/mechanistic/small-RCT/observational), **C** (weak/preliminary),
> **Experimental**. This chapter touches TWO gates: the **immune/allergy gate** (OAS — allergist territory) and the
> **CYP gate** (a few of Brendan's curious foods brush CYP2C9/3A4 — flagged where real).

---

## 0. THE ONE-PARAGRAPH ANSWER

Brendan — the single most important correction in this chapter is that **your banana and avocado reactions are
probably not the same syndrome as your cucumber/stone-fruit/peanut/tree-nut reactions.** Classic Oral Allergy Syndrome
(pollen-food syndrome) runs on birch/grass-pollen-mimicking proteins that fall apart in heat and stomach acid — that's
why it usually just tingles your mouth. Banana and avocado's best-documented allergenic protein is a **chitinase** that
mimics a *latex* protein, not a pollen protein — a related but genuinely different syndrome (**latex-fruit syndrome**)
that carries a real chance of **systemic**, not just oral, reactions [F129]. That's worth a specific conversation with
your allergist (latex sensitization is a cheap, easy test), because it also means avocado/banana are **not** candidates
for "maybe pollen immunotherapy fixes this someday" — different biology entirely. On immunotherapy itself: the honest
read is that **treating your birch/grass allergy has NOT been reliably shown to make the cross-reactive foods safe to
eat** [F134] — two systematic reviews and the cleanest RCT found allergy blood markers improve while actual food-challenge
outcomes often don't. On your curiosity list: **liver is genuinely the most nutrient-dense fix for the deficiencies UC
causes, but beef liver alone can push you toward the vitamin-A upper limit in a single serving** [F136] — chicken liver
or smaller/rarer portions are the safer play, and desiccated capsules are the riskiest form because the dosing is
invisible. **Broccoli sprouts and castor oil are the two items where "trendy" and "verified" diverge hardest**: sprouts'
UC benefit is real in mice, thin in the one small human trial, and the widely-shared "helps pediatric Crohn's" headline
is actually a *mouse* study [F143]; oral castor oil is a genuine stimulant laxative with a real IBD-perforation caution
attached to it in clinical drug-interaction databases — this is not a "detox," skip it [F144]. On the two open-ended
questions: **seasonal eating matters less for you specifically than it would for someone in Ohio** — Southern California
(via the Salinas→Imperial Valley→Oxnard growing relay) is one of the few places in the country that's already close to
its own year-round produce source [F145] — and **the "microwaves destroy nutrients" fear is a myth built on a
misreported 2003 study; boiling is the real nutrient thief, and your daily microwave habit is fine** (just don't use
plastic containers for fatty leftovers — that's a separate, real concern) [F149, F150].

---

## 1. OAS — THE IMMUNOLOGY, IN PLAIN TERMS

### 1.1 What's actually happening in your mouth

Your immune system made IgE antibodies against birch and/or grass pollen proteins. Some food proteins are structural
look-alikes of those pollen proteins — close enough that your IgE antibodies "recognize" them too. Two protein families
do almost all of this work:

- **PR-10 proteins** (named for "pathogenesis-related protein family 10") — the food version of birch's major allergen,
  Bet v 1. Found in apple (Mal d 1), hazelnut (Cor a 1), soy (Gly m 4), peanut (Ara h 8), almond (Pru du 1), stone fruit
  (Pru p 1), celery, carrot.
- **Profilins** — a "pan-allergen" actin-binding protein found in nearly every plant, cross-reacting across pollen,
  latex, and produce broadly — birch's Bet v 2, grass and ragweed homologs, and food profilins in melon, cucumber, and
  others.

> 🟩 **Why it stays in your mouth (usually):** both PR-10 proteins and profilins are **heat-labile and digestion-fragile**
> — they denature almost immediately from saliva, stomach acid, and heat. That's the mechanistic reason OAS is typically
> a 30–60-minute oropharyngeal tingle and not a systemic reaction: the culprit protein rarely survives long enough to be
> absorbed. Contrast this with **lipid transfer proteins (LTPs)** and **seed-storage proteins**, which are heat- and
> acid-stable and are the ones behind systemic/anaphylactic reactions. [F127 — Tier A. Radauer & Breiteneder, *J Allergy
> Clin Immunol* 2007, PMID 17689599; Kato et al. 2024/2025 review, PMID 39278756; Popescu, *World J Methodol* 2015, PMID
> 26140270/PMC4482820; Bohle et al. — cooked-birch-food mechanistic study, PMID 16815162]

### 1.2 The cross-reactivity map, food by food

| Food | Mild/oral protein (heat-labile) | Systemic-risk protein (heat-stable) | What this means for Brendan |
|---|---|---|---|
| **Cucumber** | Cuc s 2 (profilin) | — (no known LTP-class cucumber allergen found) | Confirmed as a real, named cross-reactive food, not just a hunch — see §1.3 |
| **Peanut** | Ara h 8 (PR-10) | Ara h 1/2/3 (storage proteins), Ara h 9 (LTP) | Two totally different peanut allergies exist under one name — see §1.4 |
| **Hazelnut** | Cor a 1 (PR-10) | Cor a 9 / Cor a 14 (storage proteins) | Same split as peanut |
| **Walnut** | Jug r 5 (PR-10) | Jug r 1 (2S albumin), Jug r 3 (LTP) | Walnut leans more toward the systemic-risk side than hazelnut/almond |
| **Almond** | Pru du 1 (PR-10) | Pru du 6 (legumin/storage protein) | Same split |
| **Stone fruit (peach etc.)** | Pru p 1 (PR-10) | Pru p 3 (LTP) | Pru p 3 dominates in Mediterranean climates but appears in Central Europe too |
| **Banana** | — | Mus a 2 (class I chitinase, hevein-domain) | **Latex-fruit syndrome, not pollen-food syndrome** — see §1.3 |
| **Avocado** | — (no Bet v 1 homolog found in the literature — checked directly, appears to be a real absence) | Pers a 1 (class I chitinase, hevein-domain) | **Latex-fruit syndrome, not pollen-food syndrome** — see §1.3 |

[F128 — cucumber/Cuc s 2: Tier B. Melon-profilin (Cuc m 2) characterization PMID 12642849, 26989709, 16120089, 26989703;
review context Popescu PMID 26140270. The specific ragweed↔cucumber link is review-cited only, not pinned to one
primary study — treat that specific pairing as Tier C.]
[F130 — peanut: Tier A. Mittag et al., *J Allergy Clin Immunol* 2004, PMID 15577846; Ara h 8 mono-sensitization outcome
study (89.5% tolerated peanut or had no reaction, n=144), PMID 22738678; Ara h 2 as severity predictor, PMID 26095653.]
[F131 — tree nuts: Tier A/B. Hazelnut Cor a 9/14 review, DOI 10.1111/all.14430; walnut Jug r 5, PMID 28070926; almond
Pru du 6, DOI 10.1111/all.14613/PMC8247360.]
[F132 — stone fruit: Tier A (the Pru p 1/Pru p 3 split itself, one of the best-established distinctions in food-allergy
component testing); Tier B (exact regional-prevalence figures). Mothes-Luksch et al., *Allergy* 2017, PMID 28252802.]

> ❓ **The open question only your allergist can answer:** this literature tells you the *mechanism space*, not *which
> half of it is you*. Component-resolved IgE testing (a blood panel that tests Ara h 8 vs Ara h 2, Pru p 1 vs Pru p 3,
> etc., instead of "peanut" as one blob) would tell you which pattern each of your trigger foods follows — and that
> answer changes whether cooked versions are worth ever trying under supervision. **This is a real, concrete, cheap-ish
> next step for your allergist visit**, not a vague "more research needed."

### 1.3 🔧 BELIEF CORRECTION — banana and avocado are probably a different syndrome than the rest of your list

This is the headline finding of the chapter. Every PR-10/profilin review that lists cross-reactive foods for birch
pollen names apple, hazelnut, soy, peanut, almond, celery, carrot — **never avocado.** Avocado's actual, well-documented
allergen is **Pers a 1**, a class I chitinase whose relevant domain is homologous to **Hev b 6 (prohevein)**, a major
*latex* allergen — not a pollen allergen. Banana carries the same chitinase mechanism (Mus a 2) and sits with avocado
and chestnut as the classic "latex-fruit triad," alongside kiwi. This is called **latex-fruit syndrome**, and it is
mechanistically distinct from pollen-food syndrome even though both get casually lumped under "OAS."

> 🔴 **Why this matters practically, not just academically:** latex-fruit syndrome carries a meaningfully **higher rate
> of systemic (not just oral) reactions** than classic PR-10/profilin OAS — one review-level synthesis put it around
> ~73% systemic vs. ~27% oral-only (treat this ratio as an approximate, review-derived figure, not a single clean RCT
> statistic). Two practical implications worth raising with your allergist: **(1)** it may be worth checking latex-specific
> IgE/sensitization, since latex-fruit syndrome is the more clinically serious of the two categories, and **(2)**
> avocado/banana simply don't belong on the "might improve with birch immunotherapy" side of the ledger the way apple
> or hazelnut theoretically might — different protein, different pathway, different pollen (or no pollen at all).

[F129 — Tier B/A. Díaz-Perales et al., class I chitinases as latex-fruit panallergens, PMID 10069887; Blanco et al.,
*Ann Allergy* 1994 (52% of latex-allergic patients had fruit allergy), PMID 7943998; Yagami, *Int Arch Allergy Immunol*
2002, PMID 12218365; Gromek et al., "Revisiting Latex-Fruit Syndrome after 30 Years of Research," *J Clin Med* 2024,
DOI 10.3390/jcm13144222/PMC11278189.]

### 1.4 Cooked vs. raw — a food-by-food answer, not a blanket rule

Because heat-lability is *why* PR-10/profilin OAS exists, cooking should logically help — and it does, but **only for
the heat-labile mechanism, and only for foods where that's actually your mechanism.**

| Food | Cooked/processed help expected? | Evidence |
|---|---|---|
| **Peanut** | **No — and roasting may make it *worse*.** Roasting does not reduce allergenicity; the Maillard reaction occurring during roasting **increased IgE binding ~90-fold** vs. raw in one key study. Boiling reduces allergenicity somewhat (leaches soluble protein) but is not a reliable tolerance path. | Tier A — the best-verified claim in this whole report. Maleki et al. PMID 11031348; boiling study PMID 11398088; Maillard/IgE-binding study PMID 15769170. |
| **Tree nuts** | Presumptively no, unless component testing shows a pure PR-10 pattern (hazelnut/almond) — and even then this is extrapolation, not directly tested per-nut. | Tier B (inference from PR-10 heat-lability + the component data in §1.2). |
| **Stone fruit** | Depends entirely on whether you're Pru p 1 (PR-10, plausible improvement) or Pru p 3 (LTP, heat-stable, no improvement) — untestable from literature alone. | Tier A (the mechanism split); the *answer* for you is Tier B/unresolved pending your own testing. |
| **Apple** (reference case, not your trigger, but the best-studied) | Yes — cooking/baking reliably reduces reactivity; a recent trial specifically tested structured fresh-apple consumption for birch-pollen food syndrome. | Tier A/B. PMID 40633686 (recent trial); Bohle 2006 mechanistic in vitro + in vivo, PMID 16815162. |
| **Cucumber** | Mechanistically plausible (profilins denature well below cooking temperature, ~55–65°C) but **zero direct cucumber-cooking clinical data exists.** | Tier C — flag as inference only, not a tested claim. |
| **Banana** | If truly latex-pathway (chitinase), cooking may help since chitinases are generally heat-labile — but this is a different mechanism than classic OAS and wasn't directly tested per-food. | Tier C — inference, unresolved. |
| **Avocado** | No literature found either way; typically eaten raw only. | Unresolved. |

[F133 — see per-row citations above.]

> ⚠️ **PROVIDER-GATED, not a DIY project.** None of the "cooked might help" cells above are a green light to try cooked
> stone fruit or cooked cucumber at home. You have *confirmed* reactions; any reintroduction trial — cooked or
> otherwise — belongs in an allergist's office (oral food challenge protocol), not your kitchen. This section tells you
> **what's worth asking about**, not what to try.

### 1.5 Is birch/grass immunotherapy (SLIT/SCIT) a path to resolving OAS? — the honest, disappointing answer

This is the weakest evidence in the whole chapter, and it cuts against the hopeful framing you'll find on wellness
blogs. **Two independent systematic reviews concluded pollen immunotherapy's efficacy for resolving food reactions is
not established**, and the single cleanest randomized, placebo-controlled trial found is a **negative result**:

> 🔴 **Hansen et al. (birch-pollen SCIT vs. hazelnut allergy), double-blind placebo-controlled, n=19:** skin-prick tests
> and IgG4 antibody levels improved substantially with active treatment — but **double-blind, placebo-controlled
> hazelnut food-challenge outcomes did not significantly improve.** This is the clearest documented case of "the allergy
> blood test looks better, but you still react to the food" in this literature. [PMID 20933256]

Two systematic reviews back this up: a 2024 review (DOI 10.3389/falgy.2024.1360073/PMC11187334) and an earlier
11-trial systematic review (PMC4406457) both concluded a firm efficacy role for PFAS/food-reaction resolution is **not
established.** One small, uncontrolled observational study reported encouraging subjective outcomes (77% "responders"
at 12 months) — but with no placebo control, this is exactly the kind of result that regresses to the mean or reflects
placebo effect, and shouldn't be weighed against the controlled negative data above.

[F134 — Tier C overall. Sources as cited inline above.]

> ⚠️ **PROVIDER-GATED.** If you're ever curious about pursuing SLIT/SCIT — for your birch/grass allergy generally, or
> hoping it loosens the food restrictions — this is a conversation for your allergist, for two reasons: **(1)** the
> evidence that it reliably fixes the *food* side is weak/mixed even where it improves the *pollen* side, and food
> challenges would likely still be needed regardless, and **(2)** any immunomodulatory treatment needs to be coordinated
> with your GI given etrasimod. This chapter is not recommending it; it's telling you not to expect it to be a cure if
> you do pursue it.

### 1.6 Does OAS change over time?

The literature's honest answer is **"the list can grow, but whether existing reactions intensify isn't well studied."**
New pollen sensitizations open new food clusters — birch → apple/hazelnut/stone-fruit/soy; mugwort → celery/spice/
mustard/chamomile; ragweed → melon/banana/cucumber cluster. If you develop a new environmental pollen sensitivity down
the road (something your allergist could test for), new cross-reactive foods could join your list. Whether your
*existing* six reactions get stronger or weaker with age is a real evidence gap — the literature itself states this
progression pattern "has not been elucidated," which is a more honest answer than the confident-sounding "can progress
to anaphylaxis over time" claims floating around online (that specific claim, along with a "70% react to >2 foods"
statistic seen in secondary sources, could not be traced to a primary study this run and is deliberately **not**
registered as a finding).

[F135 — Tier B for list-expansion-via-new-sensitization; explicitly unresolved for intensification-over-time. Popescu
2015 review PMID 26140270; mugwort/food-allergy co-sensitization review PMC9820039.]

---

## 2. THE CURIOSITY LIST — EIGHT FOODS, STRAIGHT ANSWERS

### 2.1 Liver — the best deficiency-fighter with a real ceiling

Liver is genuinely the highest-density fix for the deficiencies IBD is documented to cause (B12, folate, iron, zinc,
vitamin A — see Ch10 F097). But it comes with a real number problem: **beef liver runs roughly 5,000–9,000 mcg RAE of
preformed vitamin A per 100g** (source-dependent, cooking concentrates it further via water loss) against an **adult
upper limit of 3,000 mcg RAE/day** — meaning a single generous beef-liver serving can approach or exceed the daily
ceiling on its own. Chicken liver runs meaningfully lower. **Desiccated beef-liver capsules are the riskiest format**:
dosing happens by capsule count, and labels often don't disclose exact retinol content, making silent over-supplementation
easy without anyone noticing a "serving size" the way you would with a plate of food.

> 🔧 **NUANCE, not a green light to eat liver daily:** a 2025 meta-analysis (18 studies, ~1.38 million people) found red
> and organ meat intake associated with a **65% higher risk of *developing* UC** per +100g/day **in the general
> population** — but did **not** find a significant association with *relapse* in people already diagnosed (i.e.,
> Brendan's actual situation). This is a population-mismatch caveat, not a green light: it argues for **occasional,
> moderate liver** (a real nutrient upgrade a few times a month) rather than daily liver or daily capsules, and rather
> than dismissing the signal outright.

[F136 — Tier A (deficiency relevance + vitamin A UL data). NIH ODS Vitamin A/Copper DRI fact sheets (Tier S); USDA
FoodData Central beef-liver retinol values; Hwang, Ross & Mahadevan, *Inflamm Bowel Dis* 2012, PMID 22488830.]
[F137 — Tier B. Frontiers in Nutrition 2025 meta-analysis, DOI 10.3389/fnut.2025.1668302.]

### 2.2 Dandelion root — traditional use, thin evidence, a real (small) drug flag

The NIH's National Center for Complementary and Integrative Health states there is **no compelling scientific evidence**
for any of dandelion's traditional indications (diuretic, digestive, liver-support) in humans. The one human diuretic
study that exists (n=17, unblinded) tested the *leaf*, not the root — so even that thin evidence doesn't map onto the
root specifically. There **is** real in-vitro data showing dandelion root inhibits CYP3A4 (IC50 140.6 μg/mL) — one of
etrasimod's three metabolizing enzymes — and no CYP2C8/2C9 data exists at all (absence of data, not evidence of safety).
As a bonus flag: dandelion is in the Asteraceae family (the ragweed family), and ragweed-cluster OAS foods include
banana and cucumber — both already on your held list — which makes an untested-but-plausible cross-reactivity risk
worth naming.

> ⚠️ **PROVIDER-GATED if you ever move past occasional tea toward a concentrated tincture/extract** — don't stack it
> with curcumin (also 3A4) without GI input, per the same single-inhibitor caution the rest of the protocol already
> applies to curcumin and quercetin.

[F138 — Tier C/Experimental (efficacy); real CYP3A4 flag (in vitro). NCCIH dandelion fact sheet (Tier S, authoritative,
negative finding); Clare, Conroy & Spelman 2009 human pilot, PMID 19678785; Dufay et al., CYP3A4 inhibition, PMID
24824478.]

### 2.3 Sweet potato — cooking method is the real lever, not the blender

Cooking method drives glycemic response far more than blending does: **boiled sweet potato runs a low glycemic index
(41–50)** while **baked runs high (82–94)** — a large, human-verified spread from the same food. No study was found
testing Ninja Creami/blended preparation specifically (a real gap, not a reassurance either way — you can note it as
untested rather than assuming blending is neutral). Separately: the international IBD consensus (IOIBD) guideline
explicitly states fiber should generally **not** be restricted in UC remission, which supports sweet potato (skin
included, fiber-rich) staying in regular rotation rather than being peeled/limited out of an outdated fiber-fear.

[F139 — Tier A (cooking-method GI data, human-verified); Tier A (fiber-in-remission guidance). Bahado-Singh et al.,
PMCID PMC3205609; IOIBD dietary guidance, PMID 32068150.]

### 2.4 Cocoa powder — real benefit, real caveats, real contamination context (not alarm)

The honest read on the COSMOS trial (the largest cocoa-flavanol RCT) is more nuanced than the headlines: the **primary
endpoint (total cardiovascular events) was not statistically significant**, while a **secondary endpoint (CVD death)
showed a real 27% reduction** — worth knowing, but don't let "cocoa prevents heart attacks" stand as the takeaway.
Separately, a Cochrane meta-analysis confirms a real blood-pressure-lowering effect from cocoa flavanols. **Cognitive
benefit** in COSMOS belonged to the multivitamin arm of the trial, not the cocoa arm — a specific, worth-knowing
correction if you've seen cocoa credited for the brain-health finding.

On heavy metals: cadmium/lead contamination in cocoa is real and measurable, but the WHO/FAO's own JECFA risk
assessment estimates cocoa contributes only **0.1–9.4% of the tolerable cadmium intake** — the alarming headlines
you may have seen typically use California Prop 65 thresholds, which are roughly **1,000× more conservative** than the
FDA/WHO safety limits. This is a real contamination signal that deserves acknowledgment, not the "your chocolate is
poisoning you" framing it sometimes gets.

Processing matters more than contamination for the benefit you're actually chasing: **Dutch/alkalized processing
destroys up to ~98% of epicatechin (the key flavanol)** — natural (non-alkalized) cocoa is the version worth choosing
if the flavanol benefit matters to you. Check your TJ dark-chocolate label for "processed with alkali" — if present,
you're mostly buying flavor and antioxidant-marketing, not the flavanol benefit.

[F140 — Tier S/A (COSMOS + Cochrane); Tier A (heavy-metal risk context); Tier A (alkalization chemistry). Sesso et al.,
COSMOS, *Am J Clin Nutr* 2022 (DOI confirmed; PMID not independently pinned this run); Ried, Fakler & Stocks Cochrane
review, PMID 28439881; JECFA 91st meeting cadmium risk assessment (Tier S); alkalization/flavanol-loss chemistry, DOI
10.1021/jf801670p.]

### 2.5 Gelatin / collagen — joint pain real, skin claim weakens under scrutiny, gut-healing claim unresolved

Joint-pain benefit has genuine human RCT support and is the strongest leg of this stool. The skin-benefit literature
**looked** positive until a 2025 meta-analysis that specifically stratified by funding source found the effect
**disappears in non-industry-funded, higher-quality trials** — a real red flag worth knowing before crediting collagen
powder for skin outcomes. The gut-barrier/"heals the gut" framing you'll see marketed alongside collagen has **no
human IBD data at all**, and the animal data that exists is directly **contradictory**: one mouse study found collagen
peptide *worsened* DSS-induced colitis (via microbiota/macrophage effects) while another found benefit. Given that
split, this chapter is **not** recommending collagen as a UC-specific gut-healing intervention — that claim is cut, not
merely downgraded. One practical note with no downside either way: gelatin is roughly 26–34% glycine by mass, so a 10g
serving would roughly **double** your existing 3g/day glycine supplement — worth being aware of as additive, not a
safety problem.

[F141 — Tier A (joint pain); Tier C (skin, downgraded on funding-bias evidence); killed as a UC-specific recommendation
(contradictory animal-only data, zero human IBD data). Lin et al. meta-analysis, DOI 10.1186/s13018-023-04182-w; Clark
et al. 2008, PMID 18416885; collagen-worsens-colitis mouse study, PMID 36313077; collagen-helps-colitis mouse study,
PMID 27185300.]

### 2.6 Coconut oil — not really an "MCT oil," raises LDL like other saturated fat, antimicrobial claims thin

Coconut oil is ~45–52% lauric acid, but lauric acid is metabolically **not a "true" MCT** — it's absorbed predominantly
via lymphatic chylomicrons (the long-chain-fat route), not the direct-to-liver portal-vein route that defines genuine
medium-chain-triglyceride metabolism. Only ~12–15% of coconut oil's fat is true MCT (C8/C10). On cardiovascular
outcomes: the best available meta-analysis (16 RCTs) plus the 2017 AHA advisory both confirm coconut oil **raises LDL
similarly to other saturated fats** when compared against unsaturated oils — though it does look more favorable than
butter specifically in head-to-head trials, and it raises HDL too. Antimicrobial/monolaurin claims are almost
entirely **in-vitro**; a dedicated review found only 3 human studies, and all three were **topical**, not oral — so
"coconut oil kills gut pathogens" has essentially no oral-ingestion human evidence behind it. No CYP/etrasimod
interaction signal was found (an in-silico screen was negative, and etrasimod's own label shows no meaningful
high-fat-meal food effect).

[F142 — Tier S (LDL-raising vs. unsaturated oils); Tier A/B (better-than-butter nuance); Tier C/Experimental
(antimicrobial-in-humans). Neelakantan et al., *Circulation* 2020, DOI 10.1161/CIRCULATIONAHA.119.043052; Khaw et al.,
BMJ Open, PMID 29511019.]

### 2.7 Broccoli sprouts — real chemistry, thin human UC data, one media mischaracterization worth flagging

Sprouts genuinely concentrate glucoraphanin (sulforaphane's precursor) far above mature broccoli — the foundational
1997 PNAS paper reports a 10–100× range across crucifer species broadly; the broccoli-specific multiplier is less
precisely pinned down in secondary sourcing (~15× is commonly cited but treat it as approximate). The Nrf2-pathway
anti-inflammatory mechanism that would explain a UC benefit is **animal/in-vitro only**. The one human UC trial found
is a small pilot (23 completers, Japan) that showed reduced fecal calprotectin but **no significant change in clinical
disease-activity score** — real, but thin; don't oversell it. **A specific media-mischaracterization worth flagging
directly**: the widely-shared "broccoli sprouts help pediatric Crohn's" headline traces back to a **mouse** study, not
a human trial — a good example of how a real animal finding gets reported as if it were clinical.

On cooking: cooking destroys the native myrosinase enzyme needed to convert glucoraphanin into active sulforaphane —
but adding **raw mustard-seed powder** (which carries a heat-resistant myrosinase isoform) to cooked broccoli is a
**human-trial-confirmed fix**, raising measured sulforaphane bioavailability roughly 4-fold in a randomized crossover
trial. This is the single strongest, cleanest human data point in this entire cluster.

> ⚠️ **A real CYP flag worth naming**: sulforaphane shows documented in-vitro inhibition of **CYP2C9 and CYP3A4** — two
> of etrasimod's three metabolizing enzymes — though the literature itself describes clinical significance as "not well
> established." Occasional dietary sprouts are a different exposure tier than a concentrated sulforaphane supplement;
> if you ever consider the latter, that's a conversation for your GI, not a solo decision.

[F143 — Tier A (mustard-seed-rescue human RCT, the standout finding); Tier C (human UC pilot, thin); Experimental
(Nrf2/colitis mechanism, animal-only). Fahey, Zhang & Talalay, *PNAS* 1997, DOI 10.1073/pnas.94.19.10367; Okunade et
al. 2018 human feeding trial, PMID 29806738.]

### 2.8 Castor oil for GI use — real laxative mechanism, real IBD caution, skip the "detox" framing

Oral castor oil's mechanism is genuinely well-characterized: ricinoleic acid activates EP3/EP4 prostaglandin receptors,
driving gut motility and secretion — this is a **real stimulant laxative**, mechanistically, not a benign "gut detox."
Multiple clinical drug-interaction sources state that **stimulant laxatives (including castor oil) carry a real
colonic-perforation caution in patients with inflammatory bowel disease** and should be used with caution or avoided,
particularly in active disease — this caution rests on drug-interaction-database-level consensus rather than a
dedicated castor-oil-in-IBD trial, but it's consistent and not a fringe claim. **Topical abdominal castor oil packs**
have no credible mechanism for meaningful systemic effect, and the one relevant trial (small, elderly, unblinded) found
improved *subjective straining scores* but **no change in actual bowel-movement frequency** — thin evidence at best.

> 🔴 **This is the clearest, most actionable safety flag in the whole chapter.** Skip oral castor oil regardless of
> social-media hype — remission doesn't reverse the mechanism-based caution, and the "it's just natural, it detoxes
> you" framing is simply wrong about what the compound does in your body.

[F144 — Tier A (oral mechanism); Tier B (IBD caution, drug-database-level); Tier C/Experimental (topical packs). Tunaru
et al., *PNAS* 2012, PMC3384204; Arslan & Eşer topical-pack trial, PMID 21168117.]

---

## 3. SEASONAL EATING — DOES IT ACTUALLY APPLY TO YOU?

### 3.1 The structural case, and why it's weaker for Southern California specifically

There's a real, if under-quantified, structural argument for seasonal/local eating, but it's mostly a **freshness/
food-miles** argument, not a "seasonal produce has intrinsically superior nutrients" argument (that second claim
remains thin everywhere). Here's the part that's specific to you: **California isn't on one growing season — it runs
a regional relay.** Salinas Valley produces the bulk of the nation's leafy greens and broccoli roughly April–October;
production then shifts to the desert-irrigated Imperial Valley (plus Yuma, AZ, just across the border) for winter,
with that combined region estimated to supply 60–90% of the country's winter leafy greens (trade-press/extension
sourced, not a peer-reviewed figure — treat as directional). Oxnard/Ventura's fog-cooled microclimate fills in
strawberries and other crops nearly year-round. Imperial Valley sits roughly 113 miles from San Diego — a same-day
truck haul, unlike the cross-country hauls (or Southern-Hemisphere imports) that bring the *same* produce to a Midwest
or Northeast winter table.

> 🧭 **What this means practically:** the seasonal-eating argument is strongest for someone whose local supply chain is
> otherwise long (a Midwesterner eating "winter" produce that traveled thousands of miles). For you — Laguna Beach now,
> North County SD soon — most of what shows up "in season" at Trader Joe's/Costco/farmers markets is already close to
> its actual source most of the year. The ancestral/mismatch argument for seasonal eating is still philosophically
> plausible, but its practical marginal value for your specific zip code is genuinely lower than the framing usually
> implies.

[F145 — Tier B (structural/geographic argument; USDA NASS, CDFA, UC ANR extension sources — not a controlled nutrition
study).]

### 3.2 Nutrient decay is real — but it argues for "fresh/short-chain," not strictly "in season"

Real, controlled measurements show meaningful vitamin-C decay during storage and retail-shelf time: refrigerated
spinach lost ~29% vitamin C at 1 day and ~74% by 7 days; salad leaves lost 35–86% of their ascorbate over 10 days at
4°C; retail-shelf lettuce (25°C, 40% humidity) lost 48–69% ascorbic acid within 3–4 days. This is genuine evidence that
**time-since-harvest matters** — but it's an argument for buying produce that hasn't sat around, not specifically for
following a seasonal calendar (produce grown "in season" that then sits in a warehouse loses the same way as anything
else).

[F146 — Tier A. USDA ARS frozen/refrigerated vitamin C stability data; salad-leaf ascorbate storage study, PMC5441274;
Managa et al., lettuce supply-chain phytonutrient loss, *Food Sci Nutr* 2018, PMC6145246.]

> 🔧 **COUNTERINTUITIVE, and useful:** flash-**frozen** produce near peak ripeness often matches or beats "fresh"
> produce that's traveled and sat. A well-controlled comparison found **no significant fresh-vs-frozen difference** for
> most commodities tested, and vitamin C/vitamin E were sometimes *higher* in the frozen samples; frozen broccoli held
> at −20°C for 165 days (~5.5 months) lost less than 12% of its vitamin C. **"Fresh is always more nutritious than
> frozen" is not well supported once real supply-chain time is accounted for** — frozen vegetables are a legitimate,
> budget-friendly, non-inferior option for you, not a downgrade. [F147 — Tier A. Bouzari, Holstege & Barrett, *J Agric
> Food Chem* 2015, DOI 10.1021/jf5058793 + companion mineral/phenolic paper PMID 25525668; frozen broccoli long-term
> storage, PMC6769634.]

### 3.3 The stronger microbiome claim hiding inside "eat seasonally": plant diversity, not rotation

If the real goal behind "eat seasonally" is a healthier gut microbiome, the literature points to a more directly
actionable lever than a calendar: the **American Gut Project** found people eating **>30 unique plant types per week**
had higher gut microbial diversity and fewer detectable antibiotic-resistance genes than those eating ≤10 types/week.
This is cross-sectional/observational — self-reported diet, one stool sample, real confounding potential (income,
lifestyle) — but it's the closest thing to a human microbiome-diversity signal in this space. Critically, **no direct
human evidence was found for "seasonal rotation" as its own distinct mechanism** separate from raw plant-variety count
— the closest analog (Hadza hunter-gatherers' microbiome cycling with wet/dry seasons) reflects *scarcity-driven*
dietary shifts in foragers with no modern food-storage options, not a deliberate rotation strategy, and a published
comment even challenged parts of that paper's original analysis.

> 🧭 **The actionable rewrite:** your goal shouldn't be "follow a seasonal produce calendar" — it should be **"eat 30+
> different plant types across a week"** (fruits, vegetables, whole grains, legumes, nuts/seeds where OAS allows,
> herbs/spices all count toward the 30). This directly extends the fiber/fermentation Moneyball thread from Ch9/Ch11.
> One caveat: an Australian IBD-microbiome study found high plant-diversity dietary patterns associated with
> *increased* disease activity in **active** Crohn's (likely a FODMAP/fiber-intolerance-during-inflammation effect, not
> diversity itself being harmful) — this is a **remission-specific** recommendation; revisit it if you ever flare.

[F148 — Tier B (diversity claim, observational). McDonald et al., American Gut, *mSystems* 2018, PMID 30003142;
Smits et al., Hadza seasonal microbiome cycling, *Science* 2017, PMID 28839072 (caveat: a bioRxiv comment challenged
some original analysis); Australian IBD diversity/activity study, *Nutrients* 2024, DOI 10.3390/nu16244349.]

---

## 4. COOKING METHODS & NUTRIENT RETENTION

### 4.1 🔧 BELIEF CORRECTION — "the microwave destroys nutrients" is mostly a myth

The claim traces back to a real-but-misreported 2003 Spanish study that microwaved broccoli **with a large amount of
added water** and found big polyphenol losses — the actual cause was **water-leaching**, not microwave radiation, but
the headlines said "microwaving destroys nutrients." Properly controlled comparisons tell the opposite story: broccoli
retained more vitamin C when microwaved than when boiled (28.1% loss vs. 54.6% loss); spinach/green beans showed
similarly better retention microwaved vs. boiled. Harvard Health states plainly that microwaving is "one of the least
likely forms of cooking to damage nutrients," because it's fast and uses minimal added water — effectively steaming
food from the inside. Sulforaphane specifically can *increase* with short, high-power microwave cooking compared to
conventional heating. **Your daily microwave habit is not a nutrient-destroying behavior; boiling is the real villain**
via water-soluble vitamin leaching into water you then pour down the drain.

[F149 — Tier A (comparative retention data); Tier S (Harvard Health institutional mechanism-consensus). Vallejo,
Tomás-Barberán & García-Viguera 2003 (original, misreported study); broccoli/spinach comparative retention, PMC6049644;
sulforaphane-increase-via-microwave, PMID 32328271/PMC7174218.]

### 4.2 The real, separate microwave concern: plastic containers, not radiation

There **is** a legitimate, distinct microwave-safety issue — but it's about the container, not the appliance's
physics. Measured **phthalate migration** into food occurs during microwave heating of plastic containers (up to 7.5
µg/L DBP into liquid simulants in one study); BPA migration from polycarbonate is real but mixed/dose-dependent across
studies. Migration is **worse into fatty/oily foods** than watery ones, because these plasticizers are lipophilic —
meaning your leftover chicken thighs or cheese-topped dish in a plastic container is a higher-risk combination than
reheating soup. The FDA has no microwave-specific regulation; "microwave-safe" means the material was tested to stay
under the FDA's general migration-safety threshold, not that migration is zero. A 2023 clinical commentary explicitly
flags this as a plausible-but-not-firmly-quantified health-risk exposure route worth minimizing rather than ignoring.

> 🧭 **Practical fix:** use glass or ceramic for microwaving, especially for fatty leftovers — skip plastic takeout
> containers and don't let plastic wrap touch food in the microwave.

[F150 — Tier A (migration measurements); Tier S (FDA regulatory framing). Phthalate migration study, PMID
24380980/PMC3924457; Alpert & Chen, *Am J Med* 2023, PMID 35853480.]

### 4.3 Fat-soluble nutrients: cooking can beat raw — the tomato/carrot case

This extends Ch10's "fat-soluble vitamins need dietary fat" rule (F110) with a cooking-specific layer that cuts against
the "raw is always more nutritious" instinct: **cooked/processed tomato products deliver more bioavailable lycopene
than raw tomatoes** — heat induces isomerization of lycopene into forms the body absorbs better, and serum lycopene
rose substantially in a human trial after four weeks of processed-tomato-product intake. **Cooked, pureed carrots
delivered roughly 65% beta-carotene absorption vs. ~41% from raw, chopped carrots** in human ileostomy volunteers, a
finding independently corroborated (~2× greater absorption from puree vs. boiled-mashed) in a second study.

[F151 — Tier A, multiple converging human studies. Lycopene isomerization/bioavailability, PMID 17391568, 15596034,
10801917; carrot beta-carotene cooked-vs-raw ileostomy study, PMID 14673607; carrot puree vs. boiled-mashed, PMID
11823572.]

### 4.4 Sulforaphane and cooking time — nuance beyond a simple hierarchy (extends §2.7)

Myrosinase (the enzyme that activates sulforaphane) is thermally inactivated across a fairly narrow ~30–60°C range.
Brief steaming (around 1 minute) best preserves both the glucosinolate substrate and enzyme activity; boiling is worst
(leaching plus eventual inactivation); microwave results are genuinely **inconsistent** — highly dependent on water
volume, time, and power, ranging from severe loss to modest gains depending on protocol. Raw and briefly-steamed
broccoli produced the *highest* sulforaphane formation in one in-vitro digestion model, with yield declining as
steaming time increased. **Bottom line for your kitchen:** brief steaming (or eating sprouts raw, per §2.7) beats
prolonged cooking; add mustard-seed powder if broccoli is going to be cooked longer than that.

[F152 — Tier B (cooking-comparison studies, food-composition/in-vitro-digestion level). Myrosinase thermal kinetics,
PMID 24912716; cooking-method comparison, PMID 19650196/PMC2722699; steaming time-course, PMID 27507513.]

### 4.5 Quick-reference cooking-method card

| Nutrient class | Best method | Worst method | Why |
|---|---|---|---|
| Water-soluble vitamins (C, B, folate) | Steaming, microwave (minimal water) | Boiling | Leaching into discarded water |
| Carotenoids (lycopene, beta-carotene) | Cooked + a fat source | Raw, no fat | Heat isomerizes + fat carries absorption |
| Sulforaphane (broccoli/sprouts) | Raw, or brief (~1 min) steam + mustard powder if cooked longer | Boiling, prolonged cooking | Myrosinase inactivates ~60°C+; leaching in water |
| Overall "default" | Steaming | Boiling | Best average retention across most vegetables and nutrient classes |

---

## 5. DECISION TREE — "SHOULD I TRY THIS FOOD/PRACTICE?"

```
Is it a CONFIRMED OAS trigger (peanut, tree nuts, stone fruit, banana, avocado, cucumber)?
├─ YES → Do NOT self-experiment, cooked or raw. Ask allergist about component-resolved
│         testing (§1.2) to learn your specific mechanism (PR-10/profilin vs. LTP/chitinase) —
│         that answer, not this chapter, determines whether cooked versions are ever worth
│         a supervised food challenge.
└─ NO  → Is it a supplement/concentrated extract (not a whole-food amount)?
         ├─ YES → Check the CYP flag table below. Any 2C9/2C8/3A4 hit → GI conversation
         │         before starting, same as curcumin/quercetin.
         └─ NO  → Whole food, no CYP flag → free to try; moderate liver/organ meat per §2.1;
                   skip oral castor oil outright (§2.8) regardless of format.
```

**CYP flag table (concentrated/supplement forms only — dietary/culinary amounts are not a concern):**

| Item | CYP enzyme(s) flagged | Evidence strength | Verdict |
|---|---|---|---|
| Dandelion root (tincture/extract) | 3A4 (in vitro) | Weak (in vitro only) | Don't stack with curcumin without GI input |
| Sulforaphane (concentrated supplement) | 2C9 + 3A4 (in vitro) | Weak-moderate (in vitro; "clinical significance not established") | Occasional fresh sprouts fine; supplement form → GI conversation |
| Cocoa flavanol extract (not culinary cocoa) | 3A4/2C8/2C9 (in vitro) | Weak, dose-dependent | Culinary cocoa/chocolate: no concern; concentrated extract: low-priority flag |

---

## 6. UPDATES TO THE "TOP FOODS" THINKING (V2 CROSS-REFERENCE NOTE)

The original Master Protocol v2 document (Brendan_Protocol_Master_v2.docx) referenced in chapter_map.md is not present
in this repository, so this run cannot directly diff against its Top-50 food ranking — flagging that as a real
access gap rather than guessing at its contents. What this chapter *can* do is fold its own new information into the
running food-priority picture built across Ch9–Ch12: **sweet potato** earns a cooking-method caveat (boil > bake for
glycemic purposes, F139); **cocoa** earns a "check for alkalization" label rule (F140); **broccoli sprouts** move from
"secret superfood" hype to "real chemistry, thin human UC data, best used raw or briefly steamed with mustard powder if
cooked" (F143); **liver** earns a frequency cap, not elimination (F136/F137); and the "eat 30+ plant types/week"
target (F148) is a cleaner, more actionable restatement of "eat with the seasons" than the seasonal-calendar framing
itself.

---

## KEY FINDINGS SUMMARY

- 🔴 **Headline correction:** banana and avocado reactions are most likely **latex-fruit syndrome** (chitinase-mediated),
  a mechanistically different and higher-systemic-risk category than the birch/grass-pollen (PR-10/profilin) syndrome
  behind cucumber, stone fruit, peanut, and tree nuts [F129]. Worth raising latex-sensitization testing with the
  allergist.
- 🧬 **Cucumber is a real, named cross-reactive food** (Cuc s 2 profilin), not just a coincidence — it fits the same
  mechanism family as the rest of the pollen-food list [F128].
- Component-resolved IgE testing (Ara h 8 vs Ara h 2, Pru p 1 vs Pru p 3, PR-10 vs storage-protein tree-nut markers)
  is a concrete, answerable next step that would tell Brendan which mechanism drives *each* of his specific trigger
  foods — and therefore whether any cooked version is ever worth a supervised trial [F130–F132].
- Cooking helps for PR-10/profilin-mediated reactions but **not** for storage-protein/LTP-mediated ones — and roasting
  peanuts specifically makes things *worse* via the Maillard reaction, not better [F133].
- Birch/grass immunotherapy (SLIT/SCIT) has **not** been reliably shown to make cross-reactive foods safe to eat —
  allergy markers improve, food-challenge outcomes often don't [F134]. Don't expect a "cure."
- Liver is the best deficiency-fighter on the curiosity list but has a real vitamin-A ceiling (beef liver can approach
  the daily UL in one serving); moderate frequency, not daily, and skip desiccated capsules' invisible dosing [F136,
  F137].
- 🔴 **Actionable safety flag:** skip oral castor oil outright — it's a genuine stimulant laxative with a real
  IBD-perforation caution attached in clinical drug-interaction sources, not a "detox" [F144].
- Broccoli sprouts: real sulforaphane chemistry, thin human UC evidence (one small pilot, calprotectin only), and the
  viral "helps pediatric Crohn's" claim is a mouse study, not human [F143]. Best eaten raw/briefly steamed; add
  mustard-seed powder if cooked longer.
- Seasonal eating matters less for Brendan specifically than the framing usually implies — Southern California's own
  Salinas→Imperial Valley→Oxnard growing relay means he's already close to his produce source most of the year
  [F145]. The more actionable microbiome lever is **30+ plant types per week**, not a seasonal calendar [F148].
- 🔧 **Belief correction:** the microwave-destroys-nutrients fear is a myth from a misreported 2003 study — boiling is
  the real nutrient thief via water leaching. The real, separate microwave concern is plastic-container leaching into
  fatty foods — use glass [F149, F150].
- Cooking *increases* bioavailability for tomato lycopene and carrot beta-carotene specifically — "raw is always
  better" is wrong for carotenoids [F151].

**Cross-chapter connections:** OAS mechanism ties directly to Ch1 threat-map (allergy management) and Ch10 (OAS-safe
sourcing for fat-soluble nutrients, carotenoid-fat rule extended here to cooking method); the plant-diversity finding
(F148) extends the fiber/butyrate Moneyball thread from Ch9/Ch11; the liver vitamin-A ceiling and UC red-meat nuance
tie to Ch10's micronutrient-deficiency map; the castor-oil and dandelion CYP flags extend the Ch15/16 supplement-audit
framework before those chapters are formally run.

**Open questions for OPEN_QUESTIONS / next runs:** component-resolved IgE testing results (once Brendan gets them)
would let a future run sharpen §1.2–1.4 from "mechanism space" to "Brendan's actual pattern"; the Ninja-Creami/blending
effect on sweet-potato glycemic response remains untested; whether existing OAS reactions intensify with age remains
an acknowledged literature gap, not just a search gap.
