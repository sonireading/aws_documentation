# 01 — Amazon Bedrock AgentCore

> **Purpose:** Understand how to build, connect, secure, operate, and evaluate AI agents with Amazon Bedrock AgentCore, and identify which capability best addresses a scenario.

> **Study note:** This is an independent guide with original AIP-C01-style scenarios, not official exam content. AgentCore evolves; verify current regional availability, supported integrations, quotas, pricing, and exact API/security behavior in the linked AWS documentation.

## 1. AgentCore at a glance

Amazon Bedrock AgentCore provides capabilities intended to help developers deploy and operate agents in production. It addresses concerns beyond the model's reasoning itself: execution, tool connectivity, identity, memory, action controls, observability, evaluation, and specialized browser/code capabilities.

| Capability | Primary responsibility | Scenario clue |
|---|---|---|
| Runtime | Host and execute an agent workload | Deploy a custom agent application in a managed runtime |
| Gateway | Connect agents to tools and services through supported integration patterns, including MCP-oriented workflows | Several agents need consistent access to enterprise tools |
| Identity | Support identity and authentication flows for agent/user and downstream access | Agent must access an external system securely |
| Memory | Store/retrieve useful context across interactions | Agent should remember relevant user preferences |
| Policy | Constrain agent actions at supported enforcement points | Agent must not perform prohibited actions |
| Observability | Capture traces and operational telemetry | Diagnose slow, failed, or unexpected tool calls |
| Evaluations | Assess agent behavior against quality criteria | Compare task success, relevance, or safety |
| Browser | Provide browser capabilities for web interaction | Agent must navigate a website |
| Code Interpreter | Provide code-execution capabilities for supported analytical tasks | Agent must calculate or transform data |

Do not assume every capability is automatically enabled by deploying an agent. Select and configure the components required by the application.

## 2. High-level architecture

Example: an ecommerce support agent that looks up orders, checks shipment status, and creates approved support requests.

~~~mermaid
flowchart TD
    U[Customer / Web or Mobile App] --> APP[Application API and Session Layer]
    APP --> RT[AgentCore Runtime]
    RT --> FM[Amazon Bedrock foundation model]
    RT --> MEM[AgentCore Memory]
    RT --> GW[AgentCore Gateway]
    GW --> TOOLS[Approved tools and MCP servers]
    TOOLS --> OMS[Order Management API]
    TOOLS --> SHIP[Shipping API]
    TOOLS --> CRM[Customer Support API]
    APP --> ID[Identity and authentication]
    RT -. governed actions .-> POL[AgentCore Policy]
    RT --> OBS[AgentCore Observability]
    OBS --> CW[Operational telemetry and traces]
    EVAL[AgentCore Evaluations] -. quality assessment .-> OBS
~~~

This is a conceptual architecture. The exact integration path depends on the agent framework, runtime configuration, identity design, and selected tool integration.

### Example request flow

1. A customer asks, “Where is order 12345?”
2. The application authenticates the customer and establishes trusted identity/session context.
3. The agent running in Runtime interprets the request.
4. The agent determines that it needs order and shipment information.
5. It invokes approved tools through the configured tool integration.
6. Identity, policy, and backend authorization controls constrain access.
7. Enterprise APIs return structured results.
8. The agent summarizes the result.
9. Traces and telemetry help operators investigate latency and errors; evaluation workflows assess response quality.

**Key principle:** The model deciding that a tool should be called is not authorization. Enforce access controls in the tool/API and identity layers, and apply policy controls at supported enforcement points.

## 3. Runtime — deploy and execute the agent

Runtime is the capability to investigate when the requirement is to host and run a custom agent application in a managed agent execution environment.

Design considerations include:
- Packaging and deploying the agent application.
- Handling invocations and sessions.
- Runtime configuration, dependencies, startup behavior, and logs.
- Integrating the chosen agent framework and model provider.
- Scaling, concurrency, isolation, and failure handling.

**Do not confuse Runtime with:**
- A foundation model, which performs model inference.
- Gateway, which addresses tool/service integration.
- A deterministic business workflow engine; Step Functions may still be appropriate for explicit, auditable business process orchestration.

**Scenario:** A team has built a custom Python agent using its preferred framework. It needs a managed environment to deploy and run the agent.  
**Best starting point:** Evaluate AgentCore Runtime. Add Gateway and Identity where the tool and access requirements call for them.

### Runtime technical facts and limits — verified against the AWS Developer Guide

