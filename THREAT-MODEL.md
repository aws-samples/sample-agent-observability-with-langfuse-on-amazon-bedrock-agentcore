# Threat model (STRIDE)

> **Disclaimer:** This is sample code, for non-production usage. You should work with your security and legal teams to meet your organizational security, regulatory and compliance requirements before deployment. See the [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/).

## Scope

This covers the sample as deployed by `infra/01-deploy-langfuse.sh` (self-hosted Langfuse) and
`agent/01-deploy-agent.sh` (DSH agent on Amazon Bedrock AgentCore Runtime). The host OS, container image supply chain
beyond the pinned plugin set, and the AWS account baseline (CloudTrail, GuardDuty, SCPs) are out of scope. The account
baseline is the deployer's responsibility.

## Architecture and data flow

```
operator browser --HTTPS--> CloudFront (<langfuse-cloudfront-domain>) --VPC origin, X-Origin-Verify--> nginx :3000 --> langfuse-web
                                                                                         (EC2, private subnet, no public IP)
caller (IAM, SigV4) --> AgentCore Runtime (NetworkMode PUBLIC) --> main.py --> dsh (Node) --> bash / file tools
                                │                                    │
                                │ execution role                     ├─ Bedrock InvokeModel (Opus 5.5)
                                └─ GetSecretValue langfuse-demo/api-keys   └─ OTLP traces --> CloudFront --> Langfuse
                                                                     └─ [CW on] SigV4 relay --> X-Ray / CloudWatch
```

| Item | Details |
|---|---|
| Assets | Trace content in Langfuse (ClickHouse/Postgres/MinIO on EC2) and in CloudWatch (runtime log group, `spans` stream): prompts, model output, tool args/results; Langfuse project API keys (`langfuse-demo/api-keys`); Langfuse admin credentials (`langfuse-demo/admin`); origin secret (`langfuse-demo/origin-verify`); execution role credentials; Bedrock spend |
| Trust boundaries | Internet / CloudFront; CloudFront / VPC origin (EC2); caller / AgentCore Runtime (IAM); agent process / its tools (the model decides what bash runs); container / internet (egress) |
| Entry points | Langfuse UI and public API via CloudFront (internet-facing); `InvokeAgentRuntime` (SigV4); content the agent reads: prompt, seed data, anything bash fetches from the internet |

Key facts from the code:
- `agent/app/dshmarketing/main.py` starts DSH with `DSH_PERMISSION_MODE=danger-full-access` (no approval prompts; the
  OS-level DSH sandbox is not used). The bash tool runs arbitrary commands in the container.
- `agent/agent-stack.yaml`: `NetworkMode: PUBLIC` (unrestricted outbound internet). The execution role allows
  `secretsmanager:GetSecretValue` on `langfuse-demo/api-keys`, so any code in the container that can reach the role
  credentials (AgentCore metadata service, the generated `credential_process` profile) can read the Langfuse keys.
  DSH does not pass `DSH_*` env vars (including `DSH_LANGFUSE_OTLP_AUTHORIZATION`) to tool subprocesses, but this
  does not stop a tool from calling Secrets Manager itself.
- Langfuse project API keys (public + secret) are project-scoped: besides OTLP ingestion they authorize the Langfuse
  public API, which can read all traces of the project.
- `DSH_TRACE_CAPTURE_CONTENT` / stack parameter `CaptureContent` default `true`.

## STRIDE table

