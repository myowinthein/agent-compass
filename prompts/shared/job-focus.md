# Job Focus

Offer this read-only comparison only after Country Finder or Salary Calculator newly saves and verifies its final and checkpoint, including when an unfinished run reaches completion on resume. A saved-result replay or a Salary Calculator no-result exit ends on its existing path.

## Find the pair and ask

Use `run-list` under [the run workspace rules](../../skills/run-workspaces.md) with the retained chat key, selected person ID and other workflow. Use its active run only. Verify both finals through `state-check` under [the helper interface](../../skills/helper-runtime.md), requiring `completed: true` and each run's resolved final path. Check the saved candidate, role and level, applicable circumstances and evidence dates under the shared reuse rule. Use the intersection of Country Finder's Step 2 candidates and Salary Calculator's Step 1 research scope, retaining any skipped or excluded countries in that intersection. If the current run lacks a verified chat/person binding, the intersection is empty or no compatible pair is available, end with the normal result. Skip this optional lookup if it would require a repair, an imported source confirmation or a history search.

Present the current workflow's normal final and completion message once before asking. Identify the two saved runs by workflow and run/path, and state that the comparison covers their shared countries. Ask as a standalone Single choice under [QM](question-mechanism.md) with **Job Focus** as the question header where supported.

> Would you like to see Job Focus using your saved Country Finder and Salary Calculator results?

Choices are **Show Job Focus** and **Skip**. Skip, cancellation or an unanswered optional offer produce no analysis, report or writes. Honor QM's pause while the question is active.

Bind the opt-in to both run IDs and resolved final paths. Recheck the same pair after opt-in and any later question before using it. If either saved result was replaced or is no longer usable, explain the change and end this comparison. Analyze on the current agent using the saved evidence and applicable user-confirmed clarifications. Read the underlying saved research or shown work only as needed. Keep both finals and checkpoints read-only. The comparison needs no new research or workspace artifact.

## Group each country and path

Assess each shared country separately for **Remote (R)** and **Visa Sponsorship (VS)**. Reuse the applicable confirmed personal pay minimum for each path. If a missing or conflicting amount, currency, period, basis or path would change a classification, ask for the necessary comparison input once after opt-in and allow the user to continue without it. Keep this answer local to the report. A context-only amount can serve as the comparison benchmark with the user's confirmation and stays context-only.

Use [salary comparison rules](../../skills/salary-comparison-rules.md) and saved dated FX where needed. For any new comparison, use the existing `compare` helper and retain the basis and any conversion source in the chat report. Pay **Meets minimum** when comparable evidence supports pay at or above the minimum for a relevant role or attainable segment. Pay **Below minimum** when the relevant comparable range falls entirely below it. Keep missing or incompatible pay and straddling ranges unresolved when no independently supported segment resolves the comparison. For R, use applicable cross-border pay for the candidate's actual working location. For VS, use applicable local-employee evidence and distinguish Mainstream and Premium when it matters. Use authoritative raw values after salary recalibration. A point target can inform a comparison, but point targets alone cannot show a whole market range falls below the minimum. A personal pay comparison does not establish whether a visa salary rule is met.

Use the audited findings and [country assessment rules](../../skills/country-assessment-rules.md) for access. **Good** access needs evidence of suitable recurring opportunities and applicable cross-border hiring or employer sponsorship. **Limited** needs a supported restriction, scarce accessible opportunities or substantial fit constraint. Missing evidence stays unresolved. For VS, require the applicable route as well as employer willingness. A salary rule or the right to work without sponsorship alone cannot establish that path. Keep a supported hard exclusion visible with its reason. A pay-floor finding informs the pay axis only, including when Country Finder excludes Remote on pay alone.

| Tier | Pay | Access |
|---|---|---|
| Must | Meets minimum | Good |
| Selective | Meets minimum | Limited |
| High-paying roles only | Below minimum | Good |
| Avoid | Below minimum | Limited |

For **High-paying roles only**, name a credible higher-paying employer segment or opportunity when supported. Otherwise say that qualifying pay has not been established and make verification the next action. For any supported hard exclusion independent of pay, show **Excluded** with its reason. For insufficient evidence or a missing comparison amount, show **Needs verification** with the specific gap. These statuses stay outside the four tiers. Do not turn uncertainty into Avoid or infer hiring probabilities.

## Show Job Focus

In a separate chat response headed **Job Focus**, show one table with **Country**, **Path**, **Tier**, **Pay vs minimum**, **Access evidence** and **Next action**. Use one row per country and path in tier order above, followed by unresolved or excluded rows. Include the material basis or limitation behind each decision and refer to the two saved reports for dated evidence.
