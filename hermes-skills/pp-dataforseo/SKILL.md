---
name: pp-dataforseo
description: Use the local Printing Press-generated DataForSEO API CLI/MCP for SERP, Keywords Data, DataForSEO Labs, Backlinks, Domain Analytics, Business Data, Content Analysis, Merchant, App Data, On-Page, and AI Optimization endpoints.
version: 1.0.0
author: Hermes CLI specialist
metadata:
  hermes:
    tags: [cli, printing-press, dataforseo, seo, serp, keywords, mcp]
  openclaw:
    requires:
      bins:
        - dataforseo-pp-cli
        - dataforseo-pp-mcp
---

# DataForSEO — Printing Press CLI

Use this skill when an agent needs deterministic command-line access to DataForSEO API v3 instead of hand-written HTTP calls or browser work.

## Local install

- Project: `/home/pimmetje/.hermes/profiles/cli/workspace/projects/dataforseo-cli/generated`
- Source OpenAPI spec: `/home/pimmetje/.hermes/profiles/cli/workspace/projects/dataforseo-cli/spec/openapi_specification.yaml`
- CLI binary: `/home/pimmetje/.local/bin/dataforseo-pp-cli`
- MCP binary: `/home/pimmetje/.local/bin/dataforseo-pp-mcp`
- MCP bundle: `/home/pimmetje/.hermes/profiles/cli/workspace/projects/dataforseo-cli/generated/build/dataforseo-pp-mcp-linux-amd64.mcpb`

Verify before use:

```bash
dataforseo-pp-cli --version
dataforseo-pp-cli doctor --json --no-input --no-color --yes
```

## Authentication

DataForSEO uses HTTP Basic auth. Do **not** paste or print secrets in chat/logs.

Set credentials in the environment for the current shell/session:

```bash
export DATAFORSEO_DOCUMENTATION_USERNAME='<dataforseo_login_or_api_username>'
export DATAFORSEO_DOCUMENTATION_PASSWORD='<dataforseo_password_or_api_password>'
```

Then verify:

```bash
dataforseo-pp-cli auth status --json --no-input --no-color --yes
dataforseo-pp-cli appendix user-data --agent
```

If credentials are absent, `doctor` should still report API reachability but `auth: not configured`.

## Agent defaults

Add `--agent` to commands for JSON, compact output, non-interactive mode, no color, and confirmation-safe scripting:

```bash
dataforseo-pp-cli <resource> <operation> --agent
```

Use `--dry-run` before unfamiliar commands, especially POST/task creation endpoints that can consume DataForSEO credits:

```bash
dataforseo-pp-cli appendix status --dry-run --agent
dataforseo-pp-cli serp google-organic-task-post --dry-run --agent --stdin < request.json
```

## Discovery commands

The API surface is large (554 endpoints across 12 generated resources). Discover commands at runtime:

```bash
dataforseo-pp-cli --help
dataforseo-pp-cli which 'google serp organic task' --json --no-input --no-color --yes
dataforseo-pp-cli serp --help
dataforseo-pp-cli keywords-data --help
dataforseo-pp-cli backlinks --help
```

Top-level resources include:

- `serp`
- `keywords-data`
- `dataforseo-labs`
- `backlinks`
- `domain-analytics`
- `business-data`
- `content-analysis`
- `merchant`
- `app-data`
- `on-page`
- `ai-optimization`
- `appendix`

## Common safe/read-only examples

```bash
# API status, no credentials needed for dry-run preview
dataforseo-pp-cli appendix status --dry-run --agent

# Account usage and spending; requires credentials
dataforseo-pp-cli appendix user-data --agent

# Find exact command for a desired endpoint/capability
dataforseo-pp-cli which 'google ads search volume live' --json --no-input --no-color --yes
```

## Request bodies

Generated POST endpoints accept JSON on stdin with `--stdin`. Prefer files for repeatability and review them before running paid endpoints:

```bash
cat request.json | dataforseo-pp-cli keywords-data google-ads-search-volume-live --stdin --dry-run --agent
cat request.json | dataforseo-pp-cli keywords-data google-ads-search-volume-live --stdin --agent
```

## Safety boundaries

- Treat task-post/live endpoints as potentially paid API calls.
- Always use `--dry-run` first when constructing request bodies.
- Do not run broad batch jobs unless the user has explicitly approved spend/scope.
- Do not store credentials in repo files; use environment variables or a private config file only.

## Verification performed at creation

- `cli-hub search dataforseo` → no existing CLI found.
- `printing-press catalog search dataforseo` → no catalog entry found.
- Official spec discovered at `https://github.com/dataforseo/OpenApiDocumentation`.
- Generated with CLI Printing Press 4.5.2 from the official OpenAPI YAML.
- `go test ./...` passed.
- `dataforseo-pp-cli --version` returned `1.0.0`.
- `dataforseo-pp-cli --help` worked and listed 12 resource groups.
- `dataforseo-pp-cli doctor --json --no-input --no-color --yes` worked; API reachable, auth not configured.
- `dataforseo-pp-cli appendix status --dry-run --agent` printed `GET https://api.dataforseo.com/v3/appendix/status` without sending a request.
