<!-- Personal-Care Product Preferences — Health Robot context | context-date: 2026-07-18
     rev: created from Brendan's draft with corrections A–D applied (TiO2 topical/ingested split;
     Big Four topical downgrade w/ polysorbate-80 leave-on nuance; fragrance rationale = contact-time
     not natural-vs-synthetic; ingredient-verification-before-"vetted" rule). Governs Ch22/23/26 and any
     grooming/product recommendation. Cosmetic scope only — non-gated. -->

# Brendan's Personal-Care Product Preferences

> **What this is.** Operating context for the Health Robot when recommending or evaluating personal-care
> products (skin, hair, shave, body, deodorant, sunscreen). It refines — never overrides — the food/ingestion
> constraints in the main prompt and `constraints.md`. Everything here is **cosmetic (non-gated)**; nothing in
> this file prescribes. **Before calling any product "vetted," verify its CURRENT ingredient list against these
> rules** (see §RULE-0 — a product's formula can violate multiple rules at once).

---

## RULE-0 — Verify ingredients before "vetting" (bot hygiene, non-negotiable)

A product may only be labelled **vetted** if its *actual, current* INCI/ingredient list has been checked
against every rule below **this evaluation** — not assumed from brand reputation or a prior list. Formulas get
reformulated; "clean" brands hide flagged ingredients; one product can break several rules at once.

> **Worked failure (why this rule exists):** *Thinksport SPF 50* was previously listed as a "clean zinc surf
> pick." Its real formula contains **titanium dioxide (3.4%)**, a **fragrance** ("playful scent"), **and
> banana fruit extract** — three violations (topical-TiO₂ is actually fine, but fragrance + OAS-banana are
> real breaks). It was never actually vetted. The corrected surf pick is **Vanicream Sport SPF 35 (zinc-only,
> fragrance-free)** — see §Sunscreen.

---

## Core philosophy (5-lens framing)

- **Environmental-toxin avoidance** — no synthetic fragrance (parfum) or known endocrine disruptors in
  daily leave-on products.
- **Mast-cell awareness** — pancolitis on etrasimod (Velsipity); year-round allergen load (Bermuda grass,
  sage/mugwort, cottonwood). **Fragrance triggers mast cells whether natural or synthetic** (see §Fragrance).
- **80/20 compliance** — protocol must never become a stressor. Exposure is graded by **contact time**:
  rinse-off (bar soap, body wash, shampoo) = low residual exposure = more flexible; leave-on (deodorant,
  moisturizer, sunscreen) = high exposure = strictest.

---

## Hard avoids

### Ingested / inhaled (unchanged — these stay non-negotiable)
The main-prompt **"Big Four" additive rule applies to FOOD and to INHALATION**, by E-number:
**carrageenan · CMC (E466) · polysorbate-80 (E433) · titanium dioxide (E171)**. Also avoid **inhaled** TiO₂/
zinc — i.e. **no spray or loose-powder sunscreen** (Ch22 F377: inhalation is the only real mineral concern).

### Topical (corrected — do NOT port the food rule wholesale to skin)
The Big Four evidence (Ch11) is about **eating** emulsifiers disrupting the gut mucus layer/microbiome. It does
**not** transfer to skin. Topical screening is therefore:

| Ingredient | Topical rule | Why |
|---|---|---|
| **Titanium dioxide** | **NOT a topical avoid — fine in leave-on lotion** | Ch22 **F377**: nano-TiO₂ stays in the dead stratum corneum, doesn't reach living skin; FDA GRASE ≤25%. His own **EltaMD UV Elements (~5.7% TiO₂)** and most tinted/mineral SPFs contain it. Only *ingested/inhaled* TiO₂ is the concern. |
| **Polysorbate-80** | **Soft flag in LEAVE-ON only; ignore in rinse-off** | It's a mild skin-penetration enhancer, so mildly worth avoiding in leave-on — but it's in a huge fraction of cosmetics; do NOT hard-reject over it. |
| **Carrageenan / CMC** | **Not a topical screen** | No comparable topical/skin-barrier or mast-cell evidence. |

### OAS (topical exposure also avoided — heat-stable proteins/oils carry through)
Tree nuts (almond, cashew, hazelnut, walnut), stone fruits, **banana**, avocado, cucumber, peanuts.
✅ **Coconut is OAS-CLEAR** (botanically a drupe, not a true tree nut; low cross-reactivity) — safe in all products.
Do **not** conflate coconut with tree nuts.

---

## Fragrance — the rationale, corrected

**Natural essential-oil scent is NOT inherently safer than synthetic for mast cells or contact allergy.** The
top cosmetic sensitizers include **limonene and linalool** — which are exactly what's in citrus/coconut-lime
essential-oil products (e.g. the Plantlife bar) and cedarwood blends. So the reason to relax the rule for
rinse-off is **contact time / residual exposure**, NOT "natural = clean."

**Fragrance hierarchy (by contact time, not by natural-vs-synthetic):**
1. **Leave-on (deodorant, moisturizer, sunscreen, shave balm) → fragrance-free preferred.** This is where
   cumulative dermal + inhaled exposure actually adds up.
2. **Rinse-off (bar soap, body wash, shampoo) → light/natural scent accepted per 80/20** — low residual dose.
3. **"Unscented" ≠ "fragrance-free"** — "unscented" can hide a masking fragrance. Look for the words **fragrance-free**.

Preferred scent families (coastal/masculine): sea salt + cedar/wood · coconut + lime/citrus · clean oceanic ·
light honey (rinse-off only). **Not** heavy vanilla, floral, or sweet-feminine (Ella dislikes coconut/vanilla —
skew neutral-masculine). Scented leave-on products are an **explicit 80/20 exception**, flagged as such below.

---

## Deodorant

**Hard requirements:** no baking soda / sodium bicarbonate (confirmed contact-dermatitis/bubbling reaction —
applies to *any* baking-soda formula, e.g. Dr. Squatch, Arm & Hammer Essentials) · no aluminum · no parabens/
phthalates · no ozokerite · OAS-clear (no almond/avocado oil).

| Product | Status |
|---|---|
| **Native Sea Salt & Cedar** (2025, baking-soda-free) | Primary — but it is a **scented leave-on = explicit 80/20 EXCEPTION**, not a fragrance-free product. Accepted, flagged. |
| **Nécessaire The Deodorant (Fragrance-Free)** | Cleanest — meets the leave-on fragrance-free standard (AHA + zinc) |
| **Kosas Chemistry AHA (Fragrance-Free)** | Fragrance-free, best for heavy-sweat/flare days |
| Native Sensitive Coconut & Vanilla | Prior product; works, scent too feminine (Ella) — transitioning away |

**Do NOT suggest:** any baking-soda deodorant · Dr. Squatch · Arm & Hammer Essentials · guaiacwood/cedarwood/
lavender EO in *leave-on* format.

---

## Bar soap (rinse-off — scent flexibility applies)

Prefer bar over liquid. Scent target: coconut/lime/sea salt/honey (Fiji/tropical/beach).

- **Vetted:** **Plantlife Coconut Lime Bar** (~$7, CA-made) — saponified coconut/olive/palm-kernel/soybean
  oils, pure EO only, no synthetic fragrance/colorant, no TiO₂, OAS-clear. ✅ *(EO scent accepted as rinse-off.)*
- **Hard disqualifiers:** almond/avocado-derived oils (OAS) · spray/powder form · (TiO₂ is *not* a bar-soap
  disqualifier per the topical rule above — the earlier "Australian Botanical Coconut+Lime ruled out for TiO₂"
  logic was based on the mistaken topical-TiO₂ avoid and can be relaxed; disqualify only on fragrance/OAS grounds).

---

## Shampoo (rinse-off — lead with something he'll actually use)

Do **NOT** lead with clinical fragrance-free shampoos (Vanicream Free & Clear etc.) — he finds them
unsatisfying. Those are **flare-period backups**, not the daily driver.

- **Daily-ish (5–6×/wk):** sulfate-free, gentle, light **coastal/clean** scent — e.g. **Oars + Alps
  Sulfate-Free** (ocean) or **Ursa Major Go Easy** (woodsy). Verify no polysorbate-80 in leave-on-adjacent
  claims (rinse-off, so soft flag only). Scent family: coconut/sea-salt/clean preferred.
- **Weekly:** **Malibu C Hard Water Wellness** (chelating) — SoCal hard-water mineral buildup that flattens
  the 2A wave. ✅ Accepted.
- **Style:** lightweight leave-in → scrunch → air-dry (wave definition comes from clumping); sea-salt spray =
  occasional texture only, not daily (drying). "Clean Days-of-Dirt dupe" = any fragrance-light sea-salt spray;
  screen out parfum + high-placement denatured alcohol.

---

## Aftershave

**Primary aftershave = Paula's Choice 2% BHA immediately post-shave** (S-tier: antimicrobial, barrier,
ingrown-prevention). A balm is **supplementary moisture only.**

