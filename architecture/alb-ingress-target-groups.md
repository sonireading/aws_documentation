# ALB, Kubernetes Ingress, Listener Rules, and Target Groups

## Component responsibilities

- **ALB:** Receives HTTP/HTTPS traffic and routes requests to target groups.
- **Listener:** Accepts connections on a protocol and port, commonly HTTP:80 or HTTPS:443.
- **Listener rule:** Evaluates conditions (such as host or path) and chooses an action/target group.
- **Target group:** Defines registered destinations, protocol/port, and health-check behavior.
- **Kubernetes Ingress:** Declares desired external HTTP/HTTPS routing to Kubernetes Services.
- **AWS Load Balancer Controller:** Watches Kubernetes resources and creates/updates AWS load-balancing resources.
- **Kubernetes Service:** Provides a stable in-cluster service abstraction and selects pods.

Ingress is a Kubernetes configuration resource, not a physical proxy in the traffic path.

## Control plane versus data plane

```mermaid
flowchart TB
  subgraph Control_Plane[Configuration / Control Plane]
    I[Kubernetes Ingress] --> L[AWS Load Balancer Controller]
    L -. reconciles .-> LR[ALB Listener Rules]
    L -. reconciles .-> TG[ALB Target Groups]
  end
  subgraph Data_Plane[Live Request Data Plane]
    C[Client / CloudFront] --> A[ALB]
    A --> TG2[Selected Target Group]
    TG2 --> P[Healthy Node.js Pod]
  end
```

## Example listener rules

An HTTPS listener on port 443 might use these rules:

| Priority | Condition | Action |
|---:|---|---|
| 10 | Path is `/api/*` | Forward to `nodejs-api-tg` |
| 20 | Path is `/admin/*` | Forward to `nodejs-admin-tg` |
| Default | No earlier rule matches | Forward to `nodejs-app-tg` |

Rules are evaluated by priority. The default action applies if no preceding rule matches.

## Example target group

| Setting | Illustrative value |
|---|---|
| Name | `nodejs-app-tg` |
| Target type | IP |
| Protocol | HTTP |
| Port | 3000 |
| Health check path | `/health` |
| Health check port | Traffic port |
| Success matcher | 200 |
| Interval | 30 seconds |
| Healthy threshold | 2 |
| Unhealthy threshold | 2 |

Example pod IPs might be `10.0.2.101`, `10.0.2.102`, and `10.0.3.103`; these are documentation placeholders only.

## IP versus instance target type

### IP targets

- The target group registers pod IP addresses.
- With the common Amazon VPC CNI configuration, pods receive VPC-routable IP addresses.
- ALB forwards directly to the pod IP and target port.
- The Kubernetes Service remains useful for stable in-cluster discovery and other callers, but is not necessarily traversed on this ALB inbound path.

### Instance targets

- The target group registers worker-node instances.
- ALB forwards to a NodePort on a node.
- Kubernetes networking routes the request through the Service dataplane to a selected pod.

Confirm the actual target type in the target group's details.

## AWS Console visual walkthroughs

### 1. Inspect ALB listeners and routing rules

![Illustrative ALB listener rules console](../images/alb-listener-rules-console.svg)

In **EC2 → Load Balancers → select the ALB → Listeners and rules**, inspect the listener port, rule priority, host/path conditions, and the target group selected by each rule. This is especially useful when one ALB routes several application paths or hostnames.

### 2. Inspect target group registration and health

![Illustrative target group health console](../images/alb-target-health-console.svg)

In **EC2 → Target Groups → select the target group → Targets**, check the registered pod IPs or instance targets and their health states. Open **Health checks** to inspect the protocol, path, port, and success matcher. If a target is unhealthy, select it and review the reported health reason.

## AWS Console navigation

To inspect listener rules: **EC2 → Load Balancers → select ALB → Listeners and rules → select HTTPS:443 → View rules**.

To inspect targets and health checks: **EC2 → Target Groups → select target group → Targets / Health checks**.

Any generated AWS console-style images in this documentation are illustrative mockups, not screenshots from a live AWS account. Replace them only with sanitized screenshots if needed.

## Troubleshooting

- Confirm listener rule conditions, priority, and forward action.
- Confirm the rule points to the expected target group.
- Check target registration and health.
- Verify health-check path and expected response.
- Verify target port matches the application port (IP mode) or NodePort (instance mode).
- Check security groups and network ACLs for ALB-to-target traffic.
- Inspect Ingress events and AWS Load Balancer Controller logs.
- Confirm Service selectors match pod labels.
