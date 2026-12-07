---
title: High Director V2 Security and Configuration Reference
summary: Current authentication, authorization, confirmation, secret-handling, IAM, OAuth, and configuration boundaries for High Director V2.
section: high-director
doc_type: agent
status: active
created: 2026-08-06
updated: 2026-12-06
last_verified: 2026-12-06
owner: High Director
order: 26
permalink: /projects/high-director/security-configuration-reference/
---

# High Director V2 Security and Configuration Reference

## Purpose

This page summarizes the current security and configuration boundaries for High Director V2. Repository-owned source and live systems remain authoritative for implementation and transient state.

## Current trust paths

High Director V2 uses three distinct integration paths:

1. **GitHub** — authenticated Lambda-backed wrapper → GitHub REST API.
2. **AWS** — exact GitHub workflow dispatch → GitHub Actions → STS AssumeRole → `HighDirectorAwsAdmin` → AWS APIs → result artifact → authenticated Lambda retrieval.
3. **Google Workspace** — separate Google OAuth path → Gmail/Calendar APIs.

Do not conflate the GitHub Lambda execution role with the broad AWS operator role. They are separate trust paths.

## GitHub request boundary

The existing Lambda Function URL remains protected at the application layer by the existing API-key mechanism for the relevant REST/helper paths.

Backend configuration includes the GitHub owner and GitHub credential. Callers pass repository name only; owner-prefixed repository values are not part of the supported contract.

Credential values, API keys, PATs, and secret material must never be published.

## Exact workflow-dispatch boundary

High Director V2 uses the authenticated helper endpoint:

```text
POST /director/workflows/{repo}/{workflow_id}/dispatch
```

The endpoint reuses the existing backend GitHub credential and returns the exact `workflow_run_id` from GitHub. V2 polls only that run.

The old single-new-run inference approach is no longer the current security/operational contract.

## Artifact retrieval boundary

Workflow results are retrieved through:

```text
GET /director/artifacts/{repo}/{artifact_id}
```

The endpoint is protected by the existing API-key mechanism and repository allowlist. It retrieves only the expected structured High Director AWS result artifact and returns parsed JSON.

The GitHub credential is not forwarded to the signed artifact-storage redirect.

## AWS authentication and authorization

GitHub Actions uses the established credential path to assume:

`HighDirectorAwsAdmin`

AWS operations then run under temporary STS credentials.

The role intentionally has broad AWS authority. The V2 migration did not create a second AWS authentication architecture.

## AWS write confirmation boundary

The operator applies separate mutation gates:

- read-like operations do not require write confirmation;
- mutating operations require `confirm_write=true`;
- delete/remove/terminate/destroy-style operations additionally require `confirm_destructive=true`.

These are application/workflow controls layered on top of the IAM authority of `HighDirectorAwsAdmin`.

## Lambda configuration boundary

Typed Lambda configuration updates support:

- description;
- memory size;
- timeout;
- revision ID;
- complete environment replacement.

Environment replacement follows AWS API semantics: the complete environment map is replaced. A current revision ID is required by the typed operation for environment replacement.

Because reads redact environment values, the complete intended map should come from an authoritative repository/configuration source before replacement.

## Generic AWS execution

`aws_execute` is the broad boto3-backed fallback for services/actions without dedicated typed wrappers.

It:

- classifies common read-like actions separately from writes;
- applies write/destructive confirmation rules;
- sanitizes common secret/token/credential fields in responses;
- redacts signed URLs;
- serializes bounded S3 streaming response bodies before result JSON is written.

This broad fallback means lack of a dedicated typed wrapper does not necessarily imply lack of AWS capability.

## S3 streaming-body boundary

S3 `get_object` returns streaming bodies that cannot be JSON-serialized directly.

The operator now reads at most 1 MiB:

- UTF-8 payloads return as text;
- binary payloads return as base64;
- oversized payloads are marked truncated.

This behavior was live-proven after cutover.

## Google Workspace boundary

Google Workspace remains a separate OAuth integration for Gmail and Calendar.

Google connector authentication problems should be handled independently and must not block unrelated GitHub/AWS work.

OAuth client secrets, access tokens, refresh tokens, authorization codes, account identities, private messages, and calendar data are not suitable for public documentation.

## Sensitive data classes

Do not publish unsanitized:

- `APP_API_KEY` values;
- GitHub credential/token values;
- Google OAuth secrets/tokens;
- AWS long-lived or temporary credentials;
- GitHub Actions secret plaintext;
- private repository content;
- private Gmail/calendar content;
- signed temporary download URLs;
- other secret-bearing AWS API response fields.

## V1 fallback boundary

High Director V1 remains available as fallback/reference only.

The original GPT Builder configuration and Action schemas are historical implementation records. Their authentication descriptions remain useful when diagnosing V1, but they are not the full current V2 security model.

Do not disable or delete V1 solely because V2 is primary; retirement would be a separate decision.

## Configuration/source-of-truth hierarchy

When sources disagree, prefer:

1. live authoritative configuration for deployed/transient state;
2. current repository implementation for backend behavior;
3. `General_Director` for durable operating architecture and policy;
4. current public summary pages;
5. historical V1 snapshots/build guides for fallback/reference only.

## Safe configuration-change rule

Changes to IAM role trust/policies, authentication architecture, GitHub credential scope, Google OAuth scopes, production secrets, public/private publication state, or other material security boundaries require a deliberate decision before implementation.

Normal documentation corrections and capability wrappers that reuse existing approved execution paths do not constitute a new authentication architecture.

## Current limitations / enhancement areas

The migration is complete. Remaining security/configuration work is operational enhancement, for example:

- dedicated typed wrappers for more AWS services;
- future credential lifecycle improvements;
- additional monitoring/alerting;
- future deliberate execution-backend changes;
- Google OAuth reconnection/verification when required.

These are not High Director V2 cutover blockers.

## Canonical sources

- `General_Director/README.md`
- `General_Director/DIRECTOR.md`
- `General_Director/migration/HIGH-DIRECTOR-V2-CUTOVER-2026-12-06.md`
- `eirepolitic-data-pipeline/scripts/high_director_aws_operator.py`
- `eirepolitic-data-pipeline/.github/workflows/high_director_aws_operator.yml`

## Related documents

- [Runtime Architecture]({{ '/projects/high-director/runtime-architecture/' | relative_url }})
- [Data Flows]({{ '/projects/high-director/data-flows/' | relative_url }})
- [AWS Operator Capability]({{ '/docs/high-director/aws-operator-capability/' | relative_url }})
- [General_Director repository documentation]({{ '/projects/repositories/general-director/' | relative_url }})