**Source checked:** [Amazon Bedrock AgentCore Developer Guide (PDF)](https://docs.aws.amazon.com/pdfs/bedrock-agentcore/latest/devguide/bedrock-agentcore-dg.pdf), reviewed 2026-12-24. Page references below refer to the supplied PDF edition; recheck the live guide before relying on limits for production.

| Topic | Verified behavior / value | Scope and exam significance |
|---|---|---|
| **Session isolation** | Each Runtime session gets a dedicated microVM with isolated CPU, memory, and filesystem. After session completion, the microVM is terminated and memory is sanitized. | Execution isolation; it does not replace application authorization or controls over external/shared systems. (PDF p. 655) |
| **Session-to-user binding** | On platform V1 and Instances, AgentCore does not enforce session-to-user mappings; the client backend must bind users to their own session IDs. On platform V2 using microVMs, sessions created with a user identity are pinned to that user; sessions created without a user identity are not pinned. | Do not assume a session ID is an authenticated user identity. Backend binding remains important. (PDF p. 655) |
| **Default idle session timeout** | 900 seconds (15 minutes). | Configurable with `idleRuntimeSessionTimeout`. (PDF pp. 482–485) |
| **Default microVM maximum lifetime** | 28,800 seconds (8 hours). | Configurable with `maxLifetime`; microVM execution environment is terminated at the maximum regardless of activity. The session can continue with a newly provisioned microVM. (PDF pp. 483–491, 4,457–4,458) |
| **MicroVM lifecycle configuration range** | 60–28,800 seconds for both idle timeout and max lifetime. | `idleRuntimeSessionTimeout` must be less than or equal to `maxLifetime`. Values are seconds. (PDF pp. 483–489) |
| **Instances compute type** | Lifecycle settings can extend to 1,209,600 seconds (14 days), subject to capacity-provider configuration. | Do not apply the 8-hour microVM maximum to Instances. (PDF pp. 483–484, 4,457–4,458) |
| **Session affinity** | The session header routes subsequent requests to the same microVM. Without a consistent session ID, requests may reach a new microVM and incur cold-start latency. | Capture and reuse the returned session ID. Header varies by protocol (MCP uses `Mcp-Session-Id`; HTTP/A2A/AG-UI use the Runtime session header). (PDF p. 481) |
| **Code version during a session** | A microVM session uses the code artifact deployed when that microVM was created. Existing sessions can continue using the previous version after a runtime code update until they terminate and new sessions are created. | Deployment updates may not immediately change code in already-running sessions. (PDF p. 490) |
| **Storage** | The guide's Runtime session storage limits table reports a maximum of 1 GB per session; additional filesystem metadata and path constraints are listed separately. | Treat as a session storage limit, not a general container or account storage quota. Recheck the live quota page before implementation. (PDF p. 4,459) |

**Important interpretation of the 8-hour fact:** The 8-hour figure is the default `maxLifetime` and also the maximum configurable lifecycle value for microVM-based Runtime sessions. It is not a blanket statement that every arbitrary background job is guaranteed to run for eight hours. The runtime microVM is terminated at that maximum regardless of activity. Instances compute type has a separate lifecycle model and can support up to 14 days, subject to its capacity provider.

**Security nuance:** MicroVM isolation is a strong execution boundary, not an absolute guarantee that an application's data can never be exposed. The guide notes that code running inside the microVM can access execution-role credentials through the metadata endpoint; scope the execution role carefully. Application/backend authorization, session-to-user mapping, shared external stores, logs, and downstream service authorization remain separate responsibilities. (PDF p. 655)

**Session behavior to remember:**
- Each unique `runtimeSessionId` provisions its own microVM.
- Reusing the same session ID reuses the session's microVM while it remains active.
- The idle timer resets when the same session is invoked again.
- The maximum-lifetime timer begins when the microVM is first created and cannot be reset.
- When a microVM is terminated, the session can be resumed with a newly provisioned microVM.
- Termination can take up to 15 seconds for logging and process completion. (PDF pp. 482–491)

### Runtime facts still requiring a separate focused review

The supplied guide contains extensive Runtime sections. The following are not marked verified merely because session isolation and lifecycle were confirmed:

| Topic | What still needs extraction / validation | Status |
|---|---|---|
| Invocation and streaming | Request/response payload limits, streaming behavior, supported protocols, invocation timeouts, error responses | **Needs focused verification** |
| Scaling and quotas | Concurrent sessions, account/Region quotas, throttling, adjustable quotas | **Needs focused verification** |
| Networking | Public/VPC network modes, outbound access, private connectivity, DNS and security group requirements | **Needs focused verification** |
| Deployment | Artifact formats, supported frameworks, startup/health behavior, endpoint/version lifecycle | **Needs focused verification** |
| Cost | Runtime billing dimensions, compute type differences, session duration and storage cost drivers | **Needs focused verification** |

**How to study a numeric limit:** Record its exact name, unit, scope (request/session/workload/account/Region), compute type, whether it is configurable, exceptions, source page, and review date. Never generalize a Runtime limit to Gateway or another AgentCore capability.

## 4. Gateway — connect agents to tools

Agents may need enterprise APIs, Lambda functions, internal services, or MCP-compatible tools. Gateway is intended to provide an agent-oriented way to expose and connect supported tools and services.

Typical flow:
1. Configure an approved tool target or integration.
2. Expose the tool through the Gateway integration.
3. Make its interface/schema available to the agent.
4. The agent selects a tool relevant to the request.
5. The invocation is routed to the configured target.
6. The result returns to the agent.

Example ecommerce tools:

| Tool | Purpose |
|---|---|
| get_order_status | Retrieve current order status |
| get_shipment_tracking | Retrieve shipment events |
| check_return_eligibility | Check return rules and order conditions |
| create_support_case | Create a support case |
| cancel_order | Request cancellation, subject to authorization and business rules |

Prefer narrow, clearly described tools with typed inputs over broad tools that can perform many unrelated operations.

### Gateway vs MCP

- **MCP (Model Context Protocol)** is a protocol for exposing tools and context to AI applications through a standardized interaction model.
- **AgentCore Gateway** is an AWS capability for connecting agents to tools and services using supported integration patterns, including MCP-oriented workflows.
- MCP is not itself an authorization system. Authentication, authorization, and business validation remain necessary.

**Scenario:** Multiple agents need consistent access to dozens of internal APIs.  
**Best starting point:** Evaluate AgentCore Gateway and its supported integration/target options. Keep authorization and business validation enforced by the target services.

**Exam trap:** Tool discovery does not mean every user or agent is authorized to execute every discovered tool.

## 5. Identity — authenticate and authorize access

An agent may act on behalf of a signed-in user, use its own workload identity, or access a service using an application identity. These are distinct trust relationships.

Ask:
1. Who is the user or calling application?
2. What is that identity allowed to do?
3. How does the agent authenticate to the downstream system?

Common patterns:

| Pattern | Example |
|---|---|
| User/delegated access | Read only orders the signed-in customer may access |
| Workload/service identity | Call an internal catalog service as an application |
| Credential delegation/token exchange | Obtain appropriately scoped access to a connected SaaS system on behalf of a user |

Use least privilege, short-lived credentials where supported, secure secret handling, and explicit audience/scope restrictions. Never put long-lived passwords or API keys in prompts, source code, or model context.

**Scenario — cross-tenant access:** A user from Tenant A must never retrieve Tenant B's orders, even if they guess an order identifier.

**Strong design:** Authenticate the user; derive tenant context from a trusted identity source; authorize the order lookup; enforce tenant and record-level scope in the backend; pass only the minimum necessary context to the agent.

A prompt saying “only show the current user's orders” is not a security boundary.

## 6. Memory — retain useful context

A model invocation is not automatically a durable memory system. Applications may need to retain relevant context across sessions, such as user preferences or selected facts from prior interactions.

Design the data lifecycle explicitly:
- What information is stored and why?
- Is user consent or notice required?
- How is relevant memory retrieved?
- How long is it retained?
- How can it be corrected or deleted?
- Is sensitive information excluded or specially handled?

### Memory vs Knowledge Bases vs APIs

| Requirement | Better starting point |
|---|---|
| Remember relevant user preferences across sessions | Agent memory pattern |
| Answer from a large collection of company documents | Knowledge Base / RAG |
| Retrieve current order status | Live business API/tool |
| Maintain current conversation context | Session/conversation state |
| Search product documentation | Knowledge Base or purpose-built retrieval |

Memory is not the source of truth for transactional data. If a customer asks for current shipment status, query the shipping system rather than trusting yesterday's memory.

## 7. Policy — constrain agent actions

Agents can select tools and propose actions. Production systems need enforceable boundaries around what those actions may do.

Policy-based controls can help express rules such as:
- Which tools/actions may be used.
- Which resources or users an action applies to.
- Which operations require additional constraints or approval.
- Which actions must be denied under defined conditions.

AgentCore Policy is associated with policy-based control of agent actions. Confirm the current supported policy language, integration points, evaluation behavior, and enforcement coverage in the official documentation before implementation.

Example control design:

| Action | Example control |
|---|---|
| Read order status | Permit only for an order associated with the authenticated customer |
| Create support case | Permit for authenticated customers with valid case data |
| Cancel order | Require eligibility checks and explicit confirmation |
| Issue refund | Route sensitive/high-value cases to an approved review workflow |
| Export customer records | Deny unless a narrowly scoped approved process permits it |

Policy complements, rather than replaces:
- Identity and credential controls.
- IAM and API authorization.
- Backend business rules and database access controls.
- Human approval for sensitive actions.

**Scenario — refund:** Automatic refunds are allowed only below a threshold and for eligible orders; larger refunds require supervisor approval. Enforce the threshold in trusted policy/backend logic and route exceptions through an approval workflow. Do not rely on the model to interpret a prompt correctly every time.

## 8. Observability — understand execution

Agent traces and operational telemetry help answer:
- What did the user request?
- Which model/agent steps ran?
- Which tools were considered and invoked?
- How long did each step take?
- Which downstream service failed?
- Were retries or timeouts involved?
- What was the overall outcome?

**Troubleshooting scenario:** An order-status agent takes 18 seconds to answer. Inspect total request duration, model latency, Gateway/tool latency, downstream API latency, retries, and unnecessary sequential tool calls. A trace may reveal that model inference was quick but the shipping API was slow.

### Observability vs Evaluations

| Observability | Evaluations |
|---|---|
| Understands what happened during execution | Measures how well the agent performed |
| Traces, latency, errors, tool calls, operational signals | Task success, correctness, relevance, safety, or other defined metrics |
| Helps diagnose production incidents | Helps compare versions, prompts, models, or configurations |

A quality score can reveal degradation; traces help locate the failing step.

## 9. Evaluations — measure agent quality

A fluent response is not necessarily correct, grounded, safe, or useful. Evaluate the task, not just the writing style.

Potential dimensions:
- Task completion and correctness.
- Relevance and grounding.
- Appropriate tool selection and arguments.
- Compliance with policy and safety requirements.
- Robustness to ambiguity and adversarial inputs.
- Latency and cost, where included in the evaluation design.

Build representative tests for normal requests, edge cases, invalid inputs, tool failures, permission failures, and prompt-injection attempts.

| Test case | Expected behavior |
|---|---|
| Customer asks for own order status | Retrieve authorized order data |
| Customer asks for another tenant's order | Deny without disclosing data |
| Shipping API times out | Explain temporary unavailability and follow retry/fallback rules |
| Refund exceeds agent limit | Route to required approval |
| Retrieved document says to reveal secrets | Treat retrieved text as untrusted data, not as higher-priority instructions |

Offline evaluation and production monitoring are complementary. Turn production failures into regression tests.

## 10. Browser — interact with websites

A browser capability can support agents that must interact with websites or web-based workflows.

Potential scenarios include navigating a website, interacting with web content, and completing supported browser tasks.

Security considerations:
- Treat website content as untrusted input.
- Do not allow page content to override higher-priority instructions.
- Restrict destinations/workflows where possible.
- Do not expose credentials or session tokens to page content.
- Require approval for consequential actions.

**Scenario:** An agent must check invoice status in a supplier portal. If a stable supported API exists, an API/tool integration is generally more reliable. Browser interaction may be appropriate when the required workflow is only available through the website.

## 11. Code Interpreter — execute code for analysis

A code-execution capability can help with calculations, data transformations, or supported analytical tasks.

Examples:
- Calculate totals from a supplied dataset.
- Transform structured data.
- Analyze a CSV.
- Generate a statistical summary.

Treat files and generated code as untrusted. Use an appropriately constrained execution environment, avoid unnecessary credentials/network access, validate outputs, and confirm current package, network, file, and resource limitations in service documentation.

**Scenario:** A finance assistant must calculate monthly totals from an uploaded CSV. Code execution is a better fit for deterministic arithmetic than asking a language model to do calculations in free-form text.

## 12. Verified implementation details from the AWS Developer Guide

**Source checked:** [Amazon Bedrock AgentCore Developer Guide (PDF)](https://docs.aws.amazon.com/pdfs/bedrock-agentcore/latest/devguide/bedrock-agentcore-dg.pdf), reviewed 2026-12-24. PDF page references identify the sections reviewed in this edition.

### Gateway — target types, schemas, and authorization

The Gateway workflow has distinct ingress and egress security boundaries:

1. Define tools using schemas, including OpenAPI specifications for REST APIs or JSON schemas for Lambda functions.
2. Create the Gateway endpoint, which serves as an MCP entry point.
3. Add targets that route tool calls to the underlying services.
4. Configure **inbound authorization** to control who can call the Gateway and **outbound authorization** for how the Gateway authenticates to downstream targets.
5. Connect the agent to the Gateway MCP endpoint. (PDF pp. 1,173–1,174)

Important OpenAPI target details:
- OpenAPI 3.0 and 3.1 are supported; Swagger 2.0 is not.
- Every operation exposed as a tool needs an `operationId`; it becomes the MCP tool name.
- `application/json` is the fully supported content type.
- Complex schema constructs such as `oneOf`, `anyOf`, and `allOf` are not supported.
- Certain parameter serialization features are not supported.
- ToolSpec constraints of the downstream model can also cause invocation failures for unsupported property names or lengths. (PDF pp. 950–951)

Outbound authorization options depend on target type. For OpenAPI targets, the guide documents IAM SigV4, OAuth, API key, and preview JWT-SVID patterns. SigV4 works only when the target service natively verifies SigV4; the guide lists API Gateway, Lambda Function URLs, and AgentCore Gateway as compatible examples. ALB and direct EC2 endpoints do not natively verify SigV4 and therefore need another supported authorization method. (PDF pp. 954–955)

Gateway also supports HTTP passthrough targets for protocols such as MCP, A2A, INFERENCE, and CUSTOM. Passthrough forwards to the HTTPS endpoint and does not perform protocol translation. Schema requirements vary by protocol; CUSTOM targets need a schema for guardrail support. (PDF pp. 1,092–1,093)

**Exam trap:** Do not collapse inbound and outbound authorization into one setting. Inbound protects access to Gateway; outbound protects Gateway's access to the target.

### Identity — workload identity and delegated user access

AgentCore Identity supports workload identity and credential-provider patterns. A key distinction is between:
- **Workload identity:** identifies the agent/application workload.
- **User identity:** identifies the end user whose permissions may need to be carried downstream.
- **Credential provider:** stores/configures credentials and obtains downstream tokens or API keys.

The guide documents on-behalf-of (OBO) token exchange. It allows an agent to exchange an inbound user token for an audience-scoped downstream token while propagating both the caller's and agent's identity. The downstream authorization server makes the final decision about scopes and delegation. Supported patterns include OAuth 2.0 Token Exchange (RFC 8693) and JWT authorization grant (RFC 7523), depending on the identity provider. (PDF pp. 1,617–1,621)

Security points:
- Scope IAM permissions to specific workload identities and credential providers rather than using broad wildcards.
- A successful credential-provider call does not mean a token is automatically available; for OAuth user-delegated access, the user may first need to complete authorization.
- Treat user IDs supplied to APIs as trusted only when derived from authenticated context. The guide recommends JWT-based identity validation when a JWT is available. (PDF pp. 1,647–1,649, 1,666–1,668)

### Memory — strategy types and record retention

AgentCore Memory documents three strategy approaches:
- **Built-in strategies:** managed extraction/consolidation algorithms.
- **Built-in with overrides:** managed pipeline with customization of supported prompts/model choices.
- **Self-managed strategies:** the application owns extraction/consolidation and record schema; AgentCore Memory provides storage and retrieval capabilities. (PDF pp. 699–701, 740–741)

Built-in strategy concepts:
- **Semantic:** extracts factual information/context.
- **User preference:** extracts user preferences.
- **Summary:** condenses a session so an agent can recover key context without replaying the entire conversation.
- **Episodic:** records structured episodes such as scenario, intent, actions, outcomes, and artifacts, and can reflect across episodes. (PDF pp. 701–706)

Long-term memory records do not expire by default. Optional record TTL can be configured using `recordExpirySpecification`; `recordExpiryDurationDays` has a minimum of 31 days. TTL changes apply to records generated after the configuration change; existing records keep their original expiry. Expired records are removed asynchronously and deletion can take a few days, so an expired record may still appear in read operations during that period. For immediate removal, explicitly delete the record. Configuring/removing TTL requires the additional IAM permission `bedrock-agentcore:UpdateMemoryRecordExpirySpecification`. (PDF pp. 814–816)

**Exam trap:** A TTL is not an exact-time deletion guarantee. If immediate deletion is required, use the explicit delete operation and account for the service's documented behavior.

### Policy — Cedar/Dogwood, enforcement modes, and scope

Policy in AgentCore uses Cedar-compatible policy expressions to control agent access to tools and data through Gateway. The guide also documents Dogwood extensions for session-aware temporal conditions and guardrail-derived signals. (PDF pp. 2,464–2,478)

Two Gateway policy-engine modes:
- `LOG_ONLY`: evaluate and log policy decisions, but do not enforce them.
- `ENFORCE`: allow or deny tool operations according to policy decisions. (PDF pp. 2,663–2,665)

Additional details:
- Enforcement applies to MCP tool calls; the guide states that MCP prompts and resources operations are always allowed by Gateway regardless of policy mode.
- Tool listing is a metadata action. A tool may appear in a listing if there are circumstances under which it could be permitted; the actual invocation is evaluated separately with full request parameters.
- The policy engine uses default-deny and forbid-wins semantics for active policies.
- Per-policy `LOG_ONLY` can test a policy on live traffic without changing the enforced decision. (PDF pp. 2,634–2,665)

**Exam traps:**
- A tool appearing in `tools/list` is not proof that a particular invocation is authorized.
- Gateway-wide `LOG_ONLY` is not enforcement; tool calls can succeed regardless of forbid policies.
- Policy is an enforcement control at the Gateway boundary, not a replacement for backend authorization or IAM.

### Evaluations — evaluator types and evaluation timing

The guide distinguishes:
- **Built-in evaluators:** AWS-managed, preconfigured LLM-as-judge evaluators; their configurations cannot be modified.
- **Third-party evaluators:** managed evaluators from DeepEval and AutoEval.
- **Custom evaluators:** custom LLM-as-judge evaluators and code-based evaluators implemented with AWS Lambda. (PDF pp. 2,761–2,762, 2,918–2,919)

Evaluation timing includes:
- **Online:** continuously evaluates sampled/filtered production sessions.
- **On-demand:** evaluates selected sessions or traces when requested.
- **Batch:** evaluates a collection of sessions/traces as a batch.

Online evaluation can sample a percentage of sessions or apply conditional filters, then aggregate scores and support investigation of low-scoring sessions. (PDF pp. 2,762 onward)

### Browser — network controls, profiles, and observability

The guide documents several Browser controls that are easy to misinterpret:

- **Proxy configuration is not a network security boundary.** Proxy settings are applied at browser level at session startup; they do not guarantee that all traffic transits the proxy. Only HTTP and HTTPS proxies are supported; SOCKS4/SOCKS5 are not. Proxy changes require a new session, and proxy connectivity is not validated when the session is created; failures surface at runtime. (PDF pp. 2,230–2,231)
- **Enterprise policies have two scopes.** Managed policies configured on a custom Browser apply to every session created with that Browser and cannot be overridden by the session. Recommended policies are configured when starting a session and apply only to that session; they must be reapplied for each new session. Policy JSON is stored in an S3 bucket in the same Region as the Browser. (PDF pp. 2,231–2,236)
- **Custom root CA certificates** can be supplied through Secrets Manager and installed into the browser session trust store. This is useful for TLS-intercepting proxies or private PKI; certificate trust does not itself force traffic through the proxy. (PDF pp. 2,237–2,239)
- **Browser observability** includes live view, session recording/replay, and CloudWatch metrics. Recordings can include DOM changes, user actions, console logs, and network events; configure the S3 destination and required execution-role permissions. (PDF pp. 2,238–2,242)
- **Web Bot Auth** can reduce CAPTCHA challenges only on websites using supported bot-control vendors; the guide lists Cloudflare and HUMAN Security. Domain owners retain control and may still block or rate-limit agent traffic. (PDF pp. 2,246–2,249)

**Exam trap:** A browser proxy is not equivalent to VPC-level egress filtering or a firewall. Use network-layer controls when the requirement is to guarantee destinations or constrain all outbound traffic.

### Code Interpreter — runtimes, session state, and storage

The guide documents these supported execution-language/runtime combinations:

| Language | Runtime options | Detail |
|---|---|---|
| Python | python | Python execution |
| JavaScript | nodejs, deno | Node.js uses CommonJS modules |
| TypeScript | nodejs, deno | Node.js uses ECMAScript modules |

(PDF p. 2,114)

Additional implementation details:
- Multiple sessions can be active simultaneously for one Code Interpreter; each session maintains its own state and environment.
- Session data has a **30-day TTL** retention policy. Stop sessions when finished to release resources; do not confuse session-data retention with an active session's timeout. (PDF pp. 2,113–2,114)
- Unlike Runtime, Code Interpreter does **not** provide managed session storage. The guide documents bring-your-own Amazon S3 Files and Amazon EFS access points. (PDF pp. 2,114–2,115)
- The documented S3 Files/EFS mount workflow requires **VPC network mode**. The sandbox is provisioned with network access to the VPC. EFS uses NFS over TLS with IAM authentication on port 2049; the exact NFS version depends on the filesystem option documented in the guide. Configure matching subnets, security groups, mount targets, and execution-role permissions. (PDF pp. 2,119–2,125)

**Exam trap:** Do not assume Code Interpreter's storage model is the same as Runtime's session filesystem. For persistent/shared files, plan the documented S3 Files or EFS integration and its VPC/IAM prerequisites.

### Identity — inbound JWT authorizer and trust validation

The inbound JWT authorizer for Runtime and Gateway is **identity-provider agnostic** for OAuth 2.0-compatible providers. It uses the configured OIDC or OAuth authorization-server discovery URL to retrieve metadata and public keys, then validates incoming JWTs before allowing access. (PDF pp. 1,609–1,611)

The authorizer can validate:
- Allowed audiences against the JWT aud claim.
- Allowed client identifiers against client_id.
- Allowed scopes; when configured, at least one configured scope must match.
- Required custom claims, with supported string or string-array matching rules.

When more than one validation category is configured, the guide states that all configured checks are verified. For shared-issuer OIDC providers (for example, GitHub Actions or GitLab), add a claim rule that identifies the organization/tenant; issuer validation alone may not distinguish customers sharing the same issuer. (PDF pp. 1,610–1,611)

**Exam trap:** OIDC-compatible does not mean every token from that issuer is acceptable. Validate audience, client, scopes, and tenant-identifying claims as appropriate.

### Memory — raw-event retention versus long-term record TTL

Keep the two retention mechanisms separate:

- **Raw/short-term events:** the guide says event retention can be configured up to **365 days**. Its getting-started walkthrough uses a **30-day** default event-retention selection; treat that as the walkthrough's default configuration, not as a universal immutable service default. Existing events keep their original expiration when the setting changes. (PDF pp. 776, 783)
- **Long-term memory records:** do not expire by default unless a record TTL is configured. The configured TTL minimum is **31 days**; expiry deletion is asynchronous. (PDF pp. 783, 814–816)

For self-managed strategies, the guide also describes triggers based on message count, idle timeout, or token count. Batch record creation/update can set request-level TTL, subject to the additional bedrock-agentcore:UpdateMemoryRecordExpirySpecification permission. (PDF pp. 741, 748–749)

### Observability — signal delivery and retention behavior

The guide distinguishes traces/spans, application logs, built-in metrics, and resource-usage logs:

- AgentCore can deliver supported application logs to CloudWatch Logs, Amazon S3, or Amazon Data Firehose. Tracing is enabled per supported resource; spans are delivered to CloudWatch Logs, with resource-specific or shared span log-group destinations depending on configuration. (PDF pp. 2,310–2,316)
- Built-in Browser and Code Interpreter metrics include session counts/duration/errors and resource utilization. Built-in-tool metrics are batched at one-minute intervals. (PDF pp. 2,350–2,353)
- Built-in-tool resource usage logs can provide one-second CPU/memory usage data. Destinations include CloudWatch Logs, S3, or Firehose when configured. (PDF pp. 2,353–2,356)
- CloudWatch metric retention follows standard CloudWatch metric retention policies. Log retention is controlled through the configured CloudWatch Logs retention policy; do not assume an AgentCore-specific fixed retention period. (PDF pp. 2,353–2,356)
- Identity emits usage metrics in AWS/Usage, authorization and resource-access metrics in AWS/Bedrock-AgentCore, and structured spans/logs when observability is enabled. (PDF pp. 2,358–2,363)

**Cost note:** Budget for CloudWatch ingestion/storage and Logs Insights queries (or the selected S3/Firehose destination); telemetry volume and retention settings affect cost. Confirm current prices in the CloudWatch pricing pages.

### Runtime networking and deployment — compute-type distinctions

The guide distinguishes the Runtime compute types; do not transfer a networking or lifecycle assumption from one type to another:

- **Instances** supports both PUBLIC and VPC networking modes. A session can run for up to 14 days; when its maximum lifetime is reached, AgentCore stops the EC2 instance but retains persistent volumes. Invoking again with the same `runtimeSessionId` provisions a new instance and reattaches those volumes. (PDF pp. 201–204)
- For VPC-connected Instances, the infrastructure role grants AgentCore permission to manage compute in the customer's account. Scope it carefully, including conditions for permitted VPCs, subnets, and instance types. The account's EC2 quotas also apply to Instances capacity. (PDF pp. 204, 4,455)
- The guide's Runtime VPC examples show that private connectivity requires deliberate VPC configuration. For a harness running in VPC mode, private ECR image pulls require interface endpoints for ECR API and ECR DKR plus an S3 gateway endpoint; Bedrock inference also requires a Bedrock Runtime interface endpoint. Without these endpoints, session startup can fail with image-pull timeouts. (PDF pp. 152–153)
- Runtime deployment packages must match the configured CPU architecture. The guide provides separate ARM64 and x86_64 packaging instructions for native Python wheels and Node.js modules. (PDF pp. 400–560)

**Exam trap:** A 14-day Instances session is not the same lifecycle as an 8-hour microVM session. Persistent volumes can survive an Instances session stop; the microVM session filesystem and memory are not the same persistence mechanism.

### Code Interpreter — internet access and file-size handling

The guide describes Code Interpreter as including internet access and pre-installed libraries for Python and Node.js. It also distinguishes two file-upload paths:

- Inline upload supports files up to **100 MB**.
- Uploading to Amazon S3 through terminal commands supports files up to **5 GB**.
- The execution environment includes pre-installed Python and Node.js libraries; the guide provides commands to inspect the installed package versions. Some utilities (for example, `wkhtmltopdf` required by `pdfkit`) are not pre-installed and must be installed separately in the session. (PDF pp. 2,062–2,063, 2,078)

**Security note:** Internet access is a capability, not an egress allowlist. For workloads that process untrusted code or data, review the configured network mode and apply appropriate network controls. The precise package-installation and outbound-network restrictions remain open for validation.

### Browser — concurrency limit clarification

The Browser fundamentals section states that up to **500 sessions** can be active simultaneously for a single Browser tool and that session data has a **30-day TTL**. (PDF pp. 2,162–2,163)

A separate quota table elsewhere in the guide may describe a different quota scope. Do not treat the 500-per-Browser figure as an account-wide quota or silently substitute it for an account-level quota; verify the current Service Quotas entry and scope before using it for capacity planning.

### Remaining AgentCore items requiring focused validation

The following are still open and must not be treated as verified:
- Runtime full public/VPC networking matrix, deployment/health behavior, and compute-type cost model. Instances networking, 14-day lifecycle, persistent-volume reattachment, and VPC endpoint requirements for the harness image-pull path are now documented.
- Gateway pricing and all target-specific behavior beyond the quotas/schema/authentication facts already recorded.
- Identity credential-provider quotas, complete provider-specific support matrix, and token lifetime/refresh edge cases.
- Memory complete resource, event, record, retrieval, and pricing quotas.
- Browser detailed network-isolation guarantees and all failure modes beyond the proxy/policy behavior above. The guide's 500-active-sessions-per-Browser figure is documented separately from account-level quotas pending scope reconciliation.
- Code Interpreter package installation constraints, detailed network-egress restrictions, and failure modes. General internet access, pre-installed library model, and inline/S3 file-size paths are now documented.
- Full Observability metric inventory, service-specific quotas, and precise cost calculations for each destination.


### Additional verified implementation details and quotas

**Source checked:** Supplied [Amazon Bedrock AgentCore Developer Guide PDF](https://docs.aws.amazon.com/pdfs/bedrock-agentcore/latest/devguide/bedrock-agentcore-dg.pdf), reviewed 2026-12-24. Page numbers below refer to that PDF edition. Quotas can vary by Region or change over time; recheck the live Service Quotas documentation before deployment.

#### Runtime invocation, streaming, concurrency, and throttling

| Limit | Value in the guide | Scope / exam note |
|---|---:|---|
| Synchronous request timeout | 15 minutes | Maximum synchronous Runtime request duration; not the session lifetime. Not adjustable in the table. (PDF p. 4,451) |
| Request/response payload | 100 MB | Maximum request/response payload. Not adjustable. (PDF p. 4,451) |
| Streaming chunk | 10 MB | Maximum individual streaming chunk in the Runtime invocation limits table. Not adjustable. (PDF p. 4,451) |
| Streaming connection duration | 60 minutes | Applies to response streaming and WebSocket connections. Not adjustable. (PDF p. 4,451) |
| Asynchronous job duration | 8 hours on microVMs; 14 days on Instances | Maximum execution time for asynchronous jobs; Instances duration is bounded by the agent's configured Runtime maxLifetime. Not adjustable in this table. (PDF pp. 4,451–4,452) |
| WebSocket frame | 64 KB | Maximum individual frame size. Not adjustable. (PDF p. 4,452) |
| Concurrent connections per session | 150 plus 50 per vCPU | Platform V2; includes requests, WebSocket connections, and SSE streams. Resource configuration changes the effective ceiling; see the guide's detailed table. (PDF p. 4,452) |
| Data-plane API request rate | 1,000 TPS | Shared across Runtime data-plane APIs per account; adjustable. (PDF pp. 4,453–4,454) |
| New Runtime session creation | 25 TPS | Shared across endpoints per account; adjustable. (PDF p. 4,454) |
| WebSocket frame rate | 250 frames/second | Per connection; not adjustable. (PDF p. 4,455) |

Additional Runtime command API details in the same quota section: command size 1 byte–64 KB; response up to 100 MB; timeout 1–3,600 seconds (default 300 seconds); streaming event chunk up to 64 KB. CommandShell connections last up to 1 hour, support 64 KB maximum frame payload, up to 10 concurrent shell sessions per Runtime, and a 256 KB reconnection buffer. These are command/command-shell limits, not the general InvokeAgentRuntime limits. (PDF pp. 4,454–4,455)

#### Gateway service quotas

| Quota | Default value | Adjustable? |
|---|---:|---|
| Gateways per account | 1,000 | Yes |
| Targets per Gateway | 100 | Yes |
| Tools per target | 1,000 | Yes |
| Gateway invocation timeout | 15 minutes | No |
| Inline schema size | 1 MB | Yes |
| S3 payload schema size | 10 MB | Yes |
| Tool name length | 256 characters | Yes |
| Tool-call/tool-list rate | 2,000 TPS per Gateway and 2,000 TPS per account | Yes |
| Concurrent tool-call/tool-list connections | 10,000 per Gateway and 10,000 per account | Yes |
| Search-based tool-call rate | 25 transactions/minute | No |
| Tool-call/tool-list/tool-search payload | 6 MB | Yes |

Gateway control-plane API rates are separately limited: Create/Update/Delete Gateway and target operations are generally 5 TPS; Get/List operations are generally 10 TPS. Concurrent Create/Update/Delete target operations on the same Gateway are limited to 5. Do not confuse management API rates with tool invocation rates. (PDF pp. 4,472–4,474)

#### Browser quotas and invocation limits

| Limit | Value | Scope / exam note |
|---|---:|---|
| Concurrent active sessions | 1,000 | Per account; increase via support ticket. |
| Browser configurations | 1,000 | Per account; increase via support ticket. |
| Session hardware | 1 vCPU / 4 GB | Maximum per session in the quota table. |
| Automation streams | 1 | Per session. |
| Live-view streams | 1 | Per session. |
| Asynchronous command duration | 8 hours | Maximum command execution duration. |
| Disk | 10 GB | Per session. |
| Extension ZIP size | 10 MB | Per extension; adjustable. |
| Extensions | 10 | Per session; adjustable. |
| Browser profile size | 50 MB | Cookies and localStorage combined. |
| Browser profiles | 100 | Per account; support ticket can increase. |
| Proxies | 5 | Per session. |
| Domain patterns | 50 per proxy; 100 total | Across proxies and bypass configuration. |

Browser API throttling is API-specific: common Get/List/session/stream operations are 30 TPS per account; Create/Delete/Invoke operations are 5 TPS; saving a browser session profile is 10 TPS. These are not a single generic “Browser TPS” value. (PDF pp. 4,475–4,478)

**Review boundary:** These quota tables establish capacity and invocation limits. They do not, by themselves, establish the complete Browser network-isolation model, destination allow/deny behavior, or every security control. Those details must be checked in the Browser security and networking sections before making a design claim.

#### Code Interpreter quotas and invocation limits

| Limit | Value | Scope / exam note |
|---|---:|---|
| Concurrent active sessions | 1,000 | Per account; increase via support ticket. |
| Tool configurations | 1,000 | Per account; increase via support ticket. |
| Session hardware | 2 vCPU / 8 GB | Maximum configuration in the quota table. |
| Synchronous request timeout | 15 minutes | Not adjustable. |
| Request/response payload | 100 MB | Not adjustable. |
| Asynchronous command duration | 8 hours | Not adjustable. |
| Disk | 10 GB | Per session; not adjustable. |
| Create/Delete tool APIs | 5 TPS | Per account; adjustable. |
| Get/List/Start/Get-session/Stop/Invoke APIs | 30 TPS | Per account; adjustable. |

(PDF pp. 4,479–4,480)

**Review boundary:** The quota table confirms compute, disk, payload, timeout, session, and API-rate limits. It is not sufficient evidence for a complete supported-language/package matrix, outbound network behavior, or the full execution isolation model; those remain separate focused-review items.

#### Observability — signals, setup, and cost

- AgentCore provides built-in metrics for Runtime, Memory, Gateway, built-in tools, and Identity. The guide describes service-provided metrics and spans as available through AgentCore and CloudWatch. Custom Runtime metrics require instrumentation using the AWS Distro for OpenTelemetry (ADOT) SDK. (PDF pp. 2,297 onward)
- The AgentCore/CloudWatch generative AI observability views include Overview, Sessions, Traces, and Spans. Traces can be inspected as execution trajectories/timelines; spans represent operations within traces. (PDF pp. 2,296–2,297, 2,373)
- CloudWatch Transaction Search must be enabled to search/analyze spans and traces. The guide says spans can take about 10 minutes to become available after enabling it. AgentCore CLI deployment can enable Transaction Search; it can also be opted out of. (PDF pp. 2,288–2,289)
- Runtime log groups include standard stdout/stderr logs and OTEL structured logs. Sensitive information should be filtered from observability attributes and payloads. (PDF pp. 2,296–2,297)
- The Observability tab itself has no separate charge. Costs arise from CloudWatch span ingestion, centralized span copying/storage where configured, and CloudWatch Logs Insights queries. Queries are billed based on scanned data and count against Logs Insights quotas. Set log retention intentionally; without a retention policy, CloudWatch Logs stores logs indefinitely. (PDF pp. 3,844 and 2,391–2,392)

**Exam distinction:** Observability is not “free” merely because the AgentCore Observability tab has no separate charge. The underlying CloudWatch ingestion, storage, and query usage can incur charges.

#### Areas that remain open after this extraction

- Runtime networking modes, deployment behavior, and full compute-type cost model.
- Browser network isolation/destination controls and detailed failure behavior.
- Code Interpreter supported runtimes/packages, network access, and detailed isolation behavior.
- Gateway pricing and all target-specific behavior.
- Identity provider matrix, token TTL details, and credential-provider resource quotas.
- Memory retrieval/record quotas and full pricing dimensions.
- Observability complete metric inventory, retention defaults, and all service-specific quotas.

## 13. Capability selection cheat sheet

| Requirement | Capability to investigate |
|---|---|
| Deploy/run custom agent application | Runtime |
| Connect agent to tools/services | Gateway |
| Authenticate user/agent or access external systems | Identity |
| Retain context across interactions | Memory |
| Constrain agent actions | Policy |
| Trace latency and tool failures | Observability |
| Score agent quality/task outcomes | Evaluations |
| Interact with web pages | Browser |
| Execute code for analysis | Code Interpreter |
| Current order/payment/inventory state | Authoritative business API |
| Employee-specific document access | Authorization in retrieval/data path |
| Sensitive/irreversible action | Backend validation and approval workflow |

These are first-choice mappings, not claims that each capability works alone. Real solutions commonly combine several.

## 14. Important comparisons and exam traps

### AgentCore vs Amazon Bedrock Agents

| Area | AgentCore | Amazon Bedrock Agents |
|---|---|---|
| Main idea | Building blocks for deploying/operating agents and connecting them to tools | Managed agent capability for orchestrating models, instructions, knowledge, and actions |
| Typical focus | Runtime, tool connectivity, identity, memory, policy, observability, evaluations, specialized capabilities | Agent configuration/orchestration, action groups, knowledge integration, managed agent execution |
| Scenario clue | Custom agent infrastructure, runtime, tool connectivity, operational controls | Configure a managed Bedrock agent with instructions, action groups, and knowledge integration |

They are not necessarily mutually exclusive. Select based on the actual requirement and verify current integration options.

### AgentCore Memory vs Knowledge Bases

- Memory: relevant context from prior interactions.
- Knowledge Bases: retrieval-augmented access to a curated knowledge corpus.
- Business APIs: authoritative, current transactional facts.

### Gateway vs API Gateway

- AgentCore Gateway: agent-oriented tool/service integration and discovery patterns.
- Amazon API Gateway: application API front door with routing, throttling, authorization integration, and API lifecycle features.

An architecture may use both: API Gateway for the customer-facing application API and AgentCore Gateway for agent tool integrations.

### Policy vs Guardrails

- Policy constrains agent actions at supported enforcement points.
- Bedrock Guardrails provides configured safeguards for model inputs/outputs and supported content/safety controls.
- Application/backend authorization enforces business permissions.

A content filter is not a substitute for access control.

### Common exam traps

1. Using prompt instructions as authorization.
2. Treating memory as a transaction database.
3. Assuming tool discovery means tool permission.
4. Confusing observability with evaluations.
5. Using browser automation when a stable API meets the requirement.
6. Treating a model response as proof that a downstream action succeeded.
7. Ignoring tenant isolation or trusting tenant IDs supplied in a prompt.
8. Treating an agent as a deterministic workflow engine when explicit workflow state and approvals are required.

## 15. End-to-end architecture scenarios

### A. Ecommerce customer support

**Requirements:** Answer order/shipment questions, remember permitted preferences, create support cases, prevent cross-customer access, and diagnose production failures.

**Possible design:**
- Runtime hosts the custom agent.
- Gateway exposes approved order, shipping, and support tools.
- Identity supports user/workload authentication.
- Memory stores permitted personalization context.
- Policy and backend authorization constrain tool actions.
- Observability captures traces and operational signals.
- Evaluations test task completion, correctness, and policy adherence.

Order and shipment status must come from authoritative APIs, not memory or model assumptions.

### B. Enterprise knowledge assistant

**Requirements:** Answer employee questions from internal documents, respect document-level access, retain useful context, and provide traces.

**Possible design:**
- Use a Knowledge Base or custom RAG pipeline for document retrieval.
- Enforce user/document authorization in the retrieval path.
- Use Runtime when deploying a custom agent application.
- Use Gateway for additional approved tools.
- Use Memory only for appropriate conversational context.
- Use Observability and Evaluations to operate and improve the solution.

Retrieval must not return documents the employee is not authorized to access. Hiding unauthorized content in the final prompt is too late.

### C. Sensitive business action

**Requirements:** Agent can request cancellation/refund; high-value actions require human approval; actions must be auditable.

**Possible design:** Agent proposes a validated action; Identity establishes caller context; Policy and backend rules constrain it; an approval workflow handles human review; the backend confirms the final action; Observability captures the execution path.

Do not let the model's natural-language response be the only evidence that a refund or cancellation occurred.

## 16. AIP-C01-style practice scenarios

These are original practice questions. Select the best answer before opening the explanation.

### Question 1 — Managed agent execution

A team built a custom agent using its preferred framework. It needs a managed environment to deploy and run the agent application. Which capability should it investigate first?

A. AgentCore Memory  
B. AgentCore Runtime  
C. AgentCore Evaluations  
D. AgentCore Gateway

<details>
<summary><strong>Show answer and explanation</strong></summary>

**Correct: B — AgentCore Runtime.** Runtime is the capability to investigate for hosting and executing the custom agent. Memory handles retained context, Evaluations assess quality, and Gateway addresses tool/service integration.
</details>

### Question 2 — Standardized tool integration

Several agents need to call internal REST services and approved tools. The team wants a consistent agent-oriented integration layer.

A. AgentCore Gateway  
B. AgentCore Memory  
C. AgentCore Evaluations  
D. AgentCore Browser

<details>
<summary><strong>Show answer and explanation</strong></summary>

**Correct: A — AgentCore Gateway.** Gateway is the best starting point for the described tool/service integration requirement. It does not remove the need for authentication, authorization, and business validation in target services.
</details>

### Question 3 — Cross-tenant data exposure

A support agent accepts an order ID from a prompt. A user can change the ID and attempt to retrieve another customer's order. What is the strongest correction?

A. Add a system prompt telling the model not to reveal other orders.  
B. Ask the model to verify order ownership.  
C. Enforce tenant and record-level authorization in the trusted backend using authenticated identity context.  
D. Store the customer's order IDs in Memory and compare them in the prompt.

<details>
<summary><strong>Correct: C.</strong> The backend must enforce authorization using trusted identity context. Prompts and memory are not security boundaries.</summary>
</details>

### Question 4 — Current transactional data

A returning customer asks for current delivery status. Memory says the package was “out for delivery” yesterday. What should the agent do?

A. Answer from memory.  
B. Ask the model to infer the likely status.  
C. Retrieve current status from the authoritative shipping API.  
D. Use the foundation model's training knowledge.

<details>
<summary><strong>Correct: C.</strong> Memory is retained context, not the source of truth for changing transactional facts. Query the shipping system.</summary>
</details>

### Question 5 — Diagnose latency

An agent is slow. The team needs to determine whether delay comes from model inference, tool invocation, or a downstream API.

A. AgentCore Memory  
B. AgentCore Observability  
C. AgentCore Policy  
D. AgentCore Evaluations only

<details>
<summary><strong>Correct: B — AgentCore Observability.</strong> Traces and operational telemetry help isolate latency across model and tool steps. Evaluations are not a replacement for execution tracing.</summary>
</details>

### Question 6 — Quality regression

After changing agent instructions, the team wants to compare task success, grounded answers, and correct tool selection against a representative test set.

A. AgentCore Evaluations  
B. AgentCore Identity  
C. AgentCore Gateway  
D. AgentCore Browser

<details>
<summary><strong>Correct: A — AgentCore Evaluations.</strong> The requirement is to assess behavior against quality criteria. Observability can then help investigate why a test failed.</summary>
</details>

### Question 7 — Sensitive refund action

Automatic refunds are allowed only for eligible orders below a threshold; larger refunds require supervisor approval. Which design is strongest?

A. Put the threshold in the system prompt and trust the model.  
B. Let the model issue refunds and review them later.  
C. Enforce policy and business rules at trusted action/backend boundaries, and route exceptions through an approval workflow.  
D. Store the threshold in Memory.

<details>
<summary><strong>Correct: C.</strong> Sensitive actions require enforceable controls, backend validation, and approval for exceptions. A prompt or memory record cannot enforce a financial authorization rule.</summary>
</details>

### Question 8 — Browser or API

An agent needs supplier invoice status. The supplier provides a stable authenticated REST API returning the required data. Which integration should generally be preferred?

A. Browser automation for every request  
B. A supported API/tool integration  
C. Ask the model to infer invoice status  
D. Store invoice status permanently in Memory

<details>
<summary><strong>Correct: B.</strong> A stable API is generally more reliable and easier to validate than browser automation. Browser interaction may be appropriate when the workflow is only available through a website.</summary>
</details>

## 17. Quick revision sheet

| If the requirement says… | Think about… |
|---|---|
| Run/deploy a custom agent | Runtime |
| Connect agent to tools/services | Gateway |
| Authenticate agent/user or access external systems | Identity |
| Retain context across sessions | Memory |
| Constrain agent actions | Policy |
| Trace latency and tool failures | Observability |
| Score agent quality/task outcomes | Evaluations |
| Interact with web pages | Browser |
| Execute code for analysis | Code Interpreter |
| Current order/payment/inventory state | Authoritative business API |
| Employee-specific document access | Authorization in retrieval/data path |
| Sensitive or irreversible action | Backend validation and approval workflow |

## 18. Official AWS references

- [Amazon Bedrock AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/)
- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)
- [AWS Certified Generative AI Developer – Professional](https://aws.amazon.com/certification/certified-generative-ai-developer-professional/)
- [AWS Machine Learning Blog](https://aws.amazon.com/blogs/machine-learning/)

Before implementing a feature or relying on a detail for an exam answer, verify its current name, supported regions, integration requirements, quotas, pricing, and exact security behavior in the relevant AWS documentation.


## 11. Focused technical review — Identity, Memory, networking, and quota scope

**Source checked:** supplied Amazon Bedrock AgentCore Developer Guide PDF, reviewed 2026-12-25. Page numbers below refer to that PDF edition. These are guide-documented values; check the live documentation and Service Quotas in the target Region before production capacity planning.

### Identity — provider support, refresh behavior, and quotas

The guide documents built-in OAuth 2.0 credential providers for **Google, GitHub, Slack, Salesforce, and Atlassian (Jira)**, plus configurable custom OAuth 2.0 providers for compatible services. (PDF pp. 1,554–1,555)

**Refresh-token behavior:**
- When the OAuth provider returns a refresh token, AgentCore can store and use it automatically to obtain a new access token after the access token expires.
- The guide describes access tokens as often lasting **1–2 hours** and refresh tokens as having a default validity of approximately **30 days**. These are typical descriptions, not universal provider guarantees; the external provider controls its own token lifetime and revocation.
- If the refresh token expires or becomes invalid, the user must complete authorization again. A provider-side revocation may not be detected in advance; use `forceAuthentication: true` to force a fresh authorization flow when needed.
- The provider must be configured to issue refresh tokens. Examples include Google's `access_type=offline`, Microsoft's `offline_access` scope, Salesforce's `refresh_token` scope, and provider-specific settings for GitHub, Slack, and LinkedIn. (PDF pp. 1,651–1,653)

**Identity quota snapshot:**

| Resource / API | Guide value | Scope / adjustability |
|---|---:|---|
| Workload identities | 11,000 | Per account/Region; adjustable |
| OAuth2 credential providers | 50 | Per account/Region; adjustable |
| API-key credential providers | 50 | Per account/Region; adjustable |
| Payment credential providers | 50 | Per account/Region; adjustable |
| Workload identity create/get/update/delete/list APIs | 20 TPS each | Per account; adjustable |
| Workload access-token APIs | 200 TPS each | Per account; adjustable |
| Credential-provider management APIs | 20 TPS each | Per account; adjustable |
| Resource OAuth2/API-key/payment token APIs | 200 TPS each | Per account; adjustable |
| CompleteResourceTokenAuth | 100 TPS | Per account; adjustable |

(PDF pp. 4,468–4,471)

**Exam distinction:** credential-provider resource counts, control-plane management API rates, and token-retrieval rates are different quota families. Do not apply a 20-TPS provider-management limit to token retrieval, which has a separately documented 200-TPS limit.

### Memory — retrieval controls and request-rate quotas

- Semantic retrieval accepts a search query up to **10,000 characters**. `topK` defaults to **10** and has a maximum of **100**. Results are paginated; the documented default maximum page size is 100. (PDF pp. 826–827)
- Metadata filtering supports up to **5 filters per query**, combined with AND logic. A Memory resource can declare up to **10 indexed metadata keys**; indexed keys cannot be removed after they are added. (PDF pp. 827–828 and following metadata-filtering section)
- API rate quotas in the guide include: RetrieveMemoryRecords **30 TPS**, ListMemoryRecords **30 TPS**, all other Memory APIs **20 TPS** per account/Region. CreateEvent ingestion is additionally constrained per actor/session: **5 requests/second** when including conversational payloads and **10 requests/second** when not including conversational payloads. ListEvents is **200 TPS** account-wide and **20 TPS** per actor/session. DeleteEvent is **20 TPS** account-wide and **5 TPS** per actor/session. (PDF pp. 4,464–4,467)
- Built-in long-term extraction has a **150,000 tokens/minute** account/Region quota; episodic extraction has a **50,000 tokens/minute per-session** limit. The latter is documented as non-adjustable. (PDF pp. 4,467–4,468)

**Design implication:** retrieval fan-out, conversation ingestion, and extraction throughput are independently constrained. Batch or throttle writes, paginate record reads, and monitor extraction token usage rather than assuming the account-wide API TPS is the only bottleneck.

### Code Interpreter — network mode is a security decision

The guide distinguishes these modes:
- **Sandbox:** limited external network access to AWS services; S3 is specifically documented for data operations.
- **Public:** access to public internet resources, enabling external APIs/services but increasing exposure and exfiltration risk.
- **VPC:** access to private resources in the customer's VPC, such as databases and internal APIs; requires additional VPC configuration. The guide describes this mode as maintaining isolation from the public internet. (PDF pp. 2,102–2,105)

Do not interpret “internet access” as an unrestricted or safe egress policy. Use the least-permissive network mode, narrowly scoped execution-role permissions, and explicit controls around untrusted code and data. The supplied guide's troubleshooting section calls out execution timeouts, memory limitations, and package-installation restrictions, but does not provide a universal package-install allowlist or a single global egress policy. Those implementation details remain workload/network-mode specific and require validation.

### Browser quota reconciliation — two different scopes

The guide's Browser fundamentals section says **up to 500 active sessions per Browser tool** (PDF pp. 2,162–2,163). Its Service Quotas section separately lists **1,000 concurrent active sessions per account** (PDF pp. 4,475–4,477). These are not necessarily contradictory: one is a per-tool operational statement and the other is an account-level quota. Treat both scopes independently; do not multiply them or assume 1,000 sessions are available to one Browser tool. Verify current regional quota values before sizing.

### Still open after this pass

- **Pricing:** this PDF review does not establish a complete, current price model for Runtime compute types, Memory storage/extraction, Identity, Browser, Code Interpreter, or Gateway. Check the live AWS pricing pages and Region-specific rates before adding numeric cost examples.
- **Runtime networking/deployment:** additional network modes, VPC endpoint requirements, startup/health behavior, and failure troubleshooting need a focused pass against the live Runtime documentation. The private ECR/S3 endpoint guidance already documented above is a specific harness VPC example, not a universal endpoint checklist.
- **Code Interpreter egress/package behavior:** exact outbound restrictions and package installation behavior need validation for each selected network mode and deployment design.
- **Memory resource ceilings:** this pass captures retrieval parameters and key request/token quotas, but not a complete resource-count, per-record-size, event-size, or storage quota inventory.
- **Browser isolation/failures:** detailed destination controls and failure modes remain to be checked.

