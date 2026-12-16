---
title: checkoutservice
summary: "Go gRPC service that places an order: reads the cart, prices items, gets a shipping quote, charges the card, ships, empties the cart and sends the confirmation."
sources: [microservices-demo]
updated: 2026-12-14
---

# checkoutservice

checkoutservice runs the "place order" step. When a shopper clicks to buy, it coordinates six other services: it collects the cart, works out the total in the shopper's currency, takes payment, arranges shipping and sends the confirmation [microservices-demo:README.md#L34]. If payment or shipping fails, the order fails. If only the email fails, the order still succeeds.

## Responsibility

Orchestrate `PlaceOrder` [microservices-demo:src/checkoutservice/main.go#L230-L280]:

1. Create an order id (UUID) [microservices-demo:src/checkoutservice/main.go#L233-L236].
2. Get the cart, get each product, convert prices to the user's currency [microservices-demo:src/checkoutservice/main.go#L288-L311], [microservices-demo:src/checkoutservice/main.go#L339-L357].
3. Get a shipping quote and convert it [microservices-demo:src/checkoutservice/main.go#L298-L305].
4. Sum items × quantity plus shipping [microservices-demo:src/checkoutservice/main.go#L243-L250].
5. Charge the card. Failure → gRPC `Internal` [microservices-demo:src/checkoutservice/main.go#L252-L255].
6. Ship. Failure → gRPC `Unavailable` [microservices-demo:src/checkoutservice/main.go#L258-L261].
7. Empty the cart (error ignored), send the confirmation (error only logged) [microservices-demo:src/checkoutservice/main.go#L263-L277].

## What it is

- **Role:** service, internal gRPC API (inferred from `pb.RegisterCheckoutServiceServer` and a ClusterIP Service) [microservices-demo:src/checkoutservice/main.go#L142], [microservices-demo:kubernetes-manifests/checkoutservice.yaml#L78-L90].
- **Exposure:** internal. Only [frontend](frontend.md) calls it [microservices-demo:src/frontend/handlers.go#L354-L370].

## Structure

| Path | What it does |
|---|---|
| `main.go` | Server, all orchestration logic |
| `money/` | Money sum and multiply, with tests [microservices-demo:src/checkoutservice/money/money_test.go] |
| `genproto.sh` | Regenerates gRPC code from `protos/demo.proto` |

## Entry points and interfaces

- gRPC `hipstershop.CheckoutService/PlaceOrder` on port 5050 [microservices-demo:protos/demo.proto#L224-L239], [microservices-demo:src/checkoutservice/main.go#L46].
- gRPC health check [microservices-demo:src/checkoutservice/main.go#L143-L144].

## Dependencies

[cartservice](cartservice.md), [productcatalogservice](productcatalogservice.md), [currencyservice](currencyservice.md), [shippingservice](shippingservice.md), [paymentservice](paymentservice.md), [emailservice](emailservice.md) [microservices-demo:src/checkoutservice/main.go#L111-L123]. Libraries: grpc-go, logrus, google/uuid, OpenTelemetry, Cloud Profiler [microservices-demo:src/checkoutservice/main.go#L17-L43].

## Related sources

| Source | What it holds |
|---|---|
| microservices-demo `kubernetes-manifests/checkoutservice.yaml` | Deployment, Service, ServiceAccount |
| microservices-demo `helm-chart/templates/checkoutservice.yaml` | Helm template |

## Configuration

| Env var | Purpose | Default |
|---|---|---|
| `PORT` | Listen port | `5050` [microservices-demo:src/checkoutservice/main.go#L105-L108] |
| `PRODUCT_CATALOG_SERVICE_ADDR`, `SHIPPING_SERVICE_ADDR`, `PAYMENT_SERVICE_ADDR`, `EMAIL_SERVICE_ADDR`, `CURRENCY_SERVICE_ADDR`, `CART_SERVICE_ADDR` | Required; panics if unset | see manifest [microservices-demo:kubernetes-manifests/checkoutservice.yaml#L55-L68], [microservices-demo:src/checkoutservice/main.go#L202-L208] |
| `ENABLE_TRACING`, `COLLECTOR_SERVICE_ADDR` | Tracing | off [microservices-demo:src/checkoutservice/main.go#L90-L96] |
| `ENABLE_PROFILER` | Profiler | off [microservices-demo:src/checkoutservice/main.go#L98-L103] |

## Build, run and test

- Docker: Go 1.27 → distroless, exposes 5050 [microservices-demo:src/checkoutservice/Dockerfile#L43-L44].
- `money/money_test.go` exists, but CI runs Go tests only for shippingservice, productcatalogservice and frontend/validator [microservices-demo:.github/workflows/ci-pr.yaml#L54].

## Publishes

Image `checkoutservice` [microservices-demo:release/kubernetes-manifests.yaml#L199].

## Where it runs and how to observe it

Runs alongside every other service; see [frontend](frontend.md#where-it-runs-and-how-to-observe-it) for the environment table. Logs: JSON on stdout. Useful messages: `[PlaceOrder] user_id=… user_currency=…`, `payment went through (transaction_id: …)`, `order confirmation email sent to …` [microservices-demo:src/checkoutservice/main.go#L231], [microservices-demo:src/checkoutservice/main.go#L256], [microservices-demo:src/checkoutservice/main.go#L273-L277].

## Notes and gotchas

- Calls to other services use plaintext gRPC [microservices-demo:src/checkoutservice/main.go#L210-L220].
- The cart is emptied **after** shipping but **before** the email. A failed empty is ignored [microservices-demo:src/checkoutservice/main.go#L263].
- Logs the shopper's email address on confirmation [microservices-demo:src/checkoutservice/main.go#L274-L276]. That is personal data in logs.
