---
title: High Director V2 & General Director Overview
summary: Current overview of High Director V2 as the primary operational interface and General_Director as its canonical reusable operating layer.
section: high-director
doc_type: agent
status: active
created: 2026-08-05
updated: 2026-12-06
last_verified: 2026-12-06
order: 10
permalink: /projects/high-director/
---

# High Director V2 & General Director
## Overview

High Director V2 is the primary operational interface for repository, pipeline, cloud, deployment, and supporting infrastructure work.

`General_Director` is the canonical repository for the reusable operating layer behind that interface: permanent operating principles, workflows, repository standards, Director Packs, project metadata, ChatGPT adapter material, and migration/cutover evidence.

High Director V1 remains available only as a fallback/reference implementation. The V1 → V2 migration cutover is complete as of 2026-12-06.

## Current operating model

High Director V2 keeps the user experience in ChatGPT while separating durable operating logic from replaceable platform integrations.

```text
User
  ↓
High Director V2
  ↓
General_Director operating layer
  ├── Director Core
  ├── reusable workflows
  ├── repository/documentation standards
  ├── project-specific Director Packs
  └── platform adapters
        ├── GitHub
        ├── AWS
        └── Google Workspace
```

The public documentation site summarizes this model. Repository-owned documentation remains canonical.

## Current execution paths

### GitHub

High Director V2 uses the existing AWS Lambda-backed GitHub integration for repository files, branches, pull requests, workflow operations, variables, secrets, and related GitHub actions. The GitHub owner remains configured in the backend; callers supply repository name only.

### AWS

AWS operations use the existing GitHub Actions execution path rather than a separate direct AWS connector:

```text
High Director V2
  → authenticated exact workflow dispatch
  → GitHub Actions
  → STS AssumeRole
  → HighDirectorAwsAdmin
  → AWS APIs
  → result artifact
  → authenticated Lambda retrieval
  → parsed result returned to ChatGPT
```

The path has been live-proven for inventory and service inspection, Lambda configuration changes, DynamoDB writes, EventBridge changes, S3 writes/body reads, and S3-backed Lambda code deployment.

`aws_execute` remains the broad fallback for AWS operations that do not yet have a dedicated typed wrapper.

### Google Workspace

Gmail and Calendar remain a separate Google OAuth integration. Google authentication problems should not be treated as failures in the GitHub/AWS execution path.

## General Director

The canonical source is the `General_Director` repository.

Start with:

- `README.md` — current architecture and repository entry point
- `DIRECTOR.md` — agent operating guidance and authoritative current state
- `core/DIRECTOR_CORE.md` — reusable operating principles
- `workflows/` — reusable operational procedures
- `director-pack/` — Repository Standard V1 and documentation governance
- `adapters/chatgpt/` — ChatGPT integration boundary and capability mappings
- `migration/HIGH-DIRECTOR-V2-CUTOVER-2026-12-06.md` — final live validation record

See also [General_Director repository documentation]({{ '/projects/repositories/general-director/' | relative_url }}).

## Current capability summary

High Director V2 has live-proven capability for:

- GitHub repository/file/branch/pull-request/workflow operations;
- AWS inventory and STS identity inspection;
- Lambda inspection, configuration updates, version/code deployment paths;
- IAM role/policy inspection;
- DynamoDB inspection and writes;
- EventBridge Scheduler inspection and mutation wrappers;
- EventBridge rule/target operations;
- CloudWatch log filtering;
- S3 bucket/object operations, including bounded object-body reads;
- exact workflow-run correlation and workflow artifact retrieval;
- broad additional AWS operations through `aws_execute` under `HighDirectorAwsAdmin`.

The current typed write set covers Lambda, DynamoDB, Scheduler, EventBridge, and S3. Other AWS services can be added as typed wrappers when repeated use justifies them.

## V1 historical material

The original Custom GPT configuration, GPT Builder Action schemas, early GitHub wrapper implementation notes, and browser-only "Build Your Own High Director" guide remain useful as historical/fallback documentation.

They should not be interpreted as the current V2 runtime architecture.

The original V1 build guide is retained at its existing URL for continuity. It describes how the earlier Custom GPT architecture was assembled, not how High Director V2 is currently operated.

## Operating documentation

- [Capability and Component Inventory]({{ '/projects/high-director/capability-component-inventory/' | relative_url }})
- [Runtime Architecture]({{ '/projects/high-director/runtime-architecture/' | relative_url }})
- [AWS Operator Capability]({{ '/docs/high-director/aws-operator-capability/' | relative_url }})
- [Operate and Update High Director]({{ '/projects/runbooks/high-director-operations-and-deployment/' | relative_url }})
- [Troubleshoot and Hand Off High Director]({{ '/projects/runbooks/high-director-troubleshooting-and-handoff/' | relative_url }})

## Verification and cutover

V2 cutover evidence is maintained canonically in:

`General_Director/migration/HIGH-DIRECTOR-V2-CUTOVER-2026-12-06.md`

That record includes the live GitHub/AWS read and write validation, exact run correlation, artifact retrieval, S3 body-read validation, and S3-backed Lambda deployment proof used to mark the migration complete.

## Documentation rule

This site should summarize the current High/General Director architecture and link to repository-owned sources. It should not become a second operational runbook that competes with `General_Director`.
