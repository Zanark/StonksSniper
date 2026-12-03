---
name: stonks-sniper-report
description: Use Stonks Sniper to explain an existing Indian-stock or ETF holding with an ELI5-first, diagram-rich HTML report and a separately collapsed detailed English report. Give evidence-based conditional hold, trim, sell and add guidance for already-invested capital; distinguish actual holdings, cash-start backtests and hypothetical scenarios. No broker orders or guaranteed forecasts.
---

# Stonks Sniper: explain my holding

## Outcome

Deliver a private, offline-readable HTML report that answers:

1. What do I own, what is it worth, and what changed?
2. What did actual past prices and the tested rules show?
3. What should I consider doing with the money already invested?
4. What would make that recommendation change, and what remains unknown?

Lead with very simple English and many useful pictures, not a jargon wall or
only a performance table. ELI5 describes reading difficulty, not the user's age.
Be respectful. Explain "sell some" before "trim", "biggest fall from a high"
before "drawdown", and "a line smoothing recent prices" before "EMA".

**No unexplained jargon, in either reading level.** At first use, expand every
acronym and immediately explain what it means and why it matters in this report.
For example: "EMA (exponential moving average): a smoothed price line giving
more weight to recent prices"; "SMA (simple moving average): an average giving
each included closing price equal weight." Expanding letters alone is not enough.
Explain strategy names, basis points, slippage, adjusted prices, ETF, T1,
unrealised loss, benchmark, holdout and hash when used. Plain-language captions
must decode diagram/table labels too. Avoid unnecessary specialist vocabulary.
Also include a visible plain-English word helper in ELI5 and a complete
alphabetical glossary before the detailed prose. A hover tooltip, external link
or glossary alone does not replace the first-use explanation.

The report is agent-authored research, not a feature embedded in the EXE.
This skill does not predict reliable profits, schedule alerts or place orders.

## Prerequisites and support files

Find a real StonksSniper source checkout: verify `pyproject.toml` identifies
`stonks-sniper` and `src\stonks_sniper\lab.py` exists. Read its
`.github\skills\stonks-sniper-lab\SKILL.md` completely and follow its execution,
data, costs, privacy and causal-signal contract. If it is unavailable, stop and
report that prerequisite; do not substitute a similarly named application.

Read `report-template.html` beside this skill. The identical public skill and
template are also maintained in `Zanark/skill-library`, under
`skills\stonks-sniper-report`. An instructions-only installation can use that
verified checkout's template or the application's repository copy. Retain the
library checkout when using its bulk installer, which installs SKILL.md only.
Do not treat unresolved template tokens as a finished report.

Use the checkout's existing Python environment. No dependencies are required
for the report's native HTML/CSS diagrams or expand/collapse controls.
The GUI-only EXE cannot run the headless lab commands.

## 1. Understand the holding, not just starting cash

Privately record the user-supplied instrument/exchange, settled and unsettled
units separately, invested cost, average cost, dated mark and its source.
Reconcile units times mark with displayed value; reconcile value minus invested
cost with profit/loss. A rounded average can differ from total cost / units.
Unexplained discrepancies remain explicit; do not silently fix the screenshot.
Label inferred totals as interpretations, not broker-verified inventory.

Ask for holding horizon, acceptable ADDITIONAL rupee loss, total exposure and
whether any new capital is available when these materially change the answer.
If absent, still explain the evidence and give a clearly conditional plan;
do not invent their preferences, risk budget, available cash or purchase date.
Already-invested capital is not additional cash available to spend again.

## 2. Execute and preserve a fair historical study

Use `stonks-sniper-lab`, not remembered quotes or invented chart illustrations.
Freeze a small justified set of hypotheses before comparing them. Fetch once;
preserve the actual dated observations, warnings, hashes and source revision.
Run the same capital/costs on the same captured observations. Keep failures,
cash/no-trade results, open units and drawdowns, not just the winner.

Report requested AND actual dates, timezone-aware fetch time, adjustment basis,
cost assumptions, next-observed-opening fills and missing-date limitations.
Do not call an absent observation a holiday without evidence. A screenshot's
mark is not interchangeable with the provider's adjusted previous close.
Flag stale or incomplete data in the uncollapsed header and ELI5 recommendation.

These lab runs start CASH. They do not inherit actual units or acquisition cost.
Choosing current holding value as hypothetical capital does not change that.
Zero trades means no entry, not a successful sale of the user's holding.
Do not say an inherited-position rescue, averaging policy or exact integer-share
strategy was tested unless it actually was. Fractional adjusted research units
are not real purchasable units. Keep independent and warmup-start benchmarks distinct.

## 3. Turn evidence into a decision, without pretending to know tomorrow

Give a plainly labelled outlook and preferred conditional action, with reasons.
Do not finish at "past performance is not a forecast" or only list all options.
Also do not promise recovery, invent a buy/sell date, assert a calibrated chance
of profit, or select a future price just to match the user's break-even cost.

