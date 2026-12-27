# 03 — Foundation Models and Inference

> **Status: initial study draft — current technical verification pending.** This chapter establishes the concepts and decision framework. Model/Region availability, API field support, payload limits, token limits, throughput quotas, pricing, and feature-specific constraints must be checked against current AWS documentation and Service Quotas before this chapter is marked verified.
>
> These are independent learning notes and original AIP-C01-style scenarios, not official AWS exam questions.

## 1. Foundation models in Amazon Bedrock

A foundation model (FM) is a pretrained model that can be adapted to many tasks through prompting, retrieval-augmented generation (RAG), or model customization. Amazon Bedrock provides managed access to models from AWS and third-party providers through a common AWS service experience.

| Model family | Typical tasks | Key selection question |
|---|---|---|
| Text generation / chat | Q&A, summarization, reasoning, content generation, agent orchestration | Does the model meet quality, latency, context-window, and cost needs? |
| Embeddings | Convert supported inputs into vectors for semantic retrieval | Is the embedding model compatible with the vector dimensions and retrieval design? |
| Reranking | Reorder retrieved candidates by relevance to a query | Does reranking improve answer quality enough to justify latency and cost? |
| Image generation | Generate or edit images from prompts and supported image inputs | Are image quality, safety controls, dimensions, and cost appropriate? |
| Multimodal | Process combinations of text, images, audio, or video where supported | Which modalities and input formats does the selected model support? |
| Speech / audio | Speech recognition, generation, or understanding, depending on model | Are streaming, language, voice, and audio-format requirements supported? |

Do not assume every model supports every modality, API, parameter, Region, or Bedrock feature. Treat capability as a matrix of model ID, Region, API, modality, and feature support.

## 2. Selecting the right model

Model selection is an engineering decision—not simply choosing the model with the strongest benchmark score.

| Requirement | What to evaluate |
|---|---|
| Task fit | Classification, extraction, summarization, coding, reasoning, chat, image generation, embeddings, or reranking |
| Quality | Accuracy on representative prompts, groundedness, instruction following, and consistency |
| Context window | Maximum input context and remaining capacity for generated output |
| Output capacity | Maximum generated tokens and model-specific response constraints |
| Latency | Time to first token and total completion time under realistic load |
| Throughput | Requests, tokens, and concurrency at expected peak traffic |
| Cost | Input/output token rates, modality pricing, batch and provisioned options |
| Data and compliance | Data handling, supported Regions, provider terms, and organizational requirements |
| Integration | Converse/API compatibility, tool use, structured output, streaming, and guardrail support |
| Operational fit | Availability, quotas, fallback options, monitoring, and model lifecycle |

### Practical selection workflow

1. Define the business task and measurable acceptance criteria.
2. Shortlist models that support the required modality, API, Region, and features.
3. Build a representative evaluation set, including normal, edge, ambiguous, and adversarial inputs.
4. Compare quality, groundedness, latency, and cost using the same prompts and test data.
5. Test realistic context sizes and expected concurrency.
6. Verify quotas and throughput capacity in the target account and Region.
7. Select a primary model and define a tested fallback strategy where appropriate.
8. Re-evaluate when model versions, prompts, retrieval data, or traffic patterns change.

**Exam principle:** The best model is the one that meets the workload's quality and operational requirements at an acceptable cost—not necessarily the largest or most expensive model.

## 3. Amazon Bedrock inference APIs

The main distinction is between provider-specific request formats and a more unified conversational interface.

### InvokeModel
- Uses the selected model's model ID or supported inference-profile identifier.
- Request and response bodies generally follow the model provider's schema.
- Offers access to model-specific capabilities and parameters.
- Requires the application to understand the selected model's payload format.

### InvokeModelWithResponseStream
- Streaming counterpart for supported models.
- Returns generated content incrementally rather than waiting for the entire response.
- Useful for interactive experiences where showing the first generated content improves perceived responsiveness.
- The application must handle stream events, partial content, completion, and error events.

### Converse
- Provides a consistent messages-based interface across supported conversational models.
- Supports multi-turn message structures and supported features such as system prompts, inference configuration, and tool configuration where available.
- Reduces provider-specific request/response handling when switching between compatible models.
- Does not make all model capabilities identical; model-specific features and constraints still differ.

### ConverseStream
- Streaming version of the Converse API.
- Delivers response events incrementally.
- Useful for chat applications and assistants where partial output should be rendered as it arrives.

### Choosing an API

