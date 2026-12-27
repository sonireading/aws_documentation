# AIP-C01 — Exam Facts and Limits Register

> **Purpose:** A cross-chapter reference for technical facts that are easy to miss in high-level summaries: exact limits, durations, defaults, quotas, isolation boundaries, supported integrations, and pricing dimensions.
>
> **Source policy:** AWS official service documentation and the current AWS Certified Generative AI Developer – Professional exam guide are the sources of truth. A fact is not “verified” merely because it appears in a study note, blog summary, or AI-generated explanation.
>
> **Last reviewed:** 2026-12-24  
> **Review cadence:** Recheck before exam preparation milestones and whenever AWS documentation or service behavior changes.

## 1. Verification status

Use one of these labels for every important technical fact:

- **Verified** — checked against the current relevant AWS official documentation. Include the source URL and date checked.
- **Needs verification** — identified as important, but not yet checked against the official source.
- **Exam emphasis** — a concept or distinction likely to matter in scenario-based questions; this label does not imply a numeric or implementation detail has been verified.
- **Changed / recheck** — previously verified, but service documentation or behavior may have changed.

For limits, record the scope and conditions. For example, distinguish a per-request timeout from a per-session duration, a configurable value from a fixed maximum, and a regional quota from a global service property.

## 2. AgentCore facts and limits

