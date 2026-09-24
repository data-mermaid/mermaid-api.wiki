# CDK Deployment Troubleshooting

## Where to look (quick reference)

When something goes wrong, check these in order:

1. **CDK output / CloudFormation Events** — the first `CREATE_FAILED`/`UPDATE_FAILED` line names the resource and reason; everything after it is rollback noise.
2. **AWS Console → CloudFormation → *stack* → Events** — source of truth for stuck stacks.
3. **ECS Console → *service* → Deployments / Events** — for ECS update failures; shows stopped-task reason.
4. **CloudWatch Logs `/mermaid/{env}/api`** — app-level errors (boot failures, migrations, exceptions).
5. **CloudWatch Dashboard / Alarms** — overview of ALB, ECS, RDS, SQS DLQs, Auth0, Sentry health.
6. **Slack** (if configured) — alarms auto-post on ALB 5xx, ECS task loss, DLQ messages, Auth0 failures, Sentry errors.

Always `cdk diff <stacks>` before deploying — it surfaces cdk-nag errors at synth time before any resource is touched.

---

## Process

- CDK CLI builds **Assets** (Docker images → ECR) and publishes them.
- CDK synthesizes CloudFormation templates, runs **cdk-nag**, creates a changeset, and initiates the update.
- CloudFormation streams events and updates resources, including ECS services with new Docker image digests.

### Stacks

`iac/app.py` defines these stacks (deploy order matters — see "Dependency stacks" below):

| Stack | Purpose |
|-------|---------|
| `GithubAccess` | OIDC role for CI deploys |
| `mermaid-api-infra-common` | Shared VPC, RDS, ECS cluster, ALB, buckets — **shared by dev and prod** |
| `dev-mermaid-api-django` / `prod-mermaid-api-django` | API services, workers, alarms, Slack |
| `dev-mermaid-static-site` / `prod-mermaid-static-site` | Static site (S3 + CloudFront) |
| `dev-mermaid-sagemaker` | SageMaker (dev only) |
| `mermaid-cloudtrail` | CloudTrail |
| `mermaid-guardduty-us-east-1` | GuardDuty |

### How deploys are triggered (CI)

`.github/workflows/deploy-cdk.yml`:
- Push to **`dev`** branch → deploys the **dev** stacks.
- Push of a **tag** (`v*` / `w*`) → deploys the **prod** stacks.
- The `deploy` job selects a GitHub **Environment** from the ref (`prod` on tags, else `dev`), scoping per-environment secrets and applying protection rules.
- Tests (`_test.yml`) run first and gate the deploy (`needs: [call-test]`).

### Local deploys

- Install the pinned CDK toolchain: `iac/install_cdk.sh` (CLI 2.1104.0, lib 2.237.1, cdk-nag 2.37.55).
- Diff before deploying: `cd iac && cdk diff <stacks>`.
- **Deploy one stack only with `--exclusively`** (see "Dependency stacks").

---

## Common Errors

### ECS Deploy Errors

ECS services use a **deployment circuit breaker with rollback**. A new deploy starts new tasks; if they fail the ALB health check (`/health/` on port 8081, 4 consecutive failures at 60s intervals ≈ 4 minutes), ECS rolls back and CloudFormation fails. The `SummaryCacheService` has the same circuit breaker.

**Symptoms:** the stack sits on an `AWS::ECS::Service` update for several minutes, then `UPDATE_ROLLBACK_COMPLETE`.

**What to check:**
- ECS console → service → **Deployments** and **Events** tabs for the stopped-task reason.
- CloudWatch logs `/mermaid/{env}/api` for app boot errors.
- Common causes: bad migration, missing env var/secret, task OOM.

### "The specified log group does not exist" (MetricFilter)

```
AWS::Logs::MetricFilter ... Resource handler returned message:
"The specified log group does not exist."
```

**Cause:** alarm metric filters reference the API log group via import, not creation. On a fresh environment the group doesn't exist yet (created lazily on first task run).

