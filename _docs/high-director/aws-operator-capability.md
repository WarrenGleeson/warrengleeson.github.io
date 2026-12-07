---
title: High Director V2 AWS Operator Capability
summary: Current AWS operating path for High Director V2 using exact GitHub Actions dispatch, HighDirectorAwsAdmin, result artifacts, and authenticated Lambda retrieval.
section: high-director
doc_type: agent
status: active
created: 2026-09-26
updated: 2026-12-06
last_verified: 2026-12-06
owner: High Director
order: 18
permalink: /docs/high-director/aws-operator-capability/
source_of_truth:
  - General_Director/migration/HIGH-DIRECTOR-V2-CUTOVER-2026-12-06.md
  - eirepolitic-data-pipeline/scripts/high_director_aws_operator.py
  - eirepolitic-data-pipeline/.github/workflows/high_director_aws_operator.yml
---

# High Director V2 AWS Operator Capability

High Director V2 has broad AWS operational capability through the existing GitHub Actions → `HighDirectorAwsAdmin` path.

This is the current AWS execution architecture. The earlier repository-variable workaround used before exact workflow-run correlation is historical and should not be used as the normal V2 path.

## Runtime path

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
  → parsed result returned to ChatGPT
```

The Site polls only the exact run ID returned by dispatch. Pending operations can resume from that run ID without redispatching.

## Authentication and role model

GitHub Actions uses the existing AWS credential path and assumes:

`HighDirectorAwsAdmin`

The role carries broad AWS administrative authority through the existing account configuration. AWS work is performed using temporary STS credentials after role assumption.

No second AWS authentication architecture was introduced during the V2 migration.

## Operator implementation

Canonical operator implementation:

`eirepolitic-data-pipeline/scripts/high_director_aws_operator.py`

Canonical workflow:

`eirepolitic-data-pipeline/.github/workflows/high_director_aws_operator.yml`

The workflow accepts structured inputs, runs the selected operation under `HighDirectorAwsAdmin`, writes a structured JSON result, and uploads that result as a GitHub Actions artifact.

The authenticated Lambda helper then retrieves and parses the matching artifact for the exact run.

## Current read capability

Live-proven V2 read paths include:

- AWS inventory and STS caller identity;
- Lambda function/configuration inspection;
- IAM role and attached-policy inspection;
- DynamoDB table inspection;
- EventBridge Scheduler inspection;
- EventBridge rule inspection;
- CloudWatch log filtering;
- S3 bucket listing;
- S3 object-body retrieval through bounded streaming serialization.

## Current write capability

High Director V2 exposes typed wrappers for common write operations in:

- Lambda;
- DynamoDB;
- EventBridge Scheduler;
- EventBridge;
- S3.

The generic `aws_execute` operation remains available for broader boto3 operations that do not yet have a dedicated typed wrapper.

### Lambda

Typed configuration updates support:

- description;
- memory size;
- timeout;
- revision ID;
- complete environment replacement.

Environment replacement follows AWS semantics: the complete environment map is replaced. A current revision ID is required for typed environment replacement.

Lambda code deployment supports staged S3 ZIPs and ECR image paths through the existing AWS API surface. S3-backed code deployment has been live-proven on disposable infrastructure.

## Confirmation model

The operator distinguishes normal writes from destructive writes.

- Read-like operations do not require write confirmation.
- Mutating operations require write confirmation.
- Delete/remove/terminate/destroy-style operations require additional destructive confirmation.

These gates are application/workflow controls layered on top of the broad IAM authority of `HighDirectorAwsAdmin`.

## Live validation

The V2 cutover included successful live validation for:

- inventory and service inspection;
- typed Lambda configuration write;
- disposable DynamoDB write/read/cleanup;
- disposable EventBridge rule create/read/delete;
- disposable S3 write/read/delete;
- bounded S3 streaming-body read;
- S3-backed Lambda code deployment on a disposable Lambda.

Canonical run IDs and detailed results are recorded in:

`General_Director/migration/HIGH-DIRECTOR-V2-CUTOVER-2026-12-06.md`

## Legacy behavior no longer current

Earlier documentation described `HIGH_DIRECTOR_AWS_OPERATION` as the programmatic selector because the then-available workflow-dispatch interface could not pass structured inputs or return the exact run ID.

That limitation is no longer current. High Director V2 uses structured workflow inputs and exact run correlation.

The repository variable may remain for historical workflows, but it is not the current V2 orchestration contract.

## Scope and expansion

`aws_execute` means the operational authority is broader than the currently published typed wrappers, subject to boto3/API support, the assumed role, account-level controls, and confirmation rules.

Additional typed wrappers for EC2, IAM writes, CloudFormation, CloudWatch configuration, Secrets Manager, or other services are optional capability expansion rather than migration blockers.

## Historical V1 relationship

The original High Director V1 Custom GPT record documented GitHub and Google Workspace Actions. That historical record remains useful as fallback/reference material.

AWS capability was added later through GitHub Actions and evolved into the current exact-run V2 operator path. Documentation should not reinterpret the original V1 Builder configuration as though it contained the current V2 AWS tool surface.

## Related documents

- [High Director V2 & General Director Overview]({{ '/projects/high-director/' | relative_url }})
- [Capability and Component Inventory]({{ '/projects/high-director/capability-component-inventory/' | relative_url }})
- [General_Director repository documentation]({{ '/projects/repositories/general-director/' | relative_url }})