**Source checked:** [Amazon Bedrock AgentCore Developer Guide (PDF)](https://docs.aws.amazon.com/pdfs/bedrock-agentcore/latest/devguide/bedrock-agentcore-dg.pdf). Reviewed 2026-12-24. Page numbers below refer to the supplied PDF edition. Recheck the live guide before production use or exam day.

| Capability | Verified fact | Scope / conditions | Status |
|---|---|---|---|
| Runtime | Each session runs in a dedicated microVM with isolated CPU, memory, and filesystem; after completion the microVM is terminated and memory sanitized. | Session execution boundary; does not replace tenant authorization. PDF p. 655. | **Verified** |
| Runtime | Session-to-user mapping is not enforced by platform V1 or Instances; backend must bind users to session IDs. Platform V2 microVM sessions created with user identity are pinned to that user. | Platform version and compute-type dependent. PDF p. 655. | **Verified** |
| Runtime | Default idle session timeout is 900 seconds (15 minutes). | Configurable with `idleRuntimeSessionTimeout`. PDF pp. 482–485. | **Verified** |
| Runtime | Default microVM max lifetime is 28,800 seconds (8 hours). | Configurable with `maxLifetime`; microVM is terminated regardless of activity. PDF pp. 483–491. | **Verified** |
| Runtime | MicroVM lifecycle configuration values range from 60 to 28,800 seconds. | Idle timeout must be <= maxLifetime. PDF pp. 483–489. | **Verified** |
| Runtime | Instances compute type can support lifecycle values up to 1,209,600 seconds (14 days). | Subject to capacity-provider lifecycle configuration. PDF pp. 483–484, 4,457–4,458. | **Verified** |
| Runtime | Same session header provides microVM stickiness; absent consistent session ID, a request may be routed to a new microVM. | Header depends on protocol; MCP uses `Mcp-Session-Id`. PDF p. 481. | **Verified** |
| Runtime | Existing microVM sessions can continue using the code artifact deployed when they were created. | New code applies to newly provisioned sessions after old sessions terminate. PDF p. 490. | **Verified** |
| Runtime | Maximum session storage size is 1 GB. | Per session; see the session storage limits table. PDF p. 4,459. | **Verified** |
| Gateway | Gateway workflow supports OpenAPI specs for REST APIs and JSON schemas for Lambda functions; it exposes targets through an MCP endpoint. | Inbound and outbound authorization are separate controls. PDF pp. 1,173–1,174. | **Verified** |
| Gateway | OpenAPI 3.0 and 3.1 supported; Swagger 2.0 unsupported. Each exposed operation needs `operationId`. | `application/json` fully supported; complex schema features such as oneOf/anyOf/allOf unsupported. PDF pp. 950–951. | **Verified** |
| Gateway | Outbound SigV4 requires a target service that natively verifies SigV4. | API Gateway, Lambda Function URLs, and AgentCore Gateway are listed as compatible examples; ALB/direct EC2 are not. PDF pp. 954–955. | **Verified** |
| Gateway | HTTP passthrough target protocol types include MCP, A2A, INFERENCE, and CUSTOM. | Passthrough does not translate protocols; schema requirements vary. PDF pp. 1,092–1,093. | **Verified** |
| Identity | OBO token exchange can propagate both caller and agent identity to downstream services. | Supports RFC 8693 token exchange and RFC 7523 JWT authorization grant patterns depending on IdP. PDF pp. 1,617–1,621. | **Verified** |
| Identity | Credential-provider access should be scoped to workload identity and provider ARNs. | Successful provider invocation does not guarantee an OAuth user token exists before user authorization. PDF pp. 1,666–1,668. | **Verified** |
| Memory | Built-in strategy families include semantic, user preference, summary, and episodic. | Built-in, built-in-with-overrides, and self-managed strategy models have different ownership/customization. PDF pp. 699–706, 740–741. | **Verified** |
| Memory | Long-term records do not expire by default; TTL minimum is 31 days. | TTL changes affect newly generated records; expiration deletion is asynchronous and can take a few days. PDF pp. 814–816. | **Verified** |
| Memory | TTL configuration/removal requires `bedrock-agentcore:UpdateMemoryRecordExpirySpecification`. | Additional permission beyond the base create/update/batch action. PDF p. 816. | **Verified** |
| Policy | Policy in AgentCore uses Cedar and supports Dogwood extensions for temporal and guardrail-derived conditions. | Policies are associated with Gateway policy engines. PDF pp. 2,464–2,478. | **Verified** |
| Policy | Gateway policy-engine modes are `LOG_ONLY` and `ENFORCE`. | LOG_ONLY evaluates/logs without enforcing; ENFORCE allows/denies MCP tool calls. PDF pp. 2,663–2,665. | **Verified** |
| Policy | Tool listing does not guarantee a subsequent invocation is authorized. | Actual tool call is separately evaluated using full input context. PDF pp. 2,664–2,665. | **Verified** |
| Policy | Active policies use default-deny and forbid-wins semantics. | Per-policy LOG_ONLY can test without affecting the enforced decision. PDF pp. 2,634–2,635. | **Verified** |
| Evaluations | Built-in evaluators are preconfigured and not modifiable; third-party evaluators include DeepEval and AutoEval; custom evaluators can be LLM-judge or Lambda code-based. | Evaluator types and providers are distinct. PDF pp. 2,761–2,762, 2,918–2,919. | **Verified** |
| Evaluations | Evaluation types include online, on-demand, and batch. | Online evaluation supports session sampling and conditional filtering. PDF pp. 2,762 onward. | **Verified** |
| Browser | Proxy is browser-level and set at session start; HTTP/HTTPS supported, SOCKS4/SOCKS5 unsupported. Proxy use does not guarantee all traffic passes through it. | Runtime connection errors surface during use; changing proxy requires a new session. PDF pp. 2,230–2,231. | **Verified** |
| Browser | Up to 500 active sessions per Browser tool; session-data TTL is 30 days. | Fundamentals section scope is one Browser tool; do not confuse with account-level Service Quotas. PDF pp. 2,162–2,163. | **Verified — scope-qualified** |
| Runtime Instances | Supports PUBLIC or VPC networking; session maximum lifetime up to 14 days. At expiry, EC2 instance stops while persistent volumes remain and can be reattached when the same session ID is invoked again. | Separate from microVM Runtime lifecycle. PDF pp. 201–204. | **Verified** |
| Runtime Instances | Customer-account EC2 quotas also apply; infrastructure role can be scoped to VPCs, subnets, and instance types. | Capacity-provider/Instances compute runs on EC2 in the customer account. PDF pp. 204, 4,455. | **Verified** |
| Runtime VPC (harness example) | Private image pull requires ECR API and ECR DKR interface endpoints plus S3 gateway endpoint; Bedrock inference requires Bedrock Runtime interface endpoint. | Missing endpoints can cause session-start image-pull timeouts. PDF pp. 152–153. This is the harness VPC example, not a universal Runtime endpoint list. | **Verified — scope-qualified** |
| Runtime deployment | Native dependencies must match the selected CPU architecture; packaging guidance differs for ARM64 and x86_64. | Incorrect architecture can fail deployment/package compatibility checks. PDF pp. 400–560. | **Verified** |
| Code Interpreter | Inline file upload up to 100 MB; terminal upload to S3 up to 5 GB. | Different upload paths; do not treat 5 GB as inline payload limit. PDF pp. 2,062–2,063. | **Verified** |
| Code Interpreter | Includes internet access and pre-installed Python/Node.js libraries; some utilities are not pre-installed and may need installation in-session. | Review network mode and egress controls for untrusted workloads. PDF pp. 2,062–2,063, 2,078. | **Verified — general capability** |
| Browser | Managed enterprise policies apply to every session created with a custom Browser and cannot be overridden; recommended policies apply only to the session where configured. | Policy JSON is stored in same-Region S3 bucket. PDF pp. 2,231–2,236. | **Verified** |
| Browser | Custom root CA certificates can be loaded from Secrets Manager into Browser session trust store. | Supports private CA/TLS-interception trust; does not enforce proxy routing. PDF pp. 2,237–2,239. | **Verified** |
| Browser | Web Bot Auth supports Cloudflare and HUMAN Security bot-control vendors in the reviewed guide. | Website/domain owner retains control and may still block/rate-limit traffic. PDF pp. 2,246–2,249. | **Verified** |
| Code Interpreter | Supported language/runtime pairs: Python/python; JavaScript/nodejs or deno; TypeScript/nodejs or deno. | Node.js uses CommonJS for JavaScript and ECMAScript modules for TypeScript. PDF p. 2,114. | **Verified** |
| Code Interpreter | Multiple sessions can be active per interpreter; each session has separate state/environment. Session data TTL is 30 days. | Retention of session data is distinct from active session timeout. PDF pp. 2,113–2,114. | **Verified** |
| Code Interpreter | No managed session-storage option; documented persistent file options are S3 Files and EFS access points. | S3 Files/EFS mount workflow requires VPC network mode; configure IAM, subnets, security groups, and mount targets. PDF pp. 2,114–2,125. | **Verified** |
| Identity | Inbound JWT authorizer is IdP-agnostic for OAuth 2.0-compatible providers and uses OIDC/OAuth discovery metadata and public keys. | Supports audience, client, scope, and required custom-claim validation. PDF pp. 1,609–1,611. | **Verified** |
| Identity | Shared-issuer OIDC providers require an organization/tenant-identifying claim rule where applicable. | Example providers include GitHub Actions and GitLab; issuer alone may not distinguish tenants. PDF pp. 1,610–1,611. | **Verified** |
| Memory | Raw event retention can be configured up to 365 days. | Getting-started walkthrough selects 30 days as its default; do not generalize that example to a universal service default. Existing events retain their original expiry after changes. PDF pp. 776, 783. | **Verified** |
| Memory | Self-managed strategy triggers can use message count, idle timeout, or token count; batch writes can set request-level record TTL. | TTL change requires bedrock-agentcore:UpdateMemoryRecordExpirySpecification. PDF pp. 741, 748–749. | **Verified** |
| Observability | Supported application logs can be delivered to CloudWatch Logs, S3, or Data Firehose; tracing is configured per resource and emits spans to CloudWatch Logs. | Resource-specific or shared span log-group destination depends on configuration. PDF pp. 2,310–2,316. | **Verified** |
| Observability | Browser and Code Interpreter built-in metrics are batched at one-minute intervals; resource-usage logs can provide one-second CPU/memory data. | Usage-log destinations include CloudWatch Logs, S3, or Firehose when configured. PDF pp. 2,350–2,356. | **Verified** |
| Observability | Identity usage metrics use AWS/Usage; authorization/resource-access metrics use AWS/Bedrock-AgentCore. | Identity spans/logs require observability to be enabled. PDF pp. 2,358–2,363. | **Verified** |
| Observability | CloudWatch metric retention follows standard CloudWatch policies; log retention is controlled by the configured CloudWatch Logs retention policy. | No single AgentCore-specific fixed retention period should be assumed. PDF pp. 2,353–2,356. | **Verified** |
| Browser | Network isolation/destination controls and detailed failure behavior | Core session, hardware, disk, stream, profile, proxy, and API-rate quotas extracted. | **Needs focused verification** |
| Code Interpreter | Supported runtimes/packages, network access, and detailed execution isolation behavior | Core session, hardware, disk, payload, timeout, and API-rate quotas extracted. | **Needs focused verification** |
| Runtime | Networking modes, deployment behavior, and full compute-type cost model | Core invocation, streaming, concurrency, and throttling limits extracted. | **Needs focused verification** |
| Gateway | Pricing and target-specific behavior | Core resource, payload, timeout, and tool-call quotas extracted. | **Needs focused verification** |
| Identity | Full provider support matrix, token TTLs, rate quotas, and credential-provider quotas | Some patterns verified; complete matrix and quotas remain to be extracted. | **Needs focused verification** |
| Memory | Complete quotas, retrieval limits, record limits, and pricing | Strategy and TTL behavior verified; complete limits not yet extracted. | **Needs focused verification** |
| Runtime | Synchronous request timeout 15 minutes; request/response payload 100 MB; streaming chunk 10 MB; streaming connection 60 minutes. | Runtime invocation limits; not session lifetime. PDF p. 4,451. | **Verified** |
| Runtime | Asynchronous job maximum is 8 hours on microVMs and 14 days on Instances. | Compute-type dependent; Instances duration is bounded by Runtime maxLifetime. PDF pp. 4,451–4,452. | **Verified** |
| Runtime | Platform V2 concurrent connections per session: 150 plus 50 per vCPU. | Includes requests, WebSockets, and SSE; resource configuration affects effective ceiling. PDF p. 4,452. | **Verified** |
| Runtime | Data-plane request rate 1,000 TPS/account; new session creation 25 TPS/account. | Shared quotas across applicable APIs/endpoints; both adjustable. PDF pp. 4,453–4,455. | **Verified** |
| Gateway | 1,000 Gateways/account; 100 targets/Gateway; 1,000 tools/target; 15-minute invocation timeout. | Schema limits: 1 MB inline and 10 MB S3; tool invocation payload 6 MB. PDF pp. 4,472–4,474. | **Verified** |
| Gateway | Tool-call/tool-list rate 2,000 TPS per Gateway and account; 10,000 concurrent connections per Gateway and account. | Search-based tool-call rate is 25/minute. Distinguish invocation quotas from management API rates. PDF pp. 4,473–4,474. | **Verified** |
| Browser | 1,000 concurrent active sessions/account; 1 vCPU/4 GB/session; 8-hour asynchronous command duration; 10 GB disk/session. | Browser quotas and invocation limits; support ticket for session quota increase. PDF pp. 4,475–4,477. | **Verified** |
| Browser | One automation stream and one live-view stream per session; 10 extensions/session; 50 MB profile size. | Profile size is cookies + localStorage; proxy/domain-pattern limits also documented. PDF pp. 4,476–4,477. | **Verified** |
| Code Interpreter | 1,000 concurrent sessions/account; 2 vCPU/8 GB/session; 15-minute synchronous timeout; 100 MB payload; 8-hour async command; 10 GB disk/session. | Code Interpreter quota and invocation limits. PDF pp. 4,479–4,480. | **Verified** |
| Code Interpreter | Create/Delete APIs 5 TPS; Get/List/Start/Get-session/Stop/Invoke APIs 30 TPS. | Per account; adjustable. PDF p. 4,480. | **Verified** |
| Observability | Built-in metrics cover Runtime, Memory, Gateway, built-in tools, and Identity; custom Runtime metrics require ADOT instrumentation. | CloudWatch/AgentCore observability; PDF pp. 2,297 onward. | **Verified** |
| Observability | Transaction Search is required for span/trace search; availability can take about 10 minutes after enabling. | AgentCore CLI can enable it during deployment. PDF pp. 2,288–2,289. | **Verified** |
| Observability | Observability tab has no separate charge, but span ingestion/copy/storage and Logs Insights queries incur CloudWatch charges. | Query cost depends on scanned data; log retention should be configured. PDF pp. 3,844, 2,391–2,392. | **Verified** |

### Important Runtime interpretation

The 8-hour figure is the default `maxLifetime` and the maximum lifecycle value for microVM-based Runtime sessions. It is not a guarantee that every arbitrary background job runs uninterrupted for eight hours. The microVM execution environment is terminated at the maximum regardless of activity. Instances compute type has a separate lifecycle model and can support up to 14 days subject to its capacity provider.

MicroVM isolation is not absolute application-level authorization. The guide notes that code inside the microVM can access execution-role credentials through the metadata endpoint; execution-role permissions must be scoped carefully. Session-to-user mapping and downstream resource authorization remain separate responsibilities.

### Important Memory TTL interpretation

TTL expiration is asynchronous, not immediate deletion at the exact expiry time. If immediate removal is required, explicitly delete the memory record. TTL changes do not retroactively change existing records' expiration.


## 3. AgentCore focused-review status

**AgentCore focused-review status (2026-12-24):** Runtime session isolation/lifecycle and core invocation/streaming/concurrency/throttling limits; Gateway schema/authorization patterns and core quotas; Identity OBO concepts; Memory strategy/TTL behavior; Policy enforcement basics; Evaluations types; Browser core quotas; Code Interpreter core quotas; and Observability core signals/setup/cost dimensions have been checked against the supplied AWS Developer Guide PDF. This remains a partial chapter audit: several networking, supported-runtime, identity, memory, pricing, and detailed behavior areas are still open.

Remaining AgentCore review targets:
- Runtime networking modes, deployment behavior, and full compute-type cost model. Invocation, streaming, concurrency, and core throttling limits are now extracted.
- Gateway pricing and all target-specific behavior. Core resource, payload, timeout, and tool-call quotas are now extracted.
- Identity credential-provider quotas, complete provider-specific support matrix, and token lifetime/refresh edge cases. Inbound JWT authorizer behavior and tenant-claim validation are now verified.
- Memory complete resource/event/record/retrieval quotas and pricing. Raw-event retention and self-managed trigger behavior are now verified.
- Observability full metric inventory, service-specific quotas, and precise destination-specific cost calculations. Log/trace delivery, metric resolution, Identity namespaces, and retention behavior are now verified.
- Browser network-layer isolation guarantees and detailed failure behavior. Proxy caveats, enterprise policy scopes, custom CA behavior, Web Bot Auth vendor support, and 500 active sessions per Browser tool are now documented; account-level quota scope still needs reconciliation.
- Code Interpreter package installation constraints, detailed network-egress restrictions, and failure modes. General internet access, pre-installed libraries, and inline/S3 upload size paths are now documented. Language/runtime pairs, session-data retention, and S3 Files/EFS VPC prerequisites are now verified alongside core quotas.

## 4. Chapter completeness gate

A chapter is not ready for final review until each applicable item has been addressed:

- [ ] Core purpose and architecture
- [ ] All major components and capabilities
- [ ] Execution model and lifecycle
- [ ] Isolation and security boundaries
- [ ] Exact numbers, durations, defaults, quotas, and payload/resource limits
- [ ] Networking and connectivity requirements
- [ ] Supported integrations, protocols, and formats
- [ ] Identity, authentication, authorization, and credential handling
- [ ] Failure modes, retries, timeouts, and troubleshooting
- [ ] Performance, scaling, concurrency, and throttling
- [ ] Pricing dimensions and cost drivers
- [ ] Comparisons with similar AWS services/features
- [ ] Realistic architecture and troubleshooting scenarios
- [ ] Original practice questions with explanations for why alternatives are weaker
- [ ] Official AWS documentation references for technical claims
- [ ] All numeric claims carry verification status and date checked

If a detail does not apply, state why rather than silently skipping it.

## 5. How to record a verified technical fact

Use this template in chapter notes or in this register:

| Field | Value |
|---|---|
| Service / capability | |
| Fact | |
| Exact value and unit | |
| Scope | Request / session / workload / account / Region / other |
| Fixed or configurable | |
| Conditions / exceptions | |
| Official AWS source URL | |
| Date checked | |
| Status | Verified / Needs verification / Changed / recheck |
| Exam significance | |

## 6. Research workflow for every chapter

1. Read the relevant sections of the current official AWS service documentation.
2. Review the current exam guide and map the chapter to the exam domains and task statements.
3. Extract every important technical behavior, number, default, quota, and limitation.
4. Cross-check numeric claims and security statements against their specific source pages.
5. Add a technical facts table and update this consolidated register.
6. Build scenario questions that test the technical detail—not just the service name.
7. Run the chapter completeness gate.
8. Recheck facts that are time-sensitive, regional, quota-based, or likely to change.

## 7. Source hierarchy

1. Current official AWS service documentation and API references.
2. Current official AWS exam guide and official AWS training materials.
3. AWS announcements and AWS-authored technical articles for recent changes, checked against service documentation where possible.
4. Third-party material as a discovery aid only—not final authority for limits, defaults, or security guarantees.

## 8. Official starting points

- [AWS Certified Generative AI Developer – Professional (AIP-C01)](https://aws.amazon.com/certification/certified-generative-ai-developer-professional/)
- [Amazon Bedrock AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/)
- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)



## Additional focused findings — reviewed 2026-12-25

| Capability | Fact | Scope / qualification | Source | Status |
|---|---|---|---|---|
| Identity | Built-in OAuth2 providers include Google, GitHub, Slack, Salesforce, and Atlassian (Jira); custom OAuth2 providers are supported for compatible services. | Provider-specific setup still required. | Supplied AgentCore Developer Guide PDF pp. 1,554–1,555. | **Verified in supplied PDF** |
| Identity | AgentCore stores/uses refresh tokens when returned by the provider; typical lifetimes described are access token 1–2 hours and refresh token about 30 days. | Not universal guarantees; provider controls expiry/revocation. Invalid/revoked token may require forceAuthentication. | PDF pp. 1,651–1,653. | **Verified, provider-qualified** |
| Identity | Workload identity quota 11,000; OAuth2/API key/payment credential provider quotas 50 each. | Per account/Region; adjustable. | PDF pp. 4,468–4,469. | **Verified in supplied PDF** |
| Identity | Workload identity CRUD/list APIs 20 TPS; workload token APIs 200 TPS; credential-provider management APIs 20 TPS; resource token APIs 200 TPS; CompleteResourceTokenAuth 100 TPS. | Per account; adjustable. Keep management and token retrieval API families distinct. | PDF pp. 4,469–4,471. | **Verified in supplied PDF** |
| Memory | Semantic search query up to 10,000 characters; topK default 10, maximum 100; default maximum page size 100. | Retrieval controls, not a maximum total record count. | PDF pp. 826–827. | **Verified in supplied PDF** |
| Memory | Metadata filtering supports up to 5 filters/query; up to 10 indexed keys per Memory resource. | Filters use AND logic; indexed keys cannot be removed after addition. | PDF pp. 827–828 and metadata-filtering section. | **Verified in supplied PDF** |
| Memory | RetrieveMemoryRecords/ListMemoryRecords 30 TPS; other Memory APIs 20 TPS. | Per account/Region; adjustable. | PDF pp. 4,466–4,467. | **Verified in supplied PDF** |
| Memory | IngestData/CreateEvent limits include 5 requests/sec per actor/session with conversational payloads and 10/sec without; ListEvents 200 TPS account-wide and 20 TPS per actor/session; DeleteEvent 20 TPS account-wide and 5 TPS per actor/session. | Different account and actor/session scopes; some quotas adjustable, some not. | PDF pp. 4,464–4,466. | **Verified in supplied PDF** |
| Memory | Built-in long-term extraction quota 150,000 tokens/minute; episodic extraction 50,000 tokens/minute per session. | Per account/Region for general extraction; episodic per-session limit non-adjustable. | PDF pp. 4,467–4,468. | **Verified in supplied PDF** |
| Code Interpreter | Sandbox mode has limited external access to AWS services (S3 specifically documented); Public mode accesses public internet; VPC mode accesses private VPC resources and requires VPC configuration. | Network mode determines exposure/connectivity; do not infer unrestricted egress from general internet-access statements. | PDF pp. 2,102–2,105. | **Verified in supplied PDF** |
| Browser | Up to 500 active sessions per Browser tool; account Service Quotas lists 1,000 concurrent active sessions/account. | Distinct tool-level and account-level scopes; do not treat as conflicting or multiply them. | PDF pp. 2,162–2,163; 4,475–4,477. | **Verified, scope-qualified** |
| AgentCore overall | Complete current service pricing for Runtime, Memory, Identity, Gateway, Browser, and Code Interpreter not established by this PDF pass. | Pricing must be checked against live AWS pricing pages and Region-specific rates. | Current pricing source not yet checked. | **Needs verification** |


## Chapter 2 — Amazon Bedrock Agents: source audit status (2026-12-27)

| Area | Evidence reviewed | Result | Status |
|---|---|---|---|
| Agent composition | Uploaded *Amazon Bedrock User Guide*, copyright 2023, PDF pp. 111–115 | Original guide documents agent configuration, orchestration model, instructions, action groups, and optional Knowledge Base association. | **Historical concept confirmed; current behavior needs verification** |
| Prepare/test workflow | Same PDF, pp. 119–122 | Working draft is prepared before testing; traces and enable/disable controls support troubleshooting. | **Historical workflow confirmed; current lifecycle needs verification** |
| Version/alias model | Same PDF, pp. 124–125 | Versions are immutable snapshots; aliases point to versions and can be reassigned. | **Historical concept confirmed; current semantics need verification** |
| InvokeAgent/session behavior | Same PDF, pp. 125–126 | Historical API uses agent ID, alias ID, session ID; reusing session ID continues a session until idle timeout; request includes endSession and enableTrace. | **Historical API shape only; current API reference required** |
| Trace defaults | Same PDF, pp. 121–123 | Historical guide says API trace disabled unless enableTrace=true; console trace enabled by default. | **Historical behavior only** |
| Lambda action-group event/response | Same PDF, pp. 116–118 | Guide contains an updated-at-the-time contract and separately labels a prior contract deprecated; do not reuse as current production contract without checking current API docs. | **Current schema not verified** |
| IAM boundaries | Same PDF, pp. 112–115 | Agent service role and Lambda resource-based invoke permission are distinct; guide recommends source-account and agent-ARN restrictions. | **Historical IAM pattern; current policy details need verification** |
| Current model/Region support, multi-agent limits, prompt overrides, session limits, quotas, throttles, payload ceilings, pricing | Not established by this 2023 PDF | Requires current official documentation/API reference/Service Quotas/pricing review. | **Needs verification** |

**Source-quality warning:** The uploaded PDF carries a 2023 copyright notice (PDF p. 2), and its Agents section calls the service limited preview and references an October 31, 2023 Lambda payload transition (PDF pp. 98, 111–118). It is therefore historical reference material, not proof of current service behavior. Chapter 2 remains **in progress** and must not be marked complete until current official sources have been checked.

## Chapter 3 — Foundation Models and Inference: initial verification register (2026-12-27)

**Status:** Initial conceptual chapter drafted. Current model/Region/API compatibility, numeric limits, quotas, pricing, and current exam-guide objective mapping have **not** yet been verified against live AWS documentation. Do not treat the following as a current limits reference.

| Area | Facts to capture during verification | Status |
|---|---|---|
| Model catalog | Model IDs, providers, modality, lifecycle, Region availability | **Needs verification** |
| API compatibility | Converse, ConverseStream, InvokeModel, InvokeModelWithResponseStream support per model | **Needs verification** |
| Inference parameters | Supported fields, ranges, defaults, interactions per model/API | **Needs verification** |
| Tokens and context | Context window, input/output caps, token accounting | **Needs verification** |
| Payloads | Request/response size limits and streaming constraints | **Needs verification** |
| Quotas | Requests/minute, tokens/minute, concurrency, account/Region/model scope | **Needs verification** |
| On-demand | Model availability and quota dimensions | **Needs verification** |
| Provisioned Throughput | Eligible models, capacity units, minimums, commitment terms, scaling | **Needs verification** |
| Cross-Region inference | Profiles, routing Regions, data-residency constraints | **Needs verification** |
| Batch inference | Supported models, formats, job constraints, pricing | **Needs verification** |
| Prompt caching | Supported models/APIs, cacheable sections, token thresholds, TTL, pricing | **Needs verification** |
| Latency optimization | Supported latency modes and model-specific behavior | **Needs verification** |
| Pricing | Current input/output/modality rates and Region differences | **Needs verification** |
| Security | IAM resource scope, VPC endpoint support, data-handling details | **Needs verification** |

**Source policy:** Chapter 3's conceptual explanations are study material; exact facts and limits remain unverified until checked against current official Amazon Bedrock User Guide/API references, model-specific documentation, pricing pages, and Service Quotas. Record the source URL and date for every verified numeric or Region-specific claim.
