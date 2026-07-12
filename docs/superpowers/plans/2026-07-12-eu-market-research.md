# AIN369 EU Market Research Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Produce a confidence-tagged viability report answering whether Sam should sign the AIN369 founder agreement, with market size, demand evidence, break-even scenarios, and a PMF test plan.

**Architecture:** Three parallel data-gathering workstreams (search demand via Semrush/Ahrefs MCP tools, competitor mapping, market sizing via web research) feed two synthesis tasks (break-even model, final report). All numeric claims carry a confidence tag.

**Tech Stack:** Semrush MCP (`keyword_research`, `overview_research`), Ahrefs MCP (`keywords-explorer-*`, `site-explorer-metrics`), WebSearch/WebFetch, CSV + Markdown outputs.

## Global Constraints

- No git operations — the project is not a repository (user declined `git init`). "Save" replaces "commit".
- Every number in any deliverable is tagged: **[HARD]** (tool-returned data), **[EST]** (published estimate with source), or **[ASM]** (our assumption).
- If a tool returns no data for a market/keyword, record "no data" explicitly — never interpolate.
- Conflicting published figures are reported as a range with both sources, never averaged.
- Monetary values from Ahrefs are USD cents — divide by 100 before reporting.
- Spec: `docs/superpowers/specs/2026-07-12-eu-market-research-design.md`. Deliverables must match its section ①–⑧ report structure.
- All outputs to `docs/research/`. Intermediate data to `docs/research/data/`.

---

### Task 1: Search-demand mapping

**Files:**
- Create: `docs/research/data/demand-by-country.csv`
- Create: `docs/research/data/demand-notes.md`

**Interfaces:**
- Consumes: nothing (independent).
- Produces: `demand-by-country.csv` with columns `keyword,language,country,monthly_volume,trend_3yr,source_tool` — Task 3 (bottom-up sizing) and Task 6 (report §②) consume it.

- [ ] **Step 1: Build the keyword matrix.** Use exactly these seed keywords per language (add close variants the tools suggest, but always query these):
  - EN (db: uk, plus de/nl/se/dk/fi/pl/lt where tools allow English queries): `hemp clothing`, `hemp pants`, `hemp t-shirt`, `organic cotton clothing`, `polyester free clothing`, `clothes without polyester`, `plastic free clothing`, `natural fiber clothing`, `pfas free clothing`, `microplastics in clothes`
  - DE (db: de, at, ch): `hanf kleidung`, `hanfhose`, `bio baumwolle kleidung`, `kleidung ohne polyester`, `plastikfreie kleidung`
  - FR (db: fr): `vêtements en chanvre`, `vêtements sans polyester`, `vêtements coton bio`
  - NL (db: nl): `hennep kleding`, `kleding zonder polyester`, `biologisch katoen kleding`
  - PL (db: pl): `odzież konopna`, `ubrania z konopi`, `ubrania bez poliestru`
  - LT (db: lt): `kanapių drabužiai`, `drabužiai be poliesterio`, `ekologiški drabužiai`
  - SE/DK/FI (db: se, dk, fi): `hampakläder`, `hamp tøj`, `hamppuvaatteet`
- [ ] **Step 2: Query Semrush.** For each (keyword, db): call `mcp__claude_ai_Semrush__keyword_research` (follow its discovery → `get_report_schema` → `execute_report` workflow). Capture monthly volume + trend. Record failures as `no data`.
- [ ] **Step 3: Query Ahrefs for cross-check.** For the 10 highest-volume keywords from Step 2: `keywords-explorer-volume-by-country` and `keywords-explorer-volume-history` (call `doc` first per server instructions). Flag any keyword where Ahrefs and Semrush disagree by >2x.
- [ ] **Step 4: Verify.** Check: ≥6 countries have at least one `[HARD]` volume row; every row has a `source_tool`; disagreements >2x are flagged in `demand-notes.md`. If fewer than 6 countries returned data, note which and why.
- [ ] **Step 5: Save.** Write both files. `demand-notes.md` gets a 5-line summary: top-3 countries by aggregate volume, overall trend direction, data gaps.

### Task 2: Competitor refresh + European gap-fill

**Files:**
- Create: `docs/research/competitors.csv`
- Create: `docs/research/data/competitor-notes.md`

