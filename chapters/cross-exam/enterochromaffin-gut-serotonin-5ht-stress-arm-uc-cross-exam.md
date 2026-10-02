# Cross-Exam — The Enterochromaffin-Cell / Gut-Serotonin (5-HT) Arm of the Stress→Gut Cascade in UC

> **Run 103 · 2026-10-02 (Friday) · Phase 2 Organism · Mode: B2 lens cross-examination (SysBio + PNI + MicroEco + Pharmacognosy) spanning Ch13 (Stress) × Ch33 (Microbiome/SIBO) × Ch32 (UC causation) × Ch1 (UC core) × Ch15/16 (supplements) × Ch30 (immunity on S1P).**
>
> **Why this cell:** The project has exhaustively mapped two stress→gut effector arms neither etrasimod nor
> mesalamine covers — the **mast cell** (F153 Vanuytsel keystone; Runs 48/56/68) and the **sympathetic/β-adrenergic**
> limb (Run 101, F856–F862). A third effector sat essentially unexamined: the **enterochromaffin (EC) cell**, the gut's
> serotonin factory. It appeared in the notebook only incidentally. This run asks: is the EC-cell / gut-5-HT axis a
> *fourth* Moneyball lever, or does it collapse back into levers Brendan already owns? **Verdict up front: it collapses
> back — it sharpens the WHY of his existing stack and adds nothing to buy. The one genuinely new output is a safety
> *reassurance* (F877) and a de-hype of "probiotics-for-gut-serotonin" (F875).**

**Verification regime:** egress blocked (SANDBOX_CAPABILITIES) → every ID below surfaced verbatim in a live WebSearch
this run with matching title + authors/journal + year. All findings flagged `vfy:WebSearch-only` and queued for
fetch re-verification if the allowlist ever opens. Two IDs deliberately left UNPINNED (Ghia 2009, Gao 2022) — see §7.

---

## §0 · THE ONE-SCREEN ANSWER

> 🧭 **The gut makes ~90% of the body's serotonin, almost all of it in enterochromaffin cells lining the gut. That
> serotonin is a LOCAL gut signal (it does not cross into the brain) — it runs motility, secretion, and, it turns out,
> inflammation. Three things are true for a UC colon like Brendan's:**
>
> 1. **EC cells are stress sensors, like mast cells.** The same stress hormone (CRF) that opens the mast-cell→barrier
>    leak (F153) *also* makes EC cells dump serotonin (F871). Same upstream, parallel effector.
> 2. **In UC the serotonin "off-switch" is broken.** The reuptake transporter SERT is turned down in inflamed mucosa
>    (F872), so serotonin lingers — and in mice, mucosal serotonin *drives* colitis (F873). More gut serotonin is
>    plausibly *bad* for a UC colon, not good.
> 3. **Therefore the popular move is wrong for him.** "Take a probiotic / eat tryptophan to raise your gut serotonin"
>    (F875/F876) is a mood-and-motility story that does not transfer to a UC colon, where the goal is *less* mucosal
>    5-HT signaling, not more.
>
> **Net: no new supplement, no new drug. The arm's upstream (CRF/stress) is already handled by his free vagal/
> breathing/sleep-regularity levers; the protective tryptophan branch (AhR/indole, F596/F597) is already fed by his
> fiber/crucifer/fermented stack. The single actionable new fact is reassuring: his drug (etrasimod) does NOT carry
> the serotonin-syndrome interaction that its cousin ozanimod does (F877).**

---

## §1 · THE MECHANISM — EC CELLS ARE CRF-RESPONSIVE STRESS SENSORS (the parallel to the mast cell)

Enterochromaffin cells are excitable enteroendocrine cells that release 5-HT (serotonin) in response to mechanical
force, luminal nutrients, bacterial metabolites, and — the part that matters here — **neuroendocrine stress signals.**

| Observation | Model | Tier | ID |
|---|---|---|---|
| CRH / urocortin-1 acting on **CRH-R1** drive a **3–4× rise in 5-HT release** from a human EC-cell line (BON-1N); CRH also up-regulates TPH1 (the 5-HT synthesis enzyme) | Human carcinoid EC-cell model (BON-1N), in vitro | **B (cell-model)** | PMID **21123435** (*Endocrinology* 2011;152(1):126-137) |
| Functional CRF₁/CRF₂ receptors confirmed on EC-like BON cells; CRF₂ ligand (urocortin-3) also triggers ~3× 5-HT release | Human EC-cell model (BON), in vitro | B (corroborating) | PMID **17184738** (*Biochem Pharmacol* 2007) |

