---
title: High Director V2 Data Flows
summary: Current request, authentication, GitHub, AWS, Google Workspace, artifact-return, and documentation-publication flows for High Director V2.
section: high-director
doc_type: agent
status: active
created: 2026-08-06
updated: 2026-12-06
last_verified: 2026-12-06
owner: High Director
order: 25
permalink: /projects/high-director/data-flows/
---

# High Director V2 Data Flows

## Purpose

This page summarizes the current verified High Director V2 data flows. Durable implementation details remain canonical in `General_Director` and the relevant source repositories.

## Flow 1 — GitHub operations

```text
User request
  → High Director V2 selects GitHub tool
  → authenticated Lambda-backed GitHub wrapper
  → backend inserts configured GitHub owner
  → GitHub REST API
  → structured result returned to High Director V2
```

The caller supplies repository name only. GitHub credentials and owner configuration stay in the backend.

Typical operations include repository/file reads, branch creation, pull-request lifecycle, workflow inspection/dispatch, Actions variables/secrets, and workflow-run inspection.

## Flow 2 — GitHub file changes

The preferred change flow is:

```text
inspect current file
  → create/reuse focused branch
  → apply file change
  → open pull request
  → validate CI/workflows
  → merge after checks pass
```

Direct default-branch writes are avoided unless a task clearly requires them and they are safer than a branch/PR flow.

## Flow 3 — AWS exact dispatch

The current V2 AWS path is:

```text
High Director V2
  → POST authenticated workflow-dispatch helper
  → exact workflow_run_id returned
  → poll that exact GitHub Actions run
```

The migration-era "find the single new workflow run" inference workaround is retired.

## Flow 4 — AWS execution

```text
GitHub Actions run
  → load existing AWS bootstrap credentials
  → sts:AssumeRole
  → HighDirectorAwsAdmin
  → temporary STS credentials
  → selected AWS API operation
```

The operator supports typed read/write operations and a broad `aws_execute` fallback using boto3.

## Flow 5 — AWS result artifact return

```text
AWS operator
  → write high-director-aws-result.json
  → upload GitHub Actions artifact
  → V2 locates artifact for exact workflow_run_id
  → authenticated Lambda artifact endpoint
  → parsed JSON result
  → High Director V2
```

Pending calls can resume from the known run ID without dispatching again.

## Flow 6 — AWS writes

Normal writes require write confirmation. Delete/remove/terminate/destroy-style operations require additional destructive confirmation.

Examples of live-proven write paths include:

- Lambda configuration update;
- DynamoDB item mutation;
- EventBridge rule mutation;
- S3 object write/delete;
- S3-backed Lambda code deployment.

Lambda environment replacement is treated specially because AWS replaces the complete environment variable map. V2 should obtain the complete intended map from an authoritative source and use a current revision ID.

## Flow 7 — S3 object body read

`aws_execute(service="s3", action="get_object")` can return boto3 streaming bodies.

The operator serializes those bodies before writing result JSON:

- up to 1 MiB is read;
- valid UTF-8 is returned as text;
- binary data is returned as base64;
- oversized bodies are marked truncated.

This path was live-proven with disposable S3 resources during cutover.

## Flow 8 — Google Workspace

Google Workspace remains a separate OAuth path:

```text
High Director V2
  → Google OAuth-connected tool
  → Gmail / Calendar APIs
  → result returned to High Director V2
```

Google authentication state is independent from the GitHub/AWS path. A Google connector failure must not be treated as a general High Director infrastructure failure.

## Flow 9 — Gmail/Calendar mutations

Calendar creates/updates/deletes/moves and outbound Gmail sends follow their connector-specific confirmation rules before mutation.

Private email/calendar content must not be copied into public documentation unless explicitly required, sanitized, and safe to publish.

## Flow 10 — Documentation publication

```text
inspect canonical repository source
  → update public summary/reference page
  → focused branch
  → pull request
  → documentation validation
  → merge
  → confirm Pages deployment
```

The public site should summarize and link to repository-owned documentation rather than duplicate operational runbooks.

## Data that must not be published unsanitized

- API keys;
- GitHub tokens/PATs;
- OAuth client secrets or access/refresh tokens;
- AWS long-lived or temporary credentials;
- secret values passed through GitHub/AWS tools;
- private repository content;
- private Gmail/calendar content;
- personal identifiers not required for public technical documentation.

## Source of truth

For current flow details, prefer:

- `General_Director/README.md`
- `General_Director/DIRECTOR.md`
- `General_Director/migration/HIGH-DIRECTOR-V2-CUTOVER-2026-12-06.md`
- `eirepolitic-data-pipeline/scripts/high_director_aws_operator.py`
- `eirepolitic-data-pipeline/.github/workflows/high_director_aws_operator.yml`

Historical V1 Action/OpenAPI pages remain useful fallback/reference material but are not the current V2 flow contract.

## Related documents

- [Runtime Architecture]({{ '/projects/high-director/runtime-architecture/' | relative_url }})
- [AWS Operator Capability]({{ '/docs/high-director/aws-operator-capability/' | relative_url }})
- [Capability and Component Inventory]({{ '/projects/high-director/capability-component-inventory/' | relative_url }})
