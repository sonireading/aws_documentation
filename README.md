# AWS Technical Documentation

A living collection of architecture diagrams, AWS notes, Kubernetes examples, and operational checklists.

> **Public repository:** All names, domains, IP addresses, and configuration values are illustrative. Never commit credentials, tokens, private keys, production account IDs, internal hostnames, or unredacted screenshots.

## Guides

- [AIP-C01 certification preparation — topic roadmap](certification/aip-c01/README.md)
- [AIP-C01 — Amazon Bedrock AgentCore](certification/aip-c01/01-bedrock-agentcore.md)

- [Node.js on Amazon EKS](architecture/nodejs-on-eks.md)
- [ALB, Ingress, listener rules, and target groups](architecture/alb-ingress-target-groups.md)
- [EKS pod networking and traffic flow](architecture/eks-pod-networking.md)
- [AWS Step Functions — ecommerce order submission](architecture/step-functions-ecommerce-order.md)
- [Amazon Augmented AI (A2I) — invoice human review](architecture/amazon-a2i-invoice-human-review.md)
- [Amazon API Gateway — GenAI architecture and AIP-C01 study notes](architecture/api-gateway-genai-architecture.md)
- [Security and operations checklist](operations/security-and-operations.md)
- [Node.js code check-in and AWS CodePipeline deployment](deployment/nodejs-code-checkin-and-deployment.md)
- [CodeBuild build and ECR publishing buildspec](deployment/buildspec-build.yml)
- [CodeBuild deployment buildspec for EKS](deployment/buildspec-deploy.yml)
- [Example ALB Ingress manifest](kubernetes/ingress-example.yaml)

## API Gateway GenAI architecture diagram

[Open the API Gateway GenAI RAG diagram](images/api-gateway-genai-rag.svg)

The example shows API Gateway protecting a GenAI document Q&A API, with authorization, Lambda orchestration, Bedrock Knowledge Bases retrieval, Bedrock model invocation, and supporting data/monitoring services.

[Open the Lambda authorizer flow diagram](images/api-gateway-lambda-authorizer-flow.svg) — illustrates identity-source checks, Lambda evaluation, Allow/Deny decisions, caching, and backend invocation.

## AWS Step Functions architecture diagram

[Open the ecommerce order submission diagram](images/step-functions-ecommerce-order.svg)

The example shows an asynchronous order API, a Step Functions Standard workflow, inventory reservation, payment authorization, fulfillment, order confirmation, and saga compensation paths for failures.

## AWS Interview Preparation Quiz

- [**Open the interactive AWS interview quiz**](https://sonireading.github.io/aws_documentation/quiz/)

Choose multiple AWS topics and question styles (conceptual, scenario-based, architecture, and troubleshooting), then take a randomized quiz of 10, 20, 30, or 50 questions. Review explanations, scores, and topic-wise results. The quiz runs locally in your browser and requires no backend.

[View the quiz source code](quiz/index.html) if you want to inspect or modify the HTML.

## AWS Console visual walkthroughs

The architecture and operations guides include illustrative console-style walkthroughs for:

- [ALB listener rules](images/alb-listener-rules-console.svg) and [target group health](images/alb-target-health-console.svg)
- [EKS workloads and pods](images/eks-workloads-console.svg)
- [VPC route tables and NAT egress](images/vpc-route-table-console.svg)
- [CloudWatch operations dashboard](images/cloudwatch-operations-console.svg)
- [CodePipeline execution](images/codepipeline-execution-detail.svg), [CodeBuild logs](images/codebuild-build-logs.svg), and [ECR images](images/ecr-image-list.svg)

These are illustrative examples with sample values, not screenshots captured from a live AWS account.

## Architecture overview

```mermaid
flowchart TD
  C[Browser / Mobile Client] --> R[Route 53]
  R --> CF[CloudFront]
  CF --> W[AWS WAF]
  W --> ALB[Application Load Balancer]
  ALB --> P[Node.js Pods on Amazon EKS]
  P --> API[Downstream REST APIs]
  ECR[Amazon ECR] -. container image .-> P
  CTRL[AWS Load Balancer Controller] -. watches .-> ING[Kubernetes Ingress]
  ING -. configures .-> ALB
  P --> CW[CloudWatch]
```

The Ingress and AWS Load Balancer Controller are configuration/control-plane components, not extra network hops in the live request path. With ALB target type `ip`, the ALB can forward directly to pod IP targets.

## Repository conventions

- Use Markdown and Mermaid so diagrams remain editable and render on GitHub.
- Keep architecture, Kubernetes examples, and operational guidance in separate folders.
- Label assumptions and examples clearly.
- Sanitize screenshots and configuration before committing.
