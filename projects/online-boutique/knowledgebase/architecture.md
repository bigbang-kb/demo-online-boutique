---
title: Architecture
summary: "12 services in 5 languages that talk gRPC behind one public Go web front end; covers the call graph, the checkout and browse flows, and how it is deployed."
sources: [microservices-demo]
updated: 2026-12-14
---

# Architecture

Online Boutique is split into small, separate programs ("microservices"), each doing one job: the cart, payments, currency conversion and so on. Only the web front end is reachable by visitors. It asks the other services for what it needs, and they answer over gRPC, a fast, typed way for programs to call each other [microservices-demo:README.md#L15-L23]. Each service runs in its own container on Kubernetes.

## Components

| Component | Role (inferred) | Exposure | Language | Responsibility | Page |
|---|---|---|---|---|---|
| frontend | frontend | external | Go | Serves the website; calls every other service | [frontend](components/frontend.md) |
| checkoutservice | service | internal | Go | Places an order: totals, payment, shipping, email | [checkoutservice](components/checkoutservice.md) |
| cartservice | service | internal | C# | Stores each visitor's cart | [cartservice](components/cartservice.md) |
| productcatalogservice | service | internal | Go | Lists, gets and searches products | [productcatalogservice](components/productcatalogservice.md) |
| currencyservice | service | internal | Node.js | Converts money between currencies | [currencyservice](components/currencyservice.md) |
| paymentservice | service | internal | Node.js | Validates and "charges" a card (mock) | [paymentservice](components/paymentservice.md) |
| shippingservice | service | internal | Go | Quotes shipping and "ships" orders (mock) | [shippingservice](components/shippingservice.md) |
| emailservice | service | internal | Python | "Sends" order confirmations (mock) | [emailservice](components/emailservice.md) |
| recommendationservice | service | internal | Python | Suggests other products | [recommendationservice](components/recommendationservice.md) |
| adservice | service | internal | Java | Serves text ads by category | [adservice](components/adservice.md) |
| shoppingassistantservice | service (optional) | internal | Python | AI assistant: room photo to product suggestions | [shoppingassistantservice](components/shoppingassistantservice.md) |
| loadgenerator | other: traffic generator | none | Python (Locust) | Simulates shoppers; not part of the product | [loadgenerator](components/loadgenerator.md) |

Roles and exposure are inferred from the Kubernetes Services: only `frontend-external` is a LoadBalancer, all others are ClusterIP [microservices-demo:kubernetes-manifests/frontend.yaml#L124-L136], [microservices-demo:kubernetes-manifests/checkoutservice.yaml#L78-L90]. The in-cluster Redis `redis-cart` holds cart data ([cart store](data/cart-store.md)) [microservices-demo:kubernetes-manifests/cartservice.yaml#L90-L156].

## Communication

- **Browser → frontend:** HTTP. Server-rendered pages plus a few form posts [microservices-demo:src/frontend/main.go#L149-L163]. See [storefront web API](apis/storefront-web.md).
- **Service to service:** gRPC, as defined in one shared contract, `protos/demo.proto`, package `hipstershop` [microservices-demo:protos/demo.proto#L17]. See [shop gRPC API](apis/shop-grpc.md).
- **Addresses** come from environment variables such as `CART_SERVICE_ADDR=cartservice:7070`, which name Kubernetes Services [microservices-demo:kubernetes-manifests/checkoutservice.yaml#L55-L68], [microservices-demo:kubernetes-manifests/frontend.yaml#L67-L84]. A service refuses to start if one is missing [microservices-demo:src/checkoutservice/main.go#L202-L208].
- **No encryption between services by default:** gRPC clients use insecure credentials [microservices-demo:src/checkoutservice/main.go#L210-L220]. Encryption needs the Istio option ([security](security.md)).
- **frontend → shoppingassistantservice** is plain HTTP POST, not gRPC [microservices-demo:src/frontend/handlers.go#L451-L497].
- No message queues or events. All calls are synchronous.

```mermaid
flowchart LR
  browser([Browser]) --> frontend
  loadgenerator -.->|HTTP| frontend
  frontend --> productcatalogservice
  frontend --> currencyservice
  frontend --> cartservice
  frontend --> recommendationservice
  frontend --> shippingservice
  frontend --> checkoutservice
  frontend --> adservice
  frontend -.->|HTTP, optional| shoppingassistantservice
  checkoutservice --> productcatalogservice
  checkoutservice --> cartservice
  checkoutservice --> currencyservice
  checkoutservice --> shippingservice
  checkoutservice --> paymentservice
  checkoutservice --> emailservice
  recommendationservice --> productcatalogservice
  cartservice --> redis[(redis-cart)]
```

Sources: [microservices-demo:src/frontend/main.go#L132-L147], [microservices-demo:src/checkoutservice/main.go#L111-L123], [microservices-demo:src/recommendationservice/recommendation_server.py#L131-L133].

## Main flows

### Place an order

1. The browser posts the checkout form to `/cart/checkout`. The frontend validates it (HTTP 422 if invalid) and calls `PlaceOrder`, using the session id as the user id [microservices-demo:src/frontend/handlers.go#L320-L370].
2. checkoutservice creates an order id and reads the cart [microservices-demo:src/checkoutservice/main.go#L233-L238], [microservices-demo:src/checkoutservice/main.go#L324-L330].
3. For each item it gets the product and converts its price to the user's currency [microservices-demo:src/checkoutservice/main.go#L339-L357].
4. It gets a shipping quote in USD and converts it [microservices-demo:src/checkoutservice/main.go#L298-L305].
5. It totals and charges the card. On failure the order stops [microservices-demo:src/checkoutservice/main.go#L243-L256].
6. It ships the order and gets a tracking id [microservices-demo:src/checkoutservice/main.go#L258-L261].
7. It empties the cart and sends the confirmation email. An email failure is only logged [microservices-demo:src/checkoutservice/main.go#L263-L277].

```mermaid
sequenceDiagram
  participant B as Browser
  participant F as frontend
  participant C as checkoutservice
  participant Cart as cartservice
  participant P as productcatalogservice
  participant Cur as currencyservice
  participant S as shippingservice
  participant Pay as paymentservice
  participant E as emailservice
  B->>F: 1. POST /cart/checkout
  F->>C: PlaceOrder
  C->>Cart: 2. GetCart
  C->>P: 3. GetProduct (per item)
  C->>Cur: 3. Convert (per item)
  C->>S: 4. GetQuote
  C->>Cur: 4. Convert shipping
  C->>Pay: 5. Charge
  C->>S: 6. ShipOrder
  C->>Cart: 7. EmptyCart
  C->>E: 7. SendOrderConfirmation
  C-->>F: OrderResult
  F-->>B: order page
```

### Browse and add to cart

1. Every request gets a `shop_session-id` cookie if it has none (48 hours) [microservices-demo:src/frontend/middleware.go#L85-L111], [microservices-demo:src/frontend/main.go#L41-L45].
2. The home page lists products and converts prices into the visitor's currency (cookie `shop_currency`, default USD) [microservices-demo:src/frontend/main.go#L40], [microservices-demo:src/frontend/handlers.go#L499-L523].
3. A product page also shows recommendations and an ad matched to the product's categories. A recommendations failure is only logged [microservices-demo:src/frontend/handlers.go#L177-L181], [microservices-demo:src/frontend/handlers.go#L198-L205]. If an optional external "packaging service" is configured (`PACKAGING_SERVICE_URL`), the page also shows weight and dimensions [microservices-demo:src/frontend/handlers.go#L188-L196], [microservices-demo:kubernetes-manifests/frontend.yaml#L98-L99].
4. `POST /cart` adds the product to the cart in cartservice [microservices-demo:src/frontend/main.go#L153], [microservices-demo:protos/demo.proto#L24].

## Deployment view

Each service is one Kubernetes Deployment, one Service and one ServiceAccount, all in a single namespace [microservices-demo:kubernetes-manifests/adservice.yaml#L16-L88]. The same set is packaged four ways: plain manifests, Kustomize, Helm and Terraform. Optional features are switched on with Kustomize components. See [infrastructure](infrastructure.md) and [build and deploy](build-and-deploy.md).

## Cross-cutting concerns

- **Auth:** none for shoppers; anonymous sessions only. See [security](security.md).
- **Config:** environment variables only, set in the manifests (listed on each component page).
- **Logging:** JSON to stdout with `timestamp`, `severity` and `message` fields [microservices-demo:src/frontend/main.go#L93-L103], [microservices-demo:src/paymentservice/charge.js#L19-L27]. See [operations](operations.md).
- **Tracing and profiling:** OpenTelemetry and Cloud Profiler, off by default [microservices-demo:src/checkoutservice/main.go#L90-L103].
- **Health checks:** gRPC health protocol on every gRPC service [microservices-demo:protos/grpc/health/v1/health.proto]; `/_healthz` on the frontend [microservices-demo:src/frontend/main.go#L161].
- **Shared libraries:** none shared across services. Each service generates its own gRPC code from `protos/demo.proto` with its own `genproto.sh` script [microservices-demo:src/checkoutservice/genproto.sh], [microservices-demo:src/paymentservice/genproto.sh]. See [platforms](platforms.md).

## Conventions

The T0 sets no conventions. The repo's own rules for changes are on [development](development.md#conventions).
