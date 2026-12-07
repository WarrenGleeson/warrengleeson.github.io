---
title: Build Your Own High Director V1 (Legacy Guide)
summary: Historical browser-only guide for building the earlier Custom GPT + Lambda-backed GitHub Action architecture. Preserved for fallback and reference; not the current V2 build model.
section: high-director
doc_type: runbook
status: deprecated
created: 2026-09-07
updated: 2026-12-06
last_verified: 2026-09-07
order: 60
permalink: /docs/high-director/build-your-own/
---

# Build Your Own High Director V1

> **Legacy V1 guide.** This guide preserves the earlier Custom GPT + GPT Builder Action architecture. High Director V2 is now the primary operational interface and `General_Director` is the canonical current operating layer. Do not use this guide to infer the current V2 Site/tool architecture.

## What this guide preserves

This guide walks a complete beginner through creating the earlier High Director-style system from scratch.

The original path is browser-oriented and creates this chain:

```text
You
  |
  v
Custom GPT in ChatGPT
  |
  | HTTPS Action request + X-API-Key
  v
AWS Lambda Function URL
  |
  | GitHub personal access token
  v
GitHub REST API
  |
  v
Your repositories, branches, pull requests, workflows, variables, and secrets
```

The Lambda wrapper keeps the GitHub account owner configured on the backend, so the caller supplies repository name only rather than `owner/repository`.

This architecture remains useful as V1 fallback/recovery material, but it is not the current V2 operating model.

## Current system instead

For the live system, start with:

- [High Director V2 & General Director Overview]({{ '/projects/high-director/' | relative_url }})
- [General_Director repository]({{ '/projects/repositories/general-director/' | relative_url }})
- [High Director V2 Runtime Architecture]({{ '/projects/high-director/runtime-architecture/' | relative_url }})
- [High Director V2 AWS Operator Capability]({{ '/docs/high-director/aws-operator-capability/' | relative_url }})

The current V2 AWS path uses exact workflow dispatch, GitHub Actions, `HighDirectorAwsAdmin`, result artifacts, and authenticated Lambda result retrieval. It no longer depends on the legacy operation-selection workaround documented in the original guide.

## Legacy chapters

The original chapters are preserved at their existing URLs:

1. [Accounts and prerequisites]({{ '/docs/high-director/build-your-own/01-accounts-and-prerequisites/' | relative_url }})
2. [Create and prepare GitHub]({{ '/docs/high-director/build-your-own/02-github-account-and-first-repository/' | relative_url }})
3. [Create the GitHub access token]({{ '/docs/high-director/build-your-own/03-github-token/' | relative_url }})
4. [Create and prepare AWS]({{ '/docs/high-director/build-your-own/04-aws-account-and-safety/' | relative_url }})
5. [Deploy the GitHub wrapper Lambda]({{ '/docs/high-director/build-your-own/05-deploy-lambda/' | relative_url }})
6. [Create and test the Lambda Function URL]({{ '/docs/high-director/build-your-own/06-function-url-and-api-key/' | relative_url }})
7. [Create or configure the GPT]({{ '/docs/high-director/build-your-own/07-create-and-configure-gpt/' | relative_url }})
8. [Add the GitHub Action]({{ '/docs/high-director/build-your-own/08-add-github-action/' | relative_url }})
9. [End-to-end testing]({{ '/docs/high-director/build-your-own/09-end-to-end-testing/' | relative_url }})
10. [Daily use and safe operating habits]({{ '/docs/high-director/build-your-own/10-daily-operation/' | relative_url }})
11. [Troubleshooting]({{ '/docs/high-director/build-your-own/11-troubleshooting/' | relative_url }})
12. [Maintenance and credential rotation]({{ '/docs/high-director/build-your-own/12-maintenance/' | relative_url }})

Historical addenda:

- [Google Workspace]({{ '/docs/high-director/build-your-own/addendum-google-workspace/' | relative_url }})
- [Additional AWS capabilities]({{ '/docs/high-director/build-your-own/addendum-additional-aws-capabilities/' | relative_url }})

## Historical caveats

The child chapters were written against the V1 product/UI and architecture available in September 2026. Their click paths, product eligibility language, GPT Builder behavior, OpenAPI assumptions, and security model should therefore be treated as historical unless independently re-verified.

In particular:

- the current production system is V2, not a newly built Custom GPT Action stack;
- the current AWS path accepts structured inputs and returns exact workflow-run correlation;
- current AWS capability includes typed reads/writes plus `aws_execute`;
- the current reusable operating model lives in `General_Director`.

## Secret-handling rule

The original guide creates values that act like passwords, including GitHub credentials, API keys, AWS credentials, and optional Google OAuth credentials.

Never paste secret values into public documentation, GitHub files, screenshots, issues, or troubleshooting chats.

## Historical source references

The original V1 architecture is preserved in:

- [High Director V1 GPT Configuration]({{ '/projects/high-director/gpt-configuration/' | relative_url }})
- [V1 GitHub Action OpenAPI Schema]({{ '/projects/high-director/github-action-openapi-schema/' | relative_url }})
- [V1 GitHub Wrapper Lambda]({{ '/projects/high-director/github-wrapper-lambda/' | relative_url }})
- [V1 GitHub Wrapper Live AWS Configuration]({{ '/projects/high-director/github-wrapper-live-aws-configuration/' | relative_url }})

Use those pages only for historical/fallback work. Current architecture is documented under the V2 & General Director pages linked above.
