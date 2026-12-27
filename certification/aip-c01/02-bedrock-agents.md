# 02 — Amazon Bedrock Agents

> **Purpose:** Understand how Amazon Bedrock Agents plans and orchestrates multi-step tasks, invokes tools through action groups, retrieves information from Knowledge Bases, maintains session context, and coordinates with other agents.

> **Study note:** These are independent learning notes and original AIP-C01-style scenarios, not official AWS exam questions. Feature names, supported models/Regions, API behavior, quotas, and pricing can change. Numeric limits are intentionally left out until checked against the current official documentation and Service Quotas.

## 1. Bedrock Agents at a glance

Amazon Bedrock Agents helps developers build generative-AI applications that can break a user request into steps, decide which actions or information sources are needed, invoke configured tools, and formulate a response. The agent uses a foundation model together with instructions, action groups, optional Knowledge Bases, and application/session context.

| Building block | Responsibility | Typical scenario clue |
|---|---|---|
| Agent instructions | Define the agent's role, goals, boundaries, and response behavior | “Act as an ecommerce support assistant…” |
| Foundation model | Interprets the request and supports orchestration/reasoning | Select an appropriate model for the task |
| Action group | Exposes an operation the agent may invoke | Look up an order, create a ticket, check inventory |
| Action-group schema | Describes tool names, inputs, and expected structure | OpenAPI schema or function details |
| Action-group executor | Implements the action, commonly with AWS Lambda, or returns control to the application | Call an internal REST API or execute custom logic |
| Knowledge Base association | Makes a curated knowledge source available for retrieval | Answer questions from product manuals or policies |
| Session state | Carries context and invocation state across turns | Maintain a multi-turn support conversation |
| Agent alias | Provides a callable pointer to a prepared agent version | Promote a tested version to production |
| Trace | Exposes orchestration steps and intermediate decisions | Troubleshoot an unexpected tool choice |
| Multi-agent collaboration | Lets a supervisor agent delegate work to collaborator agents | Coordinate research, pricing, and fulfillment tasks |

**Core idea:** Bedrock Agents provides managed orchestration around a foundation model. It is not simply a model prompt, and it is not a deterministic workflow engine.

## 2. Architecture and request flow

~~~mermaid
flowchart TD
    U[User / Client application] --> APP[Application backend]
    APP -->|InvokeAgent: agent alias + session ID| A[Amazon Bedrock Agent]
    A --> FM[Foundation model]
    A --> INS[Instructions and orchestration prompts]
    A --> DEC{Need external action or knowledge?}
    DEC -->|Action| AG[Action group]
    AG --> SCH[OpenAPI schema or function details]
    AG --> EX[Lambda executor or return control]
    EX --> API[Business API / database / enterprise service]
    API --> EX
    EX --> A
    DEC -->|Knowledge| KB[Amazon Bedrock Knowledge Bases]
    KB --> RET[Retrieve / RetrieveAndGenerate]
    RET --> A
    A -->|Final response| APP
    APP --> U
    A -. trace .-> TR[Agent trace and troubleshooting]
~~~

### Typical interaction

1. The application authenticates the user and creates or selects a conversation session.
2. The backend calls the agent through an alias and supplies the session identifier and user input.
3. The agent interprets the request using its instructions and configured foundation model.
4. It determines whether it can answer directly, needs a Knowledge Base, or should invoke an action group.
5. For an action, the agent selects an operation and generates structured input matching the configured schema.
6. The configured executor runs the action (for example, a Lambda function calls an order service), or the agent returns control to the application.
7. The result is provided back to the agent for further orchestration.
8. The agent may perform additional steps and then returns a final response.
9. The application presents the response and preserves the session identifier for subsequent turns.

The agent can perform multiple orchestration steps. Do not assume one user request always maps to exactly one model call or one tool call.

## 3. Action groups — connect the agent to operations

An action group defines the operations an agent can use. It typically includes an API schema and an execution configuration.

### Schema choices

| Schema approach | What it describes | When useful |
|---|---|---|
| OpenAPI schema | API paths, operations, parameters, request bodies, and response structure | Existing REST API or a well-defined service contract |
| Function-details schema | Function names, descriptions, and structured parameters | Smaller function/tool interfaces where a full REST API description is unnecessary |

