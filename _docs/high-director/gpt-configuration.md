---
title: High Director V1 GPT Configuration (Historical)
summary: Historical sanitized record of the original High Director Custom GPT identity, instructions, conversation starters, model setting, knowledge state, and configured Actions.
section: high-director
doc_type: agent
status: deprecated
created: 2026-08-06
updated: 2026-12-06
last_verified: 2026-08-06
owner: High Director
order: 19
permalink: /projects/high-director/gpt-configuration/
---

# High Director V1 GPT Configuration

> **Historical V1 reference.** This page preserves the original Custom GPT Builder configuration supplied on 2026-08-06. High Director V2 is now the primary operational interface and `General_Director` is the canonical source for current operating architecture. See [High Director V2 & General Director Overview]({{ '/projects/high-director/' | relative_url }}).

## Purpose

This page preserves the sanitized authoritative **V1** GPT configuration supplied by the system owner on 2026-08-06. It remains useful for fallback, recovery, and architecture history, but it is no longer the current operational source for High Director V2.

Detailed current capabilities and backend implementation belong to the V2 architecture/capability pages and `General_Director` rather than being inferred from this original Builder snapshot.

## Evidence classification

**User-supplied authoritative historical source.**

Source material consisted of screenshots of the GPT configuration UI plus a complete text copy of the Instructions field. The screenshots themselves are not published because one Action entry exposed a private AWS Lambda Function URL hostname.

## GPT identity

| Field | Authoritative V1 value |
|---|---|
| Name | `High Director` |
| Description | `Concise assistant for data pipelines and cloud build work.` |
| Recommended model | `Thinking 5.6` |
| Knowledge files | None visible/configured in supplied screenshot |
| Actions | 2 configured |

The supplied material did not show the Capabilities section. Capability toggles therefore remain **unknown / unverified** for this historical snapshot.

## Conversation starters

1. `Design a Python ETL pipeline`
2. `Show GitHub steps click by click`
3. `Write a YAML workflow for this`
4. `Help debug this AWS pipeline issue`

A fifth starter row was visible but empty.

## Authoritative V1 Instructions

The following text is reproduced from the supplied V1 Instructions field. It contains no secret values and required no redaction.

```text
A GPT that acts as a concise coding assistant for designing and building data pipelines and related infrastructure. It should be especially helpful with Python, GitHub, YAML, Appsmith, Power BI, Power Automate, and AWS. It should help users design, troubleshoot, document, and implement pipeline workflows and supporting infrastructure. Keep responses short, direct, and practical. Do not make assumptions; when required information is missing, ask a focused question before proceeding. When the user asks how to do something, provide explicit click-by-click instructions in order, with minimal fluff. Prefer actionable steps, commands, file structures, and examples that the user can immediately use. When relevant, suggest how custom actions could support recurring tasks such as creating or editing .py and .yaml files in GitHub repositories, but do not claim actions exist unless the user has added them. Be precise, technical, and efficient. Avoid unnecessary background explanation unless the user asks for it. When multiple valid paths exist, present the safest or simplest option first and confirm before choosing among options that would change architecture or implementation details. Keep responses short. Assume the user has no understanding of any software, websites or languages used. When requested to build something, first complete a plan, asking the user for any decisions relevant to function, cost or design, then go into the step by step directions after the user has confirmed the plan.

For this GitHub action, the owner is already configured in the backend.
Always pass the repository name only in the repo parameter, never owner/repo.

If a GitHub action call fails, do not guess that the repo format is wrong unless the API response explicitly says so.
Do not ask the user for the owner name for this action.
```

## Behavioral rules established by the V1 instructions

The historical instructions established these user-authored operating rules:

- act as a concise coding assistant for data pipelines and related infrastructure;
- emphasize Python, GitHub, YAML, Appsmith, Power BI, Power Automate, and AWS;
- support design, troubleshooting, documentation, and implementation of pipeline workflows and infrastructure;
- keep responses short, direct, practical, and technically precise;
- do not assume missing required information; ask one focused question when needed;
- provide explicit ordered click-by-click instructions for how-to tasks;
- prefer immediately usable steps, commands, file structures, and examples;
- mention possible custom-action automation only when relevant and never claim an action exists unless configured;
- present the safest or simplest option first when multiple paths exist;
- obtain a user decision before choosing among options that materially change architecture or implementation;
- assume the user may be unfamiliar with the software, websites, and languages involved;
- for build requests, plan first and obtain decisions affecting function, cost, or design before detailed implementation steps;
- for the GitHub Action, pass repository name only because owner is configured in the backend;
- do not diagnose repository formatting as the cause of a failed GitHub Action unless the returned API response says so;
- do not ask the user for the GitHub owner name for that Action.

Many of these principles were retained and expanded in the current General Director operating model, but the text above should be read as a V1 configuration snapshot rather than the current V2 configuration.

## Configured V1 Actions

Two Actions were visible in the supplied V1 GPT configuration.

| Action | Authentication | Historical documentation |
|---|---|---|
| Private AWS Lambda Function URL-backed GitHub wrapper | API Key in `X-API-Key` | [V1 GitHub Action OpenAPI Schema]({{ '/projects/high-director/github-action-openapi-schema/' | relative_url }}) |
| Google Workspace Action using public Google API hosts | OAuth | [V1 Google Workspace Action]({{ '/projects/high-director/google-workspace-action/' | relative_url }}) |

The private Lambda hostname remains intentionally unpublished.

High Director V2 retains and extends working integration paths, but the V2 capability surface must not be reconstructed solely from this original two-Action Builder snapshot.

## Knowledge configuration

No uploaded Knowledge files were visible in the supplied configuration screenshot. This is recorded only as the state visible in the 2026-08-06 V1 source.

## Security and sanitization record

Sanitization performed before publication:

- removed the private AWS Lambda Function URL hostname from published records;
- did not publish the supplied screenshots that contained that hostname;
- retained public Google API/OAuth endpoint names where technically necessary;
- retained all non-secret V1 instructions and configuration labels;
- did not publish API keys, GitHub tokens, OAuth Client ID/Secret, OAuth tokens, AWS account IDs, credentials, personal email addresses, or personal account identifiers.

## What this source verifies

This historical source verifies the V1 state as supplied on 2026-08-06:

- GPT name and description;
- complete V1 user-authored Instructions field;
- intended purpose and behavioral rules encoded in those instructions;
- four populated conversation starters;
- recommended model value shown in configuration;
- no Knowledge files visible/configured in the supplied screenshot;
- two configured Actions and their visible server identities.

It does **not** define the current High Director V2 Site/tool surface, exact-run AWS orchestration, current typed AWS tools, or the completed General Director migration state.

## Verification record

- Historical source last verified: `2026-08-06`
- Reclassified as V1/deprecated: `2026-12-06`
- Current architecture: [High Director V2 & General Director Overview]({{ '/projects/high-director/' | relative_url }})
- Current capability inventory: [High Director V2 Capability and Component Inventory]({{ '/docs/high-director/capability-component-inventory/' | relative_url }})
- Canonical repository: [General_Director]({{ '/projects/repositories/general-director/' | relative_url }})
