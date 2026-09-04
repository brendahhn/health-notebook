# Cross-Exam — The Sulfur / Sulfate-Reducing-Bacteria / Hydrogen-Sulfide Axis
### "Is his protein-heavy bulk feeding the one gut toxin his meds don't touch?"

> **Run 75 · 2026-09-04 (Friday) · PHASE_2_ORGANISM · B4 new-thread exploration, delivered as a MicroEco/Tox/SysBio/EBM cross-exam**
> **Lens set:** MicroEco (SRB ecology) · Tox (H₂S as a colonocyte poison) · SysBio (colonocyte energy metabolism) · EBM (the one prospective diet cohort)
> **Chapters touched:** Ch9 (protein/nutrition) × Ch11 (dietary additives/emulsifiers) × Ch33 (microbiome) × Ch4/Ch5 (training protein demand) × Ch12 (foods)
> **Findings:** F767–F772 · **Verification:** WebSearch-corroborated (real PMID/DOI surfaced live w/ matching title+journal+year), **not fetch-verified** → all queued in AUDIT_QUEUE
> **Moneyball status:** fills a target that was **0% covered** across the entire notebook until this run.

---

## §0 · Why this thread exists (the gap map found it)

A coverage scan of the whole notebook returned **zero** prior mentions of *sulfide, sulfate-reducing bacteria, Desulfovibrio, sulfur amino acids, or red meat* as a UC mechanism. That is a real hole, and it sits on top of the Moneyball question the whole project is organized around:

> **The #1 uncovered target = the colonocyte's own energy supply.** Etrasimod sequesters lymphocytes (S1P). Mesalamine damps mucosal inflammation topically. **Neither is designed to keep the colonocyte fed.** The colonocyte runs almost entirely on **butyrate β-oxidation** — and there is a specific, diet-driven bacterial toxin that shuts that oxidation off. That toxin is **hydrogen sulfide (H₂S)**.

This thread matters *more than most* because it collides head-on with a decision Brendan is **actively making right now**: bulking toward ~180 lb lean on a high-protein, meat-forward grocery list (~150 g protein/day, per Ch38). The single most-relapse-associated dietary pattern in the UC literature is… high red/processed meat and high sulfur intake. So this is not trivia — it's a live fork in his own plan.

---

## §1 · The mechanism, in one diagram

```
   DIET                     GUT ECOLOGY                COLONOCYTE                 OUTCOME
─────────────           ──────────────────         ────────────────         ──────────────────
Sulfur amino acids  ┐
(meat, esp. red/    │   Sulfate-reducing
 processed; eggs;   ├─▶ bacteria (SRB, mostly ─▶  H₂S floods the      ─▶  Butyrate β-oxidation
 dairy protein)     │   Desulfovibrio) bloom      luminal surface        BLOCKED (F767)
                    │   + assimilatory                                        │
Inorganic sulfate/  │   sulfate reduction                                     ▼
sulfite (E220–228,  ┘                            colonocyte can't burn    Energy-starved
 processed foods,                                its main fuel            mucosa → barrier
 some wines/dried                                                         + repair fail
 fruit, carrageenan-                                                          │
 adjacent additives)                                                          ▼
                                                                        Assoc. w/ UC
                                                                        relapse (F768)
```

**The load-bearing fact (F767, Roediger 1993, PMID 8440437):** in isolated *human* colonocytes from 31 colectomy specimens, reducing-sulfur compounds — **sodium hydrogen sulfide worst**, then methanethiol, then mercaptoacetate — selectively poisoned **n-butyrate oxidation**. Roediger's phrase is the thesis of this whole chapter: sulfide "reproduces the metabolic lesion observed in active ulcerative colitis." UC has long looked, biochemically, like an **energy-deficiency disease of the colonocyte**, and H₂S is the cleanest candidate for *why*.

---

## §2 · The evidence ladder (verified this run)