Address each decision separately:

| Decision | Required explanation |
|---|---|
| Already held: keep | Why keeping exposure may fit the stated horizon/risk, what could go wrong and the review condition |
| Already held: sell some | What exposure reduction would accomplish; any fraction/quantity must be user-authorised or clearly illustrative, with remaining units/costs distinguished |
| Already held: sell all | The thesis/risk condition justifying exit; do not call a past cash target a new live sell signal |
| Add new money | Fresh-data/entry condition, amount available and exposure limit; lowering average cost alone is not a thesis |

When fresh observations or suitability inputs are missing, explicitly defer the
affected live decision and say what is needed. A valid interim recommendation is
not to add based on the presented evidence while reviewing existing exposure;
it is NOT a guarantee that holding unchanged is safe.

Explain one chosen rule in child-simple language, then its exact definition.
For example, the built-in EMA policy targets long if EMA12 > EMA26, otherwise
cash. Following a cash state, a newly observed long state can trigger the next
observed opening. At the first ready bar the state can already be long without
an observed crossover. Do not silently add an extra filter to a tested policy.
The current EMA value is NOT a fixed buy price. Repeated additions, intraday
stops and guaranteed stop prices are not supported by this cash/long backtest.

State what would confirm, invalidate or leave the outlook unchanged. Separate:
observed fact, retrospective result, untested proposal, scenario arithmetic,
and uncertain forecast. Show an actual dated decision/fill when available.

## 4. Build the ELI5-first visual report

Start from the companion template. Use semantic native HTML:

```html
<details id="eli5" open>
  <summary>Start here: the simple explanation</summary>
  <!-- ELI5 findings, diagrams and conditional recommendations -->
</details>
<details id="detailed">
  <summary>Detailed English: evidence, rules and limitations</summary>
  <!-- Full detailed report, not a shortened replacement -->
</details>
```

Both sections must toggle independently with mouse and keyboard. Only ELI5 is
open initially. Keep title, report date, data cutoff and critical freshness
warning outside both disclosures so collapsing does not hide them.
Keep existing detailed text, tables, evidence paths and actual screenshots.
When updating an existing report, preserve its original in private versioned
artifacts before restructuring. Never overwrite immutable lab inputs/receipts.

Use at least eight distinct, substantive visual explanations where evidence
permits; do not pad with repeated arrows. Prefer vertical flows and:

1. Money story: invested cost -> dated value -> gain/loss.
2. Date ladder: requested range -> actual cutoff -> report date.
3. Signal clock: completed close -> decision -> next real opening -> result.
4. Indicator analogy: fast/slow smoothed lines; explicitly schematic, not prices.
5. Strategy comparison: include losers and no-entry outcomes with clear labels.
6. Risk picture: actual biggest fall from a high, not only ending profit.
7. Existing-holding choices: keep / sell some / sell all and their conditions.
8. Add-more gate: available new money + evidence + exposure/risk limits.
9. Exit/invalidation flow: what changes the plan; no guaranteed fill price.
10. Next-action checklist: fresh data, missing user choices, then review.

Money recovery and +/- price stress diagrams are useful too, but label them
arithmetic scenarios with no probabilities, not simulated future paths.
Calculate loss% = (value - cost) / cost * 100 and recovery% =
(cost / value - 1) * 100 when cost/value are positive. Recovery differs from loss%.
Never mix adjusted research prices with unadjusted holding units for valuation.

Use self-contained CSS flows, inline SVG or local assets: no CDN, remote Mermaid
runtime, trackers, web fonts or image-model requirement. An actual chart needs
actual observations, dated axes/units and adjustment labels. An analogy must
say "schematic, not a price chart". Bars need consistent scales/baselines and
negative/zero labels. Do not use colour as the only meaning.
Provide figure captions, textual equivalents, readable mobile layouts and
visible keyboard focus. Keep critical warnings and numbers equally honest in
both reading levels. Simpler wording is not permission to hide risk.

## 5. Check and hand off

Check all numbers and dated claims against saved receipts. Verify the default
disclosure states, independent toggling, keyboard operation, narrow viewport
layout, diagram labels and local image links in a browser when available.
Static parsing is not proof of visual/browser behaviour; disclose that limit.
Audit every heading, caption, table, diagram and recommendation for unexplained
terms; a reader must not need to look up EMA or SMA to understand the conclusion.
Inspect real rendered output before claiming the diagrams are visually reviewed.
Search for unresolved template tokens and any accidental remote dependency.
Preserve complete detail and don't re-run a provider merely to change layout.

Give the report's full absolute path. State that no order or automatic monitoring
was activated. If publishing this skill/docs, publish only generic instructions,
templates and explicitly fictional examples. NEVER publish actual holdings,
screenshots, personal recommendations, raw market downloads or private paths.
Do not copy personal financial details to memory, shared context or social boards.
