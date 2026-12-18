# AWS Technical Documentation

A living collection of architecture diagrams, AWS notes, Kubernetes examples, and operational checklists.

> **Public repository:** All names, domains, IP addresses, and configuration values are illustrative. Never commit credentials, tokens, private keys, production account IDs, internal hostnames, or unredacted screenshots.

## Guides

- [Node.js on Amazon EKS](architecture/nodejs-on-eks.md)
- [ALB, Ingress, listener rules, and target groups](architecture/alb-ingress-target-groups.md)
- [EKS pod networking and traffic flow](architecture/eks-pod-networking.md)
- [Security and operations checklist](operations/security-and-operations.md)
- [Node.js code check-in and AWS CodePipeline deployment](deployment/nodejs-code-checkin-and-deployment.md)
- [CodeBuild build and ECR publishing buildspec](deployment/buildspec-build.yml)
- [CodeBuild deployment buildspec for EKS](deployment/buildspec-deploy.yml)
- [Example ALB Ingress manifest](kubernetes/ingress-example.yaml)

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