| # | Finding | What it really shows | Tier | ID |
|---|---|---|---|---|
| **F767** | Sulfide selectively blocks colonocyte butyrate oxidation (ex vivo human colonocytes, n=31 specimens); potency H₂S > methanethiol > mercaptoacetate — "reproduces the metabolic lesion of active UC" | The **mechanism**. Human tissue, but ex vivo, not an outcome. | **B** | Roediger, *Gastroenterology* 1993;104(3):802–9 · PMID **8440437** |
| **F768** | Prospective UC cohort (n=191 in remission, 1-yr follow, 52% relapsed): top-tertile **red/processed meat OR 5.19 (2.1–12.9)**, protein OR 3.0, **high sulphur OR 2.76 (1.19–6.4)**, sulphate OR 2.6, alcohol OR 2.71 → relapse | The **human outcome leg**. Prospective, but self-reported FFQ + single cohort → confounding not excluded. | **A⁻** | Jowett et al., *Gut* 2004;53(10):1479–84 · PMID **15361498** |
| **F769** | Controlled feeding (5 healthy men, metabolic ward, 5×10-d diets): meat 0→600 g/d drove **fecal sulfide 0.22 → 3.38 mmol/kg** (P<0.001), dose-dependent | Quantifies the **diet→sulfide** dose-response. Small n, healthy (not UC). | **B** | Magee et al., *Am J Clin Nutr* 2000;72(6):1488–94 · PMID **11101476** |
| **F770** | In UC patients, SRB generate faecal H₂S — and **5-ASA (mesalamine) suppresses H₂S production** in vitro; the paper explicitly frames butyrate-oxidation inhibition by H₂S as the metabolic lesion | The **partial-coverage** twist: his own drug may already hit this node. | **B** | Pitcher et al., *Gut* 2000;46(1):64–72 · PMID **10601057** (supported by Motta et al., *Gut Microbes* 2018;9(4) PMID **29561196** — diet **and** mesalazine modulate colonic H₂S) |
| **F771** | Pilot: an **8-wk reduced-sulfur diet** in UC (n=9 vs 13 control) cut sulfur intake −28 g/1000 kcal, **dropped LPS-binding protein −5,280 ng/mL** (a translocation/endotoxin surrogate; p<0.05) and **raised α-diversity** | **Proof-of-concept that the lever is pullable** — but surrogate endpoints, tiny n, no clinical-remission endpoint. | **Experimental** | Ye et al., *Int J Mol Sci* 2025;26(10):4596 · DOI **10.3390/ijms26104596** (companion: *Inflamm Bowel Dis* 2025;31:3160–71 · DOI **10.1093/ibd/izaf177**) |
| **F772** | **Bimodal caveat (the honesty guardrail):** *endogenous* physiological H₂S is **pro-resolution / mucosa-protective** — synthesis rises and degradation falls at sites of ulceration, and H₂S donors *heal* experimental colitis. The disease driver is **EXCESS luminal microbial H₂S overwhelming colonocyte detox**, not sulfur per se. | Kills the naïve "sulfur = bad, eliminate it" overclaim. | **B** (mechanism) | Flannigan/Wallace, *PLoS One* 2013;8(8):e71962 · DOI **10.1371/journal.pone.0071962**; Flannigan et al., *PNAS* 2014 · PMID **25550470** |

---

## §3 · 🎯 The Moneyball read — how much does this *actually* move for HIM?

> ### ⚠️ Honest verdict: this is a **real, uncovered, diet-controllable lever — but it is PARTIALLY covered by his mesalamine, and it must NOT be over-read into a fear of protein.**

**Three things are simultaneously true, and the value is in holding all three:**

1. **The target is genuinely uncovered by his drugs' *primary* mechanisms.** Colonocyte energy starvation via H₂S is not what etrasimod or mesalamine were designed to fix. F767 is the cleanest mechanistic story in the whole "why is my colon inflamed" question that neither med addresses head-on.

2. **…but his mesalamine is quietly playing defense here anyway (F770).** 5-ASA suppresses colonic H₂S. This is a *nice* result: it means his existing maintenance therapy may already blunt this pathway as an under-appreciated antimicrobial side-benefit — the gap is **smaller than the raw mechanism suggests**. Do **not** treat this as an open wound the meds ignore.

3. **The remaining open lever is DIET, and it points straight at his bulk.** F768 (meat/sulphur → relapse) + F769 (meat → sulfide, dose-dependent) are the exact inputs a meat-forward 150 g-protein/day plan maximizes. This is the one place where "eat as much protein as possible" and "protect the colon" genuinely trade off.

