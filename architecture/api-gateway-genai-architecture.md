# Amazon API Gateway: Architecture, GenAI patterns, and AIP-C01 study notes

## What is Amazon API Gateway?

Amazon API Gateway is a managed service for creating, publishing, securing, monitoring, and managing APIs. It provides an HTTPS entry point for applications and services, and can route requests to backends such as AWS Lambda, HTTP services, and supported AWS service integrations.

For generative AI applications, API Gateway commonly acts as the public API layer in front of an application backend that authenticates users, validates requests, applies application-level controls, orchestrates retrieval and model calls, and returns the response.

> **Exam perspective:** These notes connect API Gateway concepts to common generative-AI application architectures relevant to AWS Certified Generative AI Developer – Professional (AIP-C01) study. They are a study aid, not a claim that every item is an official exam objective or that the exam tests a specific API Gateway configuration.

## GenAI use case: secure enterprise document Q&A API

An enterprise wants to expose a Retrieval-Augmented Generation (RAG) assistant to web and mobile clients. Users ask questions about internal policy and product documents. The API must authenticate users, protect the model backend, retrieve relevant content, invoke a foundation model, and return a grounded answer.

![Amazon API Gateway fronting a secure GenAI RAG application](../images/api-gateway-genai-rag.svg)

### Request flow

1. **Client request:** A web or mobile application sends a question and conversation/session reference over HTTPS.
2. **Edge protection:** Optionally, Amazon CloudFront and AWS WAF provide edge delivery and request filtering before API Gateway. WAF can also be associated with supported API Gateway API types/configurations.
3. **API Gateway:** The API validates the request shape, applies configured throttling, routes the request, and enforces the configured authorization mechanism.
4. **Authentication and authorization:** A JWT/Cognito authorizer, IAM authorization, or Lambda authorizer validates the caller according to the API design. The backend also enforces user/tenant-level document access; authenticating a user does not automatically authorize every document.
5. **Backend orchestration:** AWS Lambda (or a containerized service behind an HTTP integration) validates business rules, applies per-user limits, and orchestrates the RAG request.
6. **Retrieve context:** The backend queries Amazon Bedrock Knowledge Bases or another approved retrieval service/vector store. The retrieval layer returns relevant passages and source references subject to the user's access scope.
7. **Guard and invoke model:** The backend invokes an Amazon Bedrock foundation model, optionally applying a Bedrock Guardrail and including the retrieved context in the prompt.
8. **Response:** The backend returns the answer and useful source references through API Gateway to the client. For long-running tasks, use an asynchronous job pattern rather than keeping an HTTP request open indefinitely.
9. **Telemetry:** CloudWatch captures API and backend telemetry. Application logs should use correlation IDs and avoid logging prompts, retrieved documents, or personal data unless explicitly required and protected.

## Main components and responsibilities

| Component | Responsibility |
|---|---|
| Amazon API Gateway | API endpoint, routing, request/response handling, authorization integration, throttling, stages, and API monitoring. |
| AWS WAF | Filters web requests using configured rules; useful for common web threats and request controls. |
| Amazon Cognito / JWT issuer | Authenticates users and issues tokens. API Gateway can validate supported JWTs using an appropriate authorizer configuration. |
| IAM authorization | Uses AWS Signature Version 4 for callers authorized through IAM. |
| Lambda authorizer | Runs custom authorization logic and returns an authorization decision/policy or supported response format. |
| AWS Lambda | Application backend: validation, tenant checks, prompt assembly, retrieval/model orchestration, and response shaping. |
| Amazon Bedrock Knowledge Bases | Retrieves relevant content from a configured knowledge base for RAG workflows. |
| Amazon Bedrock Runtime | Invokes foundation models, for example through the Converse API or model-specific APIs. |
| Amazon Bedrock Guardrails | Applies configured safeguards to supported model interactions; it complements, but does not replace, application authorization and validation. |
| Amazon S3 | Stores source documents and other durable objects used by the knowledge ingestion pipeline. |
| Vector store / search service | Stores embeddings and supports semantic retrieval, depending on the Knowledge Bases configuration. |
| DynamoDB | Optional storage for conversation metadata, user/session state, job status, idempotency, or usage counters. |
| CloudWatch | API metrics, access/execution logs where configured, Lambda logs, alarms, and operational visibility. |

## API Gateway API types: quick comparison

| API type | Best-known fit | Notes |
|---|---|---|
| **HTTP API** | Lower-cost, lower-latency HTTP APIs with common features | Supports common integrations and JWT/Lambda authorizers. Feature set differs from REST APIs. |
| **REST API** | Feature-rich API management and REST workloads | Offers features such as API keys/usage plans, request validation, caching, and a broader set of API management controls. Check feature availability for the chosen endpoint and integration type. |
| **WebSocket API** | Persistent two-way communication | Useful for interactive applications that need server-to-client messages, such as token/status notifications or live collaboration. |