- **Requirements:** no alcohol · no synthetic fragrance (leave-on → fragrance-free) · OAS-clear (no almond/
  avocado/tree-nut oils) · lightweight, fast-absorbing.
- **Vetted balm:** **Brickell Instant Relief Aftershave Balm (Unscented)** — aloe, jojoba, green tea, vit E,
  allantoin, MSM; OAS-clear, fragrance-free. ✅
- **Shave-night protocol:** shave on BHA nights (Tue/Sat) → cool rinse → Paula's Choice 2% BHA → Vanicream.
  **No alcohol splashes, ever.**

---

## Skincare (confirmed routine — see routines/final-skincare-shaving-hair-protocol.md for full detail)

**AM:** COSRX Low pH → Timeless 20% Vit C+E+Ferulic (wait 90s) → The Ordinary Azelaic Acid 10% →
The Ordinary HA 2%+B5 → Vanicream → EltaMD UV Elements Tinted SPF 44 (two finger-lengths).

**PM rotation:**
- Mon/Wed/Fri/Sun → **Obagi Retinol 1.0** (confirmed retinol — NOT The Ordinary): cleanse → 15–20 min dry →
  pea-size → 5 min → Vanicream.
- Tue/Sat → BHA nights (also shave nights): cleanse → Paula's Choice 2% BHA → Vanicream.
- Thu → rest/barrier: cleanse → Vanicream only.

