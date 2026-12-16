---
title: Build and deploy
summary: "GitHub Actions CI (unit tests, per-PR preview deploys on GKE, manifest validation), Skaffold builds, the manual release workflow, image registry and how a release reaches production."
sources: [microservices-demo]
updated: 2026-12-14
---

# Build and deploy

Every change is tested automatically on GitHub. Each pull request gets its own temporary copy of the shop on a Google Cloud cluster, with its address posted on the pull request. Releases are made by hand with a workflow that builds all images, tags the version and opens a release pull request. A person then deploys the release to the production cluster [microservices-demo:docs/releasing/README.md#L27-L97].

## Pipelines

| Pipeline | Trigger | Stages | Outputs |
|---|---|---|---|
| Continuous Integration - Pull Request | PR to main | Go tests (shippingservice, productcatalogservice, frontend/validator), `dotnet test` cartservice, save PR number | test results [microservices-demo:.github/workflows/ci-pr.yaml#L15-L72] |
| Deploy Staging - Pull Request | CI-PR succeeded | Skaffold build and deploy to `prs-gke-cluster`, namespace `pr<N>`, with network policies; comment the external IP on the PR | preview environment [microservices-demo:.github/workflows/deploy-pr.yaml#L15-L174] |
| Continuous Integration - Main/Release | push to `main` or `release/*` (not docs, kustomize, terraform or helm-only changes) | the same tests, then deploy to the CI cluster | images in `us-docker.pkg.dev/online-boutique-ci/<ref>` [microservices-demo:.github/workflows/ci-main.yaml#L15-L121] |
| Clean up deployment | hourly cron, manual | delete `pr<N>` namespaces of closed PRs | – [microservices-demo:.github/workflows/cleanup.yaml#L15-L66] |
| helm-chart-ci | push or PR touching the chart | `helm lint --strict`, `helm template` with several value sets | – [microservices-demo:.github/workflows/helm-chart-ci.yaml#L15-L97] |
| kustomize-build-ci | push or PR | `kubectl kustomize .` | – [microservices-demo:.github/workflows/kustomize-build-ci.yaml#L15-L35] |
| kubevious-manifests-ci | push or PR | manifest validation | – [microservices-demo:.github/workflows/kubevious-manifests-ci.yaml] |
| terraform-validate-ci | push or PR | `terraform init -backend=false`, `terraform validate` | – [microservices-demo:.github/workflows/terraform-validate-ci.yaml#L28-L37] |
| Manual Release Builder | manual, input `version` | build and push images, regenerate manifests, package Helm chart, branch `release/vX.Y.Z`, tag, PR | release artifacts [microservices-demo:.github/workflows/make-release.yaml#L15-L30], [microservices-demo:docs/releasing/README.md#L38-L43] |
| Cloud Build | manual | `skaffold run --default-repo=gcr.io/$PROJECT_ID` | – [microservices-demo:cloudbuild.yaml#L30-L36] |

```mermaid
flowchart LR
  pr[Pull request] --> cipr[CI - PR tests]
  cipr --> deploypr[Deploy PR preview\nprs-gke-cluster / prN]
  merge[Merge to main] --> cimain[CI - main\ntests + deploy]
  manual[Manual Release Builder] --> rel[images + manifests + Helm chart\nrelease/vX.Y.Z + tag]
  rel --> prod[kubectl apply to\nonline-boutique-release]
  closed[PR closed] -.-> cleanup[hourly cleanup]
```

## Artifacts

| Artifact | Kind | Produced by | Published to |
|---|---|---|---|
| 11 service images plus `loadgenerator` | container images | Skaffold, release workflow | `us-central1-docker.pkg.dev/online-boutique-ci/microservices-demo/<service>:vX.Y.Z` [microservices-demo:release/kubernetes-manifests.yaml#L52] |
| `shoppingassistantservice` | container image | Skaffold | not in the release manifests [microservices-demo:skaffold.yaml#L32-L33] |
| `release/kubernetes-manifests.yaml`, `release/istio-manifests.yaml` | manifests | release workflow | git, on the release branch |
| Helm chart `onlineboutique` 0.10.7 | chart | release workflow | not stated where [microservices-demo:helm-chart/Chart.yaml#L16-L38] |

## Registries

- Release images: `us-central1-docker.pkg.dev/online-boutique-ci/microservices-demo` [microservices-demo:helm-chart/values.yaml#L19-L22].
- CI and PR images: `us-docker.pkg.dev/$PROJECT_ID/...`, with project `online-boutique-ci` [microservices-demo:.github/workflows/ci-main.yaml#L112-L114], [microservices-demo:.github/workflows/deploy-pr.yaml#L116-L118].

## Environments and promotion

1. **Local:** `skaffold run` or `skaffold dev` [microservices-demo:docs/development-guide.md#L112-L114].
2. **PR preview:** automatic per PR [microservices-demo:.github/workflows/deploy-pr.yaml#L103-L120].
3. **CI main:** automatic on merge (inferred: also deploys to `prs-gke-cluster`) [microservices-demo:.github/workflows/ci-main.yaml#L98-L121].
4. **Production:** manual. After the release PR is merged and release notes are published, someone with access runs `kubectl apply -f ./release/kubernetes-manifests.yaml` on `online-boutique-release` [microservices-demo:docs/releasing/README.md#L73-L97].

See [infrastructure](infrastructure.md#deployment-inventory).

## Skaffold

Two configs, `app` and `loadgenerator`, each building its images from `src/<service>` [microservices-demo:skaffold.yaml#L16-L49], [microservices-demo:skaffold.yaml#L97-L107]. Profiles: `gcb` (build on Cloud Build), `debug`, `network-policies` [microservices-demo:skaffold.yaml#L69-L96].

## Required secrets and variables

| Name | Where | Purpose |
|---|---|---|
| `RELEASE_GCP_CREDENTIALS_JSON` or `GCP_CREDENTIALS_JSON` | GitHub secrets | Google Cloud access for releases [microservices-demo:.github/workflows/make-release.yaml#L68] |
| `PROJECT_ID`, `PR_CLUSTER`, `REGION` | workflow env | `online-boutique-ci`, `prs-gke-cluster`, `us-central1` [microservices-demo:.github/workflows/ci-main.yaml#L114-L116] |

How the PR and main workflows authenticate to Google Cloud wasn't determined (standard depth).

## Release and versioning

- Semantic versions `vX.Y.Z` [microservices-demo:docs/releasing/README.md#L7].
- The chart and app version are currently 0.10.7 [microservices-demo:helm-chart/Chart.yaml#L32-L38].
- After a release, the major tag `v0` is moved to it [microservices-demo:docs/releasing/README.md#L99-L111]. The quickstart clones `--branch v0` [microservices-demo:README.md#L54].
- Don't delete release branches or tags [microservices-demo:docs/releasing/README.md#L61].
- Dependency updates come from Renovate [microservices-demo:.github/renovate.json5].