Choose based on required capabilities, not just the label "REST" or "HTTP". Verify the feature matrix for the exact API type, Region, endpoint type, and integration.

## Authentication, authorization, and API keys

| Mechanism | What it does | When to use |
|---|---|---|
| IAM authorization | Authenticates AWS principals with SigV4-signed requests and evaluates IAM permissions | Service-to-service or AWS-aware clients. |
| Cognito/JWT authorizer | Validates a supported JWT and configured claims/scopes | User-facing applications with an identity provider. |
| Lambda authorizer | Calls custom code to make an authorization decision | Custom token formats, centralized policy checks, or bespoke authorization logic. |
| API key + usage plan | Identifies a usage-plan consumer and supports metering/throttling controls | Usage management for API consumers, not as the sole security boundary. |

**Exam trap:** An API key is not a replacement for authentication or authorization. Do not treat a secret API key as proof of user identity. Combine usage plans with an appropriate authorizer and backend authorization.

Also distinguish:
- **Authentication:** Who is calling?
- **Authorization:** What is this caller allowed to do?
- **Throttling:** How much traffic is admitted over time?
- **Quota/usage plan:** What usage allowance or metering applies to a consumer?

## Security and protection cheat sheet

- **TLS:** Use HTTPS and an appropriate custom domain/certificate configuration for client-facing APIs.
- **Authorizers:** Select IAM, JWT/Cognito, or Lambda authorization according to caller identity and policy needs.
- **Least privilege:** Restrict API Gateway invocation permissions and backend roles. Keep model invocation and data-store permissions on the backend role, not in the browser/mobile client.
- **Tenant isolation:** Derive tenant/user identity from validated claims or trusted context. Enforce document-level access in the retrieval/backend layer; never trust a client-supplied tenant ID by itself.
- **AWS WAF:** Add managed/custom rules, rate-based controls, and request filtering where supported and appropriate.
- **Throttling:** Configure account, stage, route/method, or usage-plan controls as applicable. Treat throttling as a protective limit, not a substitute for per-user business quotas.
- **Input validation:** Validate body size, content type, schema, allowed model options, and prompt length. Reject unexpected fields and unsupported file types.
- **Secrets:** Store provider/API secrets in a managed secret store; do not hardcode them in Lambda environment variables or client code.
- **Private integration:** Use private API patterns and VPC connectivity where the API should not be publicly reachable. VPC Link can connect API Gateway to supported private backend targets; verify supported target types for the API flavor.
- **Logging:** Avoid exposing Authorization headers, tokens, API keys, prompts, PII, and retrieved confidential text in logs. Configure data tracing only when justified and protect access/retention.
- **Abuse controls:** Add application-level limits for tokens, requests per user, concurrent jobs, and spend. API Gateway throttling alone cannot enforce every GenAI cost policy.

## GenAI-specific design patterns

### 1. Synchronous request/response

Use for short requests with predictable latency.

Client → API Gateway → Lambda/service → retrieval → Bedrock → response

Keep timeouts, model latency, retrieval latency, and payload sizes in mind. Do not assume the API Gateway integration can wait indefinitely for a model response.

### 2. Asynchronous inference/job pattern

Use for long document analysis, multi-step agent tasks, batch summarization, or workflows that may exceed synchronous request limits.

1. Client submits a job to API Gateway.
2. Backend validates the request, stores a job record, and starts an asynchronous workflow (for example, Step Functions or an event-driven worker).
3. API returns **HTTP 202 Accepted** and a job ID.
4. Client polls a status endpoint or receives a notification when processing completes.
5. Client retrieves the result from a protected endpoint or object location.

This pattern improves resilience and avoids tying up a client request while a long-running workflow executes.

### 3. Streaming responses

For chat experiences that need incremental output, choose an integration/API design that explicitly supports response streaming and verify its current constraints. API Gateway REST API response streaming can be used with supported integrations, including Lambda response streaming, subject to service limits and configuration. Do not assume every HTTP API integration or Lambda invocation mode streams automatically.

If streaming is not required, a normal request/response or asynchronous job pattern is simpler.

### 4. WebSocket interaction

Use a WebSocket API when the application needs persistent two-way communication, such as sending progress notifications or server-initiated updates. A common pattern stores the connection ID and uses a backend to post messages to connected clients. Design for reconnects, expired connections, and authorization.

## AIP-C01 study cheat sheet

