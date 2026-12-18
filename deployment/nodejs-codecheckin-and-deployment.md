# Node.js Code Check-in, CI/CD, and EKS Deployment with AWS CodePipeline

## 1. Purpose and scope

This guide describes a reference workflow for developing a Node.js application, storing its source in GitHub, building a Docker image, publishing it to Amazon ECR, and deploying it to Amazon EKS.

**Target toolchain:** GitHub, AWS CodePipeline, AWS CodeBuild, Amazon ECR, and Amazon EKS.

This is a proposed design, not a pipeline already configured in the AWS account. Resource names, branches, regions, IAM roles, ECR repositories, EKS cluster names, namespaces, and commands are examples. Confirm them before implementation.

## 2. End-to-end architecture

![Illustrative AWS CodePipeline console overview](../images/codepipeline-console-overview.svg)

### What a pipeline execution looks like

![Illustrative CodePipeline execution detail](../images/codepipeline-execution-detail.svg)

From this screen, you can see which stage is running, whether an action succeeded or failed, the source revision, and the execution history. Select an action in the real console to inspect its details and logs.

The stages are:

1. **Source — GitHub:** A GitHub connection (AWS CodeConnections, formerly CodeStar Connections) lets CodePipeline retrieve application source when a configured branch changes.
2. **Build and test — CodeBuild:** Install dependencies, run lint/tests, build the Node.js application, build a Docker image, and push it to ECR.
3. **Approval — optional:** Add a manual approval action before production deployment.
4. **Deploy — CodeBuild:** A deployment build uses kubectl (and optionally Helm) to update the Kubernetes Deployment in EKS and wait for rollout completion.

CodePipeline orchestrates the workflow. CodeBuild runs the shell commands. ECR stores versioned container images. EKS runs the application containers.

## 3. Suggested Git branching and code check-in process

A straightforward branch strategy:

- `main`: protected, deployable branch.
- `feature/<short-description>`: new functionality.
- `bugfix/<short-description>`: defect fixes.
- `hotfix/<short-description>`: urgent production fixes, still reviewed and tested.

### Developer workflow

1. Pull the latest `main`.
2. Create a short-lived feature or bugfix branch.
3. Make a focused code change.
4. Run local checks.
5. Commit with a meaningful message.
6. Push the branch to GitHub.
7. Open a pull request targeting `main`.
8. Resolve review comments and pass required checks.
9. Merge using the team's approved merge strategy.
10. The CodePipeline source stage detects the update to the configured branch and starts the release pipeline.

Example:

```bash
git checkout main
git pull origin main
git checkout -b feature/add-account-summary

npm ci
npm run lint
npm test
npm run build

git status
git add .
git commit -m "Add account summary endpoint"
git push -u origin feature/add-account-summary
```

These commands assume npm scripts named `lint`, `test`, and `build`. Adjust to the application's package manager and scripts.

### Pull request checklist

- [ ] PR explains the change and links the related issue/ticket.
- [ ] Scope is focused and unrelated changes are excluded.
- [ ] Unit/integration tests are added or updated.
- [ ] Linting, tests, and build checks pass.
- [ ] API and configuration changes are documented.
- [ ] No credentials, tokens, private keys, or environment files are committed.
- [ ] Reviewers approve the change.
- [ ] Database or infrastructure changes include a safe rollout/rollback plan.

Protect `main` with pull-request reviews, required checks, and restrictions on force pushes and branch deletion.

**Important CI timing:** The simple CodePipeline design in this guide watches the `main` branch, so its build/test stage runs after a merge to `main`. It does not, by itself, block a pull request from being merged. If you want tests to run before merge, configure a separate CodeBuild pull-request validation project using a GitHub webhook (or another PR-check mechanism) and make its status a required GitHub branch-protection check. Keep the deployment CodePipeline triggered only by the protected release branch.

## 4. AWS resources to create

| Resource | Purpose |
|---|---|
| AWS CodeConnections connection | Connect CodePipeline to the GitHub repository |
| AWS CodePipeline pipeline | Orchestrate Source, Build, Approval, and Deploy stages |
| CodeBuild build project — build | Run tests, build the Docker image, and push it to ECR |
| CodeBuild build project — deploy | Authenticate to EKS and apply the new image |
| Amazon ECR repository | Store immutable/versioned application images |
| Amazon EKS cluster | Run the Node.js application |
| IAM service roles | Grant CodePipeline and CodeBuild least-privilege access |
| CloudWatch Logs | Retain CodeBuild logs and aid troubleshooting |
| S3 artifact bucket | Store CodePipeline artifacts between stages |