### The pushback Brendan needs to hear (PUSHBACK 3.5–4/5):
> **Your instinct — "more protein, and red meat is the best protein" — is, per the single prospective UC-relapse cohort we have, the highest-risk dietary pattern in the dataset (red/processed meat OR ~5).** That does **not** mean eat less protein. It means **hit the same protein number from lower-sulfide-yielding sources** and stop treating red/processed meat as the default. This is a *sourcing* change, not a *quantity* change — which is the good news, because it costs you nothing on the 180-lean goal.

---

## §4 · 🍳 The actionable reframe (research-only; ⚠️ diet-pattern change → loop in GI/dietitian, §6)

**The move is NOT "low-sulfur diet."** A formal reduced-sulfur diet (F771) is a restrictive intervention with only surrogate-endpoint evidence, and restricting diet in UC risks under-eating — exactly wrong for a bulk. The move is **swap the source, keep the grams.**

### Protein sourcing, ranked by *sulfide-yield-per-gram-protein* for a UC bulk (engineer's estimate — ordinal, not measured):

| Tier | Source | Why it ranks here |
|---|---|---|
| 🥇 **Lean into** | White fish, salmon (already his ✓), poultry, **egg whites**, plain Greek yogurt/kefir, legumes/lentils, tofu | High protein-density, lower red-meat sulfide load; fish/dairy/legumes also carry the Ch33 fiber/fermentation upside. Legumes bring fermentable fiber that feeds **butyrate** — the exact fuel H₂S was blocking (net-positive on the same axis). |
| 🥈 **Fine, don't max** | Whole eggs (yolk = more sulfur amino acids than white, but nutrient-dense — keep, don't mega-dose 6+/day), whey (his ✓), pork/lean beef *occasionally* | Moderate. The dose-response (F769) is the point — occasional ≠ daily-max. |
| 🚩 **Cap hard** | **Red meat as a daily staple**, and especially **processed/cured meat** (bacon, deli, sausage) | Both the top-OR bucket in F768 **and** carry added **sulfite/sulfur preservatives** — a double hit. Processed meat is the worst square on this board. |

### Adjacent sulfur inputs worth knowing (not worth fearing individually):
- **Sulfite preservatives (E220–E228):** dried fruit, some wines, processed meats, a few packaged sauces. Adds inorganic sulfur substrate. Ties into his existing Ch11 additive-avoidance instinct — read the label, don't panic over one glass of wine.
- **Cruciferous & allium sulfur (broccoli, garlic, onion):** these are **organic** sulfur in a fiber-rich matrix and are NOT the villain — they come with fiber and polyphenols that favor butyrate producers. **Do not cut vegetables to chase this.** (This is where the F772 nuance bites: sulfur-in-vegetables ≠ luminal-H₂S-flood.)
- **Sulfur SUPPLEMENTS — flag:** MSM, high-dose NAC, glucosamine **sulfate** are direct sulfur loads with no UC upside for him. ⚠️ see §6.

### What actually *defends* the colonocyte (the positive side of the same axis):
- **Feed butyrate** to out-compete the deficit: his existing psyllium/fiber/fermented stack (Ch33, F092/F502) and legumes literally supply the fuel H₂S was blocking. **The best counter to sulfide isn't just less sulfur — it's more butyrate substrate.** This is the elegant Moneyball connection: one lever (fermentable fiber) works on *both* ends of F767.

---

## §5 · Cross-chapter connections (logged)

- **→ Ch38 (Eat Cheap & Clean):** his cheapest clean protein-dollars (eggs, legumes, canned wild salmon, poultry, Greek yogurt) are **also the lowest-sulfide** sources. Clean, cheap, *and* low-sulfide converge on the same grocery list — red/processed meat is the only real casualty, and it was never the cheap option anyway.
- **→ Ch33 / F092 / F502 (microbiome, butyrate):** fermentable fiber is the shared lever — it feeds butyrate (defends F767) *and* shifts the community away from proteolytic/sulfidogenic fermentation. This tightens the existing "feed what the emulsifiers starve" thread.
- **→ Ch11 (additives) / F124 (carrageenan):** sulfite preservatives join the additive-watch list on a *mechanistic* (sulfur-substrate) basis, not just the emulsifier basis.
- **→ Ch4/Ch5 (training protein demand):** resolves a latent tension — his hypertrophy protein target does **not** require red meat; source-swapping fully preserves the ~1.6–2.2 g/kg intake.
- **→ The "5-ASA does more than we thought" note (F770):** flag for the CRC/chemoprevention thread (Run 67, F714) — mesalamine's benefit may be partly antimicrobial (SRB/H₂S suppression), a mechanism worth a line in any future mesalamine-dose discussion.

