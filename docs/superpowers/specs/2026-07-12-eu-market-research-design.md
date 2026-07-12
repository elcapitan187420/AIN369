# AIN369 — European Market Research & Viability Study: Design

**Date:** 2026-07-12
**Status:** Approved design, pending implementation
**Decision this serves:** Sam is deciding whether to sign a founder agreement with Rokas for AIN369. The research must show whether the business is viable and how quickly it could break even — and be willing to conclude "don't sign."

## Context

AIN369 is a planned natural-fiber clothing brand (hemp + organic cotton basics), positioned against polyester/plastic fibers and PFAS finishes, with founder-led education content as the marketing engine (see `AIN369.pdf`). Existing research (`Clothing brands Research.xlsx`) benchmarks 18 mostly-US brands; European competitors are underrepresented.

**Known parameters:**
- Capital: €10–30k
- COGS anchor: €16 for 100% organic hemp pants
- Pricing: entry-premium (~€70–110 pants), undecided; margins must fund affiliate/influencer commissions
- Salary trigger: Rokas goes full-time at €3k/month revenue
- First collection: 1–4 SKUs (hero product or small basics set), PMF-driven
- Geography: Baltics/home market + pan-EU English DTC; research refines the entry sequence

## The three research questions

1. **Market size.** TAM (EU sustainable apparel) → SAM (natural-fiber basics, online, reachable markets) → SOM (realistic 3-year capture for a €10–30k DTC brand). Sized top-down from published reports AND bottom-up from search demand, cross-checked.
2. **Demand & positioning evidence.** Is interest in hemp/natural-fiber/anti-polyester clothing growing, where in Europe is it concentrated, and is AIN369's slot (education-led, proof-backed, modern basics, entry-premium) genuinely empty in the European landscape — or empty because there is no demand?
3. **Viability & break-even.** From €16 COGS through contribution margin and CAC scenarios: how many units/month reach €3k/month revenue and full payback of €10–30k, and is that volume plausible against what comparable brands (Opera Campi €131k/yr, WAMA ~$3M/yr) actually achieve?

## Honesty rules

- Every number is confidence-tagged: **hard data** / **estimate** / **assumption**.
- The report must be willing to conclude "don't sign."
- PMF cannot be proven by desk research. The report ends with the cheapest real-world validation test, with go/kill thresholds.

## Workstreams

1. **Search-demand mapping** *(hard data — Semrush + Ahrefs MCP tools)*
   Keyword volumes and multi-year trends for category terms ("hemp clothing", "organic cotton basics", "polyester free clothing", "PFAS clothing" and local-language equivalents) across DE, FR, NL, Nordics, Poland, Baltics, UK. Output: demand heatmap by country + trend direction.
2. **European competitor gap-fill** *(hard data + web research)*
   Refresh the 18 existing brands with current traffic data; add missing European players (HempAge, Thought, Kombinat Konopny et al.). Price-position every brand. Output: expanded matrix + positioning map testing whether AIN369's slot is empty.
3. **Market sizing** *(published estimates, tagged)*
   Top-down EU sustainable-apparel figures narrowed to natural-fiber basics; bottom-up cross-check from workstream 1 volumes × benchmark conversion rates. Includes regulatory tailwind timeline (EU PFAS restriction proposal, ESPR / EU Textile Strategy 2030, France microplastic labeling) — the "why now."
4. **Break-even model** *(explicit assumptions)*
   €16 COGS → retail margin → contribution after shipping, returns, payment fees, influencer commission → three CAC scenarios (pessimistic/base/optimistic) → units/month to €3k/mo revenue and months to payback at €10k and €30k capital. Sanity-checked against competitor revenue reality.
5. **PMF validation plan**
   Cheapest real test (landing page + founder TikTok content + waitlist/pre-order measurement), with budget, timeline, and explicit go/kill thresholds.

**Execution:** workstreams 1–3 run in parallel via research subagents; 4–5 build on their outputs.

## Deliverables

1. `docs/research/2026-07-12-ain369-eu-market-viability.md` — main report:
   ① Executive verdict (go / conditional-go / don't-sign + the 3–5 driving numbers)
   ② Demand evidence ③ Competitor landscape + positioning map ④ Market size (both methods, confidence-tagged) ⑤ Regulatory tailwinds ⑥ Break-even scenarios ⑦ Top risks ⑧ PMF validation plan
2. `docs/research/competitors.csv` — refreshed + expanded competitor matrix, Excel-importable.
3. `docs/research/breakeven-model.csv` — scenario math, every assumption on a labeled row.

Optional (ask first): private web artifact of the report with charts for sharing with Rokas.

## Out of scope

- No git repository (user declined git init).
- Brand identity/naming review, 24-month P&L, investor formatting.
- Building the landing page or any validation asset — the plan for it only.

## Error handling / data quality

- If a Semrush/Ahrefs query fails or returns no data for a market, the report notes the gap explicitly rather than interpolating.
- Conflicting published market-size figures are shown as a range with sources, not averaged silently.
- Competitor revenue figures from the existing spreadsheet are treated as estimates unless re-verified.

## Success criteria

Sam can read the executive verdict and, with the confidence tags visible, make the founder-agreement decision. The break-even model is editable by non-analysts (labeled CSV rows). Every claim in the report traces to a source or a flagged assumption.
