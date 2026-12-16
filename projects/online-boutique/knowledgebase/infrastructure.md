---
title: Infrastructure
summary: "Runs on Kubernetes (GKE Autopilot in Google's setups): deployment inventory per environment, the four packaging options, 15 opt-in Kustomize deployment options, Terraform, networking and managed services."
sources: [microservices-demo]
updated: 2026-12-14
---

# Infrastructure

Online Boutique runs on Kubernetes, the standard system for running containers. Google's own copies run on Google Kubernetes Engine (GKE) in the Autopilot mode, where Google manages the machines [microservices-demo:terraform/main.tf#L40-L59]. The default setup needs nothing outside the cluster: even the cart database runs inside it. Google Cloud services such as managed databases, a service mesh and monitoring can be switched on as options.

## Runtime

Each service is a Kubernetes Deployment with one ServiceAccount and one ClusterIP Service (`frontend` also has a LoadBalancer), all in one namespace [microservices-demo:kubernetes-manifests/frontend.yaml#L16-L141]. Containers run as non-root with a read-only filesystem ([security](security.md)).

| Workload | CPU request / limit | Memory request / limit |
|---|---|---|
| adservice | 200m / 300m | 180Mi / 300Mi [microservices-demo:kubernetes-manifests/adservice.yaml#L54-L58] |
| cartservice | 200m / 300m | 64Mi / 128Mi [microservices-demo:kubernetes-manifests/cartservice.yaml#L54-L58] |
| redis-cart | 70m / 125m | 200Mi / 256Mi [microservices-demo:kubernetes-manifests/cartservice.yaml#L133-L138] |
| loadgenerator | 300m / 500m | 256Mi / 512Mi [microservices-demo:kubernetes-manifests/loadgenerator.yaml#L90-L94] |
| others | 100m / 200m | 64Mi / 128Mi [microservices-demo:kubernetes-manifests/checkoutservice.yaml#L71-L75] |

## Deployment inventory

The T0 defines no environments. These are inferred from CI and docs.

| Component | Environment | Cluster / namespace | Deployed by |
|---|---|---|---|
| all services | Local | minikube, kind or Docker Desktop | `skaffold run` [microservices-demo:docs/development-guide.md#L85-L114] |
| all services | PR preview | `prs-gke-cluster` (us-central1, project `online-boutique-ci`) / `pr<N>` | Deploy Staging - Pull Request workflow [microservices-demo:.github/workflows/deploy-pr.yaml#L103-L120] |
| all services | CI main | `prs-gke-cluster` (inferred) | Continuous Integration - Main workflow [microservices-demo:.github/workflows/ci-main.yaml#L98-L121] |
| all except loadgenerator | Production | `online-boutique-release` (us-central1-c, project `online-boutique-ci`), namespace not stated | manual `kubectl apply -f release/kubernetes-manifests.yaml` [microservices-demo:docs/releasing/README.md#L77-L95] |
| shoppingassistantservice | – | not deployed in any environment in the sources | – |

## Deployment options

The same app can be installed four ways [microservices-demo:README.md#L45-L136]:

| Way | Where | Notes |
|---|---|---|
| Plain manifests | `kubernetes-manifests/` (dev, untagged images), `release/kubernetes-manifests.yaml` (tagged) | Quickstart uses the release file [microservices-demo:README.md#L81-L85] |
| Kustomize | `kustomize/base` + components | `kubectl apply -k .` [microservices-demo:kustomize/README.md#L15-L33] |
| Helm | `helm-chart/` | Flags for network policies, sidecars, authorization policies, OTel collector, all off by default [microservices-demo:helm-chart/values.yaml#L24-L60] |
| Terraform | `terraform/` | Creates the cluster, then applies Kustomize [microservices-demo:terraform/main.tf#L40-L100] |

**Kustomize components (opt-in variants).** Combine them in `kustomize/kustomization.yaml` [microservices-demo:kustomize/README.md#L68-L124]:

| Component | Effect |
|---|---|
| `alloydb` | Cart in AlloyDB |
| `spanner` | Cart in Spanner |
| `memorystore` | Cart in Memorystore Redis |
| `google-cloud-operations` | Turn on tracing, metrics and profiler; add an OpenTelemetry collector |
| `network-policies` | Deny all traffic, then allow per app |
| `service-mesh-istio` | Istio Gateway and route instead of the public LoadBalancer |
| `non-public-frontend` | Remove the public LoadBalancer |
| `shopping-assistant` | Add the Gemini assistant and an AlloyDB catalogue |
| `cymbal-branding` | "Cymbal Shops" branding |
| `custom-base-url` | Serve under `/online-boutique` |
| `single-shared-session` | One shared session for all visitors |
| `without-loadgenerator` | Remove the load generator |
| `container-images-registry`, `container-images-tag`, `container-images-tag-suffix` | Change image registry or tag |

Sources: the `README.md` in each `kustomize/components/<name>/` folder, e.g. [microservices-demo:kustomize/components/non-public-frontend/README.md]. `service-mesh-istio` and `non-public-frontend` can't be combined; both delete `frontend-external` [microservices-demo:kustomize/components/service-mesh-istio/README.md#L179].

### Deploying with the Istio component

1. Create a GKE Autopilot cluster and get credentials [microservices-demo:kustomize/components/service-mesh-istio/README.md#L23-L40].
2. Install Istio, either as Cloud Service Mesh (enable `mesh.googleapis.com`, register the cluster to the fleet, automatic management) or with `istioctl install --set profile=minimal` [microservices-demo:kustomize/components/service-mesh-istio/README.md#L44-L156].
3. Label the namespace for sidecar injection: `kubectl label namespace default istio-injection=enabled` [microservices-demo:kustomize/components/service-mesh-istio/README.md#L77-L82], [microservices-demo:kustomize/components/service-mesh-istio/README.md#L143].
4. `cd kustomize/ && kustomize edit add component components/service-mesh-istio && kubectl apply -k .` [microservices-demo:kustomize/components/service-mesh-istio/README.md#L162-L185].
5. Get the gateway address: `kubectl get gateway istio-gateway -o jsonpath='{.status.addresses[*].value}'` [microservices-demo:kustomize/components/service-mesh-istio/README.md#L274-L285].

With istioctl on GKE, the firewall must allow port 15017 to the nodes for the sidecar injector webhook [microservices-demo:kustomize/components/service-mesh-istio/README.md#L145-L156].

## Infrastructure as code

- `terraform/`:
  - enables the container, monitoring, trace and profiler APIs;
  - creates GKE Autopilot cluster `online-boutique` in `us-central1`;
  - runs `kubectl apply -k ../kustomize/`;
  - waits for pods.

  [microservices-demo:terraform/main.tf#L16-L100], [microservices-demo:terraform/variables.tf#L20-L41]
- With `memorystore = true` it also creates `redis-cart` in Memorystore and patches the Kustomize component with its address [microservices-demo:terraform/memorystore.tf#L16-L42].
- No remote state backend is configured in the files read.
- `.github/terraform/`: infrastructure for CI (not read in detail).

## Networking

| Entry | Port | Source |
|---|---|---|
| `frontend-external` LoadBalancer | 80 → 8080 | [microservices-demo:kubernetes-manifests/frontend.yaml#L124-L136] |
| `istio-gateway` (Istio option) | 80 | [microservices-demo:kustomize/components/service-mesh-istio/frontend-gateway.yaml#L15-L27] |
| Production GKE Ingress, static IP `online-boutique-ip`, host cymbal-shops.retail.cymbal.dev | 80/443 | [microservices-demo:.github/release-cluster/README.md#L1-L20] |

Internal ports: see [shop gRPC API](apis/shop-grpc.md#addresses-default-manifests). With Istio, egress to `*.googleapis.com` and the metadata server is allowed by ServiceEntries [microservices-demo:istio-manifests/allow-egress-googleapis.yaml#L16-L36].

## Managed services

All optional: Memorystore, Spanner, AlloyDB ([cart store](data/cart-store.md)), Cloud Trace, Cloud Profiler, Cloud Monitoring ([operations](operations.md)), Secret Manager, the Gemini API, Artifact Registry.

## Diagram

```mermaid
flowchart TB
  user([Internet]) --> lb[frontend-external LoadBalancer\nor Istio gateway / GKE Ingress]
  subgraph cluster[GKE cluster, one namespace]
    lb --> fe[frontend]
    fe --> svcs[9 gRPC services]
    svcs --> redis[(redis-cart)]
    lg[loadgenerator] --> fe
  end
  svcs -.optional.-> managed[(Memorystore / Spanner / AlloyDB)]
  svcs -.optional.-> ops[Cloud Operations]
```
