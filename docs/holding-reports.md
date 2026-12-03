# ELI5 holding reports for agents and humans

Use the [stonks-sniper-report skill](../.github/skills/stonks-sniper-report/SKILL.md)
after the [simulation lab workflow](agent-lab.md) to turn evidence into an
understandable holding review. Its
[offline HTML template](../.github/skills/stonks-sniper-report/report-template.html)
is a scaffold, not a completed report or market dataset.

## Three reading levels, one honest answer

The three headers are exactly **ELI5**, **Simple**, **Technical**, in that order.
The first section is **ELI5: open by default and collapsible**. It uses everyday
English and at least eight meaningful picture stories with coins, toys, bags
and small next steps. **No market jargon is allowed here, even if defined.**
No acronym glossary, indicator names, line-smoothing lessons, formulas or
percentage tables. A reader must understand this section without knowing any
stock-market words. Explain one small idea per picture; label toy stories as
made-up and connect them back to actual money and choices.

The second section is **Simple**: preserve the existing simple explanation,
diagrams, word helper and initial open state. Adding ELI5 does not replace it.

The third section is **Technical: closed by default and independently
collapsible**. It retains the full evidence, tables, actual screenshots, methods,
costs, failures, sources and limitations. Warnings and the data cutoff also
remain visible outside all three sections. No network service, JavaScript or diagram
CDN is required to read or expand the report.

In Simple and Technical, explain every specialist term in place when first used, including the
labels inside diagrams and tables. Expand an acronym AND explain its meaning:
EMA is an exponential moving average, a smoothed price line weighting recent
prices more heavily; SMA is a simple moving average giving each included close
equal weight. Keep Technical's complete glossary and Simple's existing word helper,
but put neither in ELI5.
Neither hovering nor opening an external search should be necessary to follow.

The agent supplies this report; the desktop EXE has no new automatic report
button or embedded language model.

## What a useful recommendation contains

Explain the preferred conditional action and why. Address the capital already
invested separately from new money: keep, sell some, sell all and add more are
different decisions. Identify what would change the recommendation and the
missing horizon, exposure or additional-loss budget when relevant.

Do not confuse a cash-start simulation with carrying the learner's real units.
No trades does not mean a successful exit. Oversold does not mean a guaranteed
bottom. A high historical return can hide a much larger temporary loss.
An indicator value is not a future price target.

Use actual dated evidence for charts and explicitly label schematic analogies
and arithmetic stress scenarios. Do not invent a recovery date, calibrated
probability, stop guarantee or order quantity. If the observations are stale,
explain what must be refreshed before a live decision.

## Agent entry point

Example request, with no supplied portfolio data:

> Use stonks-sniper-report to review a holding I will provide. Run the actual
> Stonks Sniper lab and use the exact headers ELI5, Simple and Technical. Add a
> child picture story with no market words, preserve the existing Simple content
> and complete collapsed Technical report, and give conditional next
> steps for already-invested capital. Do not place orders or publish my data.

Read the skill's five stages before execution. Use private artifact directories,
preserve immutable observations/results, and keep a version of any report being
restructured. Validate all three independent disclosures, images, numbers and a narrow
browser layout; distinguish static checks from actual visual review.

## Distribution and privacy

The same generic skill/template are mirrored in
`Zanark/skill-library`, under `skills\stonks-sniper-report`.
Its runbook covers usage and installation. The lab remains part of the separate
StonksSniper application/source checkout; the skill library does not bundle it.

Only the generic workflow and scaffold belong in Git. Personal holding values,
screenshots, recommendations and downloaded datasets remain private. Publishing
a reusable skill does not authorise publishing a user's report.
