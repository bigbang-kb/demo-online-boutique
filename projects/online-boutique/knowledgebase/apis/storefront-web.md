---
title: Storefront web API
summary: "The public HTTP surface served by the frontend: page routes, form posts (cart, checkout, currency), the assistant proxy and the health check."
sources: [microservices-demo]
updated: 2026-12-14
---

# Storefront web API

This is what the outside world can reach: the shop's web pages and the forms behind its buttons. It is a website, not a JSON API; most responses are HTML pages [microservices-demo:src/frontend/main.go#L149-L163].

## Overview

- **Style:** HTTP, server-rendered HTML with form posts; JSON only on `/bot` and `/product-meta/{ids}`.
- **Base path:** `/` by default, or `BASE_URL` (e.g. `/online-boutique` with the custom-base-url component) [microservices-demo:src/frontend/main.go#L111], [microservices-demo:kustomize/components/custom-base-url/README.md].
- **Auth:** none. A `shop_session-id` cookie identifies the visitor anonymously [microservices-demo:src/frontend/middleware.go#L85-L111].
- **Served by:** [frontend](../components/frontend.md).

## Operations

| Method | Path | Purpose | Calls |
|---|---|---|---|
| GET, HEAD | `/` | Home: product list | productcatalog, currency, cart, ad [microservices-demo:src/frontend/handlers.go#L59-L116] |
| GET, HEAD | `/product/{id}` | Product page | productcatalog, currency, cart, recommendation, ad [microservices-demo:src/frontend/handlers.go#L144-L209] |
| GET, HEAD | `/cart` | View cart | cart, recommendation, shipping, productcatalog, currency [microservices-demo:src/frontend/handlers.go#L251-L290] |
| POST | `/cart` | Add item (`product_id`, `quantity`) | productcatalog, cart [microservices-demo:src/frontend/handlers.go#L211-L237] |
| POST | `/cart/empty` | Empty cart | cart [microservices-demo:src/frontend/handlers.go#L239-L243] |
| POST | `/cart/checkout` | Place order (form fields below) | checkout, recommendation, currency [microservices-demo:src/frontend/handlers.go#L320-L401] |
| POST | `/setCurrency` | Set `shop_currency` cookie, redirect back | – [microservices-demo:src/frontend/handlers.go#L499-L523] |
| GET | `/logout` | Clear cookies | – [microservices-demo:src/frontend/handlers.go#L418] |
| GET | `/assistant` | Assistant page | currency |
| POST | `/bot` | Proxy JSON to shoppingassistantservice | shoppingassistant [microservices-demo:src/frontend/handlers.go#L451-L497] |
| GET | `/product-meta/{ids}` | Product data | productcatalog [microservices-demo:src/frontend/handlers.go#L430] |
| GET | `/_healthz` | Returns `ok` | – |
| GET | `/robots.txt` | Disallow all | – |
| GET | `/static/*` | CSS, images | – |

Routes: [microservices-demo:src/frontend/main.go#L150-L163].

## Gateway exposure

| Setup | Public entry |
|---|---|
| Default | Service `frontend-external`, LoadBalancer, port 80 → 8080 [microservices-demo:kubernetes-manifests/frontend.yaml#L124-L136] |
| Istio component | Gateway API `istio-gateway` on port 80, HTTPRoute `/` → `frontend:80`; `frontend-external` removed [microservices-demo:kustomize/components/service-mesh-istio/frontend-gateway.yaml#L15-L42], [microservices-demo:kustomize/components/service-mesh-istio/kustomization.yaml#L21-L28] |
| non-public-frontend component | No public entry |
| Production | GKE Ingress with static IP `online-boutique-ip`, managed certificate, Cloud Armor [microservices-demo:.github/release-cluster/README.md#L7-L62] |

## Access

Anyone who can reach the entry point can use every route. There are no accounts, roles or API keys. See [security](../security.md).

## Main models

Checkout form fields: `email`, `street_address`, `zip_code`, `city`, `state`, `country`, `credit_card_number`, `credit_card_expiration_month`, `credit_card_expiration_year`, `credit_card_cvv` [microservices-demo:src/frontend/handlers.go#L324-L335]. Invalid input returns HTTP 422 [microservices-demo:src/frontend/handlers.go#L349-L351].

Currency codes accepted: USD, EUR, CAD, JPY, GBP, TRY [microservices-demo:src/frontend/main.go#L49-L56].

## Consumers

Browsers and the [loadgenerator](../components/loadgenerator.md) [microservices-demo:src/loadgenerator/locustfile.py#L34-L75].

## Differences between spec and implementation

There is no written spec. Routes are taken from code.