> 🧬 **The Moneyball link (F871).** This is the EC-cell analogue of the F153 cascade. Brendan's single cleanest
> Moneyball citation is *stress → CRF → mast-cell → barrier leak, cromolyn-blocked, cortisol-independent* (Vanuytsel,
> PMID 24153250). Here the **same CRF signal** hits a **second** cell type — the EC cell — and makes it release
> serotonin. So "stress reaches the gut" is not one pathway; it is at least three converging effectors
> (mast cell · sympathetic/β-adrenergic · EC-cell/5-HT), all downstream of the same CRF drive.
>
> ⚠️ **Honesty cap:** BON-1N is a carcinoid *cell line*, not primary human mucosa in vivo. This establishes the
> *mechanism* (EC cells can read CRF), not an in-vivo-human effect size. Hard-capped at B.

---

## §2 · WHAT UC DOES TO THE SEROTONIN SYSTEM (the broken off-switch)

| Finding | Evidence | Tier | ID |
|---|---|---|---|
| In human UC mucosa, **SERT (the 5-HT reuptake transporter, gene SLC6A4) is down-regulated** → impaired clearance → mucosal 5-HT lingers longer. Coates found mucosal 5-HT content, TPH1 mRNA, **and** SERT all reduced | Human mucosal biopsies, UC + IBS vs control | **B** | PMID **15054452** (Coates, *Gastroenterology* 2004;126(7):1657-1664) |

> ⚔️ **A real literature tension — flagged, not smoothed over.** Coates 2004 found 5-HT *content* and TPH1 *reduced*
> in UC. Later work (e.g. *Am J Physiol Gastrointest* 2020, DOI 10.1152/ajpgi.00244.2020) found the opposite for
> synthesis — **SERT down but TPH1 UP** in active disease. The field does not agree on the direction of *content/
> synthesis*. What **replicates** across studies is the **SERT down-regulation** — the clearance half of the system
> is impaired. That is the robust, load-bearing claim; the synthesis direction is marked uncertain and queued for
> fetch re-verification.

> 🔴 **And mucosal 5-HT is PRO-inflammatory, not protective (F873 — mouse).** TPH1-knockout mice (which cannot make
> gut 5-HT) show **delayed-onset, milder** DSS- and DNBS-induced colitis; 5-HT stimulates macrophage proinflammatory
> cytokine output via NF-κB.
> *Ghia et al, Gastroenterology 2009;137(5):1649-1660 (DOI 10.1053/j.gastro.2009.08.041) — **MOUSE → Experimental,
> PMID deliberately unpinned (never echoed verbatim this run).*** This is the single most important reframe of the
> chapter: in a colitic gut, **less** mucosal serotonin signaling is the direction of benefit. Any intervention that
> *raises* gut 5-HT is therefore suspect for him until proven otherwise in humans.

---

## §3 · THE MAST CELL AND THE 5-HT ARM ARE THE SAME STORY (they are coupled)

This is the finding that keeps the EC-5-HT arm from being a separate rabbit hole: **the mast cell controls the
serotonin off-switch.**

| Finding | Evidence | Tier | ID |
|---|---|---|---|
| **Mast-cell-derived PGE₂ down-regulates mucosal SERT → raises mucosal 5-HT.** Fecal LPS + trypsin stimulate mucosal mast cells → PGE₂ → SERT↓. Mast-cell stabilizers, COX-2 inhibitors, and a PGE₂-receptor antagonist all *prevented* the SERT loss | Patient fecal supernatant → mouse mucosa; IBS-D-derived | **B (mechanism; IBS not UC)** | Gao, Xiong, Grabauskas, Owyang, *Gastroenterology* 2022;162(7):1962-1974 (pii S0016-5085(22)00144-5) — **PMID ambiguous (35341788 resolves to the companion editorial); left UNPINNED** |

> 🧬 **Why this matters (F874):** Brendan's whole Moneyball frame centers on the mast cell (F153). This says the mast
> cell doesn't just open the barrier — it *also* turns up mucosal serotonin by knocking out SERT. So the two
> "uncovered arms" are one coupled node: **a mast-cell stabilizer would, in principle, fix the barrier leak AND
> restore serotonin clearance.** The catch is the one the project already hit (F588/F589/F640): there is **no
> mast-cell stabilizer that is both effective in UC and safe on his CYP-gated drug** — cromolyn is weak/pediatric-only
> in UC (F589), and the clean nutraceutical candidate (PEA, F636–F640) is gated and IBS-evidenced, not UC.
> **The coupling raises the value of the free upstream lever (lowering CRF drive), not of any new drug.**
> ⚠️ Derived from an **IBS-D** model — hard-capped B, "not UC-proven." Do not harden into a UC claim.