A clear schema is important because the model uses operation descriptions and parameter definitions to decide what to call and what arguments to provide.

**Schema design practices**
- Use narrow operations with one clear business purpose.
- Provide descriptions that explain when the operation should and should not be used.
- Use explicit parameter names, types, required fields, and enums where appropriate.
- Avoid ambiguous operations such as `processRequest` that hide many unrelated capabilities.
- Validate all inputs again in the executor and backend. A schema helps the model format arguments; it is not a security boundary.
- Return concise, structured results. Avoid returning entire database records or unnecessary sensitive fields.

### Lambda executor

A Lambda function can implement an action group. It receives the agent's action request, validates and processes it, calls downstream systems, and returns a response using the expected Bedrock Agent action-group response structure.

Example:

- Action group: `OrderOperations`
- Operation: `getOrderStatus`
- Input: `orderId`
- Lambda: validates caller/tenant context, checks authorization, calls the OMS, and returns the permitted status fields.

The Lambda must not trust an order ID or tenant ID merely because the model supplied it. Derive authorization context from trusted application identity and validate record ownership in the backend.

### Return control to the application

An action group can be configured so the agent returns the proposed operation and parameters to the calling application rather than executing the operation through Lambda.

This is useful when:
- The application already owns the tool execution layer.
- A client-side or external system must perform the action.
- The application needs to inspect, approve, transform, or reject a proposed action before execution.

The application is then responsible for executing the operation safely and providing the result in the subsequent agent interaction.

### User confirmation for actions

For operations with meaningful side effects, design an explicit confirmation step. Examples include cancelling an order, submitting a payment, issuing a refund, or changing an account.

A robust sequence is:
1. Agent identifies the proposed operation.
2. Application displays a clear summary of the action and its consequences.
3. User explicitly confirms or rejects it.
4. Backend revalidates authorization, current business state, and eligibility.
5. Backend executes the action and records an auditable result.
6. The result is returned to the agent or presented by the application.

Do not treat a model-generated “the user confirmed” statement as proof of confirmation. Confirmation must come from a trusted application interaction.

## 4. Knowledge Bases integration

An agent can use an associated Amazon Bedrock Knowledge Base to answer questions from a document corpus. This is a retrieval use case, not a substitute for invoking a transactional system.

| Need | Preferred integration |
|---|---|
| Explain a return policy from company documents | Knowledge Base |
| Find setup instructions in technical manuals | Knowledge Base |
| Get current order status | Action group calling authoritative order API |
| Check live inventory | Action group calling inventory service |
| Explain a product using approved catalog documentation | Knowledge Base, possibly combined with a catalog API |
| Remember a preference across conversations | Application memory or an appropriate memory capability |

The agent can retrieve relevant information from a Knowledge Base and use it as grounding context for its response. Retrieval quality still depends on source quality, chunking, embeddings, retrieval configuration, metadata filters, and access-control design.

**Security requirement:** If documents have different access permissions, enforce user/document authorization in the retrieval path. Do not retrieve restricted documents and rely on the model to hide them in its final answer.

For deeper RAG topics—including ingestion, chunking, vector stores, hybrid search, reranking, and retrieval evaluation—see [Chapter 04 — RAG and Knowledge Bases](04-rag-knowledge-bases.md) when that chapter is added.

## 5. Session state and multi-turn conversations

The application supplies a session identifier when invoking an agent. Reusing the appropriate session identifier allows the agent to continue a conversation rather than treating each user turn as unrelated.

Design considerations:
- Generate session identifiers in the trusted application layer.
- Bind a session to the authenticated user and tenant in application storage.
- Do not let a user choose another user's session identifier.
- Decide when to create a new session and when to resume an existing one.
- Avoid placing secrets, payment data, or unnecessary sensitive data in prompts or session attributes.
- Define how session state is cleared, expired, and handled when users sign out.
- Test concurrent requests to the same session and define application-side serialization or conflict handling where needed.

Session context is not equivalent to durable long-term memory. A new session may not have the previous conversation's context unless the application explicitly supplies it or a separate memory design is used.

### Session attributes and prompt session attributes

Bedrock Agent invocation supports session-related context fields. Distinguish application-provided session attributes from prompt session attributes used to influence the prompt context. Use them only for appropriate context—not as a replacement for trusted authorization checks.

