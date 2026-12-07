---
title: High Director V2 Runtime Architecture
summary: Current runtime architecture for High Director V2, General Director, GitHub, AWS, Google Workspace, and the public documentation layer.
section: high-director
doc_type: agent
status: active
created: 2026-08-06
updated: 2026-12-06
last_verified: 2026-12-06
owner: High Director
order: 24
permalink: /projects/high-director/runtime-architecture/
---

# High Director V2 Runtime Architecture

## Purpose

This page summarizes the current verified High Director V2 runtime and the major trust/execution boundaries around it. Detailed operating logic remains canonical in `General_Director` and the relevant source repositories.

## Architecture summary

High Director V2 is the primary ChatGPT operational interface. `General_Director` is the canonical reusable operating layer behind it.

The current system uses three distinct integration paths:

1. GitHub through the existing AWS Lambda-backed GitHub wrapper;
2. AWS through GitHub Actions, STS role assumption, and `HighDirectorAwsAdmin`;
3. Google Workspace through a separate Google OAuth integration.

The public documentation site is a presentation/summary layer. It is not the canonical operational source and does not mediate normal runtime requests.

## Component diagram

```text
User
  ↓
High Director V2
  ↓
General_Director operating model
  ├───────────────────────────────────────────────┐
  │                                               │
  │ GitHub                                        │ Google Workspace
  ↓                                               ↓
Authenticated Lambda-backed wrapper           Google OAuth
  ↓                                               ↓
GitHub REST API                               Gmail / Calendar APIs
  │
  └─ workflow dispatch for AWS
        ↓
      exact workflow_run_id
        ↓
      GitHub Actions
        ↓
      STS AssumeRole
        ↓
      HighDirectorAwsAdmin
        ↓
      AWS APIs
        ↓
      JSON result artifact
        ↓
      authenticated Lambda retrieval
        ↓
      parsed result returned to High Director V2
```

## General Director boundary

`General_Director` owns durable behavior and reusable operating knowledge:

- Director Core principles;
- repository and implementation workflows;
- GitHub/AWS/deployment/troubleshooting workflows;
- Repository Standard V1;
- documentation governance;
- Director Pack conventions;
- ChatGPT adapter/capability mapping;
- migration and cutover evidence.

Platform-specific integrations should remain thin and replaceable. Generic operating behavior should not be duplicated into each connector.

## GitHub architecture

The existing Lambda-backed GitHub integration remains active and was preserved through the V2 migration.

Key properties:

- GitHub owner configured in the backend;
- callers supply repository name only;
- API-key-protected request path;
- GitHub requests authenticated by the backend GitHub credential;
- support for repository/file/branch/pull-request/workflow/variable/secret operations;
- 28 migrated GitHub tools retained in V2.

V1 implementation notes and OpenAPI snapshots remain useful historical/fallback records, but they are not the sole description of the current V2 capability surface.

## AWS architecture

### Exact dispatch

High Director V2 dispatches the AWS operator workflow through the authenticated Lambda helper endpoint and receives the exact GitHub Actions run ID.

This replaces the migration-era single-new-run inference workaround.

### Execution

The workflow assumes `HighDirectorAwsAdmin` through STS and runs the selected operation using temporary credentials.

Canonical implementation lives in `eirepolitic-data-pipeline`:

- `.github/workflows/high_director_aws_operator.yml`
- `scripts/high_director_aws_operator.py`

### Result return

The operator writes a structured JSON result artifact. High Director V2 locates the artifact for the exact run and retrieves parsed JSON through the authenticated Lambda artifact endpoint.

Pending operations can resume from the known run ID without dispatching again.

### Capability model

V2 exposes typed read/write tools for common AWS operations plus `aws_execute` as the broad boto3-backed escape hatch.

Live-proven paths include Lambda, DynamoDB, EventBridge, Scheduler reads, CloudWatch logs, S3, exact run correlation, artifact return, S3 streaming-body reads, and S3-backed Lambda deployment.

## Google Workspace architecture

Google Workspace remains a separate OAuth integration for Gmail and Calendar capability.

This is intentionally independent from GitHub/AWS. A Google authentication problem should not block repository or AWS work.

Google account identity, OAuth token lifecycle, and platform-managed refresh behavior should be verified from live connector state when Google operations are required rather than inferred from historical V1 screenshots.

## Public documentation/control plane

`warrengleeson.github.io` is the active public documentation site.

Its role is to:

- summarize current architecture and capabilities;
- provide navigation and public project context;
- link to canonical repository-owned documentation;
- preserve clearly labelled historical/fallback records where useful.

Its publication flow is separate from normal High Director execution.

## Trust boundaries

### User → High Director V2

The user supplies intent, approvals, and project decisions. High Director applies the General Director operating model and the available tool semantics.

### High Director V2 → GitHub Lambda helper/wrapper

The Lambda Function URL is protected at the application layer by the existing API-key mechanism for the relevant helper endpoints and legacy REST path.

### Lambda wrapper → GitHub

The backend authenticates to GitHub and enforces the configured owner boundary. Repository arguments should not include an owner prefix.

### GitHub Actions → AWS

GitHub Actions assumes `HighDirectorAwsAdmin` using the established AWS credential path and temporary STS role credentials.

### AWS result → High Director V2

Results are written as GitHub Actions artifacts and retrieved through the authenticated Lambda artifact endpoint for the exact workflow run.

### High Director V2 → Google Workspace

Google uses its own OAuth trust path and scopes for Gmail/Calendar operations.

## Write and destructive boundaries

The AWS operator applies separate confirmation gates:

- normal writes require write confirmation;
- delete/remove/terminate/destroy-style actions require destructive confirmation;
- Lambda environment replacement requires the complete intended environment map and a current revision ID.

These application-level gates are separate from the IAM authority of `HighDirectorAwsAdmin`.

## V1 fallback boundary

High Director V1 is retained as fallback/reference only. It should not be deleted or disabled solely because V2 is primary.

Original GPT Builder configuration, custom Action schemas, and V1 build guides should be treated as historical architecture unless specifically used for recovery/reference.

## Source of truth

For current state, prefer:

- `General_Director/README.md`
- `General_Director/DIRECTOR.md`
- `General_Director/migration/HIGH-DIRECTOR-V2-CUTOVER-2026-12-06.md`
- `eirepolitic-data-pipeline/scripts/high_director_aws_operator.py`
- `eirepolitic-data-pipeline/.github/workflows/high_director_aws_operator.yml`
- live GitHub/AWS/ChatGPT/Google state for transient facts.

## Current limitations

Remaining work is normal operational enhancement rather than migration completion. Examples include dedicated typed wrappers for more AWS services and future deliberate execution-backend evolution.

Do not infer that an unwrapped AWS service is unavailable if `aws_execute` and `HighDirectorAwsAdmin` can support it.

## Related documents

- [High Director V2 & General Director Overview]({{ '/projects/high-director/' | relative_url }})
- [Capability and Component Inventory]({{ '/projects/high-director/capability-component-inventory/' | relative_url }})
- [AWS Operator Capability]({{ '/docs/high-director/aws-operator-capability/' | relative_url }})
- [General_Director repository documentation]({{ '/projects/repositories/general-director/' | relative_url }})
