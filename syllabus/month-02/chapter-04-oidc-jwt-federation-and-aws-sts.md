# Month 2 — Chapter 4: OIDC JWT Federation & AWS STS Internals

- **Parent Volume:** [Month 2 Handbook Index](../month-02.md)
- **Mandatory Deliverable:** [Runbook 002: CI/CD Pipeline Operations](../../docs/runbooks/002-cicd-pipeline-operations.md)

---

## 1. Learning Objectives

1. **Trace Wire-Level RS256 OIDC JWT Exchange:** Inspect `iss`, `aud`, `sub`, `job_workflow_ref`, `repository_owner_id`, and `jti` claims verified by AWS STS against GitHub's JWKS keys.
2. **Eliminate Static Cloud Keys:** Author exact `StringEquals` IAM Trust Policies bound to protected GitHub `environment:` claims with `900s` STS session TTLs.
3. **Prevent Org-Rename & Wildcard Escalation:** Understand why `StringLike` `repo:org/*` and missing `environment:` qualifiers expose production roles to arbitrary branches.

---

## 2. Core Concepts & Wire-Level Cryptography

### 2.1 How GitHub OIDC -> AWS STS Works Under the Hood

When a job with `id-token: write` calls `ACTIONS_ID_TOKEN_REQUEST_URL?audience=sts.amazonaws.com`, GitHub's identity provider signs a 3-part Base64URL **RS256 JSON Web Token (`header.payload.signature`)**:

```mermaid
sequenceDiagram
  participant RUNNER as GitHub Runner VM (id-token: write)
  participant GH_OIDC as GitHub OIDC Issuer
  participant STS as AWS STS (AssumeRoleWithWebIdentity)
  participant IAM as AWS IAM OIDC Provider + Trust Policy

  RUNNER->>GH_OIDC: GET JWT (Bearer ACTIONS_ID_TOKEN_REQUEST_TOKEN)
  GH_OIDC-->>RUNNER: RS256 JWT (iss, aud, sub, job_workflow_ref, jti)
  RUNNER->>STS: AssumeRoleWithWebIdentity(WebIdentityToken=JWT, RoleArn)
  STS->>IAM: Verify RS256 signature against /.well-known/jwks
  IAM->>IAM: Evaluate Condition StringEquals(aud, sub)
  STS-->>RUNNER: Ephemeral AccessKeyId + SecretAccessKey + SessionToken (900s TTL)
```

1. **Header (`{"alg": "RS256", "kid": "..."}`):** Identifies the RSA-SHA256 public key ID published at `https://token.actions.githubusercontent.com/.well-known/jwks`.
2. **Payload (Signed Claims):**
   - `iss`: `"https://token.actions.githubusercontent.com"`
   - `aud`: `"sts.amazonaws.com"`
   - `sub`: `"repo:acme-org/orders-api:environment:production"` (or `:ref:refs/heads/main` when no `environment:` is declared)
   - `job_workflow_ref`: `"acme-org/orders-api/.github/workflows/deploy.yml@refs/heads/main"`
   - `repository_owner_id`: Immutable numeric GitHub Org ID (defends against org-rename squatting attacks)
   - `exp` / `iat` / `jti`: 5-minute token lifetime and unique JWT ID preventing replay.

### 2.2 Production-Grade Annotated IAM Trust Policy & Deploy Workflow

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnforceExactRepoAndProtectedEnvironmentOIDC",
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:acme-org/orders-api:environment:production"
        }
      }
    }
  ]
}
```

```yaml
name: Production OIDC Deployment
on:
  push:
    branches: [main]
permissions:
  contents: read
# NON-DEFAULT: Never cancel an active production deploy mid-apply.
concurrency:
  group: deploy-production
  cancel-in-progress: false
jobs:
  deploy:
    runs-on: ubuntu-latest
    # NON-DEFAULT: Binds OIDC sub claim to "...:environment:production" and enforces human reviewers.
    environment: production
    permissions:
      contents: read
      # NON-DEFAULT: Enable JWT minting strictly on the deploy job.
      id-token: write
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
      - uses: aws-actions/configure-aws-credentials@e3dd6a429d7300a6a4c199c26e0f8d7bede128eb # v4.0.2
        with:
          role-to-assume: arn:aws:iam::123456789012:role/gha-orders-api-prod
          aws-region: us-east-1
          role-session-name: gha-${{ github.run_id }}
          # NON-DEFAULT: Clamp temporary STS credentials to 15 minutes (900s).
          role-duration-seconds: 900
      - run: aws sts get-caller-identity
```

---

## 3. Technology Comparisons, Low-Level Inspection & Failure Modes

| Auth Method | Secret Lifetime | Blast Radius on Leak | Branch / Workflow Binding |
| :--- | :--- | :--- | :--- |
| **Static IAM User Keys** | Indefinite until manual rotation | Full permanent IAM permissions | **None** |
| **OIDC `sub = repo:org/app:ref:main`** | `15–60 min` STS session | Single job window | Branch-bound |
| **OIDC `sub = repo:org/app:environment:production`** | `15 min` STS session | Single approved deploy | **Environment + Reviewer + Branch bound** |

```bash
# Inspect live GitHub OIDC discovery metadata & JWKS public keys
curl -sS https://token.actions.githubusercontent.com/.well-known/openid-configuration | jq .
curl -sS https://token.actions.githubusercontent.com/.well-known/jwks | jq '.keys[] | {kid, alg, use}'

# Decode a runner JWT payload locally to debug sub/aud mismatches
echo "<jwt_token>" | cut -d '.' -f 2 | tr '_-' '/+' | base64 -d 2>/dev/null | jq .
```

- **Failure Mode (`sub` Override Outage):** Adding `environment: production` to a workflow immediately changes `sub` from `repo:org/app:ref:refs/heads/main` to `repo:org/app:environment:production`, causing `Not authorized to perform sts:AssumeRoleWithWebIdentity` until the IAM Trust Policy matches.
- **Reference:** Configuring OpenID Connect in AWS: <https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services>
