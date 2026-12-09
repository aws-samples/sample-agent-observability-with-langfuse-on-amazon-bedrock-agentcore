# Third-Party Notices

This repository's own code is licensed under MIT-0 (see [LICENSE](LICENSE)). It adapts
or depends on the third-party components listed below, which remain under their own licenses.
License identifiers and copyright holders are as stated by the upstream projects
(checked 2026-12-08 against the upstream LICENSE files and package registry metadata).

## Adapted in this repository

### Langfuse (self-hosted docker-compose)

- **Used for**: `infra/instance/docker-compose.yml` is adapted from the official Langfuse
  docker-compose file (credential defaults removed, only the origin-verify proxy publishes a port,
  signup disabled; see the header of that file).
- **Upstream**: https://github.com/langfuse/langfuse (file: https://github.com/langfuse/langfuse/blob/main/docker-compose.yml)
- **License**: MIT (MIT Expat) for content outside the `ee/` directories, per
  https://github.com/langfuse/langfuse/blob/main/LICENSE. The adapted compose file is outside `ee/`.
- **Copyright**: Copyright (c) 2023-2026 ClickHouse, Inc.

## Dependencies installed at build time (not vendored in this repository)

### DeepSeek Harness (`deepseek-harness-sdk`, `deepseek-harness-runtime-bin` 0.2.3a3)

- **Used for**: the agent runtime. Declared in `agent/app/dshmarketing/pyproject.toml`
  (pinned in `agent/app/dshmarketing/uv.lock`) and installed into the container image by
  `agent/app/dshmarketing/Dockerfile`. No DeepSeek Harness source is included in this repository.
- **Upstream**: https://github.com/deepseek-ai/deepseek-harness
- **License**: MIT (upstream LICENSE; PyPI `license_expression` for both packages is `MIT`)
- **Copyright**: Copyright (c) 2026 DeepSeek

### LoongSuite DSH plugin (`@loongsuite/dsh-plugin` 0.1.3)

- **Used for**: OpenTelemetry instrumentation of DeepSeek Harness. Declared in
  `agent/app/dshmarketing/dsh/plugin-profile/package.json` (pinned in
  `agent/app/dshmarketing/dsh/plugin-profile/pnpm-lock.yaml`) and installed from npm in the
  `dsh-plugins` build stage of the Dockerfile. The glue plugins in `.../plugin-profile/langfuse-attrs/`
  and `.../plugin-profile/cw-export/` are original code of this repository (MIT-0) that hook into it.
- **Upstream**: https://github.com/loongsuite/dsh-plugin (npm: https://www.npmjs.com/package/@loongsuite/dsh-plugin)
- **License**: Apache-2.0 (npm registry metadata and upstream LICENSE)
- **Copyright**: not stated upstream (no NOTICE file or copyright line; see upstream)
- Its dependency `@loongsuite/otel-util-genai` 0.1.1 (https://github.com/alibaba/loongsuite-js) is also Apache-2.0.

## Other notable runtime dependencies (used, not redistributed)

These are pulled from their public registries at build or deploy time; this repository only
references them by name/tag.

| Component | Where referenced | Upstream | License (as stated upstream) |
|---|---|---|---|
| Langfuse web / worker images (`langfuse/langfuse:3`, `langfuse/langfuse-worker:3`) | `infra/instance/docker-compose.yml` | https://github.com/langfuse/langfuse | MIT outside `ee/` (see above) |
| nginx (`nginx:1.27-alpine`) | `infra/instance/docker-compose.yml` | https://github.com/nginx/nginx | BSD-2-Clause |
| PostgreSQL (`postgres:17`) | `infra/instance/docker-compose.yml` | https://github.com/postgres/postgres | PostgreSQL License |
| ClickHouse (`clickhouse/clickhouse-server`) | `infra/instance/docker-compose.yml` | https://github.com/ClickHouse/ClickHouse | Apache-2.0 |
| Redis (`redis:7.2`, pinned by digest) | `infra/instance/docker-compose.yml` | https://github.com/redis/redis | BSD-3-Clause (7.2 line; 7.4+ is RSALv2 / SSPLv1, so this sample pins 7.2) |
| MinIO (`cgr.dev/chainguard/minio`) | `infra/instance/docker-compose.yml` | https://github.com/minio/minio (image packaging: https://github.com/chainguard-images/images) | MinIO: AGPL-3.0; Chainguard image definitions: Apache-2.0 |
| AWS Distro for OpenTelemetry Python (`aws-opentelemetry-distro` 0.24.0) | `agent/app/dshmarketing/pyproject.toml` | https://github.com/aws-observability/aws-otel-python-instrumentation | Apache-2.0 |
| Amazon Bedrock AgentCore SDK (`bedrock-agentcore`) | `agent/app/dshmarketing/pyproject.toml` | https://github.com/aws/bedrock-agentcore-sdk-python | Apache-2.0 |
| Langfuse Python SDK (`langfuse`) | `agent/app/dshmarketing/pyproject.toml` | https://github.com/langfuse/langfuse-python | MIT |

Full license texts are available at the upstream URLs above.