---

## §4 · THE MICROBIOME SETS THE SEROTONIN SUPPLY — AND WHY THAT'S A TRAP FOR HIM

| Finding | Evidence | Tier | ID |
|---|---|---|---|
| **Indigenous spore-forming bacteria raise colonic EC-cell 5-HT biosynthesis** (↑TPH1, ↑EC 5-HT, ↓SLC6A4 transcript). Germ-free mice are 5-HT-deficient in the gut; ~20 spore-forming species restore it via specific metabolites | Mouse + human-microbiota-into-mouse | **B/Experimental** | PMID **25860609** (Yano/Hsiao, *Cell* 2015;161(2):264-276; erratum 2020) |

> 🟥 **DE-HYPE (F875) — the "probiotics boost your serotonin" story is the wrong lesson for a UC colon.** The
> wellness framing of Yano 2015 is "feed spore-formers → more serotonin → better mood/gut." But (a) gut 5-HT does
> **not** reach the brain (blood-brain barrier) so the mood angle is a category error, and (b) per §2 (Ghia, F873)
> **more mucosal 5-HT is plausibly pro-inflammatory in a colitic gut.** So raising EC-cell 5-HT output with a
> spore-forming probiotic (e.g. *Bacillus*-based "spore" products) is **not a validated good for him** and could be
> working the wrong direction. This does **not** condemn his existing fiber/fermented stack — those are justified by
> other mechanisms (SCFA/butyrate F510, diversity F148, AhR/indole §5) — but it removes "it'll raise my gut
> serotonin" from the reasons to do them, and it specifically flags **spore/Bacillus probiotic supplements** as
> a "no clear rationale, possible wrong-direction" buy for a UC colon. ⚠️ Experimental; mouse-dominant.

---

## §5 · THE TRYPTOPHAN FORK — WHERE THE ACTIONABLE LEVER ACTUALLY IS

Dietary tryptophan is partitioned three ways at the gut wall, and the split is the whole game:

```
                         ┌─────────────────────────────────────────────┐
   DIETARY TRYPTOPHAN ──►│  (1) EC cell / TPH1  → SEROTONIN (5-HT)      │  motility, secretion,
                         │                                               │  pro-inflammatory in colitis (F873)
                         │  (2) Microbiota      → INDOLES → AhR          │  IL-22, mucins, barrier repair  ✅ PROTECTIVE
                         │  (3) Host IDO1       → KYNURENINE             │  ↑ in inflammation; quinolinic acid
                         └─────────────────────────────────────────────┘    pro-inflammatory
```

| Finding | Evidence | Tier | ID |
|---|---|---|---|
| **Inflammation induces IDO1 and shunts tryptophan toward kynurenine, AWAY from both the 5-HT and the protective indole/AhR branches.** In IBD: indole production ↓, Kyn/Trp ratio ↑, serotonin dysregulated → barrier dysfunction | Review of human + mechanistic data | **B (review)** | PMID **34473368** (*FASEB J* 2021, "Tryptophan-derived serotonin–kynurenine balance in immune activation and intestinal inflammation") |

