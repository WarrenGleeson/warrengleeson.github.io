---
title: General_Director
summary: Canonical repository for the reusable High Director V2 operating layer, Repository Standard V1, workflows, adapters, and migration/cutover evidence.
section: repositories
doc_type: repository
status: active
created: 2026-12-06
updated: 2026-12-06
last_verified: 2026-12-06
owner: Warren Gleeson
repository: General_Director
order: 5
permalink: /projects/repositories/general-director/
technologies:
  - GitHub
  - Python
  - Markdown
  - ChatGPT
  - GitHub Actions
related:
  - /projects/high-director/
  - /projects/repositories/warrengleeson-github-io/
---

# General_Director

## Summary

`General_Director` is the canonical repository for the reusable High Director V2 operating layer and Repository Standard V1.

High Director V2 is the primary operational interface. `General_Director` owns the durable operating model: permanent principles, reusable workflows, repository-specific Director Packs, project metadata, documentation governance, ChatGPT adapter material, and migration/cutover evidence.

High Director V1 remains available only as fallback/reference material.

## Source of truth

For current architecture and operating rules, prefer the repository-owned files in `General_Director` over duplicated public-site prose.

Key sources:

- `README.md` — human entry point and current architecture summary
- `DIRECTOR.md` — agent operating guidance and authoritative current state
- `core/DIRECTOR_CORE.md` — reusable operating principles
- `workflows/` — platform-neutral operational workflows
- `director-pack/` — Repository Standard V1 and documentation governance
- `adapters/chatgpt/` — ChatGPT-specific adapter boundary and capability mappings
- `migration/V1-MIGRATION.md` — migration history and cutover status
- `migration/HIGH-DIRECTOR-V2-CUTOVER-2026-12-06.md` — final V2 parity and live validation record

## Current execution paths

### GitHub

High Director V2 continues to use the existing AWS Lambda-backed GitHub integration for repository, pull-request, workflow, variable, secret, and related GitHub operations.

### AWS

The proven path is:

```text
High Director V2
  → exact GitHub workflow dispatch
  → GitHub Actions
  → STS AssumeRole
  → HighDirectorAwsAdmin
  → AWS
  → result artifact
  → authenticated Lambda retrieval
  → parsed result returned to chat
```

### Google Workspace

Gmail and Calendar capability remains a separate Google OAuth integration. Authentication state is operationally independent from GitHub/AWS.

## Cutover state

High Director V2 cutover was completed on 2026-12-06. GitHub capability, AWS reads/writes, exact run correlation, result-artifact return, S3 body reads, and S3-backed Lambda deployment were live-validated before cutover was marked complete.

Future work is capability expansion and normal operational maintenance, not migration completion.
