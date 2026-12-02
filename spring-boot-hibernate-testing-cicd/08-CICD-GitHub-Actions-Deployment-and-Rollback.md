# Testing & CI/CD Study Notes — Section 08

## 8. CI/CD, GitHub Actions, Deployment & Rollback

> **Priority:** High

---

### 8.1 Production CI/CD Pipeline Architecture

A mature microservice CI/CD pipeline enforces **Build Once, Deploy Everywhere** (the exact same immutable Docker image digest promoted from dev → staging → prod — never rebuilt per environment!).

```text
PR Opened / Push to main
  │
  ├─ 1. Build & Fast Feedback (<2 min)
  │     └─ Compile, Unit Tests (JUnit 5 + Mockito), Checkstyle/Spotless
  ├─ 2. Quality & Security Gates
  │     └─ JaCoCo coverage, SonarQube/CodeQL (SAST), Trivy/Dependabot (SCA CVEs)
  ├─ 3. Integration & API Tests (Testcontainers + REST Assured + WireMock)
  │     └─ Real PostgreSQL, RabbitMQ/Kafka, Flyway migrations, RBAC & contract tests
  ├─ 4. Package Immutable Container Image
  │     └─ Multi-stage Docker build (non-root distroless/alpine) ─► Trivy image scan
  │        ─► Push to AWS ECR tagged by Git SHA (`:sha-a1b2c3d`) + SBOM/Cosign sign
  ├─ 5. Deploy to Staging (AWS EKS)
  │     └─ Run DB migrations (Expand phase) ─► Helm/ArgoCD sync ─► Smoke/API tests
  └─ 6. Production Release (Manual Approval / Automated Canary)
        └─ Progressive rollout ─► Watch Prometheus/CloudWatch error rate & P99
           ─► Promote OR Auto-Rollback!
```

---

### 8.2 GitHub Actions Deep Dive

#### Key Concepts
- **Workflow (`.github/workflows/*.yml`):** Triggered by `push`, `pull_request`, `workflow_dispatch`, `schedule`, or `workflow_call` (reusable workflow).
- **Jobs & Runners:** Jobs run in parallel by default (use `needs:` for sequencing) on clean ephemeral VMs (`ubuntu-latest`) or self-hosted runners.
- **Concurrency Control:** Automatically cancels outdated in-progress PR runs when a developer pushes a new commit:
  ```yaml
  concurrency:
    group: ${{ github.workflow }}-${{ github.ref }}
    cancel-in-progress: true
  ```
- **Matrix Builds:** Test across multiple Java versions (Java 17 & 21), OSes, or browsers (Chromium/Firefox/WebKit) in parallel.
- **Dependency & Docker Layer Caching:**
  - `actions/setup-java@v4` with `cache: maven` (or `gradle`) caches `~/.m2/repository`.
  - `docker/build-push-action` with `cache-from: type=gha` / `cache-to: type=gha,mode=max` caches Docker BuildKit layers.
- **OIDC Authentication to AWS (No Static Access Keys!):**
  - **Never store long-lived `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` in GitHub Secrets!**
  - Use **GitHub OIDC (`id-token: write`)** with `aws-actions/configure-aws-credentials@v4` to assume a scoped IAM Role via short-lived STS tokens!
- **Environments & Protection Rules:** Protect `production` environment with **required reviewers**, **deployment branch policies** (`main` only), and environment-scoped secrets.
- **Reusable Workflows (`workflow_call`) & Composite Actions:** Standardize build/test/deploy logic across 9+ microservices without copy-pasting YAML.
- **Build-Time CI Secrets vs Runtime Kubernetes / GitOps Secrets:**
  - **Build/Deploy CI secrets** (OIDC role ARN, Sonar token) live in GitHub Environment Secrets—never baked into Docker images or logged.
  - **Runtime app secrets** (DB passwords, Keycloak client secrets) in GitOps clusters (ArgoCD/Flux) must **never** be committed as plaintext Kubernetes `Secret` YAML! Use **External Secrets Operator (ESO)** synced from **AWS Secrets Manager / Parameter Store**, **HashiCorp Vault**, or **Bitnami Sealed Secrets**.