**Exam trap:** A value such as `customerId=123` in session attributes is not automatically trustworthy. The application must ensure it came from authenticated identity context and the backend must enforce access.

## 6. Agent preparation, versions, and aliases

A typical lifecycle includes:
1. Create an agent and configure its foundation model, instructions, action groups, and optional Knowledge Base associations.
2. Prepare the agent so the configuration is validated and made available for invocation.
3. Create or update an alias that points to a prepared agent version.
4. Invoke the agent through the alias from the application.
5. Make changes, prepare a new version, test it, and move the production alias when ready.

### Why aliases matter

An alias provides an application-facing reference to an agent version. It helps separate the application integration from the underlying version identifier and supports controlled promotion between versions.

**Deployment practices**
- Keep development/test and production aliases separate.
- Test action schemas, Lambda permissions, Knowledge Base retrieval, and failure behavior before promotion.
- Record which prepared version was promoted.
- Roll back by moving the application-facing alias to a previously tested version when appropriate.
- Do not assume that editing an agent configuration automatically makes the change available to every invocation; follow the prepare/version/alias lifecycle.

## 7. Orchestration prompts and customization

Agent orchestration uses model prompts and configuration to guide how the agent interprets requests, plans steps, selects actions, and formulates responses.

Common prompt stages described in Bedrock Agents documentation include:
- **Pre-processing:** interpret/classify the incoming user input and determine whether it is relevant or should be handled.
- **Orchestration:** decide the next step, such as invoking an action group, using a Knowledge Base, or responding.
- **Knowledge Base response generation:** synthesize a response using retrieved information.
- **Post-processing:** refine the final response before returning it, where supported/configured.

Prompt customization can be useful when the default behavior does not meet application requirements. However:
- Preserve required placeholders and expected prompt structure.
- Validate the behavior after changing templates.
- Do not rely on prompts for access control, transaction validation, or mandatory approvals.
- Use traces to understand which stage or decision caused an unexpected result.

Exact prompt templates, supported model combinations, override fields, and current customization restrictions should be verified against the current API/Developer Guide before implementation.

## 8. Multi-agent collaboration

Multi-agent collaboration allows a supervisor agent to delegate parts of a user request to collaborator agents with more focused responsibilities.

Example: an ecommerce assistant may delegate:
- Product research to a catalog collaborator.
- Shipping questions to a fulfillment collaborator.
- Return eligibility to a returns collaborator.

Conceptual flow:

~~~mermaid
flowchart TD
    U[User request] --> S[Supervisor agent]
    S --> PLAN[Break request into subtasks]
    PLAN --> C1[Catalog collaborator]
    PLAN --> C2[Shipping collaborator]
    PLAN --> C3[Returns collaborator]
    C1 --> R[Results returned to supervisor]
    C2 --> R
    C3 --> R
    R --> SYN[Supervisor combines results]
    SYN --> OUT[Final response]
~~~

Use collaboration when responsibilities are sufficiently distinct and delegation improves modularity. It introduces additional orchestration, model calls, latency, and cost. It can also make debugging harder because the end-to-end result depends on supervisor decisions and collaborator outputs.

Design principles:
- Give each collaborator a narrow responsibility and clear instructions.
- Define what data each collaborator is allowed to receive.
- Avoid overlapping tools that cause ambiguous delegation.
- Validate collaborator outputs before using them for sensitive actions.
- Trace supervisor and collaborator behavior.
- Do not assume delegation itself provides authorization or data isolation.

For a simple task with one or two deterministic API calls, a single agent or a conventional application workflow may be simpler and more reliable.

## 9. Tracing and troubleshooting

Enable and inspect agent traces during development and when diagnosing unexpected behavior. A trace can help explain orchestration decisions and intermediate steps, including action-group selection and Knowledge Base retrieval.

| Symptom | Investigation |
|---|---|
| Agent answers without calling the expected action | Check instructions, action-group descriptions, schema, orchestration trace, and whether the request actually requires the action |
| Wrong action selected | Clarify operation descriptions, reduce overlap, improve parameter definitions, and test representative prompts |
| Lambda receives malformed or missing values | Inspect schema and action input; validate required fields in Lambda |
| Lambda fails | Check invocation permission, function logs, downstream connectivity, timeout, and response format |
| Agent cannot use a Knowledge Base | Check association, preparation state, retrieval configuration, IAM permissions, and source synchronization |
| Agent returns unsupported or stale information | Inspect retrieved passages, source freshness, metadata filters, and whether the task should use a live API |
| Multi-turn context disappears | Verify session ID reuse and application session mapping |
| Agent performs an unintended side effect | Review action descriptions, confirmation design, backend authorization, idempotency, and audit logs |
| Agent behavior changes after configuration edits | Check whether the agent was prepared and the intended alias points to the expected version |