**Interfaces:**
- Consumes: existing `Clothing brands Research.xlsx` (18 brands, already extracted in conversation).
- Produces: `competitors.csv` with columns `brand,country,website,materials,price_pants_eur,price_tee_eur,monthly_traffic,traffic_trend,revenue_estimate,revenue_confidence,positioning_notes` — Task 4 (sanity checks) and Task 6 (report §③) consume it.

- [ ] **Step 1: Refresh existing brands.** For each of the 18 brands in the xlsx: `mcp__claude_ai_Ahrefs__site-explorer-metrics` (or Semrush `overview_research`) for current monthly organic traffic + trend. Keep the xlsx revenue figures but tag them `[EST]` unless re-verified.
- [ ] **Step 2: Discover European players.** WebSearch for at minimum: `hemp clothing brand Europe`, `Hanf Kleidung Marke`, `sustainable basics brand Europe hemp organic cotton`, plus check these named candidates: HempAge (DE), Thought (UK), hessnatur (DE), Armedangels (DE), Living Crafts (DE), Organic Basics (DK), Colorful Standard (DK), Asket (SE), Kombinat Konopny (PL), Opera Campi (IT, already in sheet). Add every serious DTC player found (target: ≥8 European brands total).
- [ ] **Step 3: Price-position every brand.** WebFetch each brand's shop page; record actual pants and tee prices in EUR. If a brand sells no pants/tee, note nearest equivalent.
- [ ] **Step 4: Verify.** Check: ≥8 European brands present; every brand has price data or an explicit `n/a` reason; traffic numbers tagged `[HARD]`, revenues `[EST]`.
- [ ] **Step 5: Save.** Write CSV + notes. Notes must answer: which brands occupy "entry-premium modern basics, education-led, anti-plastic" positioning in Europe, and is the slot empty?

### Task 3: Market sizing + regulatory timeline

**Files:**
- Create: `docs/research/data/market-sizing.md`

**Interfaces:**
- Consumes: `demand-by-country.csv` (Task 1) for the bottom-up estimate.
- Produces: TAM/SAM/SOM figures with tags + regulatory timeline table — Task 6 (report §④⑤) consumes them.

- [ ] **Step 1: Top-down.** WebSearch for published figures: EU apparel market size, EU sustainable apparel share, hemp clothing market size Europe, organic cotton apparel market. Record each figure with source + year. Conflicts → ranges.
- [ ] **Step 2: Bottom-up.** From Task 1 data: aggregate monthly search volume for buying-intent keywords × benchmark CTR-to-visit (~30% `[ASM]`) × ecommerce conversion 1–2% `[ASM]` × AOV €85 `[ASM]` = monthly demand ceiling reachable via organic search. Show the arithmetic.
- [ ] **Step 3: Cross-check.** State whether top-down SAM and bottom-up estimate are within an order of magnitude; if not, explain which assumption is most suspect.
- [ ] **Step 4: Regulatory timeline.** WebSearch current status of: EU-wide PFAS restriction proposal (ECHA), EU Strategy for Sustainable and Circular Textiles 2030 / ESPR, France microplastic labeling law (AGEC). Output a table: regulation, status, effective date, what it means for AIN369.
- [ ] **Step 5: Verify + save.** Every figure has a tag and source. SOM is stated as a range with explicit reasoning (e.g., "capture 0.05–0.2% of SAM in year 3 `[ASM]`").

### Task 4: Break-even model

**Files:**
- Create: `docs/research/breakeven-model.csv`

**Interfaces:**
- Consumes: competitor prices (Task 2) to justify the price assumption; competitor revenues for sanity check.
- Produces: units/month to €3k revenue, months-to-payback per scenario — Task 6 (report §⑥) consumes them.