- **Flaky Test Governance in CI:**
  - Never mask flaky tests with global auto-retries (hides real race conditions!). Use a **Quarantine Pattern**: isolate flaky tests into a tracked suite, measure flake rate (`>1%` triggers an owner ticket), and fix root causes (shared DB state, hardcoded ports, missing `Awaitility`).
- **Immutable Image Tags (`:sha` / `@sha256:...`) vs Mutable `:latest` Trap:**
  - Using `:latest` with default `imagePullPolicy: IfNotPresent` causes EKS nodes to reuse stale cached images and silently skip deploying new code! Always tag and deploy by **Git commit SHA** or **OCI digest (`@sha256:...`)**.

#### Production-Grade GitHub Actions Workflow Example (Java + Testcontainers + AWS EKS)

```yaml
name: Build, Test & Deploy to EKS

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write   # Required for AWS OIDC federation

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
          cache: maven

      - name: Unit & Integration Tests (JUnit 5 + Testcontainers + REST Assured)
        run: ./mvnw verify -B

      - name: Upload Test & Coverage Reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-reports
          path: target/surefire-reports/

  build-and-deploy:
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    needs: test
    runs-on: ubuntu-latest
    environment: production   # Enforces manual approval gate / prod secrets
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS Credentials via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ap-south-1

      - name: Login to Amazon ECR
        id: ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, Scan & Push Immutable Image
        env:
          IMAGE: ${{ steps.ecr.outputs.registry }}/billing-service:${{ github.sha }}
        run: |
          docker build -t "$IMAGE" .
          trivy image --exit-code 1 --severity CRITICAL,HIGH "$IMAGE"
          docker push "$IMAGE"

      - name: Deploy to AWS EKS & Verify Rollout
        env:
          IMAGE: ${{ steps.ecr.outputs.registry }}/billing-service:${{ github.sha }}
        run: |
          aws eks update-kubeconfig --name prod-eks --region ap-south-1
          helm upgrade --install billing-service ./charts/billing-service \
            --namespace billing \
            --set image.tag=${{ github.sha }} \
            --atomic --timeout 5m
```
> Notice `helm upgrade --atomic --timeout 5m`: if new pods fail readiness probes within 5 minutes, Helm **automatically rolls back** to the previous known-good release!

---

### 8.3 Deployment Strategies Compared

| Strategy | How It Works | Zero Downtime? | Rollback Speed | Cost / Complexity |
| --- | --- | --- | --- | --- |
| **Recreate** | Kills all old pods, starts new pods | **No** (downtime!) | Slow | Lowest (dev/batch only) |
| **Rolling Update** *(K8s default)* | Gradually replaces old pods with new pods (`maxSurge: 1`, `maxUnavailable: 0`) | **Yes** (requires backward compatibility between v1 & v2!) | Fast (`rollout undo`) | Low — no extra cluster capacity needed |
| **Blue-Green** | Runs full Green (v2) stack alongside Blue (v1); switches ALB/Service selector 100% at once | **Yes** | **Instant** (flip router back to Blue!) | 2x compute during switchover |
| **Canary** *(Argo Rollouts / Istio / ALB weighted targets)* | Routes small traffic slice (5% → 25% → 50% → 100%) to v2 while monitoring 5xx & P99 latency | **Yes** | **Instant** (route 0% to canary; auto-aborts on SLO breach!) | Medium-high (requires strong observability) |
| **Feature Flags (Dark Launch)** | Deploys code dark/disabled; enables features dynamically per user/tenant without redeploying | **Yes** | **Milliseconds** (toggle flag off — no deploy!) | Requires flag hygiene/cleanup |