**Resolution:** create the log group, then re-run the deploy:
```bash
aws logs create-log-group --log-group-name /mermaid/<env>/api --region us-east-1
aws logs put-retention-policy --log-group-name /mermaid/<env>/api --retention-in-days 30 --region us-east-1
```

### "Slack channel ... has already been configured for AWS account" (Chatbot)

```
AWS::Chatbot::SlackChannelConfiguration ... Invalid request provided:
Slack channel with ID ... in Slack team ... has already been configured for AWS account ...
```

**Cause:** AWS Chatbot allows only one configuration per Slack channel per account. If dev and prod share the same `SLACK_CHANNEL_ID`, the second deploy fails.

**Resolution:** give each environment its own Slack channel via per-environment GitHub Environment secrets. Leave `SLACK_CHANNEL_ID` empty to skip Chatbot creation entirely.

**Note:** the Slack workspace must be connected in the AWS Console first (AWS Chatbot → Configured clients → Slack → Add client) before CDK can reference it by workspace ID. Deploying without this step will also fail.

### "suppression path did not match any resource" (cdk-nag, at synth)

```
Suppression path "/<stack>/Alerts/SlackChannelConfigurationRole/Resource"
did not match any resource.
```

**Cause:** `iac/nag_suppressions.py` has a suppression for a resource that wasn't created (Slack resources only exist when both Slack IDs are set).

**Resolution:** suppressions for optional resources are gated with `_path_exists(...)`. Wrap any suppression for a conditionally-created resource the same way.

### "Export ... cannot be deleted as it is in use by ..." (CloudFormation)

```
Export mermaid-api-infra-common:ExportsOutputRef... cannot be deleted as it is in use by <stack>.
```

**Cause:** a cross-stack export is still imported by a deployed stack when the common stack tries to remove it.

**Resolution:** deploy the **consuming** stack(s) first to drop the import, then the common stack that removes the export.

### `cdk deploy <stack>` also updates other stacks (dependency stacks)

```
Including dependency stacks: mermaid-api-infra-common, ...
```

**Cause:** `cdk deploy <stack>` automatically includes dependency stacks, which can pull in an unrelated common-stack change.

**Resolution:** deploy a single stack in isolation:
```bash
cdk deploy --exclusively prod-mermaid-api-django --require-approval never
```

### "Branch ... is not allowed to deploy to <env>" (GitHub Environment protection)

```
Branch "refs/pull/.../merge" is not allowed to deploy to dev due to environment protection rules.
```

**Cause:** a job with `environment: <env>` triggers GitHub's deployment protection (required reviewers, branch restrictions).

**Resolution:**
- **prod:** approve the run (expected).
- **dev / PR diffs:** relax the dev Environment (no required reviewers, deployment branches: No restriction), or remove `environment:` from read-only jobs. PR `cdk-diff` intentionally has no `environment:`.

### Local deploy: "no credentials have been configured" / `ExpiredToken`

**Cause:** CDK doesn't auto-load AWS SSO profile credentials; SSO tokens expire.

**Resolution:**
```bash
aws sso login --profile <profile>
eval $(aws configure export-credentials --profile <profile> --format env)
unset AWS_PROFILE
```
If `ExpiredToken` persists right after login, check host clock skew (`sudo timedatectl set-ntp true`).

### "Daily or weekly frequencies only support Email subscriptions" (Cost Anomaly Detection)

**Cause:** SNS-backed cost anomaly subscriptions require `frequency=IMMEDIATE`; `DAILY`/`WEEKLY` are email-only.

**Resolution:** use `frequency="IMMEDIATE"` for SNS subscribers and ensure the SNS topic policy allows `costalerts.amazonaws.com` to publish.

### Database connections rejected after enabling SSL enforcement

**Cause:** `rds.force_ssl=1` rejects non-SSL connections and requires an instance reboot to take effect.

**Resolution:**
- The app connects with `sslmode=require` (dev) / `verify-full` (prod) — fine.
- Ad-hoc connections (e.g. `make cloudtunnel` + `psql`) must add `sslmode=require`.
- After deploying the parameter-group change, manually reboot the instance in the RDS console if needed.