The pipeline and its resources should normally be created in the same AWS Region unless there is a deliberate cross-Region design.

## 5. Configure the GitHub source connection

1. Open the AWS Console and go to **Developer Tools → Settings → Connections** (the exact navigation label may vary).
2. Choose **Create connection** and select **GitHub**.
3. Give the connection a clear name, such as `github-nodejs-app`.
4. Choose **Connect to GitHub** and authorize the AWS GitHub App for the intended organization/repository.
5. Complete the GitHub App installation/authorization flow.
6. Confirm the connection status is **Available**.
7. In CodePipeline, choose this connection as the source provider, then select the repository and branch (for example, `main`).

Grant the GitHub App access only to the required repository where possible. The connection is not the same as storing a personal access token in the pipeline.

## 6. Create the ECR repository

![Illustrative Amazon ECR image list](../images/ecr-image-list.svg)

The ECR repository view lets you confirm that each pipeline run published an image, compare commit-based tags, and inspect image details such as digest, push time, and scan findings.

Create a private ECR repository for the application, for example `nodejs-app`.

The build will push an image tagged with the source commit ID:

`<account-id>.dkr.ecr.<region>.amazonaws.com/nodejs-app:<commit-id>`

A commit-based tag makes it possible to identify which source revision produced an image. Consider enabling image scanning, lifecycle policies, and tag immutability. Retain images needed for rollback.

## 7. Build stage — AWS CodeBuild

### What happens during a build

![Illustrative CodeBuild build logs](../images/codebuild-build-logs.svg)

The build details page is useful for checking each phase, finding the command that failed, reviewing test output, and confirming that the Docker image was pushed.

Create a CodeBuild project, for example `nodejs-app-build`:

- Source: CodePipeline.
- Environment: managed Linux image with a supported Docker runtime.
- Privileged mode: enabled if the build environment needs to run Docker daemon commands to build the image.
- Service role: a dedicated IAM role with permissions to write to the specific ECR repository and publish build logs.
- Buildspec: `buildspec-build.yml` from the application source repository.

The example buildspec is in [`deployment/buildspec-build.yml`](buildspec-build.yml). It assumes:
- A root-level Dockerfile.
- An npm lockfile.
- npm scripts named `lint`, `test`, and `build`.
- CodeBuild environment variables `AWS_DEFAULT_REGION`, `AWS_ACCOUNT_ID`, and `ECR_REPOSITORY_URI`.

Set `ECR_REPOSITORY_URI` to the full ECR repository URI, not just its short name. The build creates `imagedefinitions.json` as a pipeline artifact containing the image URI and container name.

## 8. Deploy stage — AWS CodeBuild to Amazon EKS

![Illustrative Amazon EKS workloads view](../images/eks-workloads-status.svg)

After deployment, use the EKS Workloads view to check the Deployment status, desired versus ready pods, image version, pod status, and restart count.

Create a second CodeBuild project, for example `nodejs-app-deploy`:

- Source: CodePipeline.
- Buildspec: `buildspec-deploy.yml`.
- Service role: a dedicated deployment role.
- Environment variables: `EKS_CLUSTER_NAME`, `K8S_NAMESPACE`, `K8S_DEPLOYMENT`, and `K8S_CONTAINER`.
- Install a kubectl version compatible with the EKS cluster version, or use a controlled custom CodeBuild image that already contains the approved deployment tools.

The deploy build needs:
1. AWS IAM permissions to describe the target EKS cluster and obtain cluster connection details.
2. Authorization in the EKS cluster to update only the intended Kubernetes resources. Configure an EKS access entry / access policy or the cluster's supported access mechanism for the role.
3. Network connectivity to the EKS Kubernetes API endpoint. If the endpoint is private, place CodeBuild in suitable VPC subnets and configure routing, security groups, DNS, and endpoint access accordingly.

The buildspec reads the image URI from the previous stage's `imagedefinitions.json`, updates the named container in the Kubernetes Deployment, and waits for rollout. See [`deployment/buildspec-deploy.yml`](buildspec-deploy.yml).

Do not assume that granting the IAM role AWS permissions alone automatically grants Kubernetes API authorization. Both AWS IAM authentication and EKS/Kubernetes authorization must be configured.

## 9. Assemble the CodePipeline stages

