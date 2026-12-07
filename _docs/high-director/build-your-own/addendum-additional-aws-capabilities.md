---
title: "Build Your Own High Director V1 — Addendum B: Additional AWS Capabilities (Historical)"
summary: Historical record of the September 2026 GitHub-Actions AWS operator extension. Superseded for current High Director V2 operation by structured exact-run dispatch and the current AWS operator.
section: high-director
doc_type: runbook
status: deprecated
created: 2026-09-07
updated: 2026-12-06
last_verified: 2026-09-26
order: 74
permalink: /docs/high-director/build-your-own/addendum-additional-aws-capabilities/
---

# Build Your Own High Director V1 — Addendum B: Additional AWS Capabilities

> **Historical V1 reference.** This page records the September 2026 AWS operator design and the transition from the original two-Action Custom GPT. Its `HIGH_DIRECTOR_AWS_OPERATION` workaround is no longer the current High Director V2 orchestration model. See [High Director V2 AWS Operator Capability]({{ '/docs/high-director/aws-operator-capability/' | relative_url }}).

## What changed in V1

The original High Director build used two GPT Builder Actions:

- GitHub
- Google Workspace

AWS was initially documented as a future extension. On 2026-09-26, the production V1 deployment added broad AWS administration through GitHub Actions rather than a third GPT Builder Action.

The verified historical path was:

```text
High Director V1
  -> GitHub Action
  -> repository workflow
  -> dedicated GitHub AWS IAM user
  -> sts:AssumeRole
  -> HighDirectorAwsAdmin
  -> temporary STS credentials
  -> AWS APIs
```

That decision established the same broad AWS administrator role that remains part of the current V2 execution path.

## Historical implementation

The original bootstrap and workflow evidence were maintained in `eirepolitic-data-pipeline` and demonstrated:

- `sts:AssumeRole` into `HighDirectorAwsAdmin`;
- AWS caller-identity/status inspection;
- CloudFormation deployment of a DynamoDB publication ledger;
- CloudFormation deployment of EventBridge Scheduler, SQS, IAM, and CloudWatch support resources;
- read-only invocation of the Instagram publisher Lambda healthcheck.

The role uses broad administrative AWS authority. That historical capability decision remains relevant; the orchestration details have since evolved.

## Historical operation-selection workaround

The September 2026 workflow used the repository Actions variable:

`HIGH_DIRECTOR_AWS_OPERATION`

because the then-available High Director GitHub dispatch interface could not reliably pass structured workflow inputs and did not provide exact dispatch-to-run correlation.

The historical sequence was:

1. set `HIGH_DIRECTOR_AWS_OPERATION`;
2. dispatch the workflow;
3. inspect the resulting workflow run;
4. restore the variable to a safe non-mutating value.

### This is no longer the current V2 path

High Director V2 now:

1. sends structured inputs to the authenticated exact-dispatch helper;
2. receives the exact `workflow_run_id`;
3. polls only that run;
4. retrieves its matching result artifact through the authenticated Lambda artifact endpoint;
5. returns parsed AWS JSON to ChatGPT.

The current operator also provides typed AWS read/write tools plus the broad boto3-backed `aws_execute` fallback.

Do not restore the repository-variable workaround as the normal V2 orchestration path.

## Broad authority model

The architectural reason for the broad role remains relevant: the owner wanted High Director to perform general AWS engineering work without repeated IAM redesign for every new service.

The broad model uses:

```text
GitHub Actions
  -> existing bootstrap credential path
  -> sts:AssumeRole
  -> HighDirectorAwsAdmin
  -> temporary AWS session
```

`AdministratorAccess` is technical authority, not an instruction to perform every destructive operation automatically. Current V2 applies write and destructive confirmation boundaries in the AWS operator layer.

## If reproducing the historical V1 design

For a new independent system, choose AWS authority deliberately rather than copying this page blindly.

A narrow role remains appropriate when the workload is tightly bounded. A broad operator role may be appropriate when broad AWS administration is explicitly intended and the owner accepts the resulting authority.

Do not add broad AWS permissions to the GitHub-wrapper Lambda execution role merely for convenience. The GitHub wrapper and the AWS operator remain separate trust paths.

## Current production reference

For current High Director V2 operation, use:

- [High Director V2 AWS Operator Capability]({{ '/docs/high-director/aws-operator-capability/' | relative_url }})
- [High Director V2 Capability and Component Inventory]({{ '/docs/high-director/capability-component-inventory/' | relative_url }})
- [High Director V2 Runtime Architecture]({{ '/projects/high-director/runtime-architecture/' | relative_url }})
- [General_Director repository documentation]({{ '/projects/repositories/general-director/' | relative_url }})

The detailed cutover evidence is canonical in `General_Director/migration/HIGH-DIRECTOR-V2-CUTOVER-2026-12-06.md`.
