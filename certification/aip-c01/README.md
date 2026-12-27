# AWS Certified Generative AI Developer – Professional (AIP-C01)

A structured study guide, kept separate from the repository's general AWS architecture notes.

> These are independent learning notes and original AIP-C01-style practice scenarios, not official AWS exam questions or a guarantee of exam coverage. Compare preparation with the current [official exam guide](https://aws.amazon.com/certification/certified-generative-ai-developer-professional/).

## Study chapters

| # | Topic | Focus |
|---|---|---|
| 01 | [Amazon Bedrock AgentCore](01-bedrock-agentcore.md) | Runtime, Gateway, Identity, Memory, Policy, Observability, Evaluations, Browser, Code Interpreter |
| 02 | [Amazon Bedrock Agents](02-bedrock-agents.md) | Orchestration, action groups, Lambda, Knowledge Bases, session management, multi-agent collaboration |
| 03 | [Foundation models and inference](03-foundation-models-and-inference.md) *(initial draft; verification pending)* | Model selection, invocation, Converse API, streaming, throughput, latency, cost |
| 04 | RAG and Knowledge Bases *(planned)* | Ingestion, chunking, embeddings, vector search, hybrid search, filtering, reranking |
| 05 | Prompt engineering *(planned)* | Prompt structure, few-shot examples, templates, structured outputs, injection-aware design |
| 06 | Guardrails and responsible AI *(planned)* | Content filters, denied topics, sensitive information, grounding, prompt-attack defenses |
| 07 | Model customization *(planned)* | Fine-tuning, continued pre-training, distillation, data preparation, RAG vs customization |
| 08 | Evaluation and observability *(planned)* | Model, retrieval, and agent evaluation; tracing; production monitoring |
| 09 | Security and governance *(planned)* | IAM, identity, encryption, private connectivity, secrets, tenant isolation |
| 10 | GenAI application architecture *(planned)* | API Gateway, Lambda, event-driven patterns, Step Functions, human review |
| 11 | Performance, cost, and scaling *(planned)* | Token usage, caching, throughput, concurrency, async processing, resilience |

## Chapter format

Each chapter will include core concepts, architecture/request flows, service comparisons, realistic exam scenarios, troubleshooting, a cheat sheet, common exam traps, and original practice questions with detailed explanations.

## Suggested study sequence

Start with AgentCore, then Bedrock Agents and RAG. Continue with inference, prompting, guardrails, customization, and evaluation. Finish with security, end-to-end architecture, and performance trade-offs.

## Official starting points

- [AWS Certified Generative AI Developer – Professional](https://aws.amazon.com/certification/certified-generative-ai-developer-professional/)
- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)
- [Amazon Bedrock AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/)