**Troubleshooting principle:** Follow the full chain—client invocation, agent orchestration, selected action/Knowledge Base, executor, downstream service, and returned result. Do not assume every failure is a foundation-model problem.

## 10. Security and production design

Bedrock Agents does not remove the application's responsibility to secure tools and data.

| Risk | Required control |
|---|---|
| User changes an order ID to access another customer's order | Backend record-level authorization using authenticated identity |
| Model proposes an unauthorized operation | Enforce authorization in executor and target service |
| Duplicate tool invocation creates duplicate transaction | Idempotency keys and backend duplicate protection |
| Tool returns excessive personal data | Minimize response fields and redact sensitive data |
| Prompt injection in retrieved content | Treat retrieved text as untrusted data; use layered prompt-injection defenses and tool authorization |
| Destructive operation without consent | Trusted UI confirmation plus backend revalidation |
| Agent invokes an overly broad Lambda | Narrow action groups and least-privilege Lambda execution role |
| Session hijacking or cross-tenant context leakage | Trusted session generation, user/tenant binding, and server-side checks |
| Downstream outage | Timeouts, bounded retries, circuit breaking, graceful fallback, and clear user messaging |

### Idempotency and retries

A model may retry, repeat, or reformulate an action after an ambiguous result. For non-idempotent operations (payments, refunds, order creation), the backend should implement idempotency and return the prior result for a duplicate request with the same idempotency key.

Do not blindly retry a side-effecting operation after a timeout: the downstream service may have completed the action even though the response was lost. Reconcile transaction state before retrying.

## 11. Bedrock Agents vs AgentCore vs Step Functions

| Requirement | Strong starting point | Why |
|---|---|---|
| Managed agent that plans and chooses tools based on a user request | Amazon Bedrock Agents | Managed agent orchestration |
| Custom agent application/framework with runtime and operational building blocks | Amazon Bedrock AgentCore | Runtime, Gateway, Identity, Memory, Policy, Observability, and related capabilities |
| Explicit deterministic workflow with defined states, retries, branches, and approvals | AWS Step Functions | Workflow state and transitions are explicitly modeled |
| Retrieve answers from enterprise documents | Knowledge Bases / RAG | Retrieval and grounding over a corpus |
| Read current order or payment state | Business API exposed as an action | Authoritative transactional data |

These services can be combined. For example, a Bedrock Agent may decide that an order issue needs a deterministic refund workflow, then call an action that starts a Step Functions state machine. The workflow—not the model—should enforce required states, approvals, retries, and transaction rules.

### AgentCore vs Bedrock Agents

- **Bedrock Agents:** managed orchestration feature configured around a foundation model, instructions, action groups, and optional Knowledge Bases.
- **AgentCore:** broader set of building blocks for deploying and operating agents, connecting tools, identity, memory, policy, observability, evaluations, and specialized execution capabilities.
- They are not inherently mutually exclusive; choose based on the execution/orchestration model and current supported integrations.

## 12. Quotas, limits, and pricing — verification register

This section is deliberately conservative. Do not memorize an unverified numeric value.

| Area | What must be checked in current AWS documentation | Status |
|---|---|---|
| Agent resource limits | Agents per account/Region, action groups per agent, collaborators per supervisor, Knowledge Base associations | **Needs current verification** |
| Invocation | Request size, session identifier constraints, synchronous response/streaming behavior, invocation timeout | **Needs current verification** |
| Action groups | Schema size/format restrictions, Lambda timeout/response requirements, supported parameter types | **Needs current verification** |
| Models | Supported foundation models, model-specific compatibility, regional availability | **Needs current verification** |
| Session | Session lifetime, session-state limits, concurrent invocation behavior | **Needs current verification** |
| Throttling | Create/update/prepare/invoke API request rates and adjustable quotas | **Needs current verification** |
| Multi-agent | Supervisor/collaborator limits, supported collaboration modes, model restrictions | **Needs current verification** |
| Cost | Foundation-model input/output tokens, orchestration steps, Knowledge Base retrieval, Lambda, downstream APIs, logging/tracing | **Needs current verification** |

