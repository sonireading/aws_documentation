# Node.js Code Check-in, CI/CD, and EKS Deployment

## 1. Purpose and scope

This guide describes a reference development and release workflow for a Node.js application running on Amazon EKS.

It covers:
1. Developer changes and Git check-in.
2. Pull request review and automated quality checks.
3. Container image build and publishing to Amazon ECR.
4. Deployment to EKS.
5. Post-deployment verification and rollback.

**Important:** This is a recommended reference workflow, not a description of a pipeline verified in the application environment. Adapt repository names, branch strategy, package manager, test commands, AWS regions, ECR repositories, cluster names, namespaces, deployment names, and deployment tooling before use.

## 2. End-to-end CI/CD architecture

```mermaid
flowchart TD
  DEV[Developer] --> BR[Feature branch]
  BR --> PR[Pull request]
  PR --> REVIEW[Code review]
  PR --> CI[GitHub Actions CI]
  CI --> TEST[Lint, unit tests, build]
  REVIEW --> MERGE[Merge to main]
  TEST --> MERGE
  MERGE --> BUILD[Build Docker image]
  BUILD --> SCAN[Image / dependency scan]
  SCAN --> ECR[Push immutable image to Amazon ECR]
  ECR --> DEPLOY[Deploy to Amazon EKS]
  DEPLOY --> VERIFY[Rollout and smoke checks]
  VERIFY --> LIVE[Application running]
  VERIFY -. failure .-> ROLLBACK[Rollback to prior image]
```

The documentation repository is separate from the application source repository. The application pipeline should normally live with the application code (or in a dedicated deployment repository), while this repository describes the process.

## 3. Suggested Git branching and check-in process

A simple branch strategy works well for many application teams:

- `main`: protected, deployable branch.
- `feature/<short-description>`: new functionality.
- `bugfix/<short-description>`: defect fixes.
- `hotfix/<short-description>`: urgent production fixes, subject to the same review and release controls.

### Developer workflow

1. Start from the latest `main` branch.
2. Create a short-lived feature or bugfix branch.
3. Make a focused code change.
4. Run local checks before committing.
5. Commit with a meaningful message.
6. Push the branch to GitHub.
7. Open a pull request (PR) targeting `main`.
8. Resolve review comments and ensure required CI checks pass.
9. Merge using the team's approved merge strategy.
10. Delete the feature branch after merge.

Example commands:

```bash
git checkout main
git pull origin main
git checkout -b feature/add-account-summary

# Make code changes, then run project checks
npm ci
npm run lint
npm test
npm run build

git status
git add .
git commit -m "Add account summary endpoint"
git push -u origin feature/add-account-summary
```

Use the package manager and scripts defined by the application. The commands above assume npm scripts named `lint`, `test`, and `build` exist; adjust them to the actual project.

### Pull request checklist

- [ ] PR explains the change and links the related issue/ticket.
- [ ] Scope is focused and unrelated changes are excluded.
- [ ] Unit/integration tests are added or updated.
- [ ] Linting, tests, and build checks pass.
- [ ] API changes and configuration changes are documented.
- [ ] No credentials, tokens, private keys, or environment files are committed.
- [ ] Reviewers approve the change.
- [ ] Any database or infrastructure changes include a safe rollout/rollback plan.

### Recommended GitHub branch protection

Protect `main` with:
- Pull requests required before merge.
- At least one approval (more for sensitive systems if required).
- Required CI status checks.
- No force pushes or branch deletion by default.
- Restricted bypass permissions.
- CODEOWNERS review for sensitive directories, where useful.

## 4. Continuous Integration (CI)

On each pull request, run automated checks before allowing a merge. Typical stages:

1. Check out the source.
2. Set up the required Node.js version.
3. Install dependencies from the lock file (for npm, `npm ci`).
4. Run formatting/lint checks.
5. Run unit tests and, where practical, integration tests.
6. Build the application.
7. Optionally run dependency, secret, static-analysis, and container scans.

CI should fail the PR when required checks fail. Avoid placing production credentials in pull-request workflows, especially for workflows that run code from forks.

## 5. Continuous Delivery / Deployment (CD)

A typical deployment flow after merge to `main`:

1. GitHub Actions starts a deployment workflow.
2. The workflow builds a Docker image.
3. The image is tagged with the Git commit SHA (and optionally a release tag).
4. The workflow authenticates to AWS using GitHub Actions OIDC and an IAM role.
5. The image is pushed to Amazon ECR.
6. The workflow obtains EKS cluster credentials.
7. The Kubernetes Deployment is updated to the new immutable image tag.
8. Kubernetes performs a rolling update according to the Deployment strategy.
9. The workflow waits for rollout completion and runs a smoke test.
10. A failed deployment is investigated and rolled back to the last known-good image.

### Example environment progression

| Environment | Trigger | Release control |
|---|---|---|
| Development | Merge to development branch or approved CI run | Automated |
| QA / Staging | Successful build and deployment promotion | Automated or team approval |
| Production | Approved release from a tested artifact | Manual approval / protected environment |

The exact branch and promotion strategy is a team decision. Prefer promoting the same built image between environments rather than rebuilding different images for each environment.

