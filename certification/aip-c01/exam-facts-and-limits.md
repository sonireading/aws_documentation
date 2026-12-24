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
| Observability | Detailed signal inventory, retention, quotas, and pricing dimensions | Requires focused extraction from the relevant guide sections. | **Needs focused verification** |
| Browser | Browser isolation, network/destination controls, session lifecycle, quotas, and failure behavior | Requires focused extraction from the relevant guide sections. | **Needs focused verification** |
| Code Interpreter | Execution isolation, supported runtimes/packages, file/network access, resource/time limits, and quotas | Requires focused extraction from the relevant guide sections. | **Needs focused verification** |
| Runtime | Invocation payloads, streaming, concurrency, throttling, networking, deployment, and cost | Not covered by the Runtime facts extracted so far. | **Needs focused verification** |
| Gateway | Full target quotas, payload limits, timeouts, throttling, and pricing | Not covered by the Gateway facts extracted so far. | **Needs focused verification** |
| Identity | Full provider support matrix, token TTLs, rate quotas, and credential-provider quotas | Some patterns verified; complete matrix and quotas remain to be extracted. | **Needs focused verification** |
| Memory | Complete quotas, retrieval limits, record limits, and pricing | Strategy and TTL behavior verified; complete limits not yet extracted. | **Needs focused verification** |

### Important Runtime interpretation

The 8-hour figure is the default `maxLifetime` and the maximum lifecycle value for microVM-based Runtime sessions. It is not a guarantee that every arbitrary background job runs uninterrupted for eight hours. The microVM execution environment is terminated at the maximum regardless of activity. Instances compute type has a separate lifecycle model and can support up to 14 days subject to its capacity provider.

MicroVM isolation is not absolute application-level authorization. The guide notes that code inside the microVM can access execution-role credentials through the metadata endpoint; execution-role permissions must be scoped carefully. Session-to-user mapping and downstream resource authorization remain separate responsibilities.

### Important Memory TTL interpretation

TTL expiration is asynchronous, not immediate deletion at the exact expiry time. If immediate removal is required, explicitly delete the memory record. TTL changes do not retroactively change existing records' expiration.


## 3. AgentCore focused-review status

**AgentCore focused-review status (2026-12-24):** Runtime session isolation/lifecycle, Gateway core schema/authorization patterns, Identity OBO concepts, Memory strategy/TTL behavior, Policy enforcement basics, and Evaluations types have been checked against the supplied AWS Developer Guide PDF. This is a partial chapter audit, not a claim that every technical limit, quota, feature, or pricing detail has been extracted.

Remaining AgentCore review targets:
- Runtime invocation/streaming payloads, concurrency, quotas, networking, deployment, and cost.
- Gateway target quotas, payload/timeouts, throttling, and pricing.
- Identity provider support matrix, token TTLs, quotas, and credential-provider limits.
- Memory complete quotas, retrieval limits, record limits, and cost.
- Observability signal inventory, retention, quotas, integrations, and pricing.
- Browser isolation/network/session/quotas/failure behavior.
- Code Interpreter isolation/runtime/network/file/resource/time limits and quotas.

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