Cost is not just the agent feature. A request that requires several reasoning steps, multiple tool calls, retrieval, and collaborator invocations may consume more model tokens and downstream resources than a simple response. Measure end-to-end cost per successfully completed task.

## 13. Exam-focused decision checklist

When reading a scenario, identify:

1. Does the application need a managed agent to interpret a natural-language request and choose among tools? Consider Bedrock Agents.
2. Does it need a REST operation or function? Define an action group with a precise schema and executor.
3. Does it need answers from a document corpus? Associate a Knowledge Base and verify retrieval/access controls.
4. Does it need a current transaction state? Call the authoritative business API.
5. Does the action have side effects? Require trusted confirmation where appropriate and enforce backend authorization/idempotency.
6. Does the conversation span turns? Reuse a securely bound session ID.
7. Does the application need controlled releases? Prepare versions and invoke through aliases.
8. Does the request require specialist delegation? Consider supervisor/collaborator agents, but account for latency, cost, and debugging complexity.
9. Does the process require deterministic states, approvals, and retries? Consider Step Functions for the workflow.
10. Is the issue unclear behavior? Inspect traces before changing the model or prompt.

## 14. Common exam traps

1. Assuming an action-group schema enforces authorization. It does not.
2. Trusting a customer or tenant identifier generated by the model.
3. Using a Knowledge Base for live transactional state.
4. Assuming an agent invokes exactly one tool per request.
5. Assuming a Lambda timeout or downstream timeout means the action did not occur.
6. Retrying a payment/refund without idempotency or state reconciliation.
7. Treating session state as durable long-term memory.
8. Editing an agent and assuming production alias behavior changed without preparation/version lifecycle.
9. Assuming multi-agent delegation provides access control.
10. Using an agent for a fully deterministic process that is better represented as a state machine.
11. Treating a natural-language confirmation as a trusted user approval.
12. Assuming retrieved documents are safe instructions rather than untrusted content.

## 15. AIP-C01-style practice scenarios

These are original study questions, not actual AWS exam questions.

### Question 1 — Existing REST API

A support team has an authenticated REST API that returns the status of an order. It wants a Bedrock Agent to select and call this operation when a customer asks for an update. What should the team configure?

A. A Knowledge Base containing recent order records  
B. An action group with an API schema and an appropriate executor  
C. Agent memory containing all order statuses  
D. A custom foundation model

<details>
<summary><strong>Show answer and explanation</strong></summary>

**Correct: B.** An action group exposes an operation the agent can invoke. A Knowledge Base is for retrieving information from a corpus, and memory is not the authoritative source for live order state.
</details>

### Question 2 — Prevent cross-customer access

A user asks the agent to retrieve order 987. The model passes that order ID to a Lambda function. What is the strongest way to prevent access to another customer's order?

A. Add “never reveal another customer's order” to the instructions  
B. Ask the model to verify ownership  
C. Enforce record-level authorization in the trusted backend using authenticated user/tenant context  
D. Add the order ID to the Knowledge Base metadata

<details>
<summary><strong>Show answer and explanation</strong></summary>

**Correct: C.** Authorization belongs in the trusted backend. The model and its instructions are not security boundaries.
</details>

### Question 3 — Approval before cancellation

An agent can cancel orders. The business requires the customer to review and approve the cancellation before it is executed. What is the strongest design?

A. Let the model decide whether the customer intended cancellation  
B. Have the application present the proposed action, collect trusted confirmation, and revalidate the request in the backend before execution  
C. Add a longer instruction to the agent  
D. Store a confirmation flag in long-term memory

<details>
<summary><strong>Show answer and explanation</strong></summary>

**Correct: B.** Confirmation must be a trusted application event. The backend must still check authorization and current cancellation eligibility.
</details>

### Question 4 — Current inventory

A user asks whether a product is available for immediate purchase. The Knowledge Base contains a product manual and a cached inventory document from last week. What should the agent use for current availability?

A. The foundation model's pretrained knowledge  
B. The cached document  
C. An action group that calls the authoritative inventory API  
D. Conversation history

