# Deployment and operations

[Handbook](Saplings-Developer-Handbook) · [Security](Security-Tenancy-and-Providers) · [Quality](Quality-and-Release-Gates)

## 1. Choose the deployment topology

The following is a recommended AWS reference layout, not a claim that cloud resources are provisioned by Saplings. Use `packages/infra/opentofu`, `packages/infra/helm` and the Starter deployment assets. Select only modules that match your actual environment.

```mermaid
flowchart TB
  U[Browser / native client] --> L[TLS load balancer / ingress]
  L --> A[Application API replicas on EKS]
  A --> K[Kingsman identity integration]
  A --> D[(Private PostgreSQL / RDS)]
  A --> V[(Shared Valkey)]
  A --> S[S3 / external adapters]
  W[Worker deployment] --> D
  W --> S
  A --> O[OTLP collector / telemetry]
  W --> O
  O --> G[Prometheus, Grafana, alert routing]
  I[Trusted secret delivery] --> A
  I --> W
  CI[Reviewed CI and deployment identity] --> R[Image registry]
  R --> A
  R --> W
```

## 2. Prepare infrastructure safely

1. Establish separate AWS accounts or strong environment isolation, approved region, VPC, subnets, routing and security groups. Use private database and worker networking.
2. Provision and qualify encrypted/versioned state storage and locking using the package-owned backend references. Review state access and backup policy.
3. Inspect the specific OpenTofu module/root README, set environment variables/inputs and use a scoped deployment role. Run `tofu init`, `tofu validate`, `tofu plan -out=reviewed.tfplan` only in the intended root. Independently review plan and apply the exact approved plan with `tofu apply reviewed.tfplan`; do not automate approval by default.
4. Build a reproducible image, scan it and record immutable digest. Configure migrations as a dedicated controlled job. Inject secrets via trusted runtime mechanisms such as reviewed Infisical integration where supported; avoid plaintext Helm values.
5. Render the selected package-owned Helm chart using `helm template` with reviewed values. Verify namespace, RBAC, resource requests/limits, probes, network policy and rollout/rollback. Use the actual chart README and deployment runbook for install/upgrade commands. Generic workload plans do not replace app migrations or worker orchestration.

## 3. Generate a bounded workload plan

```ts
import { createWorkloadPlan } from '@saplings/infra';
const plan = createWorkloadPlan({
  name: 'requests-api', namespace: 'requests', environment: 'staging',
  image: 'registry.example.invalid/requests-api@sha256:' + '0'.repeat(64),
  port: 3000, healthPath: '/health', existingSecret: 'requests-runtime',
});
console.log(plan.files.map(file => file.path));
```

The example digest is deliberately illustrative; substitute a real immutable image. Use the actual health endpoint and runtime secret. The renderer does not create the namespace, credentials or cloud resources. Production requires at least two replicas. Review generated YAML/JSON before materializing it. Restrict ingress where appropriate; do not assume a same-namespace policy also restricts egress.

```mermaid
stateDiagram-v2
  [*] --> Proposed
  Proposed --> Approved: Independent reviewer
  Approved --> Applying: Current revision and target verified
  Applying --> Deployed: Confirmed observation
  Applying --> Uncertain: Ambiguous failure
  Uncertain --> Deployed: Reconcile matching resources
  Deployed --> Proposed: New or rollback proposal
```

This is a conceptual deployment lifecycle. The host-bound deployment controller rejects stale revisions and requires distinct approval. Ambiguous writes must not be blindly retried. Fence the old worker, inspect actual resources and reconcile; rollback creates a new reviewed proposal.

## 4. Deploy and verify staging

Before rollout: confirm config, secrets, tenant scope, migration compatibility, image digest, resource bounds, deployment identity and rollback plan. Start API and workers separately; register only actual handlers. Use `sdk.readiness()` to report configured probe results. Set worker tenant sources and shutdown signal using the documented `sdk.worker.run` contract. Verify liveness/readiness and graceful termination; test a real operation, callback and persistence after restart. Never promote a local mock outcome as live acceptance.

## 5. Operate the service

| Signal | Monitor | First response |
|---|---|---|
| HTTP | Error rate, latency, saturation | Check recent rollout, dependency status and trace correlation |
| Database | Pool saturation, latency, storage, backup | Inspect slow queries and role/connection issues; no uncontrolled retries |
| Jobs | Queue age, retry count, uncertain operations | Verify handler, lease and provider receipt; reconcile before replay |
| Security | Rejected requests, auth and rate anomalies | Investigate scope and policy without logging credentials |
| Providers | Errors, callbacks, quota, latency | Check status and credentials through approved channels |

Set measurable SLOs and alert routing for your workload. Test alert delivery, backup restore in a separate failure domain, RPO/RTO and rollback in staging. Do not infer measured performance from reference diagrams. See [infra README](https://github.com/snrakshith/saplings/blob/main/packages/infra/README.md), [OpenTofu](https://github.com/snrakshith/saplings/tree/main/packages/infra/opentofu), [Helm](https://github.com/snrakshith/saplings/tree/main/packages/infra/helm) and [release validation](https://github.com/snrakshith/saplings/blob/main/docs/RELEASE_VALIDATION.md).
