---
title: shippingservice
summary: "Go gRPC mock shipping service: quotes a flat $8.99 for any non-empty cart and returns a generated tracking id for ShipOrder."
sources: [microservices-demo]
updated: 2026-12-14
---

# shippingservice

shippingservice pretends to be a shipping company. It quotes a delivery price and "ships" an order by handing back a tracking number. No carrier is involved [microservices-demo:README.md#L32].

## Responsibility

- `GetQuote`: count the items. Any non-empty cart costs **$8.99**, an empty one $0 [microservices-demo:src/shippingservice/main.go#L119-L138], [microservices-demo:src/shippingservice/quote.go#L34-L39].
- `ShipOrder`: build a tracking id from the address and random characters [microservices-demo:src/shippingservice/main.go#L142-L153], [microservices-demo:src/shippingservice/tracker.go#L23-L45].

## What it is

- **Role:** service, internal gRPC API; a mock of a carrier (inferred).
- **Exposure:** internal. Called by [checkoutservice](checkoutservice.md) and [frontend](frontend.md), which shows the quote in the cart [microservices-demo:src/frontend/main.go#L145].

## Structure

| Path | What it does |
|---|---|
| `main.go` | Server and handlers |
| `quote.go` | Quote calculation |
| `tracker.go` | Tracking id generation |
| `shippingservice_test.go` | Unit tests |

## Entry points and interfaces

gRPC `hipstershop.ShippingService`: `GetQuote`, `ShipOrder` on port 50051 [microservices-demo:protos/demo.proto#L107-L136], [microservices-demo:kubernetes-manifests/shippingservice.yaml#L47-L50].

## Dependencies

None.

## Related sources

| Source | What it holds |
|---|---|
| microservices-demo `kubernetes-manifests/shippingservice.yaml` | Deployment, Service |

## Configuration

| Env var | Purpose | Default |
|---|---|---|
| `PORT` | Listen port | `50051` in manifest |
| `DISABLE_TRACING`, `DISABLE_PROFILER`, `DISABLE_STATS` | Turn observability off; note the inverted naming compared with other Go services | profiler disabled in manifest [microservices-demo:src/shippingservice/main.go#L57-L84], [microservices-demo:kubernetes-manifests/shippingservice.yaml#L51-L52] |

## Build, run and test

- Docker: Go → distroless, exposes 50051 [microservices-demo:src/shippingservice/Dockerfile#L43-L44].
- `go test` runs in CI [microservices-demo:.github/workflows/ci-pr.yaml#L54-L58].

## Publishes

Image `shippingservice` [microservices-demo:release/kubernetes-manifests.yaml#L126].

## Where it runs and how to observe it

Same environments as all services ([frontend](frontend.md#where-it-runs-and-how-to-observe-it)). Logs `[GetQuote] received request` and `[ShipOrder] received request` [microservices-demo:src/shippingservice/main.go#L120], [microservices-demo:src/shippingservice/main.go#L143].

## Notes and gotchas

- The quote ignores the address and the number of items beyond "at least one" [microservices-demo:src/shippingservice/quote.go#L34-L39].
- `initStats` is a TODO [microservices-demo:src/shippingservice/main.go#L155-L157].