> 🧭 **The actionable residue (F876) — and it points back to a lever he already owns.** The naïve read ("eat more
> tryptophan to make more serotonin") is wrong twice over for him: extra Trp during inflammation preferentially feeds
> the **kynurenine** sink, and any extra 5-HT is the wrong direction (§2). The *right* lever is to feed the
> **protective indole→AhR branch** — exactly the **food-first AhR play already logged (F596 dietary crucifer AhR
> ligands, F597 microbial Trp→indole route, resolving OQ143)** and the broccoli-sprout/fiber work (F143, Ch12/33).
> This is **double-duty**: it supports the barrier via IL-22/mucins *and* competes tryptophan away from the
> inflammatory kynurenine arm. **No new buy — it re-justifies the crucifer + fiber + fermented stack he already has.**

---

## §6 · THE DRUG ANGLE — SSRIs, TPH INHIBITORS, AND THE ONE GENUINELY NEW (REASSURING) FACT

> ⚠️ **PROVIDER-GATED — everything in this section is a medication decision. Research only.**

**6.1 · Etrasimod is NOT the serotonin-syndrome liability that ozanimod is (F877 — the new, reassuring fact).**

| Finding | Evidence | Tier | ID |
|---|---|---|---|
| In a post-hoc safety analysis of ELEVATE UC 52 + UC 12 (527 etrasimod patients; 14.6% on concomitant opioids, 6.6% on antidepressants incl. SSRI/SNRI/TCA/**MAOI**), serotonin-syndrome-related AEs were **low (≤8.6%) and comparable** across subgroups. Mechanistically, **unlike ozanimod, etrasimod does NOT inhibit monoamine oxidase (MAO)** | Post-hoc of 2 phase-3 RCTs | **B (post-hoc)** | Afzali et al, *United European Gastroenterol J* 2025 (DOI 10.1002/ueg2.12745; PMC12188354) — PMID unpinned (2025) |

> 🟢 **Belief-calibration / reassurance.** A reasonable worry — "my S1P drug + any serotonergic med = serotonin
> syndrome" — is true for **ozanimod** (whose metabolite inhibits MAO-B, carrying tyramine/serotonergic cautions) but
> **does not transfer to etrasimod.** If an antidepressant is ever indicated for Brendan (mood, migraine, anything),
> the S1P-class serotonin-syndrome concern is not a blocker on etrasimod specifically. **Still provider-gated** — this
> removes a *myth*, not the need for a prescriber.

**6.2 · The CYP footnote that DOES matter if an SSRI is ever chosen.** His gate is CYP2C8/2C9/3A4. SSRIs differ
sharply: **fluvoxamine is a strong CYP inhibitor (incl. CYP2C9/CYP3A pathways) → would raise etrasimod exposure** and
is the one to avoid on that basis; sertraline/escitalopram are comparatively gentle on those three. ⚠️ Provider + pharmacist
call — flagged here only so the *choice* isn't made blind to the etrasimod CYP gate.

**6.3 · SSRIs are not a validated UC-course lever (don't let the mechanism oversell it).** Blocking SERT (already
down-regulated in UC, §2) would, on mechanism alone, raise mucosal 5-HT further — the *wrong* direction per Ghia
(F873). The clinical data are mixed-to-null, not confirmatory: the Cochrane review of antidepressants in IBD
(CD012680) rates the effect on remission **uncertain / very-low-certainty**; one prospective cohort found continued
SSRI use associated with **steroid dependency and no benefit** on UC course. **Verdict: SSRIs are a mental-health
decision, not a UC-treatment decision; their effect on his colitis is unproven and possibly unhelpful.**

**6.4 · TPH inhibitors (telotristat / LX-class).** Peripheral-5-HT-lowering agents exist (telotristat is approved for
carcinoid-syndrome diarrhea). **No UC indication, no disease-endpoint UC trial.** Mechanistically "correct direction"
per Ghia, but entirely experimental for IBD — not a path for him. (Logged as the human-bridge gap, OQ236.)

---

## §7 · CRITIC PASS (Step 3C) — what was cut, capped, and left unpinned

- **0 fabricated IDs.** Every registered ID surfaced verbatim this run.
- **2 IDs deliberately LEFT UNPINNED** (the worst failure mode is a hallucinated PMID — "when in doubt, cut"):
  - **Ghia 2009** (F873): title/authors/journal/year/DOI all richly matched across searches, but the **PMID was never
    echoed verbatim** → registered by DOI 10.1053/j.gastro.2009.08.041 + journal/vol/pages, flagged PMID-unpinned.
    Mouse → Experimental regardless.
  - **Gao/Owyang 2022** (F874): the only PMID returned (35341788) **resolves to the companion editorial**
    ("Disruption of the Mucosal SERT Through Gut Dysbiosis," pii S0016-5085(22)00291-8), not the research article
    (pii S0016-5085(22)00144-5). Registered by journal/vol/pages+pii, flagged PMID-ambiguous. IBS-derived → B/mechanism.
- **Hard caps applied:** F871 capped B (cell line, not in-vivo). F873 capped Experimental (mouse). F874 capped B
  (IBS-D, not UC). F875 capped Experimental (mouse-dominant) **and reframed** so it cannot read as "take spore
  probiotics." F872 keeps only the replicated half (SERT↓); the synthesis-direction is marked contested.
- **2 candidate findings CUT:**
  - *IL-33 → EC-cell 5-HT release (Immunity 2020)* — real paper, but adds a parallel immune trigger without changing
    any Brendan action → **fortune-cookie, CUT.**
  - *Am J Physiol Gastrointest 2020 SERT↓/TPH1↑ paper* — **CUT as a standalone register entry** (PMID not surfaced;
    redundant to Coates 15054452 for the load-bearing SERT↓ claim); retained in prose (§2) only as the source of the
    TPH1-direction tension.
- **Reverse-causation / confounding check:** the UC 5-HT-system changes (§2) are cross-sectional — inflammation could
  be cause or consequence of the SERT/TPH1 shift. The mouse TPH1-KO data (F873) is what supplies the *causal*
  direction, and it is mouse → the human causal claim stays Experimental and is the explicit OQ236 bridge.

---

## §8 · KEY FINDINGS (→ FINDINGS_REGISTER F871–F878)

- **F871** — CRF drives 5-HT release from human EC-cell model (CRH-R1/CRF₂; 3–4×) → EC cells are a CRF-responsive
  stress sensor parallel to the mast cell. *B, PMID 21123435 (+17184738).*
- **F872** — UC down-regulates mucosal SERT (robust); 5-HT content/TPH1 direction contested. *B, PMID 15054452.*
- **F873** — Mucosal 5-HT is pro-inflammatory in experimental colitis (TPH1-KO mice protected). *Experimental (mouse),
  Ghia 2009 DOI 10.1053/j.gastro.2009.08.041, PMID unpinned.*
- **F874** — Mast-cell PGE₂ down-regulates SERT → raises mucosal 5-HT; couples the mast-cell arm (F153) to the 5-HT
  arm. *B (IBS-derived), Gao 2022 Gastroenterology 162:1962-1974, PMID ambiguous/unpinned.*
- **F875** — Microbiome (spore-formers) sets EC-cell 5-HT supply; **double-edged for a UC colon** → de-hypes
  "probiotics-for-gut-serotonin" and flags spore/Bacillus 5-HT-boosting products as no-rationale for him.
  *Experimental, PMID 25860609.*
- **F876** — Tryptophan fork (5-HT / indole-AhR / IDO1-kynurenine); inflammation shunts to kynurenine → the lever is
  feeding the protective AhR/indole arm (F596/F597), **not** Trp-loading. *B (review), PMID 34473368.*
- **F877** — Etrasimod (unlike ozanimod) does NOT inhibit MAO; antidepressant/opioid co-use serotonin-syndrome AEs
  low in ELEVATE → reassurance. ⚠️ provider-gated; SSRI *choice* still CYP-gated. *B (post-hoc), Afzali 2025 DOI
  10.1002/ueg2.12745, PMID unpinned.*
- **F878** — 🧬 **MONEYBALL SYNTHESIS:** the EC-cell/gut-5-HT arm is a third stress→gut effector (parallel to mast
  cell F153 and sympathetic/β-adrenergic F856/F860), same CRF upstream, **adds no new buy.** Upstream already handled
  by free vagal/sleep/breathing levers; protective Trp branch already fed by his fiber/crucifer/fermented stack;
  5-HT-targeted drugs (SSRI/TPH-inhibitor) are not validated UC levers. *Synthesis/derived.*

### Cross-chapter connections
- **EC-5-HT ↔ mast cell (F153):** coupled via mast-cell-PGE₂→SERT↓ (F874). One node, not two.
- **EC-5-HT ↔ sympathetic arm (F856/F860, Run 101) ↔ mast cell:** three CRF-downstream effectors; the shared,
  CYP-clean, on-target lever remains **down-regulating CRF drive** (slow breathing/HRV, sleep regularity) — the same
  verdict the sympathetic and mast-cell cross-exams reached.
- **EC-5-HT ↔ AhR/indole (F596/F597, OQ143):** the tryptophan fork makes the crucifer/fiber play double-duty.
- **EC-5-HT ↔ PEA (F636–F640) & mast-cell-stabilizer verdict (F588/F589):** the coupling (F874) would make a mast-cell
  stabilizer attractive, but none is both UC-effective and CYP-safe for him — unchanged.

### Open questions (→ OPEN_QUESTIONS)
- **OQ235** — Is raising gut 5-HT (spore-formers, F875) net-helpful or net-harmful in a *quiescent UC* colon, given
  mucosal 5-HT is pro-inflammatory in mice (F873)? No human UC interventional data. *Moneyball: medium — settles
  whether any part of his microbiome stack has a hidden 5-HT downside.*
- **OQ236** — B3 scout: is there ANY human UC trial of a 5-HT-targeted agent (SSRI / TPH1-inhibitor like telotristat /
  5-HT₃/5-HT₄ modulator) with a **disease** endpoint (calprotectin/endoscopy), not symptoms/mood? Would move the Ghia
  mouse causal claim (F873) toward human.

---

*vfy: all findings WebSearch-corroborated, not fetch-verified (egress blocked). Queued in AUDIT_QUEUE for fetch
re-verification if the allowlist opens. PMID-unpinned items (Ghia 2009, Gao 2022, Afzali 2025) flagged for ID resolution.*