---

## §6 · ⚠️ PROVIDER-GATING (Step 5 — hard rule)

> ⚠️ **PROVIDER-GATED — research only; discuss with GI / a registered dietitian before implementing.**
> - A **structured "reduced-sulfur diet"** (F771) is a therapeutic diet with only surrogate-endpoint pilot evidence and a real under-eating risk on a bulk. **Do not self-impose it.** The *source-swap* framing in §4 is the low-risk version; a formal RS protocol is a dietitian conversation.
> - **Do not start, stop, or change any sulfur-containing supplement (MSM, NAC, glucosamine sulfate) on the basis of this note.** If any are in his stack, that's a GI/dietitian line-item, not a self-adjustment.
> - Nothing here touches CYP2C8/2C9/3A4, so the automatic CYP flag does not fire — but the "touches supplement/diet decisions" gate does.
> - **Provider beats literature for his body, always.** This note *finds and tiers*; his GI decides.

*(No medication change is implied or endorsed. The mesalamine observation F770 is a mechanism note, explicitly NOT a dosing recommendation.)*

---

## §7 · KEY FINDINGS SUMMARY

1. **The colonocyte-energy target the whole project is built around has a specific, named, diet-driven toxin: microbial H₂S, which shuts off butyrate oxidation (F767).** Until this run it was 0% covered.
2. **The one prospective UC-relapse cohort fingers exactly his bulking pattern** — red/processed meat (OR ~5) and high sulphur intake (OR ~2.8) (F768) — and controlled feeding confirms meat drives colonic sulfide dose-dependently (F769).
3. **But two things keep this honest:** his **mesalamine already suppresses colonic H₂S (F770)**, shrinking the gap; and **endogenous H₂S is protective — only *excess luminal* H₂S is the problem (F772)**, so the answer is emphatically **not** "fear sulfur / cut vegetables."
4. **The actionable output is a sourcing swap, not a restriction:** hit the same protein grams from fish/poultry/eggs/dairy/legumes, **cap red and especially processed meat**, and **feed butyrate** (fiber/fermented) to defend the same node from the other side — all of which *also* align with his cheap-and-clean grocery list (Ch38).

### Open questions spawned (ranked, → OPEN_QUESTIONS):
- **OQ (new):** Does shifting his bulk protein source-mix (cap red/processed meat, ↑fish/poultry/legumes) while holding grams constant move his stool stability / (aspirationally) calprotectin over a quarter? *(n=1, high value, zero downside, ties F768×F092.)*
- **OQ (new):** Is there a UC-relapse cohort that isolates **sulfur amino-acid intake** from total protein/meat (to separate "protein" from "sulfur" as the actual culprit)? *(Would sharpen F768's mechanism vs. confounder question.)*
- **OQ (new):** Given F770, is mesalamine's SRB/H₂S suppression dose-dependent — i.e., does the ≥1.2 g/day chemoprevention band (F714) also sit where H₂S suppression is meaningful? *(GI question, ties Run 67.)*

---

*Verification regime: WebSearch-corroborated, not fetch-verified (egress allowlist blocks PubMed/DOI fetch per SANDBOX_CAPABILITIES). Every ID above surfaced live this run with matching title + journal + year. F767–F772 queued in AUDIT_QUEUE for fetch re-verification if egress is ever opened. Two candidates CUT this run for failing the ID bar: Gibson 1991 SRB/Desulfovibrio proportions (no clean PMID surfaced) and the sulfur-microbial-diet → bowel-resection figure (ECCO conference abstract P1150, no journal PMID).*
