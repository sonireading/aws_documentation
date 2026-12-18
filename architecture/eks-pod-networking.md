# EKS Pod Networking and Traffic Flow

## Inbound traffic with ALB IP targets

In a common Amazon VPC CNI deployment, pods receive VPC-routable private IP addresses. With target type `ip`, the ALB target group registers pod IPs and forwards traffic to the pod target port.

```mermaid
flowchart LR
  CF[CloudFront] --> ALB[ALB]
  ALB -->|HTTP to pod IP:3000| A[Node.js Pod A]
  ALB -->|HTTP to pod IP:3000| B[Node.js Pod B]
  ALB -->|HTTP to pod IP:3000| C[Node.js Pod C]
  subgraph EKS[EKS Cluster / VPC]
    A
    B
    C
  end
```

This is why an architecture diagram may show ALB connecting directly to pods rather than passing through a Kubernetes Service. The Service still provides stable in-cluster addressing and is used by other service consumers.

## Inbound traffic with instance targets

With instance targets, the target group registers worker nodes. ALB sends traffic to a NodePort, and Kubernetes networking forwards it to a pod selected by the Service.

```mermaid
flowchart LR
  ALB[ALB] -->|NodePort| N[Worker Node]
  N --> S[Kubernetes Service]
  S --> P[Selected Node.js Pod]
```

## Example Kubernetes Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nodejs-app-service
spec:
  type: ClusterIP
  selector:
    app: nodejs-app
  ports:
    - name: http
      port: 3000
      targetPort: 3000
      protocol: TCP
```

The Service selector must match pod labels, and the target port must match the port on which the application listens.

## Outbound traffic to REST APIs

Inbound ALB routing and outbound API connectivity are separate flows. Public REST API access commonly uses a NAT Gateway for pods/workloads in private subnets. A NAT Gateway supports outbound-initiated connections and their responses; it does not make private pods directly reachable from the internet.

For private APIs, consider private routing, VPC endpoints/PrivateLink, VPC peering, Transit Gateway, or an internal ALB as appropriate.

## AWS Console visual walkthroughs

### Inspect workload placement and pod state

![Illustrative EKS workloads console](../images/eks-workloads-console.svg)

In **Amazon EKS → Clusters → select the cluster → Workloads**, inspect the namespace, Deployment, pod status, restart count, and node placement. For pod IP details, use the pod's details view or the Kubernetes command `kubectl get pods -o wide`.

### Understand private-subnet outbound routing

![Illustrative VPC route table console](../images/vpc-route-table-console.svg)

In **VPC → Route Tables → select the private application route table → Routes**, inspect the local VPC route and default route. A common public-API egress pattern sends the default route to a NAT Gateway. This is an outbound path; it does not expose private pods to unsolicited inbound internet traffic.

## Diagnostic commands

```bash
kubectl get pods -o wide
kubectl get nodes -o wide
kubectl get svc
kubectl get endpointslices
kubectl get ingress
kubectl describe ingress <ingress-name>
kubectl logs deployment/<deployment-name> --all-containers=true
```

Run commands against the intended cluster and namespace. Do not paste secrets or sensitive environment variables into public tickets or documentation.