| Situation | Likely API | Why |
|---|---|---|
| Common chat interface across compatible models | Converse | Common messages-oriented contract |
| Provider-specific request fields | InvokeModel | Direct model-specific payload |
| Chat UI renders generated text as it arrives | ConverseStream | Streaming conversational response |
| Provider-specific generation should stream | InvokeModelWithResponseStream | Streaming model-specific invocation |
| Offline processing of many independent prompts | Evaluate batch inference | Asynchronous bulk processing may fit better |

Always check the current API reference and selected model's feature support. Do not infer that a model supports Converse, streaming, tool use, or a response format merely because it is available in Bedrock.

## 4. Request structure and inference parameters

A conversational request typically contains messages with roles and content. Depending on API and model, it can also include system instructions, inference configuration, tool configuration, guardrail configuration, and additional model request fields.

| Parameter | Meaning | Trade-off / caution |
|---|---|---|
| maxTokens or model-specific equivalent | Upper bound on generated output | Too low can truncate; too high can increase latency/cost |
| temperature | Controls randomness in token selection | Lower values often improve consistency; higher values can increase variation |
| topP | Nucleus sampling threshold | Restricts sampling to a probability mass; support and interaction with temperature vary |
| topK | Restricts candidate tokens to the top K choices | Not supported by every model/API |
| stopSequences | Strings that stop generation when encountered | Choose carefully so valid content is not cut off |
| system | High-level instructions guiding model behavior | Not an authorization or data-isolation boundary |

Exact parameter names, ranges, defaults, and interactions are model/API-specific. Confirm supported fields for the selected model rather than copying one model's payload into another.

### Temperature versus top-p
- Temperature adjusts the sharpness of the probability distribution used for sampling.
- Top-p limits the candidate set to tokens whose cumulative probability reaches the configured threshold.
- Lower randomness can improve consistency for extraction, but does not guarantee correctness.
- For constrained outputs, use schema/structured-output capabilities where supported and validate results in application code.

**Exam trap:** Low temperature does not guarantee factual accuracy, groundedness, or valid JSON.

## 5. Context windows, tokens, and truncation

A token is a unit used by a model to represent input and output text. Tokens are not equivalent to words or characters; counts vary with language, formatting, code, and tokenizer.

The effective context budget can include:
- System instructions.
- Conversation history.
- Current user input.
- Retrieved RAG passages.
- Tool definitions and tool results.
- Other model-specific request content.
- Generated response tokens, depending on model context accounting.

Design implications:
1. Do not send unbounded conversation history on every request.
2. Summarize or selectively retain relevant history.
3. Retrieve relevant context rather than stuffing the entire corpus into the prompt.
4. Reserve enough output capacity for the response.
5. Track token usage and truncation behavior.
6. Test long inputs and boundary conditions using the target model.

Maximum context window, maximum output tokens, and whether input and output share a combined limit are model-specific. Exact values belong in the facts register only after official verification.

## 6. Synchronous, streaming, and asynchronous inference

| Pattern | Interaction | Good fit | Design considerations |
|---|---|---|---|
| Synchronous | Client waits for complete response | Short requests with predictable latency | API timeout, retries, concurrency, user wait time |
| Streaming | Client receives response events incrementally | Interactive chat and live generation | Partial output, disconnects, cancellation, completion events |
| Asynchronous / batch | Submit work and retrieve results later | Large offline workloads or long-running generation | Job tracking, result storage, retries, idempotency |

Streaming is incremental delivery for an active invocation. Batch inference is asynchronous processing of a collection of inputs. The correct choice depends on interaction requirements, request volume, latency tolerance, and model support.

## 7. Throughput and inference capacity

Bedrock inference capacity can be consumed by request count and token volume. A workload can hit throttling even when average traffic seems modest if requests arrive in bursts or use large prompts.

| Concept | Meaning |
|---|---|
| On-demand inference | Invoke a supported model without reserving dedicated model capacity in advance; subject to quotas and availability |
| Provisioned Throughput | Dedicated model capacity for supported models and terms |
| Cross-Region inference profile | Profile that can route eligible inference requests across supported Regions, subject to profile and data-residency constraints |
| Invocation quota | Quota governing a particular API/model/account/Region dimension |
| Token throughput | Input/output token processing capacity; exact quota dimensions vary |
| Concurrency | Number of simultaneous in-flight invocations; not the same as requests per minute |

### Capacity planning
Estimate average and peak requests per second, burst duration, input/output tokens per request, concurrent requests, streaming duration, model latency, retries, and fallback demand. Validate actual Service Quotas and model-specific constraints in the target account and Region.

