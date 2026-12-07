---
title: High Director V2 Capability and Component Inventory
summary: Current inventory of High Director V2 capabilities, General Director components, execution paths, verification status, and remaining optional expansion areas.
section: high-director
doc_type: agent
status: active
created: 2026-08-06
updated: 2026-12-06
last_verified: 2026-12-06
order: 17
permalink: /projects/high-director/capability-component-inventory/
---

# High Director V2 Capability and Component Inventory

## Purpose

This page summarizes the current callable capability surface and the major components supporting High Director V2. Durable implementation details and cutover evidence remain canonical in `General_Director` and the relevant source repositories.

## Capability inventory

| Capability | Status | Current implementation |
|---|---|---|
| Repository/file/branch/PR/workflow GitHub operations | Live-proven | Existing AWS Lambda-backed GitHub integration; 28 migrated GitHub tools retained in V2 |
| GitHub owner scoping | Active | Owner configured in backend; callers pass repository name only |
| GitHub workflow dispatch with exact run correlation | Live-proven | Authenticated `/director/workflows/{repo}/{workflow_id}/dispatch` endpoint returns the exact `workflow_run_id` |
| Workflow artifact retrieval | Live-proven | Authenticated Lambda endpoint returns parsed result JSON for the matching GitHub Actions artifact |
| AWS inventory and STS identity | Live-proven | GitHub Actions → STS AssumeRole → `HighDirectorAwsAdmin` |
| Lambda reads | Live-proven | Function/configuration inspection through typed AWS tools |
| Lambda configuration writes | Live-proven | Typed operation supports description, memory, timeout, revision ID, and complete environment replacement |
| Lambda code deployment | Live-proven | S3-backed `update_function_code` path tested end-to-end using disposable infrastructure |
| IAM inspection | Available | Role and attached-policy inspection tools |
| DynamoDB inspection and writes | Live-proven | Typed reads/writes plus `aws_execute` fallback |
| EventBridge Scheduler inspection/writes | Typed capability published | Typed create/update/delete wrappers; read path live-proven; mutations mock-tested during cutover |
| EventBridge rule/target writes | Live-proven | Rule mutation tested using disposable resources |
| CloudWatch log filtering | Live-proven | Bounded filter-log-events path |
| S3 bucket/object operations | Live-proven | Bucket listing, object writes/deletes, and bounded object-body reads |
| Broad AWS operations | Active | `aws_execute` uses boto3 under the existing `HighDirectorAwsAdmin` role for services/actions not yet wrapped |
| Gmail/Calendar operations | Separate integration | Google Workspace OAuth integration; authentication state is independent from GitHub/AWS |
| Repository standards/documentation governance | Active | `General_Director/director-pack/` and Repository Standard V1 |

## Current typed AWS write surface

### Lambda

- `aws_update_lambda_configuration`
- `aws_update_lambda_code`
- `aws_update_lambda_code_from_s3`
- `aws_publish_lambda_version`
- `aws_update_lambda_alias`

### DynamoDB

- `aws_put_dynamodb_item`
- `aws_update_dynamodb_item`
- `aws_delete_dynamodb_item`
- `aws_batch_write_dynamodb_items`
- `aws_update_dynamodb_table`

### EventBridge Scheduler

- `aws_create_scheduler_schedule`
- `aws_update_scheduler_schedule`
- `aws_delete_scheduler_schedule`

### EventBridge

- `aws_put_eventbridge_rule`
- `aws_put_eventbridge_targets`
- `aws_remove_eventbridge_targets`
- `aws_delete_eventbridge_rule`
- `aws_enable_eventbridge_rule`
- `aws_disable_eventbridge_rule`

### S3

- `aws_put_s3_object`
- `aws_copy_s3_object`
- `aws_delete_s3_object`

`aws_execute` remains available for broader boto3 operations.

## Core component inventory

| Component | Current status | Canonical source |
|---|---|---|
| High Director V2 Site/Plugin | Primary operational interface | Current owner-only Site state plus `General_Director` adapter/cutover docs |
| General Director Core | Active/canonical | `General_Director/core/` |
| Reusable workflows | Active/canonical | `General_Director/workflows/` |
| Repository Standard V1 | Active | `General_Director/director-pack/` |
| ChatGPT adapter/capability maps | Active | `General_Director/adapters/chatgpt/` |
| GitHub wrapper Lambda | Active shared backend | Existing Lambda wrapper source/runtime plus V2 helper routes |
| Exact workflow dispatch helper | Active/live-proven | `General_Director/execution_plane/workflow_dispatcher.py` and shared Lambda deployment |
| Artifact retrieval helper | Active/live-proven | `General_Director/execution_plane/artifact_reader.py` and shared Lambda deployment |
| AWS operator | Active/live-proven | `eirepolitic-data-pipeline/scripts/high_director_aws_operator.py` |
| AWS operator workflow | Active/live-proven | `eirepolitic-data-pipeline/.github/workflows/high_director_aws_operator.yml` |
| `HighDirectorAwsAdmin` | Active | Existing AWS role assumed by GitHub Actions |
| Google Workspace integration | Separate integration | Google OAuth/Gmail/Calendar connector state |
| Public documentation site | Summary/presentation layer | `warrengleeson.github.io` |
| V1 Custom GPT configuration | Historical/fallback | Retained V1 documentation and original Builder records |

## Proven AWS execution path

```text
High Director V2
  → authenticated exact workflow dispatch
  → exact workflow_run_id
  → GitHub Actions
  → STS AssumeRole
  → HighDirectorAwsAdmin
  → AWS APIs
  → result artifact
  → authenticated Lambda artifact retrieval
  → parsed JSON returned to chat
```

The old "find the single new run" workaround is retired. The Site polls only the exact run returned by dispatch and can resume a pending call by run ID without dispatching again.

## Live validation summary

The V2 cutover record includes successful live validation for:

- AWS inventory;
- Lambda inspection;
- DynamoDB inspection;
- Scheduler inspection;
- CloudWatch log filtering;
- S3 bucket listing;
- typed Lambda configuration write;
- DynamoDB disposable write/read/cleanup;
- EventBridge disposable create/read/delete;
- S3 disposable write/metadata/delete;
- bounded S3 object-body read;
- S3-backed Lambda code deployment on a disposable function.

Canonical run IDs and validation details are maintained in `General_Director/migration/HIGH-DIRECTOR-V2-CUTOVER-2026-12-06.md`.

## Important operational boundaries

- V2 is primary; V1 remains fallback/reference and is not deleted or disabled.
- The existing AWS path should be reused rather than creating a second auth architecture.
- Lambda environment updates replace the complete environment map; use a current revision ID and an authoritative full map.
- Generic `aws_execute` writes require write confirmation; destructive delete/remove/terminate-style actions require additional destructive confirmation.
- Google Workspace authentication is separate and should not block unrelated GitHub/AWS work.
- Existing AWS resource names containing `eirepolitic` remain intentionally unchanged after GitHub ownership migration.

## Remaining capability expansion

The migration is complete. Remaining gaps are optional typed wrappers or richer workflows for services such as:

- EC2;
- IAM writes;
- CloudFormation mutations;
- CloudWatch configuration;
- Secrets Manager;
- other AWS services already reachable through `aws_execute` when role/API support permits.

These are enhancements, not cutover blockers.

## Historical V1 material

The original GPT Builder Action schemas, original GPT configuration snapshot, early Lambda wrapper notes, and browser-only build guide remain useful for fallback/recovery and architectural history. They should be read as V1 records, not as the current callable V2 contract.
