# Node.js Application on Amazon EKS

## Purpose

Reference architecture for a Node.js web application deployed to Amazon Elastic Kubernetes Service (EKS), fronted by Amazon CloudFront and an Application Load Balancer (ALB), and calling multiple downstream REST APIs.

All resource names and values in this guide are examples, not details from a live AWS account.

## High-level architecture

```mermaid
flowchart TD
  Client[Browser / Mobile Client] --> DNS[Amazon Route 53]
  DNS --> CF[Amazon CloudFront]
  CF --> WAF[AWS WAF]
  WAF --> ALB[Application Load Balancer]
  ALB --> Pods[Node.js Pods on EKS]
  Pods --> APIs[Downstream REST APIs]
  ECR[Amazon ECR] -. image deployment .-> Pods
  Pods --> CW[CloudWatch Logs and Metrics]
  Ingress[Kubernetes Ingress] -. watched by .-> Controller[AWS Load Balancer Controller]
  Controller -. provisions and configures .-> ALB
```

Ingress describes desired routing. The AWS Load Balancer Controller watches Kubernetes resources and reconciles corresponding AWS load-balancing resources. Neither is normally an additional proxy hop in the request path.

## Inbound request flow

1. The client resolves the application hostname through Route 53.
2. The client connects to CloudFront.
3. CloudFront applies the configured cache behavior and forwards dynamic requests to the ALB origin.
4. AWS WAF filters requests if associated with the CloudFront distribution and/or ALB.
5. The ALB evaluates its listener rules and selects a target group.
6. The ALB forwards traffic to a healthy target: typically a pod IP in IP target mode, or a worker node/NodePort in instance target mode.
7. The Node.js application handles the request and returns the response through the ALB and CloudFront.

## Outbound calls to REST APIs

Calls from Node.js pods to downstream APIs are outbound connections; they do not route through the inbound ALB.

For public APIs, a common pattern is private-subnet workloads using a NAT Gateway in a public subnet for outbound internet connectivity. Private APIs may instead be reached through private routing, VPC peering, Transit Gateway, AWS PrivateLink, or an internal load balancer, depending on the design.

```mermaid
flowchart LR
  Pod[Node.js Pod] --> VPC[VPC routing]
  VPC --> NAT[NAT Gateway]
  NAT --> IGW[Internet Gateway]
  IGW --> API[Public REST API]
```

## Common AWS components

| Component | Responsibility |
|---|---|
| Route 53 | DNS |
| CloudFront | Edge delivery, caching, origin forwarding |
| AWS WAF | Web request filtering |
| ACM | TLS certificates |
| ALB | Layer 7 routing |
| Amazon EKS | Managed Kubernetes control plane |
| AWS Load Balancer Controller | Reconciles Ingress/Service resources into AWS load balancer resources |
| Amazon ECR | Container image registry |
| VPC CNI | Pod networking in the common Amazon VPC CNI setup |
| CloudWatch | Logs, metrics, alarms |

## Typical production layout

- ALB is deployed across public subnets in multiple Availability Zones.
- EKS worker nodes and application pods commonly run in private subnets.
- Security groups restrict ALB-to-workload traffic to required ports.
- NAT or private connectivity provides required egress.
- Multiple pod replicas are spread across Availability Zones.
- Readiness and liveness probes are configured appropriately.

Actual subnet placement depends on the ALB scheme, target mode, CNI configuration, and network design.

## AWS Console visual walkthroughs

### Check the EKS application workload

![Illustrative EKS workloads console](../images/eks-workloads-console.svg)

In **Amazon EKS → Clusters → select the cluster → Workloads**, choose the application namespace and Deployment. Check desired versus ready replicas, the deployed image tag, pod status, and restart counts. Open an individual pod to review its events and logs.

### Review application and load balancer health

![Illustrative CloudWatch operations dashboard](../images/cloudwatch-operations-console.svg)

In **CloudWatch → Dashboards**, review application and load balancer metrics over the same time range. Useful signals include healthy/unhealthy ALB targets, target response time, and target-generated 5xx errors. The dashboard values shown are examples.

## Health checks

Expose a lightweight endpoint such as `GET /health` that returns HTTP 200 when the process can serve traffic. Keep the ALB health check focused on application availability; do not make it fail solely because an unrelated downstream API is temporarily unavailable, or a dependency outage could cause every target to be marked unhealthy.

Example health check: HTTP, path `/health`, traffic port, expected status `200`. Tune thresholds and intervals to the application's startup and recovery behavior.

## Items to verify in a real environment

- CloudFront origin and origin protocol policy.
- WAF association point(s).
- TLS termination and ACM certificate region.
- ALB scheme, subnets, security groups, listeners, and target type.
- AWS Load Balancer Controller installation and IAM permissions.
- Kubernetes Service ports and selectors.
- Pod networking/CNI configuration.
- Egress route and authentication for each downstream API.
