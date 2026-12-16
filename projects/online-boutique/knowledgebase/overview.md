---
title: Overview
summary: "What Online Boutique is: a demo web shop of 12 microservices on Kubernetes, who it is for, what it does and what it is built with."
sources: [microservices-demo]
updated: 2026-12-14
---

# Overview

Online Boutique is a sample online shop. Visitors can browse products, put them in a cart and place an order, without creating an account [microservices-demo:README.md#L6-L7], [microservices-demo:README.md#L27]. It is not a real business: payment, shipping and email are simulated. Google maintains it to show how a modern application runs on Kubernetes and Google Cloud, and to give people new to Kubernetes something realistic to deploy [microservices-demo:docs/purpose.md#L3-L10].

## Purpose

- Demonstrate Google Kubernetes Engine (GKE), Anthos and Google Cloud Operations, plus the tools commonly used with them [microservices-demo:docs/purpose.md#L3-L8].
- Stay accessible and useful to people new to Kubernetes [microservices-demo:docs/purpose.md#L10].
- Work on any Kubernetes cluster, not only Google Cloud [microservices-demo:README.md#L9]. The default setup must always be deployable on a free local *kind* cluster [microservices-demo:docs/product-requirements.md#L13-L21].

Work that doesn't fit this purpose is meant to live in a fork [microservices-demo:docs/purpose.md#L12-L15].

## Users and consumers

| Who | How they use it |
|---|---|
| Shoppers (simulated) | Use the web shop in a browser [microservices-demo:README.md#L6-L7] |
| Developers learning Kubernetes | Deploy it with the quickstart, Kustomize, Helm or Terraform [microservices-demo:README.md#L45-L136] |
| Presenters of live demos and tutorials | Walk through the main shopping journey [microservices-demo:docs/product-requirements.md#L23-L31] |
| The load generator | Sends simulated shopper traffic so dashboards and traces have data [microservices-demo:README.md#L37] |

## Capabilities

- Browse a catalogue of 9 products and search it by name or description [microservices-demo:src/productcatalogservice/products.json], [microservices-demo:src/productcatalogservice/product_catalog.go#L60-L66].
- Show prices in six currencies: USD, EUR, CAD, JPY, GBP, TRY [microservices-demo:src/frontend/main.go#L49-L56].
- Keep a shopping cart per visitor [microservices-demo:protos/demo.proto#L23-L27].
- Check out: shipping quote, card payment, shipment and confirmation email, all simulated [microservices-demo:src/checkoutservice/main.go#L230-L280].
- Recommend up to 5 other products [microservices-demo:src/recommendationservice/recommendation_server.py#L70-L86].
- Show text ads related to the page [microservices-demo:src/adservice/src/main/java/hipstershop/AdService.java#L94-L118].
- Optional: an AI shopping assistant that suggests products from a photo of a room, using Gemini [microservices-demo:kustomize/components/shopping-assistant/README.md], [microservices-demo:src/shoppingassistantservice/shoppingassistantservice.py#L62-L102].

## How it works, in plain terms

The main journey, as used in demos [microservices-demo:docs/product-requirements.md#L27-L31]:

1. A visitor opens the shop. They get an anonymous session automatically; there is no sign-up or login [microservices-demo:src/frontend/middleware.go#L85-L111].
2. They pick a product and add it to the cart.
3. The checkout form comes pre-filled with placeholder details, such as a shipping address.
4. They place the order. The shop totals the items and a flat shipping fee, "charges" the card, "ships" the order, empties the cart and "sends" a confirmation email [microservices-demo:src/checkoutservice/main.go#L230-L280].

**Business rules visible in the code:**
- Only Visa and MasterCard are accepted. Invalid or expired cards are refused [microservices-demo:src/paymentservice/charge.js#L61-L80].
- Shipping costs $8.99 for any non-empty order, whatever the size or address [microservices-demo:src/shippingservice/quote.go#L34-L39].
- A failed confirmation email doesn't fail the order [microservices-demo:src/checkoutservice/main.go#L273-L277].
- Prices are converted between currencies through the euro, using fixed exchange rates shipped with the app [microservices-demo:src/currencyservice/server.js#L105-L169].
- No real money moves and no email is sent: payment returns a made-up transaction id [microservices-demo:src/paymentservice/charge.js#L85], and email runs in "dummy mode" only [microservices-demo:src/emailservice/email_server.py#L118-L124].

## Tech stack

| Layer | Technology | Where |
|---|---|---|
| Web front end | Go, server-rendered HTML templates | [frontend](components/frontend.md) |
| Services | Go, C# (.NET 10), Node.js, Python, Java 21 | [architecture](architecture.md#components) |
| Service-to-service calls | gRPC with Protocol Buffers | [microservices-demo:protos/demo.proto] |
| Cart storage | Redis by default; Spanner, AlloyDB or Memorystore as options | [cart store](data/cart-store.md) |
| AI assistant (optional) | Python, Flask, LangChain, Gemini, AlloyDB vector search | [shoppingassistantservice](components/shoppingassistantservice.md) |
| Containers | Docker multi-stage builds, distroless and alpine images | [build and deploy](build-and-deploy.md) |
| Runtime | Kubernetes (GKE Autopilot in Google's setups) | [infrastructure](infrastructure.md) |
| Deployment | Kubernetes manifests, Kustomize, Helm, Skaffold, Terraform | [build and deploy](build-and-deploy.md) |
| Service mesh (optional) | Istio / Cloud Service Mesh | [infrastructure](infrastructure.md#deployment-options) |
| Observability (optional) | OpenTelemetry, Cloud Trace, Cloud Profiler | [operations](operations.md) |
| CI/CD | GitHub Actions, Cloud Build | [build and deploy](build-and-deploy.md) |

## System context

```mermaid
flowchart LR
  shopper([Shopper's browser]) -->|HTTP| shop[Online Boutique]
  loadgen([Load generator]) -->|simulated HTTP traffic| shop
  shop -->|optional: cart data| gcpdb[(Spanner / AlloyDB / Memorystore)]
  shop -->|optional: AI assistant| gemini[Gemini API]
  shop -->|optional: traces, profiles| ops[Google Cloud Operations]
```

Sources: [microservices-demo:README.md#L9], [microservices-demo:kustomize/README.md#L70-L90].

## Environments

The T0 defines no environments. These are inferred from CI and docs:

| Environment | Where | Source |
|---|---|---|
| Local | minikube, kind or Docker Desktop, deployed with `skaffold run` | [microservices-demo:docs/development-guide.md#L85-L120] |
| PR preview | GKE cluster `prs-gke-cluster`, namespace `pr<N>`, project `online-boutique-ci` (inferred) | [microservices-demo:.github/workflows/deploy-pr.yaml#L103-L120] |
| CI (main) | The same CI cluster, on every push to `main` or `release/*` (inferred) | [microservices-demo:.github/workflows/ci-main.yaml#L15-L32] |
| Production | GKE cluster `online-boutique-release`, at cymbal-shops.retail.cymbal.dev | [microservices-demo:docs/releasing/README.md#L73-L97] |

See [infrastructure](infrastructure.md) for details.
