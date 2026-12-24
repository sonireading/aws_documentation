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

### Runtime technical facts and limits — verification register

The following details are important enough to memorize only after checking the current AWS documentation. Do not treat a remembered number or secondary summary as authoritative.

| Topic | Detail to capture | Current status | Exam / design significance |
|---|---|---|---|
| **Session isolation boundary** | Reported behavior: each Runtime session is hosted in its own isolated microVM. Treat this as an execution-isolation boundary—not proof of tenant authorization, data classification, or downstream access control. | **UNVERIFIED — confirm in current AWS docs** | Understand session isolation and its security limits |
| **Maximum session/workload duration** | Reported maximum: **up to 8 hours**. Confirm whether this is the maximum session lifetime, asynchronous job duration, or another workload limit, and check applicable Runtime mode/API and configuration. | **UNVERIFIED — confirm exact scope and conditions** | Long-running workload design and numeric exam questions |
| Session lifecycle | Exact session creation, reuse, termination, and cleanup behavior | **Needs verification** | Affects state management and isolation assumptions |
| Invocation model | Supported invocation patterns, request handling, streaming, and response behavior | **Needs verification** | Determines how the application integrates with Runtime |
| Scaling and concurrency | Scaling model, concurrency behavior, quotas, and throttling | **Needs verification** | Important for burst traffic and capacity planning |
| Resources | CPU, memory, storage, and other runtime resource constraints | **Needs verification** | Determines workload suitability |
| Networking | Inbound/outbound connectivity, VPC options, and network restrictions | **Needs verification** | Important for private enterprise APIs and data boundaries |
| Deployment | Supported packaging, agent frameworks, configuration, and deployment lifecycle | **Needs verification** | Determines operational model |
| Security | Runtime identity, credential handling, session boundaries, and logging exposure | **Needs verification** | Avoids treating isolation as a substitute for authorization |
| Observability | Available logs, traces, metrics, and correlation identifiers | **Needs verification** | Supports production troubleshooting |
| Cost | Billing dimensions and cost drivers | **Needs verification** | Supports workload and architecture choices |

**High-priority facts to verify (do not memorize as confirmed yet):**

- **MicroVM isolation:** the reported design is one isolated microVM per Runtime session. Verify the exact AWS wording and what resources are isolated. Do not translate this into an absolute guarantee that data can never leak; application bugs, shared external stores, credentials, logs, and downstream authorization remain separate concerns.
- **8-hour duration:** the reported maximum is up to 8 hours. Verify the precise limit name, whether it applies to a session or asynchronous workload, supported Runtime configuration/mode, and whether idle timeout is a separate setting.

**Important distinction:** Session isolation is not the same as user authorization. Even if the runtime provides an isolated execution environment, the application and downstream services must still enforce tenant, user, and resource-level access controls.

**How to study a numeric limit:** Record the exact limit, its unit, whether it is a hard limit or configurable timeout, the scope it applies to (request, session, workload, or account), and the AWS documentation page/date where it was verified. Do not generalize a limit across Runtime, Gateway, or other AgentCore capabilities.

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

## 12. Capability selection cheat sheet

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

## 13. Important comparisons and exam traps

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

## 14. End-to-end architecture scenarios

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

## 15. AIP-C01-style practice scenarios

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

## 16. Quick revision sheet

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

## 17. Official AWS references

- [Amazon Bedrock AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/)
- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)
- [AWS Certified Generative AI Developer – Professional](https://aws.amazon.com/certification/certified-generative-ai-developer-professional/)
- [AWS Machine Learning Blog](https://aws.amazon.com/blogs/machine-learning/)

Before implementing a feature or relying on a detail for an exam answer, verify its current name, supported regions, integration requirements, quotas, pricing, and exact security behavior in the relevant AWS documentation.
