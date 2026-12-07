---
title: High Director V2 & General Director
summary: Current operational architecture, capabilities, runbooks, canonical General Director sources, and clearly separated V1 historical references.
section: high-director
layout: docs
permalink: /docs/high-director/
---

High Director V2 is the primary operational interface. `General_Director` is the canonical repository for its reusable operating model, workflows, standards, adapters, and cutover evidence.

The older High Director V1 Custom GPT material is preserved for fallback, recovery, and architectural history, but it is no longer the current operating model.

## Current documentation

Start here for the current system:

- [High Director V2 & General Director Overview]({{ '/projects/high-director/' | relative_url }})
- [General_Director repository]({{ '/projects/repositories/general-director/' | relative_url }})
- [Capability and Component Inventory]({{ '/docs/high-director/capability-component-inventory/' | relative_url }})
- [GitHub Integration]({{ '/docs/high-director/github-integration/' | relative_url }})
- [AWS Operator Capability]({{ '/docs/high-director/aws-operator-capability/' | relative_url }})
- [Runtime Architecture]({{ '/projects/high-director/runtime-architecture/' | relative_url }})
- [Data Flows]({{ '/projects/high-director/data-flows/' | relative_url }})
- [Security and Configuration Reference]({{ '/projects/high-director/security-configuration-reference/' | relative_url }})
- [V2 Verification Record]({{ '/projects/high-director/verification-record/' | relative_url }})

## Current runbooks

- [Operate and Update High Director V2]({{ '/projects/runbooks/high-director-operations-and-deployment/' | relative_url }})
- [Troubleshoot and Hand Off High Director V2]({{ '/projects/runbooks/high-director-troubleshooting-and-handoff/' | relative_url }})

Detailed operational procedures should live in the relevant source repository—especially `General_Director`—rather than being duplicated on this site.

## Canonical source

For durable High/General Director architecture and operating rules, use:

- `General_Director/README.md`
- `General_Director/DIRECTOR.md`
- `General_Director/core/`
- `General_Director/workflows/`
- `General_Director/director-pack/`
- `General_Director/adapters/chatgpt/`
- `General_Director/migration/HIGH-DIRECTOR-V2-CUTOVER-2026-12-06.md`

For transient state, inspect the live Site, GitHub, GitHub Actions, AWS, and Google Workspace integrations.

## V1 historical and fallback references

The following material is intentionally retained, but describes the earlier Custom GPT / Builder architecture rather than the current V2 system:

- [High Director V1 GPT Configuration]({{ '/projects/high-director/gpt-configuration/' | relative_url }})
- [V1 GitHub Action OpenAPI Schema]({{ '/projects/high-director/github-action-openapi-schema/' | relative_url }})
- [V1 GitHub Wrapper Lambda snapshot]({{ '/projects/high-director/github-wrapper-lambda/' | relative_url }})
- [V1 GitHub Wrapper AWS configuration snapshot]({{ '/projects/high-director/github-wrapper-live-aws-configuration/' | relative_url }})
- [V1 Google Workspace Action record]({{ '/projects/high-director/google-workspace-action/' | relative_url }})
- [Legacy Build Your Own High Director guide]({{ '/docs/high-director/build-your-own/' | relative_url }})

These records remain useful when diagnosing or recovering V1. Do not use them to infer the current V2 tool surface or AWS orchestration model.

## Related experiments and historical initiatives

The older Sly Director / Claude build material and completed documentation-workstream plans remain published for reference, but they are separate from the current High Director V2 architecture and are intentionally not part of this current-state index.
