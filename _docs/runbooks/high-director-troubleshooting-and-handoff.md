---
title: Troubleshoot and Hand Off High Director V2
summary: Current troubleshooting, recovery, evidence-capture, and handoff runbook for High Director V2 and its GitHub, AWS, and Google integrations.
section: runbooks
doc_type: runbook
status: active
created: 2026-08-06
updated: 2026-12-06
last_verified: 2026-12-06
owner: High Director
order: 61
permalink: /projects/runbooks/high-director-troubleshooting-and-handoff/
tags:
  - high-director
  - general-director
  - troubleshooting
  - handoff
  - recovery
---

# Troubleshoot and Hand Off High Director V2

## Purpose

Use this runbook to diagnose High Director V2 failures without falling back to obsolete V1 assumptions.

Start from the failing execution path, inspect live state, preserve safe evidence, and avoid redispatching or mutating resources unnecessarily.

## Source of truth

Start with:

- `General_Director/DIRECTOR.md`
- `General_Director/migration/HIGH-DIRECTOR-V2-CUTOVER-2026-12-06.md`
- the relevant source repository/workflow
- the current live GitHub/AWS/ChatGPT/Google state

Use public-site V1 pages only for historical/fallback diagnosis.

## Immediate rules

1. Do not paste or publish credentials, API keys, tokens, signed URLs, or private user data.
2. Do not create a second AWS auth path as a troubleshooting shortcut.
3. Do not redispatch an AWS operation if an exact workflow run ID already exists; resume/poll that run.
4. Stop repeated writes if the mutation outcome is uncertain.
5. Separate GitHub, AWS, and Google Workspace failures; they use different trust paths.
6. Preserve run IDs, workflow IDs, repository names, PR numbers, commit SHAs, timestamps, and sanitized error messages.

## Triage order

1. Identify the user-visible operation that failed.
2. Identify the path: GitHub, AWS, Google Workspace, or public documentation.
3. Inspect the exact returned status/error first.
4. Check live workflow/run state before retrying.
5. Use low-risk reads to establish current state.
6. Apply the smallest corrective action that preserves working behavior.
7. Update canonical documentation only if the durable architecture/behavior changed.

## GitHub failures

### Repository not found / 404

Check repository name only. Do not add an owner prefix; the owner is configured in the backend.

If a 404 occurs:

1. retry with repository name only;
2. verify branch/path/workflow/PR identifiers;
3. distinguish stale old-owner references from a genuine missing repository;
4. do not assume the repository itself is missing until live GitHub state confirms it.

### GitHub backend/API errors

Preserve the exact upstream status/message. Do not guess that repository formatting, permissions, or token scope caused the failure unless the response supports that conclusion.

### PR/merge/workflow failures

Inspect current PR/workflow state before retrying. Avoid repeated merge or dispatch attempts when branch protection, conflicts, required checks, or an existing run explain the failure.

## AWS dispatch failures

The current flow must return an exact `workflow_run_id`.

If dispatch fails:

1. verify the authenticated helper endpoint is reachable;
2. verify repository/workflow/ref/structured input values;
3. do not revert to "find the single new run" inference;
4. preserve the HTTP/status response and workflow ID;
5. if no run ID was returned, confirm whether GitHub created a run before redispatching.

## AWS run failures

Given an exact run ID:

1. inspect that run only;
2. inspect jobs/steps;
3. distinguish AWS authentication/role-assumption failure from operator/API failure;
4. preserve sanitized AWS error output;
5. retry only after identifying whether the previous operation could have mutated state.

## Artifact retrieval failures

If the AWS workflow succeeded but the result cannot be returned:

1. list artifacts for the exact run;
2. confirm the expected High Director result artifact exists;
3. call the authenticated artifact endpoint using the artifact ID;
4. distinguish artifact expiration/missing artifact from authentication or JSON-parse failure;
5. do not fall back to unauthenticated archive URLs.

## S3 body-read failures

The operator supports bounded serialization of `StreamingBody` and `StreamingChecksumBody` values.

If `get_object` body retrieval fails:

1. verify the current operator version includes streaming serialization;
2. confirm object size/content type and that the object exists;
3. remember only the first 1 MiB is returned;
4. expect UTF-8 text or base64 binary output;
5. use metadata/head-object checks to separate serialization issues from S3 permission/object issues.

## Lambda configuration write failures

For typed Lambda updates:

- verify the function name;
- read the latest configuration first;
- use the current revision ID where required;
- for environment replacement, obtain the complete intended map from an authoritative source;
- if AWS reports a revision conflict, reread current state rather than forcing the write.

Do not reconstruct redacted environment values from memory.

## Lambda code deployment failures

For S3-backed deployment:

1. verify the staged S3 package/key/version;
2. verify function/update state before retrying;
3. inspect `LastUpdateStatus` and related reason fields;
4. use existing rollback/version procedures where available;
5. do not test production deployment capability by changing production code unnecessarily.

## DynamoDB/EventBridge/Scheduler/S3 mutation failures

If a write result is uncertain:

1. perform a read to establish actual current state;
2. avoid blindly repeating create/put/update calls;
3. for delete/remove operations, verify the target and destructive confirmation;
4. clean up disposable test resources only after confirming what was created.

## Google Workspace failures

Google OAuth is separate from GitHub/AWS.

If Gmail/Calendar authentication fails:

- treat it as a connector/OAuth issue;
- do not allow it to block unrelated GitHub/AWS work;
- do not expose OAuth secrets/tokens;
- preserve connector/API error details;
- verify live account/auth state when Google operations are required.

If an email/calendar mutation outcome is uncertain, read current state before repeating the mutation.

## Documentation failures

### Validation failure

Do not merge. Inspect the documentation validation workflow, correct the specific defect, and rerun.

### Pages deployment failure

Confirm the deployment corresponds to the merged commit SHA, inspect the failed build/deploy job, and fix through a focused PR.

### Public/canonical mismatch

Treat the repository-owned documentation as canonical. Update the public summary rather than changing canonical architecture to match a stale website page.

## Handoff record

Record:

- affected capability/path;
- exact repository/workflow/run/PR identifiers;
- sanitized error/status;
- expected vs observed result;
- current live state;
- actions already attempted;
- unresolved issue;
- next safe action;
- whether a material architecture/security/production decision is still required.

Do not rely on conversation history when the repository contains the durable continuation state.

## V1 fallback

Use V1 only if V2 is unavailable and fallback is genuinely required. The original GPT Builder/OpenAPI documentation remains available for that purpose.

Do not silently switch the canonical architecture back to V1 while troubleshooting.

## Completion criteria

Troubleshooting is complete when the issue is resolved or clearly bounded, current state is verified, no duplicate mutation risk remains, durable findings are documented in the canonical repository if needed, and any public summary affected by the change is synchronized.

## Related documents

- [Operate and Update High Director V2]({{ '/projects/runbooks/high-director-operations-and-deployment/' | relative_url }})
- [Runtime Architecture]({{ '/projects/high-director/runtime-architecture/' | relative_url }})
- [Data Flows]({{ '/projects/high-director/data-flows/' | relative_url }})
- [Security and Configuration Reference]({{ '/projects/high-director/security-configuration-reference/' | relative_url }})
- [General_Director repository documentation]({{ '/projects/repositories/general-director/' | relative_url }})
