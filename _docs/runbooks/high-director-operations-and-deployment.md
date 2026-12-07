---
title: Operate and Update High Director V2
summary: Current operating and deployment runbook for High Director V2, General Director, GitHub, AWS, Google Workspace, and public documentation.
section: runbooks
doc_type: runbook
status: active
created: 2026-08-06
updated: 2026-12-06
last_verified: 2026-12-06
owner: High Director
order: 60
permalink: /projects/runbooks/high-director-operations-and-deployment/
tags:
  - high-director
  - general-director
  - deployment
  - operations
---

# Operate and Update High Director V2

## Purpose

Use this runbook for normal High Director V2 maintenance, General Director documentation/workflow updates, and approved GitHub/AWS/Google operational changes.

V2 is the primary operational interface. V1 remains fallback/reference only.

## Source of truth

Use these sources in this order:

1. live GitHub/AWS/ChatGPT/Google state for transient facts;
2. `General_Director/README.md` and `General_Director/DIRECTOR.md` for durable architecture and operating rules;
3. source repositories for implementation details;
4. this public site for summaries/navigation;
5. V1 Builder/OpenAPI/build-guide pages for historical/fallback reference only.

## Normal GitHub change flow

1. Inspect the current repository/file state.
2. Create or reuse a focused branch.
3. Apply the minimal change.
4. Open a pull request.
5. Inspect relevant CI/workflow results.
6. Merge after checks pass.
7. Verify the resulting deployment/publication where applicable.

Do not force-push or delete branches/repositories/configuration without explicit instruction.

## Normal AWS operation flow

High Director V2 uses the existing path:

```text
V2 → exact workflow dispatch → GitHub Actions → HighDirectorAwsAdmin → AWS
   → result artifact → authenticated Lambda retrieval → parsed result
```

Operational sequence:

1. Select a typed AWS tool where one exists; otherwise use `aws_execute`.
2. Supply structured inputs to the exact dispatch endpoint.
3. Record the returned `workflow_run_id`.
4. Poll that exact run only.
5. Retrieve the artifact for that run.
6. Return the parsed result to the user.
7. If a call is pending/interrupted, resume from the existing run ID rather than redispatching.

## AWS write rules

- Normal mutations require write confirmation.
- Delete/remove/terminate/destroy-style actions require destructive confirmation.
- Lambda environment updates replace the complete map; obtain the full intended map from an authoritative source and use a current revision ID.
- Prefer reversible changes and existing deployment paths.
- Existing AWS resource names containing `eirepolitic` should not be renamed merely to match GitHub ownership changes.

## Lambda deployment

The S3-backed Lambda deployment path is proven.

Typical flow:

1. identify or create the intended deployment artifact;
2. place the ZIP in the approved S3 location;
3. use the typed Lambda code tool or `aws_execute(lambda.update_function_code)`;
4. wait for update completion;
5. verify the deployed version/configuration;
6. use existing rollback/version safeguards where the repository provides them.

Do not modify a production Lambda merely to test deployment capability. The migration proof used disposable infrastructure.

## S3 body reads

For `s3.get_object`, the operator serializes the streaming body into result JSON:

- maximum 1 MiB returned;
- UTF-8 as text;
- binary as base64;
- oversized payloads marked truncated.

## Google Workspace

Google Workspace is a separate OAuth integration.

- Treat Gmail/Calendar authentication failures independently from GitHub/AWS.
- Preserve connector-specific confirmation requirements for sending email and mutating calendar events.
- Do not publish private email/calendar content or OAuth credentials.

## Public documentation updates

The public site should summarize and link to canonical repository docs rather than duplicate operational detail.

For a public documentation change:

1. inspect the canonical repository source;
2. update the smallest relevant public page(s);
3. preserve existing permalinks where practical;
4. create a focused branch/PR;
5. run documentation validation;
6. merge after validation succeeds;
7. confirm GitHub Pages deployment succeeds.

## V1 maintenance

Use V1 only when fallback/recovery requires it.

Original GPT Builder configuration, custom Action schemas, and the browser-only build guide are historical references. Do not update those as though they define current V2 architecture.

Do not delete/disable V1 without a separate retirement decision.

## Completion criteria

A High Director maintenance task is complete when:

- live state matches the intended change;
- no secrets/private data were exposed;
- applicable CI/workflow checks passed;
- deployment/runtime verification passed where relevant;
- canonical repository documentation is updated if durable architecture/behavior changed;
- the public site is updated only when the change matters to public understanding.

## Related documents

- [High Director V2 & General Director Overview]({{ '/projects/high-director/' | relative_url }})
- [Runtime Architecture]({{ '/projects/high-director/runtime-architecture/' | relative_url }})
- [AWS Operator Capability]({{ '/docs/high-director/aws-operator-capability/' | relative_url }})
- [General_Director repository documentation]({{ '/projects/repositories/general-director/' | relative_url }})
