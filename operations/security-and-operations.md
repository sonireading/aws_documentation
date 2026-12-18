# Security and Operations Checklist

Baseline checklist for a CloudFront → ALB → EKS application. Validate against the actual deployment and organizational requirements.

## Edge and network

- [ ] Use HTTPS for client-to-edge and edge-to-origin traffic as appropriate.
- [ ] Manage TLS certificates with ACM and verify certificate-region requirements.
- [ ] Associate AWS WAF with the intended CloudFront distribution and/or ALB.
- [ ] Restrict ALB ingress to intended sources.
- [ ] Place worker nodes and application pods in private subnets in a typical production design.
- [ ] Restrict workload ingress to required ports and sources.
- [ ] Provide controlled egress through NAT or private network paths.

## Kubernetes and application

- [ ] Run multiple replicas across Availability Zones.
- [ ] Configure readiness and liveness probes.
- [ ] Expose a lightweight health endpoint such as `/health`.
- [ ] Set CPU and memory requests/limits based on measured needs.
- [ ] Use rolling deployments and an appropriate PodDisruptionBudget.
- [ ] Verify Service selectors and ports.
- [ ] Patch and scan container images.

## Identity and secrets

- [ ] Use IRSA or EKS Pod Identity where appropriate.
- [ ] Grant least-privilege IAM permissions.
- [ ] Store secrets in an approved managed secret store.
- [ ] Never commit credentials, API tokens, private keys, or secret manifests.
- [ ] Rotate credentials and review access regularly.

## Observability and resilience

- [ ] Collect application/platform logs and metrics.
- [ ] Monitor ALB latency, request count, target response time, and unhealthy hosts.
- [ ] Monitor pod restarts, CPU/memory pressure, node capacity, and autoscaling.
- [ ] Alert on sustained target health failures and elevated error rates.
- [ ] Set timeouts and bounded retries for downstream REST APIs.
- [ ] Test recovery from pod, node, Availability Zone, and dependency failures.

## AWS Console visual walkthroughs

### Monitor load balancer and application health

![Illustrative CloudWatch operations dashboard](../images/cloudwatch-operations-console.svg)

In **CloudWatch → Dashboards**, review operational metrics such as ALB healthy and unhealthy host counts, target response time, and target-generated 5xx errors. Set the dashboard time range to match the incident window and compare changes with deployment times.

### Verify target health

![Illustrative ALB target health console](../images/alb-target-health-console.svg)

In **EC2 → Target Groups → select the target group → Targets**, confirm that registered targets are healthy. Use the health-check reason and the Health checks tab to investigate failures before changing application or network settings.

## Public repository hygiene

- [ ] Use placeholders such as `app.example.com` and example IPs.
- [ ] Remove account IDs, production ARNs, private DNS names, and internal URLs.
- [ ] Review screenshots for account, resource, and network details.
- [ ] Never include access keys, session tokens, passwords, certificates, or private keys.
- [ ] Assume public content may be copied or forked even if the repository is later made private.