### Throttling and resilience
1. Identify the exact API, model/profile, account, and Region dimension.
2. Apply bounded exponential backoff with jitter for retryable throttling responses.
3. Limit concurrency and smooth bursts with a queue or rate limiter.
4. Reduce unnecessary prompt and output tokens.
5. Request a quota increase or evaluate Provisioned Throughput where justified.
6. Consider a tested fallback model/profile; do not blindly retry against the same saturated capacity.

Avoid retry storms. Use request deadlines, bounded attempts, and idempotency for surrounding business operations.

## 8. Latency optimization

End-to-end latency includes application processing, network transit, retrieval, reranking, prompt construction, model queueing, time to first token, generation, and post-processing.

Potential optimizations:
- Choose a model whose quality is sufficient without unnecessary size or complexity.
- Reduce irrelevant prompt history and retrieved context.
- Set a reasonable output-token limit.
- Stream output when progressive rendering improves user experience.
- Evaluate caching for repeated prompts or reusable context where supported.
- Parallelize independent retrieval or preprocessing tasks.
- Measure time to first token separately from total response time.
- Use smaller/faster models for routing, classification, or extraction when evaluation supports it.

Measure p50/p95/p99 under realistic concurrency and include cold-start, throttling, and downstream service time.

## 9. Cost model and cost controls

Inference cost depends on model, inference mode, token volume, modality, and optional features. Different model families can use different billing units.

Common cost dimensions:
- Input tokens and output tokens.
- Image, audio, or video processing/generation units where applicable.
- Provisioned Throughput capacity and commitment terms.
- Batch inference pricing and eligibility where offered.
- Embedding and reranking calls in a RAG pipeline.
- Guardrails, retrieval, storage, logging, and surrounding AWS services.
- Architecture-specific network costs where applicable.

Cost controls:
1. Track usage by application, tenant, model, and environment.
2. Set token budgets and sensible maximum output lengths.
3. Avoid repeatedly sending unchanged conversation history.
4. Cache eligible repeated work when correctness and freshness allow.
5. Route simple tasks to lower-cost models and complex tasks to stronger models.
6. Evaluate batch processing for non-interactive workloads.
7. Monitor spend and token trends; alert on unusual growth.
8. Include retries and failed requests in cost analysis.

**Verification note:** Do not hardcode model prices in a long-lived study guide without a date and official pricing reference. Pricing varies by Region, model, and usage mode.

## 10. Tool use, structured output, and Guardrails

### Tool use
A model can request that an application execute a tool. The model does not itself become the trusted executor.

Typical flow:
1. Application sends a user request and tool definitions.
2. Model responds with a tool-use request and structured input.
3. Application validates the requested tool and arguments.
4. Application checks authorization and business rules.
5. Application executes the tool and returns the result in the required message format.
6. Model uses the result to formulate a response.

Never execute arbitrary tool calls merely because a model requested them. Validate tool name, argument schema, caller identity, tenant boundary, and side effects.

### Structured output
Where supported, constrained output can help produce responses conforming to a schema. It does not replace parsing, schema validation, semantic validation, authorization, business-rule validation, or safe handling of malformed/refused responses.

### Guardrails
Guardrails can apply configured safety controls to supported model interactions. Verify guardrail version, model/API compatibility, content types, and whether the integration is applied at the correct point in the request flow.

Guardrails are not a substitute for application authorization, secure retrieval filtering, input validation, or output validation. Detailed coverage is in Chapter 06.

## 11. Model invocation security

- Use IAM roles and least-privilege policies for applications invoking Bedrock.
- Scope permissions to required actions, models, inference profiles, and resources where supported.
- Protect credentials; avoid embedding long-lived AWS keys in clients.
- Use private connectivity where required and validate endpoint/service support.
- Apply data classification and retention rules before sending enterprise data to a model.
- Avoid putting secrets or authorization decisions in prompts.
- Enforce tenant/document access controls before retrieval and tool execution.
- Log operational metadata without unnecessarily recording sensitive prompts or responses.
- Review provider, Region, and organizational data-governance requirements.

A model response is untrusted output. Escape or sanitize content before rendering it in a browser, and validate generated code, SQL, URLs, or tool arguments before execution.

## 12. Troubleshooting matrix