| ID | STRIDE | Threat | Component | Existing mitigation in this sample | Residual risk | Recommended for production |
|---|---|---|---|---|---|---|
| T1 | Spoofing | Brute force / credential stuffing on the Langfuse login page | CloudFront, langfuse-web | Sign-up disabled (`AUTH_DISABLE_SIGNUP: "true"`, `infra/instance/docker-compose.yml`); single admin user with a random generated password in Secrets Manager (`infra/01-deploy-langfuse.sh`); HTTPS only (`redirect-to-https`) | High: login is internet-facing; no AWS WAF, no rate limiting, no MFA/SSO, no IP restriction | AWS WAF web ACL on the distribution with a rate-based rule and AWS Managed Rules (incl. account takeover prevention); restrict viewers by IP (WAF IP set) or put Langfuse behind private access; Langfuse SSO (OIDC/SAML) with MFA; alert on failed logins |
| T2 | Info disclosure / Spoofing | Langfuse API key leak (public + secret key) gives read of every trace and lets an attacker write fake traces | Secrets Manager `langfuse-demo/api-keys`, agent process, Langfuse public API | Keys generated at deploy time, stored only in Secrets Manager; role can read only this one secret (`agent/agent-stack.yaml` `ReadLangfuseApiKeys`); keys passed only in the dsh child env, never written to files/logs (`agent/app/dshmarketing/plugin_tracing.py`); not visible to tool subprocesses | Medium: key is project-wide (read + write), no automatic rotation, usable from the internet through CloudFront; readable by anything running as the execution role (see T3) | Rotate keys regularly (Secrets Manager rotation or a scheduled job creating a new Langfuse key); separate ingest-only path (in-container OTel Collector or a separate project per environment) so the agent never holds a key that can read traces; WAF/IP restriction on `/api/public/*`; customer managed KMS key with a key policy limiting decrypt |
| T3 | Elevation / Info disclosure | Prompt injection (direct, or indirect via files/web content the agent reads) makes the bash tool, which runs in `danger-full-access` with internet egress, read the Langfuse secret via the role, pull all traces through the Langfuse API, or send workspace files, data or credentials out | DSH bash tool, execution role, `NetworkMode: PUBLIC` | Container is the only sandbox; execution role is least privilege (one model, one secret, own log group; see `agent/README.md`); invoke requires IAM (SigV4); plugin set pinned by version + integrity | High: any successful injection can exfiltrate whatever the role and container can reach; no egress filtering; no input/output guardrails | Remove or restrict the bash tool and use a non-`danger-full-access` permission mode where a workflow allows it; `NetworkMode: VPC` with egress only to the required endpoints (VPC endpoints for Bedrock/Secrets Manager/STS/Logs, Network Firewall or proxy allowlist for Langfuse); move secret access out of the agent process (collector sidecar or separate service holding the key); Amazon Bedrock Guardrails (prompt attack filter, sensitive information filters) on input and output; treat tool output as untrusted |
| T4 | Info disclosure | Sensitive data / PII in traces (prompts, model input messages, tool args/results, file contents) stored in Langfuse and CloudWatch | Langfuse, CloudWatch runtime log group | Capture is a switch: `CaptureContent=false` (`agent/agent-stack.yaml`) -> `DSH_TRACE_CAPTURE_CONTENT=false` keeps structure, timing, model, tokens and tool names only; Langfuse only via CloudFront, EBS encrypted; log group access via IAM | Medium: demo default is `true`; no masking/redaction; Langfuse data retention not configured | `CaptureContent=false` in production or redact before export (Langfuse masking, collector processor); Langfuse data retention; least-privilege access to the log group and Langfuse projects; classify the data the agent handles |
| T5 | Spoofing | Unauthorized caller invokes the agent | AgentCore Runtime | Inbound auth is IAM SigV4 (`bedrock-agentcore:InvokeAgentRuntime`); trust policy restricted by `aws:SourceAccount` / `aws:SourceArn` (`agent/agent-stack.yaml`) | Low: any principal in the account with the action can invoke | Scope `InvokeAgentRuntime` to specific principals/runtime ARN; JWT inbound auth for end users; per-user session ids |
| T6 | Tampering / Spoofing | Direct access to the Langfuse origin, bypassing CloudFront | EC2, security group, nginx | EC2 in a private subnet, no public IP (`infra/langfuse-stack.yaml`); CloudFront VPC origin; SG ingress only from the `com.amazonaws.global.cloudfront.origin-facing` prefix list on port 3000; nginx returns 403 without the `X-Origin-Verify` secret header (`infra/instance/nginx/default.conf.template`); IMDSv2 required, hop limit 1; access via SSM, no SSH | Low: origin secret is static; CloudFront to origin is HTTP inside the VPC | Rotate the origin header secret; TLS to the origin; keep containers patched (images are pinned by digest in this sample; bump them deliberately after testing) |
| T7 | Repudiation | Actions cannot be traced to a user/caller | CloudFront, Langfuse, AgentCore | AgentCore runtime logs and spans in CloudWatch; Langfuse traces per AgentCore session id; CloudFront standard logging to a private, encrypted S3 bucket (`LogBucket`, 90-day expiry); AWS API calls in CloudTrail (account baseline, not created by this sample) | Medium: no WAF logs; single shared Langfuse admin | Add WAF logging; CloudTrail (incl. data events for Secrets Manager reads) with alerts on `GetSecretValue`; individual Langfuse users via SSO |
| T8 | Denial of service / cost | Flood of invocations or long agent loops drive Bedrock token spend and runtime cost; floods of the Langfuse endpoint exhaust the single EC2 | AgentCore Runtime, Bedrock, Langfuse EC2 | IAM-only invoke; `max_tokens=32000` per model call (`main.py`); CloudFront in front of Langfuse | Medium: no per-caller quotas, no budget alarms, single-instance Langfuse | AWS Budgets / cost anomaly alarms; Bedrock and AgentCore quota monitoring; caller-side rate limits; WAF rate rules; scale Langfuse (managed DB/ClickHouse, multiple instances) |
| T9 | Elevation | Execution role or instance role broader than needed | IAM roles | Execution role: one ECR repo, one inference profile + model, one secret, own log group; `*` only for actions without resource-level permissions (`agent/README.md` lists every statement); instance role: secrets under the `langfuse-demo/` prefix + `AmazonSSMManagedInstanceCore` | Low | IAM Access Analyzer policy checks; permission boundary; condition keys (e.g. `aws:SourceVpc` once in VPC mode) |

## Out of scope / assumptions

- Amazon Bedrock (the model provider) and the Amazon Bedrock AgentCore service are trusted (AWS shared responsibility).
- No end-user data is expected in the demo prompts or seed data (`agent/app/dshmarketing/seed/data/`).
