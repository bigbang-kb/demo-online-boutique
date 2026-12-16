---
title: paymentservice
summary: "Node.js gRPC mock payment service: validates a card (VISA or MasterCard, not expired) and returns a random transaction id; no money moves."
sources: [microservices-demo]
updated: 2026-12-14
---

# paymentservice

paymentservice pretends to charge the shopper's card. It checks the card details look valid, then returns a made-up transaction id. No payment provider is involved and no money moves [microservices-demo:README.md#L31], [microservices-demo:src/paymentservice/charge.js#L55-L86].

## Responsibility

`Charge` rules [microservices-demo:src/paymentservice/charge.js#L61-L86]:

- The card number must be valid, else "Credit card info is invalid".
- Only `visa` and `mastercard` are accepted. Others, such as AMEX, are refused.
- The card must not be expired, compared by year and month.
- On success, a random UUID transaction id is returned.

Errors carry code 400 (invalid argument) [microservices-demo:src/paymentservice/charge.js#L30-L53].

## What it is

- **Role:** service, internal gRPC API; a mock of a payment provider (inferred).
- **Exposure:** internal. Only [checkoutservice](checkoutservice.md) calls it [microservices-demo:src/checkoutservice/main.go#L369-L377].

## Structure

| Path | What it does |
|---|---|
| `index.js` | Entry; reads `PORT` [microservices-demo:src/paymentservice/index.js#L70-L75] |
| `server.js` | gRPC server and handlers [microservices-demo:src/paymentservice/server.js#L57-L104] |
| `charge.js` | Card validation and mock charge |
| `proto/` | Its own copy of `demo.proto` |

## Entry points and interfaces

gRPC `hipstershop.PaymentService/Charge` on port 50051 [microservices-demo:protos/demo.proto#L177-L195], [microservices-demo:kubernetes-manifests/paymentservice.yaml#L48-L51].

## Dependencies

Library `simple-card-validator` for card checks [microservices-demo:src/paymentservice/charge.js#L15].

## Related sources

| Source | What it holds |
|---|---|
| microservices-demo `kubernetes-manifests/paymentservice.yaml` | Deployment, Service |

## Configuration

| Env var | Purpose | Default |
|---|---|---|
| `PORT` | Listen port; no default in code | `50051` in manifest |
| `DISABLE_PROFILER` | Turn off Cloud Profiler | `1` [microservices-demo:kubernetes-manifests/paymentservice.yaml#L52-L53] |

## Build, run and test

Docker: Node 24 → alpine, `node index.js`, exposes 50051 [microservices-demo:src/paymentservice/Dockerfile#L43-L45]. No unit tests in CI.

## Publishes

Image `paymentservice` [microservices-demo:release/kubernetes-manifests.yaml#L939].

## Where it runs and how to observe it

Same environments as all services ([frontend](frontend.md#where-it-runs-and-how-to-observe-it)). Each charge logs `Transaction processed: <type> ending <last 4> Amount: …` [microservices-demo:src/paymentservice/charge.js#L82-L83].

## Notes and gotchas

- Full card numbers and CVVs pass through frontend → checkout → payment over plaintext gRPC by default [microservices-demo:protos/demo.proto#L181-L186], [microservices-demo:src/checkoutservice/main.go#L210-L220]. Fine for a demo; see [security](../security.md#risks-noticed).
