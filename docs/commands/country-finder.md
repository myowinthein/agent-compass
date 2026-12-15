---
title: Country finder
parent: Commands
nav_order: 1
has_children: true
description: Find countries worth targeting for remote work or employer-sponsored relocation, with independent assessments against your profile and current evidence.
detailed: /docs/commands/country-finder/detailed.html
has_toc: false
---

# Country finder

{% include guide-depth.html %}

Find countries worth targeting for remote work or employer-sponsored relocation. Each path is assessed separately against your profile and current evidence.

## Flow

```mermaid
flowchart TD
  Profile["Confirm your profile and criteria"] --> Discover["Choose countries and compare both markets"]
  Discover --> Assess["Research gaps and assess each track"]
  Assess --> Rank["Audit and rank Remote and Relocation separately"]
```

New chats start fresh. In the same chat, a matching completed search offers View previous results / Start fresh; an unfinished search offers Resume / Start fresh. Earlier searches are preserved.

## Start the command

```text
Codex → $country-finder    Claude → /country-finder
```

Use the prefix from [Setup]({{ '/docs/setup/' | relative_url }}#run-a-command). No country argument is needed. If you have no saved profile, provide your resume; its name can identify the person. Review the extraction and reply **yes** to save it, or list corrections. The assistant confirms the save before intake. Initial questions use consistent wording and order, with only unanswered items numbered; later clarifications adapt to your replies.

## What to expect

1. [Criteria intake](country-finder/step1-criteria-intake.html): confirm your background, timezone preference, relocation timeline and country preferences.
2. [Country discovery](country-finder/step2-country-discovery.html): use your exact list, reuse countries from the previous Country Finder or Salary Calculator search for you in this chat, or review the default. No extra countries are automatically added.
3. [Research](country-finder/step3-research-prompt-generator.html): investigate non-excluded tracks, including discovery gaps, with separate research tasks and targeted follow-up. Without suitable research access, you receive prompts and wait for manual results.
4. [Validation](country-finder/step4-data-validation.html): preserve accepted research and report skips.
5. [Scoring](country-finder/step5-scoring.html): assess market demand, personal fit, access, pay and confidence independently.
6. [Final ranking](country-finder/step6-final-ranking.html): audit the evidence and assign separate Remote and Relocation priorities.

Scoring and the final audit run on your current model and effort, continuing without model-selection prompts. See [Model and effort]({{ '/docs/specialist-agents.html' | relative_url }}).

## Your result

Chat shows separate Remote and Relocation tables with priority, fit, confidence, main limitation and next action. Investigate next identifies promising markets whose access or pay needs verification. A weak track can be deprioritized while the other remains unknown.

`country-finder-06-final-results.md` holds the full audit and `.country-finder-state.json` tracks progress. If a compatible [Salary Calculator](salary-calculator.html) result is already saved for you in this chat, you can choose **Job Focus** after the audit. It groups shared countries into four tiers, shows both fits side by side and identifies the priority path. You can also choose a country for [Portal Finder](portal-finder.html).