| Symptom | Likely areas to inspect | Practical response |
|---|---|---|
| Access denied | IAM action/resource scope, model/profile ARN, endpoint policy, Region | Inspect exact denied action/resource and correct least-privilege policy |
| Model unavailable | Model access, Region availability, lifecycle, profile support | Verify model/Region/API compatibility |
| Validation error | Request schema, parameter names/ranges, unsupported feature | Compare payload with selected model's API contract |
| Throttling | Requests, tokens, concurrency, burst traffic | Backoff with jitter, rate-limit, smooth bursts, review quotas |
| Slow first token | Queueing, model choice, large prompt, retrieval, network | Measure stages and reduce prompt/retrieval overhead |
| Truncated response | Output cap, context budget, stop sequence | Adjust output allowance where supported; shorten input; review stop strings |
| Poor answer quality | Model-task mismatch, prompt ambiguity, weak retrieval | Evaluate model, prompt, and retrieval strategy |
| Invalid structured output | Unsupported schema, prompt-only constraint, incomplete generation | Use supported structured output and validate safely |
| Streaming disconnect | Client timeout, network interruption, event parsing | Handle partial output and retry according to application semantics |
| Unexpected spend | Token growth, repeated history, retries, model choice | Attribute usage by model/app/tenant and add budgets/alerts |

## 13. Service and feature selection cheat sheet

| Requirement | Consider | Remember |
|---|---|---|
| Standard multi-turn chat | Converse / ConverseStream | Verify selected model support |
| Provider-specific capability | InvokeModel / InvokeModelWithResponseStream | Payload is model-specific |
| Interactive token-by-token experience | Streaming API | Handle event stream and disconnects |
| Large offline prompt collection | Batch inference, if supported | Asynchronous job/result workflow |
| Predictable dedicated capacity | Provisioned Throughput, if supported | Capacity, commitment, and cost need evaluation |
| Regional routing for eligible models | Cross-Region inference profile | Check Region and data-residency implications |
| Semantic retrieval | Embedding model + vector store | Model and index dimensions must match |
| Improve candidate ordering | Reranking model | Adds latency and cost |
| Apply safety policies | Guardrails | Not a replacement for authorization or validation |

## 14. Exam traps and distinctions

- Converse is a common conversational interface, not a guarantee that every provider-specific feature is portable.
- InvokeModel uses model-specific request/response formats.
- Streaming is incremental delivery, not asynchronous batch processing.
- Temperature and top-p affect sampling; neither guarantees correctness.
- Context-window capacity is not the same as maximum output-token capacity.
- Requests/minute, tokens/minute, and concurrent invocations are different capacity dimensions.
- On-demand does not mean unlimited capacity.
- Provisioned Throughput is not simply a quota increase; it is a distinct capacity and pricing model.
- Cross-Region inference can have data-residency implications; inspect the exact profile.
- Model availability does not imply availability in every Region or support for every API.
- Model-generated tool requests must be validated and authorized by the application.
- Guardrails do not replace IAM, tenant authorization, or retrieval access controls.
- The largest model is not automatically the best model.

## 15. Original AIP-C01-style practice questions

### Question 1 — Standardized conversational API
A team wants to evaluate several compatible chat models while minimizing provider-specific request handling. Which API should it evaluate first?

A. Converse  
B. InvokeAgent  
C. Retrieve  
D. CreateKnowledgeBase

**Answer: A — Converse.** It provides a common messages-based interface for supported conversational models. InvokeModel is for model-specific payloads; InvokeAgent invokes a configured agent.

### Question 2 — Provider-specific feature
An application needs a model-specific request field not exposed through the common conversational interface. Which approach is appropriate?

A. Converse only  
B. InvokeModel with the model's documented schema  
C. RetrieveAndGenerate  
D. StartIngestionJob

**Answer: B.** InvokeModel uses the selected model's native request/response contract. Confirm the feature in that model's documentation.

### Question 3 — Streaming experience
A chat application should display generated content as soon as it becomes available. Which approach best fits?

A. Batch inference  
B. ConverseStream for a supported model  
C. Create Provisioned Throughput only  
D. Increase context size

**Answer: B.** Streaming delivers response events incrementally; batch inference is asynchronous bulk processing.

### Question 4 — Throttling
A production application sees bursts of throttling and retries every failed request immediately. What is the best improvement?

A. Retry indefinitely without delay  
B. Add bounded exponential backoff with jitter and control concurrency  
C. Increase temperature  
D. Resend the entire conversation history

**Answer: B.** Immediate retries amplify overload. Smooth bursts, cap concurrency, inspect the quota dimension, and request capacity changes when justified.

### Question 5 — Model selection
A high-volume application performs simple classification. A large reasoning model meets accuracy requirements but is expensive and slower than necessary. What should the team do?

A. Always keep the largest model  
B. Evaluate a smaller, faster model against a representative test set  
C. Increase max output tokens  
D. Switch every request to batch inference

**Answer: B.** Select based on measured task quality, latency, throughput, and cost.

### Question 6 — Sampling controls
A developer lowers temperature and assumes the model can no longer produce incorrect answers. Which statement is correct?