| Topic | Remember |
|---|---|
| API Gateway's role | Managed API front door; it is not the LLM and does not itself implement RAG. |
| Backend orchestration | Lambda or a service backend validates, authorizes data access, retrieves context, calls Bedrock, and shapes responses. |
| Model access | Keep Amazon Bedrock credentials/permissions on the backend execution role; never expose AWS credentials to clients. |
| User identity | JWT/Cognito, IAM, or Lambda authorizer depending on the client and trust model. |
| API key | Usage identification/metering; not user authentication. |
| RAG authorization | Filter retrieval by the authenticated user's/tenant's allowed corpus. |
| Guardrails | Use Bedrock Guardrails for supported content safeguards; still validate inputs and enforce authorization in application code. |
| Rate and cost control | API throttles + per-user quotas + token/input limits + concurrency controls + usage monitoring. |
| Long-running task | Return 202 + job ID; orchestrate asynchronously and expose a status/result API. |
| Streaming chat | Confirm that the selected API type and integration support the desired streaming behavior. |
| Observability | Correlation ID across API Gateway, Lambda, retrieval, Bedrock call, and workflow/job. Avoid sensitive payload logging. |
| Private backend | Use private integrations/VPC connectivity where required; API exposure and backend network reachability are separate concerns. |

### Quick scenario questions

**Scenario: Public GenAI chatbot; users sign in with a corporate identity provider.**
- Use a JWT authorizer when the provider issues compatible JWTs and configure issuer/audience/scopes correctly.
- Enforce document permissions in the backend/retrieval layer; valid login does not imply access to all indexed documents.

**Scenario: A partner needs usage metering, but each partner user must also be authenticated.**
- Use an authorizer for identity/authorization and API keys/usage plans for consumer metering/throttling where appropriate.
- Do not use the API key as the only security mechanism.

**Scenario: Model summarization takes several minutes.**
- Use an asynchronous job pattern, often with Step Functions or an event-driven backend.
- Return 202 and a job ID, persist status, and provide a status/result endpoint or notification.

**Scenario: Chat UI needs tokens as they are generated.**
- Select a streaming-capable integration and verify API Gateway's current response-streaming support and constraints, or use another suitable streaming architecture.
- Do not assume a standard buffered Lambda proxy response will stream.

**Scenario: Users must only retrieve documents belonging to their department.**
- Derive identity/department from trusted token claims or server-side identity data.
- Enforce filtering in the retrieval service/backend. Never rely only on a department value supplied in the request body.

## AWS Console walkthrough

1. Open **API Gateway → APIs** and choose **Create API**.
2. Select HTTP API, REST API, or WebSocket API based on the requirements.
3. Configure routes/resources and methods, then connect the backend integration (for example, a Lambda function).
4. Configure the authorizer and test both authorized and unauthorized requests.
5. Configure stages, deployment, throttling, access logging, and metrics as appropriate for the API type.
6. For a custom domain, configure the API mapping and the required certificate/DNS records.
7. Send test requests and inspect API Gateway metrics and backend CloudWatch logs using a shared correlation ID.

Console labels and capabilities vary by API type and evolve over time. The companion diagram is an illustrative reference architecture, not a screenshot from a live AWS account.

## Common mistakes and interview traps

- Using an API key as the only authentication method.
- Putting Bedrock permissions or long-lived AWS credentials in a browser/mobile app.
- Assuming API Gateway automatically provides RAG, prompt safety, tenant isolation, or model cost governance.
- Trusting a client-supplied user ID or tenant ID without validating it against the authenticated principal.
- Logging full prompts, documents, tokens, or authorization headers by default.
- Using a synchronous request for work that may exceed integration/client timeouts.
- Assuming every API type has identical features, authorizers, integration types, or streaming support.
- Confusing API Gateway throttling with a complete per-user token/spend budget.
- Assuming WAF, API Gateway authorization, and backend authorization are interchangeable; they address different layers.

## Interview-ready summary

Amazon API Gateway is the managed HTTPS/API entry point for a GenAI application. It handles API routing and can enforce configured authorization, throttling, and monitoring. A backend such as Lambda performs request validation, tenant-level authorization, retrieval, Bedrock model invocation, and response shaping. For long-running inference, use an asynchronous job/workflow pattern; for incremental chat output, verify a streaming-capable integration. API keys support usage management but are not authentication, and the backend must protect model permissions and retrieved data.

## Official documentation to review

- [Amazon API Gateway documentation](https://docs.aws.amazon.com/apigateway/)
- [Choose between HTTP APIs and REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)
- [API Gateway authorization](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-control-access-to-api.html)
- [API Gateway throttling](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html)
- [API Gateway response streaming](https://docs.aws.amazon.com/apigateway/latest/developerguide/response-transfer-mode.html)
- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)
- [AWS Certified Generative AI Developer – Professional](https://aws.amazon.com/certification/certified-generative-ai-developer-professional/)

## Review checklist

- [ ] Select API type based on required features and interaction pattern.
- [ ] Configure a real authorizer; do not rely on API keys for authentication.
- [ ] Enforce user/tenant authorization in the backend and retrieval layer.
- [ ] Keep Bedrock invocation permissions on a least-privilege backend role.
- [ ] Apply throttling and application-level request/token/spend limits.
- [ ] Choose synchronous, asynchronous, or streaming behavior deliberately.
- [ ] Protect logs and correlate API/backend/model operations.
- [ ] Test unauthorized access, cross-tenant retrieval, malformed input, throttling, timeouts, and backend failures.