## 6. Docker image and Amazon ECR

Build the application image once and tag it with a unique identifier, such as the Git commit SHA:

`<account-id>.dkr.ecr.<region>.amazonaws.com/<repository>:<git-sha>`

For example, the tag `a1b2c3d` identifies a particular source revision. Avoid relying only on mutable tags such as `latest` for production rollbacks and auditability.

Recommended practices:
- Use a reviewed Dockerfile and a small, maintained base image.
- Use a multi-stage build where appropriate.
- Add a `.dockerignore` file.
- Do not bake secrets into image layers or build arguments.
- Scan images and dependencies.
- Apply ECR lifecycle policies and image retention rules.
- Record the image digest as well as the tag for stronger artifact identity.

## 7. GitHub Actions authentication to AWS

Prefer GitHub Actions OpenID Connect (OIDC) with a dedicated IAM role rather than long-lived AWS access keys stored as GitHub secrets.

At a high level:
1. Configure an OIDC identity provider for GitHub Actions in AWS IAM.
2. Create an IAM role with a trust policy restricted to the intended GitHub organization/repository and branch or GitHub Environment.
3. Grant only the permissions needed to push to the specific ECR repository and deploy to the intended EKS cluster.
4. Configure EKS access for that IAM role using the cluster's supported access-entry or aws-auth mechanism.
5. Store non-secret deployment settings as GitHub variables or environment configuration; keep secrets in an approved secrets manager.

Do not copy a broad administrator policy into the workflow role. The role needs separate, narrowly scoped permissions for ECR publishing and cluster deployment.

## 8. Kubernetes deployment and rollout

The workflow updates a Kubernetes Deployment to reference the new ECR image. For example:

```bash
kubectl set image deployment/nodejs-app \
  nodejs-app=<ECR_IMAGE_URI>:<GIT_SHA> \
  --namespace=<NAMESPACE>

kubectl rollout status deployment/nodejs-app \
  --namespace=<NAMESPACE> \
  --timeout=180s
```

Replace the Deployment name, container name, namespace, and image URI with the actual values. The container name is the name inside the Kubernetes Deployment spec; it may differ from the Deployment name.

A rolling update requires an appropriate Deployment strategy, readiness probes, and sufficient available capacity. The readiness probe should prevent traffic from reaching a pod before it is ready.

## 9. Example GitHub Actions workflow

An illustrative workflow is provided at [`.github/workflows/eks-deploy-example.yml`](../.github/workflows/eks-deploy-example.yml).

It demonstrates:
- CI checks on pull requests.
- Building and pushing an image after changes reach `main`.
- OIDC-based AWS role assumption.
- ECR image publishing with a commit-SHA tag.
- Updating an EKS Deployment and waiting for rollout.

It is intentionally parameterized with placeholders. Before enabling it, configure repository variables, the AWS OIDC provider and IAM role, ECR repository, EKS cluster access, Kubernetes namespace, Deployment and container names, and the correct Node.js commands. Review the workflow and permissions with your platform/security team.

## 10. Deployment verification

After deployment, verify both Kubernetes health and application behavior:

```bash
kubectl get deployment nodejs-app -n <NAMESPACE>
kubectl get pods -n <NAMESPACE> -o wide
kubectl rollout status deployment/nodejs-app -n <NAMESPACE>
kubectl describe deployment nodejs-app -n <NAMESPACE>
kubectl logs deployment/nodejs-app -n <NAMESPACE> --tail=100
```

Also verify:
- ALB target group shows the expected targets as healthy.
- The application health endpoint returns the expected status.
- A smoke test succeeds through the public application URL.
- Key application metrics, logs, and error rates are normal.
- Downstream REST API calls work as expected.

## 11. Rollback

If a rollout is unhealthy, stop further promotion and investigate. Kubernetes can roll back to the previous Deployment revision:

```bash
kubectl rollout undo deployment/nodejs-app -n <NAMESPACE>
kubectl rollout status deployment/nodejs-app -n <NAMESPACE>
```

A rollback is only safe if the previous image remains available and compatible with the current data/schema state. Database migrations should be backward-compatible where possible; do not assume rolling back application pods also reverses a database change.

Record the failed release's commit SHA, image tag/digest, deployment time, observed symptoms, and rollback result.

## 12. Operational release record

For each production release, retain:
- Application repository and commit SHA.
- PR/review reference.
- CI run link and test results.
- Container image tag and digest.
- Target AWS account/environment, cluster, and namespace (in internal systems; do not publish sensitive identifiers here).
- Deployment start/end time and outcome.
- Smoke-test result.
- Approver, if required.
- Rollback reference, if performed.

## 13. Decisions to confirm for the actual application

- Application source repository and default branch.
- Node.js version and package manager.
- Existing test/lint/build commands.
- Dockerfile location and build context.
- ECR repository and image naming convention.
- EKS cluster/environment names and namespaces.
- Kubernetes Deployment and container names.
- Deployment method (plain manifests, Helm, Kustomize, or GitOps).
- Environment promotion and production approval requirements.
- Whether GitHub Actions is the existing CI/CD platform or only a proposed option.
