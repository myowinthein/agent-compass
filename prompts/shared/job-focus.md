# Job Focus

Offer this read-only comparison only after Country Finder or Salary Calculator newly saves and verifies its final and checkpoint, including when an unfinished run reaches completion on resume. A saved-result replay or a Salary Calculator no-result exit ends on its existing path.

## Find the pair and ask

Use `run-list` under [the run workspace rules](../../skills/run-workspaces.md) with the retained chat key, selected person ID and other workflow. Use its active run only. Verify both finals through `state-check` under [the helper interface](../../skills/helper-runtime.md), requiring `completed: true` and each run's resolved final path. Check the saved candidate, role and level, applicable circumstances and evidence dates under the shared reuse rule. Use the intersection of Country Finder's Step 2 candidates and Salary Calculator's Step 1 research scope, retaining any skipped or excluded countries in that intersection. If the current run lacks a verified chat/person binding, the intersection is empty or no compatible pair is available, end with the normal result. Skip this optional lookup if it would require a repair, an imported source confirmation or a history search.

Present the current workflow's normal final and completion message once before asking. Identify the two saved runs by workflow and run/path, and state that the comparison covers their shared countries. Ask as a standalone Single choice under [QM](question-mechanism.md) with **Job Focus** as the question header where supported.

> Would you like to see Job Focus using your saved Country Finder and Salary Calculator results?

Choices are **Show Job Focus** and **Skip**. Skip, cancellation or an unanswered optional offer produce no analysis, report or writes. Honor QM's pause while the question is active.

Bind the opt-in to both run IDs and resolved final paths. Recheck the same pair after opt-in and any later question before using it. If either saved result was replaced or is no longer usable, explain the change and end this comparison. Analyze on the current agent using the saved evidence and applicable user-confirmed clarifications. Read the underlying saved research or shown work only as needed. Keep both finals and checkpoints read-only. The comparison needs no new research or workspace artifact.

## Assess each path

Assess each shared country separately for **Remote (R)** and **Visa Sponsorship (VS)**. Reuse the applicable confirmed personal pay minimum for each path. If a missing or conflicting amount, currency, period, basis or path would change a classification, ask for the necessary comparison input once after opt-in and allow the user to continue without it. Keep this answer local to the report. A context-only amount can serve as the comparison benchmark with the user's confirmation and stays context-only.

Use [salary comparison rules](../../skills/salary-comparison-rules.md) and saved dated FX where needed. For any new comparison, use the existing `compare` helper and retain the basis and any conversion source in the chat report. Pay **Meets minimum** when comparable evidence supports pay at or above the minimum for a relevant role or attainable segment. Pay **Below minimum** when the relevant comparable range falls entirely below it. Keep missing or incompatible pay and straddling ranges unresolved when no independently supported segment resolves the comparison. For R, use applicable cross-border pay for the candidate's actual working location. For VS, use applicable local-employee evidence and distinguish Mainstream and Premium when it matters. Use authoritative raw values after salary recalibration. A point target can inform a comparison, but point targets alone cannot show a whole market range falls below the minimum. A personal pay comparison does not establish whether a visa salary rule is met.

Use the audited findings and [country assessment rules](../../skills/country-assessment-rules.md) for access. **Good** access needs evidence of suitable recurring opportunities and applicable cross-border hiring or employer sponsorship. **Limited** needs a supported restriction, scarce accessible opportunities or substantial fit constraint. Missing evidence stays unresolved. For VS, require the applicable route as well as employer willingness. A salary rule or the right to work without sponsorship alone cannot establish that path. Keep a supported hard exclusion visible with its reason. A pay-floor finding informs the pay axis only, including when Country Finder excludes Remote on pay alone.

## Group countries

Assign a tier to each path using comparable pay and hiring access for the same role and opportunity set on that path. Put each country in the first tier below that either path independently supports.

| Tier | Pay | Access |
|---|---|---|
| Must | Meets minimum | Good |
| Selective | Below minimum | Good |
| Watchlist | Meets minimum | Limited |
| Avoid | Below minimum | Limited |

For **Selective**, use a short note to identify any supported higher-paying opportunity worth checking. For a supported hard exclusion independent of pay, keep that path out of the tier comparison and show **Excluded**. When missing evidence could change the tier or priority path, flag **Needs verification** with the specific gap. Leave a country outside the tier tables if neither path has a supported tier, or if its only supported tier is Avoid and the other path is unresolved. Account for those countries in the notes.

## Show Job Focus

In a separate chat response headed **Job Focus**, use these four section headings in order. Explain once that ⬆️ means pay meets the minimum or opportunity is good, and ⬇️ means pay is below the minimum or opportunity is limited.

- **Must – Salary ⬆️ Opportunity ⬆️**
- **Selective – Salary ⬇️ Opportunity ⬆️**
- **Watchlist – Salary ⬆️ Opportunity ⬇️**
- **Avoid – Salary ⬇️ Opportunity ⬇️**

Use **Country**, **Remote Fit**, **Sponsorship Fit** and **Priority path** as the four columns in each tier table. Show the saved audited fits from Country Finder side by side, using **Unknown** for an unscored fit and **Excluded (pay)** for an exclusion based only on pay. Carry over country flags where present. Under **Priority path**, use **Remote** or **Sponsorship** for the path that qualifies the country for its tier, **Both** when each independently qualifies it for the same tier, and **None** in Avoid. Use “No countries in this tier” for an empty group.

Below the tables, use brief notes for material pay or access limitations, including unresolved countries and hard exclusions. Refer to the two saved reports for dated evidence and identify the basis and source of any new currency comparison. Before sending, check that a country occurs in at most one group, that each named priority path supports its group's pay and opportunity conditions, and that every shared country is accounted for in a group or the notes.
