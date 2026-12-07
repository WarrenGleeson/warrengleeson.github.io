---
title: High Director V2 GitHub Integration
summary: Current GitHub execution path for High Director V2, including repository addressing, migrated tool surface, exact workflow dispatch, and documentation workflow usage.
section: high-director
doc_type: agent
status: active
created: 2026-08-06
updated: 2026-12-06
last_verified: 2026-12-06
order: 18
---

# High Director V2 GitHub Integration

## Purpose

This page summarizes the current GitHub integration used by High Director V2. The original V1 OpenAPI schema remains useful historical/fallback evidence, but current V2 capability is broader than that Builder-era contract alone.

## Repository addressing rule

The GitHub owner is configured in the backend.

Pass repository name only, for example:

```text
General_Director
eirepolitic-data-pipeline
Overlord
warrengleeson.github.io
```

Do not pass `owner/repository`.

## Current GitHub capability

V2 retains the migrated GitHub tool surface for:

- repository/file reads and search;
- file create/update/delete workflows;
- branch operations;
- pull-request lifecycle;
- workflow listing/dispatch/inspection;
- workflow run/job/log/artifact inspection;
- Actions variables;
- Actions secrets.

The migration regression suite validated the 28 GitHub tools carried into V2.

## Backend path

The existing AWS Lambda-backed GitHub wrapper remains in service.

Current V2 also uses repository-owned helper routes in the shared Lambda execution plane for:

- exact GitHub Actions workflow dispatch with returned `workflow_run_id`;
- authenticated workflow artifact retrieval.

Those helper routes support the AWS operator path without replacing the legacy GitHub REST/tool surface.

## Exact workflow dispatch

Current AWS orchestration uses:

```text
POST /director/workflows/{repo}/{workflow_id}/dispatch
```

with structured workflow inputs.

The response includes the exact workflow run ID. V2 polls that exact run and can resume a pending operation by run ID rather than dispatching again.

The old single-new-run inference workaround is retired.

## Artifact retrieval

After the AWS operator workflow completes, V2 locates the result artifact for the exact run and retrieves it through:

```text
GET /director/artifacts/{repo}/{artifact_id}
```

The helper returns parsed structured JSON through the authenticated Lambda path.

## Authentication boundary

The existing Lambda REST/helper paths use the established application API-key mechanism where applicable. Backend GitHub authentication and owner configuration remain server-side and must not be exposed in public documentation.

## Preferred repository-change flow

1. inspect current files/state;
2. create a focused branch;
3. apply the smallest change;
4. open a pull request;
5. inspect required CI/workflows;
6. merge after checks pass;
7. verify deployment/publication if relevant.

Do not force-push or delete repository resources without explicit instruction.

## Documentation repository workflow

For `warrengleeson.github.io`, public documentation changes should pass the repository documentation validator before merge and the resulting GitHub Pages deployment should be checked after merge.

## V1 historical record

The original `GitHub GPT Wrapper` OpenAPI schema and GPT Builder Action configuration remain valuable fallback/reference material. They should not be treated as the complete current V2 capability contract.

## Current source hierarchy

Prefer:

1. live GitHub state for transient facts;
2. current Lambda/execution-plane source for backend behavior;
3. `General_Director` capability maps and cutover evidence for durable V2 architecture;
4. historical V1 OpenAPI/Builder pages for fallback/reference only.

## Related documents

- [High Director V2 & General Director Overview]({{ '/projects/high-director/' | relative_url }})
- [Runtime Architecture]({{ '/projects/high-director/runtime-architecture/' | relative_url }})
- [AWS Operator Capability]({{ '/docs/high-director/aws-operator-capability/' | relative_url }})
- [General_Director repository documentation]({{ '/projects/repositories/general-director/' | relative_url }})
