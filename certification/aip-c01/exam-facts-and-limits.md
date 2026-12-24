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

| Capability | Fact to verify and record | Status | Why it matters |
|---|---|---|---|
| Runtime | Execution isolation model, including whether execution uses isolated microVMs per session | **Needs verification** | Understand the actual isolation boundary; do not infer authorization guarantees |
| Runtime | Maximum workload/session duration; user-reported figure is up to 8 hours | **Needs verification** | Long-running workload design and exam limit questions |
| Runtime | Session lifecycle, reuse, termination, and cleanup semantics | **Needs verification** | State management and cross-session design |
| Runtime | Invocation patterns, streaming behavior, request/response constraints | **Needs verification** | Application integration |
| Runtime | Concurrency, scaling, throttling, and service quotas | **Needs verification** | Capacity planning |
| Runtime | CPU, memory, storage, and other resource constraints | **Needs verification** | Workload suitability |
| Runtime | Networking and VPC connectivity options / restrictions | **Needs verification** | Private enterprise connectivity |
| Runtime | Deployment packaging, supported frameworks, configuration, and deployment lifecycle | **Needs verification** | Build and release design |
| Runtime | Identity, credentials, session boundaries, and logging/security behavior | **Needs verification** | Secure execution |
| Runtime | Logs, traces, metrics, and correlation support | **Needs verification** | Operations and troubleshooting |
| Runtime | Billing dimensions and cost drivers | **Needs verification** | Cost optimization |
| Gateway | Supported target types, protocols, tool schemas, and integration patterns | **Needs verification** | Tool connectivity choices |
| Gateway | Authentication/authorization options and enforcement boundaries | **Needs verification** | Secure tool invocation |
| Identity | Supported identity providers, token flows, credential handling, and supported delegation patterns | **Needs verification** | User vs workload identity |
| Memory | Memory types, extraction/retrieval behavior, retention, and deletion controls | **Needs verification** | Durable context and privacy |
| Policy | Supported policy language, enforcement points, evaluation semantics, and failure behavior | **Needs verification** | Enforceable agent action constraints |
| Observability | Supported trace/log/metric signals, retention, integrations, and pricing dimensions | **Needs verification** | Production diagnosis |
| Evaluations | Supported evaluators, datasets, metrics, and evaluation workflow constraints | **Needs verification** | Quality measurement |
| Browser | Browser isolation, network access, session handling, and supported interaction constraints | **Needs verification** | Web automation security |
| Code Interpreter | Execution isolation, language/runtime support, network/file access, and resource limits | **Needs verification** | Safe code execution |

**User-identified Runtime details:** The microVM-per-session isolation detail and the “up to 8 hours” workload-duration figure were raised during study review. They are deliberately recorded as **Needs verification** until confirmed in the current official AWS documentation. Do not memorize them as verified exam facts yet.

## 3. Chapter completeness gate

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

## 4. How to record a verified technical fact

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

## 5. Research workflow for every chapter

1. Read the relevant sections of the current official AWS service documentation.
2. Review the current exam guide and map the chapter to the exam domains and task statements.
3. Extract every important technical behavior, number, default, quota, and limitation.
4. Cross-check numeric claims and security statements against their specific source pages.
5. Add a technical facts table and update this consolidated register.
6. Build scenario questions that test the technical detail—not just the service name.
7. Run the chapter completeness gate.
8. Recheck facts that are time-sensitive, regional, quota-based, or likely to change.

## 6. Source hierarchy

1. Current official AWS service documentation and API references.
2. Current official AWS exam guide and official AWS training materials.
3. AWS announcements and AWS-authored technical articles for recent changes, checked against service documentation where possible.
4. Third-party material as a discovery aid only—not final authority for limits, defaults, or security guarantees.

## 7. Official starting points

- [AWS Certified Generative AI Developer – Professional (AIP-C01)](https://aws.amazon.com/certification/certified-generative-ai-developer-professional/)
- [Amazon Bedrock AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/)
- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)

