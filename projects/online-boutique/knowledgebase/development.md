---
title: Development
summary: "How to build and run Online Boutique locally or on GKE with Skaffold, run the tests, and the repo's rules for changes and for adding a new microservice."
sources: [microservices-demo]
updated: 2026-12-14
---

# Development

Developers work on the shop by running the whole set of services in a Kubernetes cluster, either on their own machine or in Google Cloud. One tool, Skaffold, builds all the containers and deploys them. The repo has clear rules: keep the default setup simple, and add new features as opt-in options [microservices-demo:docs/development-guide.md#L1-L3], [microservices-demo:docs/product-requirements.md#L3-L11].

## Prerequisites

- Docker, kubectl, Skaffold 2.0.2 or later [microservices-demo:docs/development-guide.md#L5-L9].
- For GKE: a Google Cloud project with Artifact Registry [microservices-demo:docs/development-guide.md#L15], [microservices-demo:docs/development-guide.md#L40-L55].
- For a local cluster: minikube (4 CPUs, 4 GiB, 32 GB disk), Docker Desktop (3 CPUs, 6 GiB) or kind [microservices-demo:docs/development-guide.md#L87-L108].

## Getting started

**Local cluster** [microservices-demo:docs/development-guide.md#L85-L120]:

```sh
git clone https://github.com/GoogleCloudPlatform/microservices-demo
cd microservices-demo
kind create cluster            # or minikube start --cpus=4 --memory 4096 --disk-size 32g
skaffold run                   # first run ~20 min; use `skaffold dev` to rebuild on change
kubectl port-forward deployment/frontend 8080:8080
# open http://localhost:8080
```

**GKE** [microservices-demo:docs/development-guide.md#L19-L83]:

```sh
gcloud container clusters create-auto online-boutique --region=us-central1
skaffold run --default-repo=us-docker.pkg.dev/PROJECT_ID/microservices-demo
kubectl get service frontend-external
```

If Cloud Shell runs out of disk, build on Cloud Build with `skaffold run -p gcb ...` [microservices-demo:docs/development-guide.md#L72-L76].

**Clean up:** `skaffold delete` [microservices-demo:docs/development-guide.md#L128-L131].

## Running tests

| Component | Command | In CI |
|---|---|---|
| shippingservice, productcatalogservice, frontend/validator | `go test` in the folder | yes [microservices-demo:.github/workflows/ci-pr.yaml#L51-L59] |
| checkoutservice/money, frontend/money | `go test` in the folder | no (inferred: not in the CI list) |
| cartservice | `dotnet test src/cartservice/` | yes [microservices-demo:.github/workflows/ci-pr.yaml#L60-L63] |
| Manifests | `kubectl kustomize .`, `helm lint --strict`, `terraform validate` | yes ([build and deploy](build-and-deploy.md#pipelines)) |
| End-to-end | a PR preview deployment | yes [microservices-demo:.github/workflows/deploy-pr.yaml] |

The Node, Python and Java services have no tests in CI.

## Conventions

**Product rules for every change** [microservices-demo:docs/product-requirements.md#L3-L39]:
1. A user outside Google must be able to deploy the default configuration on a *kind* cluster.
2. Don't complicate the main demo journey: browse, add to cart, pre-filled checkout, order.
3. Don't add steps or tools to the GKE quickstart.
4. New features go into opt-in Kustomize components.

**Scope:** changes must fit the project's purpose, or belong in a fork [microservices-demo:docs/purpose.md#L12-L15].

**Adding a microservice** [microservices-demo:docs/adding-new-microservice.md#L5-L61]:
1. Create `src/<name>/`.
2. Add the code.
3. Add a Dockerfile.
4. Add manifests as a new Kustomize component.
5. Add the component to `kustomize/kustomization.yaml`.
6. Add the service to `skaffold.yaml`.
7. Add it to the Helm chart.
8. Update the docs.

**Contributing:** see `.github/CONTRIBUTING.md` and the pull request template [microservices-demo:.github/CONTRIBUTING.md], [microservices-demo:.github/pull_request_template.md]. License headers are checked [microservices-demo:.github/header-checker-lint.yml]. Code style is in `.editorconfig` [microservices-demo:.editorconfig].

**Regenerating gRPC code:** run `genproto.sh` in the service folder after changing `protos/demo.proto` [microservices-demo:src/checkoutservice/genproto.sh].

## Useful scripts

| Script | Purpose |
|---|---|
| `docs/releasing/make-release.sh` | Manual release [microservices-demo:docs/releasing/README.md#L45-L55] |
| `docs/releasing/make-docker-images.sh`, `make-helm-chart.sh`, `make-release-artifacts.sh` | Release steps |
| `kustomize/components/shopping-assistant/scripts/*.sh` | Set up AlloyDB for the assistant |