#### Semantic Health vs Infrastructure Readiness (Why Native Rolling Updates Aren't Enough!)
- Native Kubernetes `RollingUpdate` ONLY checks **infrastructure readiness** (`readinessProbe` returning `200`).
- If a bad release passes `/actuator/health/readiness` but throws **HTTP 500s on `/api/v1/checkout`** (e.g., broken serialization or downstream contract bug), Kubernetes happily rolls the broken version out to **100% of pods!**
- **Progressive Delivery Solution (Argo Rollouts / Flagger):** Shifts 5% traffic to the canary and continuously queries **Prometheus / CloudWatch** for live business & semantic metrics (5xx rate, P99 latency). Any SLO breach triggers an **automated rollback** within seconds!

#### Kubernetes Rolling Update Safety Checklist
- Set `maxUnavailable: 0` and `maxSurge: 25%` (ensures capacity never drops during rollout).
- Configure **Readiness Probe** (so traffic only shifts once Spring Boot is warm and ready) + **Startup Probe** (so slow JVM boots aren't killed by Liveness).
- Configure **`PodDisruptionBudget` (`minAvailable: 2`)** so EKS node upgrades don't evict all replicas simultaneously.
- Enable **Graceful Shutdown** (`server.shutdown=graceful` + `preStop: sleep 5` + `terminationGracePeriodSeconds: 45`).

---

### 8.4 Zero-Downtime Database Migrations (Expand-and-Contract Pattern)

During a Rolling, Blue-Green, or Canary deployment, **v1 and v2 run concurrently against the SAME database!**
If v2 runs `ALTER TABLE users RENAME COLUMN name TO full_name` or `DROP COLUMN legacy_code`, every running **v1 pod immediately crashes with `SQLGrammarException`!**

#### The Expand-and-Contract (Parallel Change) Pattern

Suppose you want to rename `name` → `full_name`:
1. **Release 1 (Expand — Backward Compatible):**
   - Flyway migration adds nullable column `full_name` (`ADD COLUMN full_name VARCHAR(255)`).
   - App v2 **dual-writes** to both `name` and `full_name`, and reads `COALESCE(full_name, name)`.
   - *Safe if v2 rolls back to v1?* **YES!** v1 keeps reading/writing `name`.
2. **Backfill (Online Background Job):**
   - Copy existing rows in small batched transactions (`WHERE full_name IS NULL LIMIT 5000`) to avoid locking the table.
3. **Release 2 (Switch Reads & Add Constraints Safely):**
   - App v3 reads/writes `full_name` only.
   - Add `NOT NULL` constraint using PostgreSQL **`ADD CONSTRAINT ... NOT VALID`** followed by **`VALIDATE CONSTRAINT`** (avoids long `ACCESS EXCLUSIVE` table locks!).
4. **Release 3 (Contract — Cleanup):**
   - Only after v1/v2 are completely gone and rollback window has passed, run Flyway migration to `DROP COLUMN name`.

> **PostgreSQL Zero-Downtime DDL Tip:** Always create indexes with **`CREATE INDEX CONCURRENTLY`** (never blocks reads/writes; set `flyway.postgresql.transactional.lock=false` or non-transactional migration because `CONCURRENTLY` cannot run inside a transaction block!).

---

### 8.5 Rollback Strategies (Stateless & Stateful)

| Scenario | How to Roll Back Safely |
| --- | --- |
| **Kubernetes Deployment bad release** | `kubectl rollout undo deployment/billing-svc` (keeps revision history via `revisionHistoryLimit: 10`) |
| **Helm Release failure** | `helm rollback billing-svc <revision>` (or automatic via `helm upgrade --atomic`) |
| **GitOps (ArgoCD / Flux)** | `git revert <bad-commit>` on the deployment repo — ArgoCD reconciles cluster cleanly without config drift! |
| **Bad feature behavior in prod** | Flip **Feature Flag** off instantly without touching pods |
| **Database migration already ran** | **NEVER run `DROP COLUMN` / destructive down-migrations in production!** Because of Expand-and-Contract, rolling back app v2 → v1 works seamlessly against the expanded schema! If bad data was written, run a targeted forward fix script ("roll-forward"). |

> **Interview Takeaway:** A reliable rollback is designed **before** deployment: immutable SHA-tagged images, backward-compatible APIs and Expand-and-Contract DB schemas, automated health/SLO gates, and GitOps/Helm revert paths.
