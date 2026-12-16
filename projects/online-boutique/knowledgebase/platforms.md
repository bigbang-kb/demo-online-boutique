---
title: Platforms
summary: "No shared sources are configured; lists the external platforms the shop depends on (Kubernetes, Google Cloud services, Gemini), which were not read."
sources: [microservices-demo]
updated: 2026-12-14
---

# Platforms

This page lists other teams' libraries and platforms the project relies on. The T0 lists no `shared` sources, and the services share no internal library: each generates its own gRPC code from the common proto file [microservices-demo:src/checkoutservice/genproto.sh].

## External platforms found in the code (not read)

| Platform | Used for | Required? | Evidence |
|---|---|---|---|
| Kubernetes | Runtime | yes | [microservices-demo:kubernetes-manifests/kustomization.yaml] |
| Google Kubernetes Engine | Google's own deployments, Terraform | no | [microservices-demo:terraform/main.tf#L40-L59] |
| Artifact Registry | Release images | for releases | [microservices-demo:helm-chart/values.yaml#L19-L22] |
| Memorystore, Spanner, AlloyDB | Cart storage options | no | [microservices-demo:src/cartservice/src/Startup.cs#L29-L56] |
| Secret Manager | AlloyDB password | with AlloyDB | [microservices-demo:src/cartservice/src/cartstore/AlloyDBCartStore.cs#L32-L40] |
| Cloud Trace, Monitoring, Profiler | Observability | no | [microservices-demo:kustomize/components/google-cloud-operations/README.md] |
| Gemini API | Shopping assistant | no | [microservices-demo:src/shoppingassistantservice/shoppingassistantservice.py#L22], [microservices-demo:src/shoppingassistantservice/shoppingassistantservice.py#L72] |
| Istio / Cloud Service Mesh | Mesh, gateway | no | [microservices-demo:kustomize/components/service-mesh-istio/README.md#L1-L3] |

## Available but not used by this project

None: no base T0 and no `shared` sources.
