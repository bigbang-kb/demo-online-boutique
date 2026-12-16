---
title: Sources
summary: "The one source read: the microservices-demo GitHub repo at commit d2e4dbd, 78 of 364 files, at standard depth."
sources: [microservices-demo]
updated: 2026-12-14
---

# Sources

Everything in this knowledge base comes from one source: the public GitHub repository of the project [T0:sources.project.microservices-demo].

| Id | Section | From | Revision | Status | Files read |
|---|---|---|---|---|---|
| microservices-demo | project | https://github.com/GoogleCloudPlatform/microservices-demo.git | `d2e4dbdd50def1eb3afd8a73e0900628fd95fa53` (2026-12-11, branch `main`) | read | 78 of 364 |

**What was read (standard depth):**
- README and all of `docs/`;
- `protos/`;
- every service's entry point, build file and Dockerfile;
- the main handlers;
- `kubernetes-manifests/`;
- the Kustomize READMEs and selected components;
- `helm-chart/values.yaml` and `Chart.yaml`;
- `terraform/`;
- `skaffold.yaml` and `cloudbuild.yaml`;
- all 9 GitHub workflows;
- `.github/release-cluster/README.md` and CODEOWNERS.

**Not read in detail:**
- HTML templates and static assets;
- generated gRPC code;
- Helm templates other than `cartservice.yaml`;
- `kustomize/tests/`;
- `.github/terraform/`;
- `.deploystack/`;
- test files;
- lock files (except to check a version).

No sources were skipped or failed.
