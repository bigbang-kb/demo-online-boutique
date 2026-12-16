---
title: Online Boutique
summary: "Start here: what Online Boutique is (a 12-service demo web shop on Kubernetes) and a map of every page in this knowledge base."
sources: [microservices-demo]
updated: 2026-12-14
---

# Online Boutique

Online Boutique is a demo online shop: visitors browse products, fill a cart and check out, with payment, shipping and email simulated. Google maintains it to show how an application built from many small services runs on Kubernetes and Google Cloud. It is built from 12 microservices in Go, C#, Node.js, Python and Java that talk over gRPC [T0:project.description], [microservices-demo:README.md#L6-L18].

## Start here

- [Overview](overview.md): what it does and for whom, in plain terms.
- [Architecture](architecture.md): the services, how they call each other, the checkout flow.
- [Development](development.md): run it yourself.

## Map

**Understand**

| Page | Summary |
|---|---|
| [Overview](overview.md) | Purpose, users, capabilities, business rules, tech stack |
| [Architecture](architecture.md) | Components, gRPC call graph, checkout and browse flows |
| [Glossary](glossary.md) | Project names and technical terms explained |

**Components**

| Page | Summary |
|---|---|
| [frontend](components/frontend.md) | Go web server; the only public entry point |
| [checkoutservice](components/checkoutservice.md) | Places orders by orchestrating six services |
| [cartservice](components/cartservice.md) | Stores carts in Redis, Spanner or AlloyDB |
| [productcatalogservice](components/productcatalogservice.md) | The 9 products: list, get, search |
| [currencyservice](components/currencyservice.md) | Currency conversion via EUR |
| [paymentservice](components/paymentservice.md) | Mock card charge (VISA/MasterCard) |
| [shippingservice](components/shippingservice.md) | Mock shipping: flat $8.99, tracking id |
| [emailservice](components/emailservice.md) | Mock order confirmation (logs only) |
| [recommendationservice](components/recommendationservice.md) | Up to 5 random other products |
| [adservice](components/adservice.md) | Text ads by category |
| [shoppingassistantservice](components/shoppingassistantservice.md) | Optional Gemini room-photo assistant |
| [loadgenerator](components/loadgenerator.md) | Simulated shoppers; not part of the product |

**APIs**

| Page | Summary |
|---|---|
| [Shop gRPC API](apis/shop-grpc.md) | Internal contract `protos/demo.proto`: 9 services |
| [Storefront web API](apis/storefront-web.md) | Public HTTP routes of the frontend |

**Data**

| Page | Summary |
|---|---|
| [Cart store](data/cart-store.md) | Redis by default; Spanner, AlloyDB, Memorystore options |

**Build and run**

| Page | Summary |
|---|---|
| [Build and deploy](build-and-deploy.md) | GitHub Actions, PR previews, releases, registry |
| [Infrastructure](infrastructure.md) | GKE, deployment inventory, 15 Kustomize options, Istio setup, Terraform |
| [Security](security.md) | No auth, exposure, hardening, risks noticed |
| [Operations](operations.md) | Logs, tracing, health checks, demo fault switches |
| [Development](development.md) | Local setup, tests, contribution rules |
| [Platforms](platforms.md) | External platforms used (no shared sources) |

**Reference**

| Page | Summary |
|---|---|
| [Changelog](changelog.md) | What changed, run by run |
| [Decisions](decisions.md) | Purpose and product requirements (no ADRs) |
| [Sources](sources.md) | What was read, at which revision |
| [Open questions](open-questions.md) | 18 gaps and contradictions found |

## Project facts

- Repository: https://github.com/GoogleCloudPlatform/microservices-demo [T0:sources.project.microservices-demo]
- Code owners: `@GoogleCloudPlatform/devrel-flagship-app-maintainers` [microservices-demo:.github/CODEOWNERS]
- License: Apache-2.0 [microservices-demo:LICENSE]
- Current release: v0.10.7 [microservices-demo:helm-chart/Chart.yaml#L38]

---

Generated 2026-12-14 by bigbang at standard depth from 1 source. Kept up to date by `/gravity`; see the [changelog](changelog.md).