A. Low temperature guarantees factual accuracy  
B. Low temperature guarantees valid JSON  
C. Temperature influences sampling randomness but does not guarantee correctness  
D. Temperature controls context-window size

**Answer: C.** Accuracy depends on model capability, prompt, grounding, and validation.

### Question 7 — Context management
A multi-turn assistant becomes slower and more expensive as conversations grow. It resends every previous message on every turn. What is a sound optimization?

A. Increase temperature  
B. Summarize or selectively retain relevant history and retrieve only needed context  
C. Disable authorization  
D. Increase stop sequences

**Answer: B.** Unbounded history increases input tokens and latency.

### Question 8 — Capacity planning
A workload stays below its requests-per-minute quota but still experiences throttling with long prompts and high concurrency. What should the team investigate?

A. Only average request count  
B. Token-throughput and concurrency quotas in addition to request-rate quotas  
C. Model temperature  
D. Number of Knowledge Bases

**Answer: B.** Capacity can be constrained by multiple dimensions. Inspect the exact model/API/account/Region quota dimensions.

### Question 9 — Tool safety
A model requests a refund using an order ID. What must the application do before executing the refund?

A. Trust the model's structured arguments  
B. Validate arguments, authorize the caller, and enforce business rules  
C. Ask the model to repeat the request  
D. Lower temperature and execute automatically

**Answer: B.** Model tool requests are untrusted input. The application owns authorization and side-effect controls.

### Question 10 — Inference mode
A company needs dedicated, predictable model capacity for a supported production workload. Which option should it evaluate?

A. Provisioned Throughput  
B. A larger stop sequence  
C. Knowledge Base chunking  
D. Prompt session attributes

**Answer: A.** Provisioned Throughput is a distinct capacity option for supported models. Evaluate availability, sizing, commitment terms, and cost.

## 16. Facts and limits requiring official verification

| Topic | Required verification |
|---|---|
| Model catalog | Current model IDs, providers, modalities, lifecycle status, supported Regions |
| API compatibility | Converse/streaming, InvokeModel/streaming, tool use, structured output, guardrail compatibility per model |
| Token limits | Context window, maximum input/output tokens, model-specific request limits |
| Payload limits | Request/response body limits and streaming constraints |
| Inference quotas | Requests/minute, input/output tokens/minute, concurrent invocations, account/Region/model scope |
| Provisioned Throughput | Supported models, capacity units, minimum purchase, commitment terms, scaling behavior |
| Cross-Region inference | Supported profiles, source/destination Regions, routing, data-residency constraints |
| Batch inference | Model eligibility, formats, job limits, processing constraints, pricing |
| Prompt caching | Model/API availability, cacheable sections, minimum tokens, TTL, pricing and invalidation |
| Latency features | Current support for latency-optimized inference or model-specific performance modes |
| Pricing | Current input/output and modality rates, batch/provisioned pricing, Region differences |
| Security | VPC endpoint support, IAM resource scoping, encryption and data-handling details |

### Completeness checklist

- [x] Core FM families and selection criteria
- [x] Invocation API distinctions
- [x] Common inference parameters and sampling concepts
- [x] Context/token budgeting
- [x] Synchronous, streaming, and batch patterns
- [x] Throughput, throttling, and capacity planning concepts
- [x] Latency and cost optimization concepts
- [x] Tool-use and structured-output safety
- [x] Invocation security and troubleshooting
- [x] Original scenario-based practice questions
- [ ] Current model/Region/API compatibility matrix
- [ ] Exact token, payload, quota, and throughput limits
- [ ] Current Provisioned Throughput and cross-Region constraints
- [ ] Current batch inference, prompt caching, and latency optimization specifics
- [ ] Current pricing verification
- [ ] Current exam-guide objective mapping

## 17. Official AWS references

- [Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
- [Amazon Bedrock API Reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/welcome.html)
- [Inference APIs](https://docs.aws.amazon.com/bedrock/latest/userguide/inference.html)
- [Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html)
- [InvokeModel API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModel.html)
- [Supported foundation models](https://docs.aws.amazon.com/bedrock/latest/userguide/models-supported.html)
- [Inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles.html)
- [Provisioned Throughput](https://docs.aws.amazon.com/bedrock/latest/userguide/prov-throughput.html)
- [Batch inference](https://docs.aws.amazon.com/bedrock/latest/userguide/batch-inference.html)
- [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/)
- [Amazon Bedrock quotas](https://docs.aws.amazon.com/bedrock/latest/userguide/quotas.html)
- [AWS Certified Generative AI Developer – Professional](https://aws.amazon.com/certification/certified-generative-ai-developer-professional/)