Create a pipeline such as `nodejs-app-pipeline`:

| Stage | Action provider | Configuration |
|---|---|---|
| Source | GitHub via CodeConnections | Repository and branch, such as `main` |
| Build | AWS CodeBuild | `nodejs-app-build` project |
| Approval (optional) | Manual approval | Add before production deployment |
| Deploy | AWS CodeBuild | `nodejs-app-deploy` project |

For the CodeBuild actions, enable the appropriate input/output artifact wiring:
- Source action produces the source artifact.
- Build action consumes source and emits the deployment artifact containing `imagedefinitions.json`.
- Deploy action consumes that deployment artifact.

Use a pipeline artifact S3 bucket with encryption and appropriate access controls. Keep the pipeline, build projects, ECR repository, and EKS cluster in a consistent Region unless cross-Region behavior is intentionally configured.

### Environment progression

For a first implementation, start with one non-production environment. Later, extend the pipeline:

- Development: automated deployment after a successful build.
- QA/staging: deploy the same image after validation.
- Production: manual approval, then deploy the same tested image.

Promote the same immutable image between environments rather than rebuilding different images for each environment.

## 10. Access setup — brief note

AWS requires the pipeline and build projects to have the appropriate access to GitHub, ECR, and the EKS cluster. For this functional walkthrough, the exact IAM roles and permission policies are intentionally out of scope. When implementing the pipeline, use the AWS Console's guided service-role setup where suitable and have the account administrator review access.

Also avoid putting application secrets in source code, buildspec files, or container images.

## 11. Deployment verification

After the deploy stage succeeds, verify Kubernetes and application health:

```bash
kubectl get deployment nodejs-app -n <NAMESPACE>
kubectl get pods -n <NAMESPACE> -o wide
kubectl rollout status deployment/nodejs-app -n <NAMESPACE>
kubectl describe deployment nodejs-app -n <NAMESPACE>
kubectl logs deployment/nodejs-app -n <NAMESPACE> --tail=100
```

Also verify:
- ALB target group targets are healthy.
- The application health endpoint returns the expected status.
- A smoke test succeeds through the application URL.
- Logs, latency, error rates, and downstream REST API calls look normal.

## 12. Rollback

If a rollout is unhealthy, stop further promotion and investigate. A basic Kubernetes rollback is:

```bash
kubectl rollout undo deployment/nodejs-app -n <NAMESPACE>
kubectl rollout status deployment/nodejs-app -n <NAMESPACE>
```

Ensure the previous image is retained in ECR. A rollback of application pods does not automatically reverse database schema changes; design migrations to be backward-compatible where possible.

For a more controlled release process, redeploy the previous known-good image tag through a controlled pipeline execution and record the reason and approver.

## 13. Troubleshooting checklist

| Symptom | Where to investigate |
|---|---|
| Source stage cannot access GitHub | CodeConnections status, GitHub App installation and repository permissions |
| Build cannot push to ECR | ECR repository URI, Region, and ECR login output in the build log |
| Docker build fails | Dockerfile path/build context, privileged mode, dependency installation |
| Deploy cannot reach EKS API | CodeBuild VPC configuration, private endpoint routing, DNS, security groups |
| EKS rejects the deployment | Confirm the deploy action is using the intended cluster and deployment identity; ask the AWS administrator to check access configuration |
| Rollout times out | Pod events, readiness probes, image pull errors, resource limits, application logs |
| ALB targets unhealthy | Target group health check path/port, pod readiness, security groups |

Use the CodeBuild build logs in CloudWatch Logs and the CodePipeline execution history to identify the failing action.

## 14. Release record

For each release, retain:
- Source repository, branch, commit ID, and pull request.
- CodePipeline execution ID and action results.
- Test results and CodeBuild logs.
- ECR image tag and digest.
- Target environment, EKS cluster, namespace, and Deployment (in internal systems).
- Approval identity and time, if required.
- Smoke-test result and rollback details, if performed.

## 15. Application details to confirm before production setup

- Actual application repository and branch.
- Node.js version, package manager, and available scripts.
- Dockerfile location and build context.
- ECR repository and AWS Region.
- EKS cluster name, Kubernetes version, endpoint access mode, and Region.
- Namespace, Deployment name, and container name.
- Whether deployment uses raw manifests, Helm, Kustomize, or GitOps.
- Development/staging/production environments and approval rules.
- Whether CodeBuild should run inside a VPC to reach a private EKS API endpoint.
