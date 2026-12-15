---
title: "Country finder"
parent: Commands
nav_exclude: true
has_toc: false
overview: /docs/commands/country-finder.html
permalink: /docs/commands/country-finder/detailed.html
title_category: Details
description: "Country Finder helps decide where to spend your application effort. It investigates cross-border Remote work and employer-sponsored relocation separately, then turns the evidence into priorities for your confirmed profile."
source_files:
  - prompts/shared/job-focus.md
  - prompts/shared/question-mechanism.md
  - skills/country-assessment-rules.md
  - skills/run-workspaces.md
  - prompts/shared/resume-extraction-prompt.md
  - workflows/country-finder.md
---

# Country finder

{% include guide-depth.html %}

Country Finder helps decide where to spend your application effort. It investigates cross-border Remote work and employer-sponsored relocation separately, then turns the evidence into priorities for your confirmed profile.

## Flow

The first diagram selects the run and confirms its profile. Fresh runs then start the pipeline in the second diagram; resumed runs return to the next unfinished step. Viewing saved results ends without new research.

### Run selection and profile

```mermaid
flowchart TD
  Start["Select the chat, person and command"] --> Existing{"Matching run?"}
  Existing -->|Completed| View{"View results or start fresh?"}
  View -->|View| Replay["Show the saved final result"]
  Existing -->|Unfinished| Resume{"Resume or start fresh?"}
  View -->|Fresh| New["Create a separate run; preserve earlier work"]
  Resume -->|Fresh| New
  Existing -->|No| New
  New --> Profile{"Confirmed profile reusable for this person?"}
  Profile -->|No| Extract["Extract resume; wait for confirmation before saving"]
  Profile -->|Yes| Ready["Use this run's confirmed profile"]
  Extract --> Ready
  Resume -->|Resume| Check["Validate saved inputs and the next unfinished step"]
  Ready --> Steps["Continue the pipeline below"]
  Check -->|Valid| Steps
  Check -->|Unusable or changed| Repair["Explain the issue; wait for the applicable repair choice"]
```

### Research, assessment and ranking

```mermaid
flowchart TD
  Criteria["1. Confirm background and search criteria"] --> Scope["2. Choose countries and research Remote/Sponsorship suitability"]
  Scope --> Empty{"Any countries in scope?"}
  Empty -->|No| Ask["Ask for a revised list or stop"]
  Empty -->|Yes| Research["3. Research non-excluded tracks and follow up promising gaps"]
  Research --> Data["4. Validate and store accepted research without rewriting it"]
  Data --> Saved{"Required outputs saved and checked?"}
  Saved -->|No| Hold["Preserve results; reconcile failure without advancing"]
  Saved -->|Yes| Assess["5. Assess fit/confidence per track"]
  Assess --> Audit["6. Audit every candidate, exclusions and gaps"]
  Audit --> Final["Save the audit; show separate Remote and Relocation priorities"]
```

## Start the command

Run country-finder in a chat for the person being assessed. The assistant uses an established identity or the name in your supplied resume; a separate label is needed only when identity is missing or unclear. In a chat with several people, identify whose search you want so their profiles stay separate.

If a profile is missing, review the extracted resume and reply **yes** to save the version shown, or give corrections. A revised profile is shown before its save decision; approving an unchanged version does not trigger another full review.

The assistant saves your confirmed profile and acknowledges it before criteria intake. Routine first questions across the command and its steps keep their wording and order. Intake omits answered items and numbers the rest consecutively across any smaller batches, keeping deadline and pay separate. Follow-up clarifications adapt to your replies. Each batch waits for your answers without an interrupting save or completion message.

A new chat starts a fresh search. In the same chat, a completed matching search offers View previous results or Start fresh; an unfinished search offers Resume or Start fresh. Earlier runs remain preserved, and another person's profile is not selected by recency.

## What to expect

### Confirm the criteria and country scope