- [ ] **Step 1: Build the assumption rows.** One labeled row per input, each tagged `[ASM]` unless sourced: retail price €90 (mid of €70–110), COGS €16 `[HARD from Rokas]`, VAT 21%, payment fees 2.9%+€0.30, shipping cost €6 charged €4, return rate 15%, influencer commission 18% on affiliate-driven sales (assume 50% of sales affiliate-driven), fixed monthly costs €300 (Shopify, tools, accounting), packaging €1.50/unit.
- [ ] **Step 2: Compute contribution per unit** for three CAC scenarios: pessimistic €50, base €30, optimistic €15. Show formula in a `formula` column so the CSV is auditable: `contribution = price/1.21 − COGS − packaging − payment − net_shipping − returns_cost − commission − CAC`.
- [ ] **Step 3: Compute the two milestones per scenario.** (a) units/month for €3,000 revenue (= 3000 / price, ~34 units at €90); (b) months to repay €10k and €30k capital from cumulative contribution, assuming a growth ramp of 10 units sold in month 1, +25% month-over-month `[ASM]`, capped at 300/mo.
- [ ] **Step 4: Sanity check.** Compare implied year-1 revenue per scenario against Opera Campi (€131k/yr, 8 yrs in) and WAMA (~$3M/yr, mature). If the base scenario beats Opera Campi's year-8 revenue in year 1, flag the ramp assumption as optimistic in a `sanity` row.
- [ ] **Step 5: Verify + save.** Every row has `label,value,tag,formula/source`. Recompute two rows by hand to confirm arithmetic.

### Task 5: PMF validation test plan

**Files:**
- Create: `docs/research/data/pmf-test-plan.md`

**Interfaces:**
- Consumes: demand heatmap (Task 1) to pick the test market/language; break-even CAC scenarios (Task 4) to set thresholds.
- Produces: report §⑧ content.

- [ ] **Step 1: Design the test.** One-page plan: landing page (product mockup + price + waitlist/pre-order button), 4 weeks of founder TikTok/Reels content on microplastics/polyester (3 posts/week), optional €300 paid boost. Total budget ≤€800 `[ASM]`, itemized.
- [ ] **Step 2: Set go/kill thresholds.** Define numerically, derived from Task 4: e.g., GO if landing-page conversion ≥5% to waitlist AND implied CAC from boosted traffic ≤ base-scenario €30; KILL if conversion <2% after ≥1,000 visitors; anything between = iterate messaging once, retest. Justify each threshold in one sentence.
- [ ] **Step 3: Verify + save.** The plan names: market, language, duration, budget, exact metrics, and what decision each outcome triggers.

### Task 6: Assemble the viability report

**Files:**
- Create: `docs/research/2026-07-12-ain369-eu-market-viability.md`

**Interfaces:**
- Consumes: all outputs from Tasks 1–5.
- Produces: the final deliverable, structured exactly as spec sections ①–⑧.

- [ ] **Step 1: Write sections ②–⑧ first** (demand evidence, competitor landscape + positioning verdict, market size both methods, regulatory timeline, break-even scenarios, top-5 risks, PMF test plan). Pull numbers only from Task 1–5 files, tags included.
- [ ] **Step 2: Write section ① last — the executive verdict.** One page: **go / conditional-go / don't-sign** plus the 3–5 driving numbers. Rubric: *go* = demand trend rising AND positioning slot empty AND base scenario pays back ≤24 months; *conditional-go* = mixed signals, conditions listed explicitly (e.g., "sign only if PMF test passes"); *don't-sign* = demand flat/falling OR slot crowded with funded players OR even optimistic scenario can't pay back in 36 months.
- [ ] **Step 3: Honesty pass.** Verify: every number in the report has a visible tag; the verdict follows from the rubric, not from optimism; data gaps are listed; PMF is explicitly stated as unproven pending the test.
- [ ] **Step 4: Save and present.** Save the report; summarize the verdict and driving numbers to Sam in the conversation.

---

## Self-Review

1. **Spec coverage:** Spec workstreams 1–5 → Tasks 1–5; report sections ①–⑧ → Task 6 Steps 1–2; honesty rules → Global Constraints + Task 6 Step 3; deliverables (report, competitors.csv, breakeven-model.csv) → Tasks 6, 2, 4. Covered.
2. **Placeholder scan:** All keyword lists, candidate brands, formulas, thresholds, and rubrics are concrete. No TBDs.
3. **Consistency:** Column names in Task 1/2 outputs match what Tasks 3/4/6 reference; €90 price assumption consistent across Tasks 4–5; tags [HARD]/[EST]/[ASM] uniform.