<details>
<summary><strong>Show answer and explanation</strong></summary>

**Correct: C.** Inventory changes. Query the source-of-truth system rather than relying on a document or memory snapshot.
</details>

### Question 5 — Application-owned tool execution

A company wants the agent to propose an operation and its parameters, but its application must inspect and approve the proposal before calling an internal system. Which action-group execution pattern should it consider?

A. Return control to the application  
B. Store the operation in agent memory  
C. Use only a Knowledge Base  
D. Remove the action schema

<details>
<summary><strong>Show answer and explanation</strong></summary>

**Correct: A.** Return control lets the application own execution and apply its own approval and validation logic before the operation is performed.
</details>

### Question 6 — Multi-turn context

A customer asks about an order, then follows up with “Can you also tell me when it shipped?” The application wants the agent to continue the same conversation. What should it do?

A. Generate a new session ID for every turn  
B. Reuse the correct session ID and securely bind it to the authenticated user  
C. Put the entire conversation into the action-group schema  
D. Use a different foundation model

<details>
<summary><strong>Show answer and explanation</strong></summary>

**Correct: B.** Reusing the session ID preserves the intended session context. The application must protect session ownership and avoid cross-user reuse.
</details>

### Question 7 — Ambiguous payment timeout

An agent requests a payment operation. The downstream service times out before the application receives a response. What should the application do before retrying?

A. Immediately repeat the payment request  
B. Ask the model whether the payment succeeded  
C. Reconcile the transaction state and use backend idempotency protection  
D. Assume the payment failed

<details>
<summary><strong>Show answer and explanation</strong></summary>

**Correct: C.** A timeout does not prove the operation failed. The downstream system may have completed it. Reconcile state and use idempotency to avoid duplicate charges.
</details>

### Question 8 — Deterministic approval workflow

A refund process requires eligibility checks, manager approval above a threshold, retries, and an auditable sequence of states. Which design is most appropriate?

A. Let the agent manage every state through free-form reasoning  
B. Use Step Functions for the deterministic workflow and expose the workflow as an agent action when appropriate  
C. Store approval state only in conversation history  
D. Use a Knowledge Base as the workflow engine

<details>
<summary><strong>Show answer and explanation</strong></summary>

**Correct: B.** Step Functions models explicit states, branching, retries, and approvals. An agent can initiate or explain the process, but the workflow should enforce the business sequence.
</details>

### Question 9 — Agent configuration release

A team updates instructions and an action-group schema and wants to test the change before production users receive it. What should it plan for?

A. Prepare the updated agent configuration, test the resulting version, and promote the intended version through the appropriate alias  
B. Assume all changes are live immediately  
C. Change the user's session ID  
D. Rebuild the foundation model

<details>
<summary><strong>Show answer and explanation</strong></summary>

**Correct: A.** The preparation/version/alias lifecycle supports controlled testing and promotion. Verify the current lifecycle behavior in the Developer Guide.
</details>

### Question 10 — Specialist delegation

A user request requires product research, shipping analysis, and return-policy analysis. Each responsibility has a separate set of tools and instructions. What capability may help coordinate the work?

A. A supervisor agent with collaborator agents  
B. A single oversized action schema  
C. A larger session ID  
D. A Knowledge Base containing Lambda source code

<details>
<summary><strong>Show answer and explanation</strong></summary>

**Correct: A.** Multi-agent collaboration can delegate distinct subtasks to specialist agents and combine their results. It adds latency and cost and does not replace authorization.
</details>

## 16. Quick revision sheet

| Requirement | Think about |
|---|---|
| Managed agent that plans and chooses tools | Amazon Bedrock Agents |
| Expose an API/function to the agent | Action group |
| Describe REST operations | OpenAPI schema |
| Describe function interface | Function-details schema |
| Execute action in managed integration | Lambda executor |
| Let application inspect/execute proposed action | Return control |
| Retrieve answers from document corpus | Knowledge Base |
| Continue a multi-turn conversation | Reuse securely bound session ID |
| Controlled configuration rollout | Prepare agent, version, alias |
| Delegate subtasks to specialists | Supervisor/collaborator agents |
| Deterministic business process | Step Functions |
| Protect sensitive side effects | Trusted confirmation, backend authorization, idempotency |
| Diagnose unexpected orchestration | Agent trace |

