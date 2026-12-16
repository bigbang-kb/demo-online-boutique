---
title: Operations
summary: "Structured JSON logs to stdout, optional OpenTelemetry tracing and Cloud Profiler, health checks, demo fault switches and the hourly PR cleanup job; no dashboards, alerts, SLOs or live systems defined."
sources: [microservices-demo]
updated: 2026-12-14
---

# Operations

The repo gives the shop the basics needed to watch it run. Every service writes structured logs, and tracing and profiling can be switched on for Google Cloud. It doesn't define dashboards, alerts, service levels or on-call. Those would live in whatever monitoring system runs the shop, and none is named in the sources [microservices-demo:kustomize/components/google-cloud-operations/README.md].

## Logging

- **Where:** stdout of each container, read with `kubectl logs` or the cluster's log collector (inferred).
- **Format:** JSON. Go services use logrus with fields `timestamp`, `severity` and `message` [microservices-demo:src/frontend/main.go#L93-L103], [microservices-demo:src/checkoutservice/main.go#L52-L64]. Node services use pino with `severity` and `message` [microservices-demo:src/paymentservice/charge.js#L19-L27]. Python services use their own `logger.py` [microservices-demo:src/emailservice/logger.py]. adservice uses Log4j 2 [microservices-demo:src/adservice/src/main/resources/log4j2.xml].
- **The frontend** logs every HTTP request through its logging middleware [microservices-demo:src/frontend/main.go#L166], [microservices-demo:src/frontend/middleware.go#L80-L82].

**Useful log lines:**

| Service | Message | Meaning |
|---|---|---|
| frontend | `order placed` (field `order`) | Checkout succeeded [microservices-demo:src/frontend/handlers.go#L375] |
| checkoutservice | `payment went through (transaction_id: …)` | Charge succeeded [microservices-demo:src/checkoutservice/main.go#L256] |
| checkoutservice | `failed to send order confirmation to …` | Email failed; order still placed [microservices-demo:src/checkoutservice/main.go#L273-L274] |
| paymentservice | `Transaction processed: <type> ending <last4>` | Mock charge [microservices-demo:src/paymentservice/charge.js#L82-L83] |
| productcatalogservice | `extra latency enabled` / `Enable catalog reloading` | A demo fault is on [microservices-demo:src/productcatalogservice/server.go#L94], [microservices-demo:src/productcatalogservice/server.go#L107] |

## Tracing, metrics and profiling

- Off by default [microservices-demo:kustomize/components/google-cloud-operations/README.md].
- `ENABLE_TRACING=1` plus `COLLECTOR_SERVICE_ADDR` sends OpenTelemetry traces over OTLP/gRPC [microservices-demo:src/checkoutservice/main.go#L154-L178].
- The `google-cloud-operations` component switches this on and adds a collector at `opentelemetrycollector:4317`, which forwards to Cloud Trace and Monitoring [microservices-demo:kustomize/components/google-cloud-operations/kustomization.yaml#L33-L37], [microservices-demo:kustomize/components/google-cloud-operations/otel-collector.yaml].
- Profiler: `ENABLE_PROFILER=1` in the Go services, `DISABLE_PROFILER` unset in the others [microservices-demo:src/checkoutservice/main.go#L98-L103], [microservices-demo:kubernetes-manifests/currencyservice.yaml#L53-L54].
- Metrics: shippingservice's `initStats` is a TODO [microservices-demo:src/shippingservice/main.go#L155-L157].

## Health checks

- All gRPC services implement `grpc.health.v1`; Kubernetes probes use it [microservices-demo:protos/grpc/health/v1/health.proto], [microservices-demo:kubernetes-manifests/adservice.yaml#L60-L68].
- The frontend has HTTP `/_healthz` [microservices-demo:kubernetes-manifests/frontend.yaml#L50-L65].

## Dashboards

None in the repo.

## Alerts

None in the repo.

## SLOs

None in the repo.

## Batch jobs and schedules

| Job | What it does | Schedule | Depends on | On failure |
|---|---|---|---|---|
| Clean up deployment (GitHub Actions) | Deletes `pr<N>` namespaces of closed PRs on `prs-gke-cluster` | hourly, `0 * * * *` | GitHub API, GKE | not stated [microservices-demo:.github/workflows/cleanup.yaml#L17-L66] |

The shop itself has no batch jobs.

## Demo fault switches

Built-in knobs for observability demos:

- `EXTRA_LATENCY` on productcatalogservice slows every call [microservices-demo:src/productcatalogservice/server.go#L87-L97].
- `kill -USR1` on its process makes it reload the catalogue on every request; `-USR2` reverts [microservices-demo:src/productcatalogservice/server.go#L99-L113].
- The load generator sets the traffic level (`USERS`, `RATE`) [microservices-demo:kubernetes-manifests/loadgenerator.yaml#L84-L87].

## Runbooks

- Quickstart deploy and teardown [microservices-demo:README.md#L45-L128].
- Production release deploy [microservices-demo:docs/releasing/README.md#L73-L97].
- Production edge setup [microservices-demo:.github/release-cluster/README.md].

## On-call and escalation

Not stated. Code owners: `@GoogleCloudPlatform/devrel-flagship-app-maintainers` [microservices-demo:.github/CODEOWNERS].

## Live systems

The T0 defines no `live` systems, so the assistant can't look up logs, metrics or tickets. It can suggest `kubectl` commands for people to run.