[Criteria intake](step1-criteria-intake.html) clarifies role, accepted working languages, timezone tolerance and any firm relocation deadline. The [shared country choice](step2-country-discovery.html#choosing-countries) uses your supplied countries exactly, or offers the preceding Country Finder or Salary Calculator list for this person in this chat, alongside your own list or the default. Every proposed country is shown before the choice, including countries later excluded or skipped by the source search. No extra countries are automatically suggested.

Previous lists transfer names only: an unfinished search, an exclusion or a skipped salary estimate does not remove countries from the offered list. No salary or eligibility conclusions are inherited, and a resumed run keeps its chosen scope.

### Investigate the two tracks independently

Remote evidence must apply to hiring someone in your actual working location. A company's domestic work-from-home policy does not establish cross-border hiring or pay. Sponsorship needs an employer-sponsored route and relevant willingness to hire; nomad or self-sponsored routes do not satisfy that track.

[Detailed research](step3-research-prompt-generator.html) follows every non-excluded track, including those where discovery found no evidence. It compares demand, personal fit, access and pay consistently, then follows up decision-changing gaps in promising markets. Research tasks receive the needed profile facts directly and are kept separate from each other. If suitable research access is unavailable, you receive prompts and the workflow waits for supplied results rather than inventing findings.

### Validate, assess and audit

[Validation](step4-data-validation.html) checks structure and preserves accepted research unchanged. It does not certify the truth of every claim. [Scoring](step5-scoring.html) assigns categorical fit and confidence independently to each supported track.

The [final audit](step6-final-ranking.html) checks missing candidates, confidence and misuse of evidence before assigning priorities. Scoring and the audit stay on your current model and effort. The workflow continues directly between these steps unless it needs a material clarification or repair decision.

## Your result

Chat shows independently ordered Remote and Relocation tables. Each gives the country, priority, fit, confidence, main limitation and next action. The saved report retains the fuller market comparison, audit and effort guidance. Unknown evidence, a known Weak fit and an explicit Exclusion remain different outcomes.

For example, a close role match and recurring hiring can justify Investigate next while the employer's Thailand eligibility or comparable pay is unresolved. Supported fit stays visible without implying an application-ready recommendation. Weak relocation evidence can receive Deprioritize even when Remote remains Pending evidence.

Only explicit exclusions skip detailed research. Incomplete tasks need recovery; completed searches can still finish with documented unresolved findings. Fully excluded tracks remain accounted for, and an empty country list needs a revised scope or a stop.

The final Summary records the audited fits. Salary Calculator can offer the full country list when you start a new salary search, and [Portal Finder](../portal-finder.html) can help find job boards for one chosen country.

### Job Focus

When a Country Finder run finishes and you have a compatible completed Salary Calculator run in the same chat, you can choose **Show Job Focus** or **Skip**. Job Focus groups the shared countries into Must, Selective, Watchlist and Avoid. Each grouped country appears once, with **Remote Fit** and **Sponsorship Fit** side by side. **Priority path** identifies the path that earned that tier. If both paths qualify for the same tier, it shows **Both**.

A country can land in **Must** through Sponsorship when employers sponsor for your role and local pay meets your minimum. Its Remote Fit stays visible, and a note flags missing cross-border pay if it could affect the recommendation. If a comparison needs a minimum or pay basis you haven't supplied, you can provide it for the report or leave the comparison unresolved.

## Explore the source

For implementation details, read [workflows/country-finder.md](https://github.com/myowinthein/agent-compass/blob/main/workflows/country-finder.md).

The shared [assessment framework](https://github.com/myowinthein/agent-compass/blob/main/skills/country-assessment-rules.md) defines the evidence factors and verification distinctions.

The [run-selection rules](https://github.com/myowinthein/agent-compass/blob/main/skills/run-workspaces.md) and [resume intake prompt](https://github.com/myowinthein/agent-compass/blob/main/prompts/shared/resume-extraction-prompt.md) define identity handling and profile confirmation.

The shared [question mechanism](https://github.com/myowinthein/agent-compass/blob/main/prompts/shared/question-mechanism.md) defines question ordering and answer handling across all steps.

The [Job Focus prompt](https://github.com/myowinthein/agent-compass/blob/main/prompts/shared/job-focus.md) defines the comparison and tiers.
