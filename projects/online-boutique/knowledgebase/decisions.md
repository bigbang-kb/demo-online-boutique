---
title: Decisions
summary: "No ADRs in the repo; the recorded decisions that shape it are the project purpose, the three product requirements and the opt-in Kustomize component model."
sources: [microservices-demo]
updated: 2026-12-14
---

# Decisions

The repo has no architecture decision records (ADRs). It does record a few decisions that shape every change, in its purpose and product-requirements documents.

| Decision | Status | Date | In one line | Link |
|---|---|---|---|---|
| Purpose | accepted | not stated | Demonstrate GKE, Anthos and Cloud Operations, accessible to new Kubernetes users | [microservices-demo:docs/purpose.md#L1-L10] |
| Golden user journey | accepted | not stated | The default config must deploy on a *kind* cluster | [microservices-demo:docs/product-requirements.md#L13-L21] |
| Simple demos | accepted | not stated | Don't complicate browse → cart → checkout | [microservices-demo:docs/product-requirements.md#L23-L31] |
| Simple quickstart | accepted | not stated | No extra steps or tools in the GKE quickstart | [microservices-demo:docs/product-requirements.md#L33-L39] |
| Extensions as Kustomize components | accepted | not stated | New features are opt-in components | [microservices-demo:docs/product-requirements.md#L9-L11], [microservices-demo:kustomize/README.md#L1-L3] |

**Why it matters.** These rules explain why the default deployment has no managed databases, no service mesh and no observability backend. They are all opt-in components, so the default stays free and cloud-agnostic [microservices-demo:docs/product-requirements.md#L21]. They also explain why payment, shipping and email stay mocks.