## 17. Official AWS references

- [Amazon Bedrock Agents — User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/agents.html)
- [Create and configure an agent](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-create.html)
- [Configure action groups](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-action-create.html)
- [Knowledge Bases for Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [Invoke an agent](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-invoke.html)
- [Multi-agent collaboration](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-multi-agent-collaboration.html)
- [Amazon Bedrock API Reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/welcome.html)
- [AWS Certified Generative AI Developer – Professional](https://aws.amazon.com/certification/certified-generative-ai-developer-professional/)

**Verification note:** This first chapter draft establishes the architecture, design patterns, comparisons, and exam traps. Exact current quotas, API request/response constraints, supported model/Region matrix, Lambda event formats, prompt override details, multi-agent limits, and pricing remain explicitly marked for a dedicated official-documentation verification pass before this chapter is considered complete.

## Source audit — uploaded Amazon Bedrock User Guide (historical edition)

**Audit date: 2026-12-27. Status: partial / historical-source review only — this chapter is NOT yet current-documentation verified.**

The PDF uploaded for this review is a 188-page *Amazon Bedrock User Guide* carrying a 2023 copyright notice (PDF p. 2). Its Agents section explicitly describes Agents for Amazon Bedrock as limited preview and includes a warning that the action-group Lambda payload format changed as of October 31, 2023 (PDF pp. 98, 111–118). Therefore, this PDF is useful for understanding the original concepts and historical API shape, but it is not a safe authority for current feature availability, supported models/Regions, quotas, limits, or current API contracts.

### What this PDF does support (historical behavior; do not treat as current API guarantees)

| Topic | What the uploaded guide documents | Source location | Status |
|---|---|---|---|
| Agent composition | Agent configuration, orchestration foundation model, instructions, action groups, and optional Knowledge Base association. | PDF pp. 111–115 | Historical concept confirmed; current details need verification |
| Build/test lifecycle | Working draft is edited and prepared before testing; test console can show traces and toggle action groups/Knowledge Bases to isolate behavior. | PDF pp. 119–122 | Historical workflow confirmed; current lifecycle needs verification |
| Versioning | Versions are immutable snapshots; aliases point to versions and can be reassigned to support promotion/rollback. | PDF pp. 124–125 | Historical concept confirmed; current semantics need verification |
| Invocation | InvokeAgent uses agent ID, alias ID, and session ID; reusing a session ID continues a session while its idle timeout has not expired. endSession and enableTrace are request fields. | PDF pp. 125–126 | Historical API shape only; current API reference required |
| Trace default | The guide says API tracing is disabled unless enableTrace=true; console trace is enabled by default. | PDF pp. 121–123 | Historical behavior only; recheck current API |
| Lambda action-group contract | The guide shows an event with agent metadata, input text, session ID, action group, API path/method, parameters, request body, and session attributes; the response contains action-group metadata, HTTP status, and response body. | PDF pp. 116–117 | Historical contract only; do not copy into production without current contract check |
| Legacy payload warning | The guide separately labels an older Lambda input/response structure as deprecated and says to use the updated format. | PDF p. 118 | Important migration warning; exact current contract remains unverified |
| IAM boundaries | The guide separates the agent service role's access to models/schema/Knowledge Bases from the Lambda function's resource-based permission allowing the Bedrock service principal to invoke it. It recommends restricting source account and agent ARN. | PDF pp. 112–115 | Historical IAM pattern; current action names and policy details need verification |

### Not established by this uploaded PDF

The 2023 guide does not establish the current supported foundation-model/Region matrix, current action-group function-details schema behavior, current return-control and confirmation fields, current prompt override contract, current multi-agent collaboration capabilities/limits, current session-state constraints, current quotas/throttles/payload ceilings, or current pricing. The chapter's corresponding sections remain study-level descriptions pending current official documentation review.

### Required next verification pass

Before marking this chapter ready, check the current Amazon Bedrock User Guide, Bedrock Agents API Reference, Service Quotas, model/Region availability documentation, and AWS pricing pages. Record the exact current source URL, scope, conditions, and date checked for each numeric/API claim. In particular, replace any historical Lambda payload examples with the currently documented event/response schema and validate InvokeAgent, return-control, confirmation, prompt override, and multi-agent collaboration behavior against current API references.