---

## Sunscreen

| Use | Pick | Notes |
|---|---|---|
| **Daily face** | EltaMD UV Elements Tinted SPF 44 | Zinc + ~5.7% TiO₂ (topical TiO₂ is fine). 40-min WR → **not** the surf pick |
| **Surf / in-water (default)** | **Vanicream Sport SPF 35 (current zinc-only formula)** | 80-min WR, **zinc-only, fragrance-free, no TiO₂, no OAS oils** — satisfies every rule. Buy the current formula (old one had octinoxate) |
| **Surf face reapply** | Fragrance-free zinc face stick | Nose/ears/cheekbones |
| **Max-UVA exception** | Anessa Perfect UV (PA++++) | Superior UVA/cosmetics, but **fragranced + alcohol + chemical filters** → explicit 80/20 exception for big-exposure days only, never the daily |
| **Post-surf body** | PanOxyl 4% Benzoyl Peroxide Wash | Back/chest/shoulders (acne mechanica) |

**Never:** spray or loose-powder sunscreen (inhalation is the one real mineral concern, Ch22 F377).

---

## General guidance for the bot

1. **Verify the ingredient list before calling anything "vetted"** (§RULE-0). The Thinksport miss is the
   canonical failure.
2. **TiO₂:** hard-avoid *ingested (E171)* and *inhaled (spray/powder)*; **topical lotion TiO₂ is fine.** Never
   reject a mineral sunscreen for containing topical TiO₂.
3. **Big Four topically:** food = hard avoid; topically only **polysorbate-80 in leave-on** is a soft flag;
   carrageenan/CMC topically are not a screen.
4. **Fragrance:** natural EO is **not** safer than synthetic — grade by **contact time** (leave-on = fragrance-
   free preferred; rinse-off = light scent OK). Flag scented leave-on (e.g. Native Sea Salt & Cedar) as an 80/20 exception.
5. **Coconut = safe; tree nuts = avoid** — never conflate.
6. **Paula's Choice BHA is already the correct aftershave** — don't replace it with a splash or stack a
   fragrant aftershave on top.
7. Scent suggestions skew **coastal/masculine** (sea salt, cedar, lime, clean oceanic) — not vanilla/floral/sweet.
8. This file is **cosmetic scope only** — it does not cover the medical skin-cancer surveillance (baseline derm
   exam on etrasimod, Ch22 F352) which remains provider-gated and lives in the routine/chapter, not here.
