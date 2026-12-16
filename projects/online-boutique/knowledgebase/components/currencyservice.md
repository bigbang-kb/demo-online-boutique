---
title: currencyservice
summary: "Node.js gRPC service that lists supported currencies and converts money between them via EUR, using a bundled table of exchange rates."
sources: [microservices-demo]
updated: 2026-12-14
---

# currencyservice

currencyservice turns a price in one currency into another, so shoppers can see prices in their own currency. Rates come from a file shipped with the service, not from a live feed [microservices-demo:src/currencyservice/server.js#L105-L112]. The README calls it the busiest service (highest requests per second) [microservices-demo:README.md#L30].

## Responsibility

- List supported currency codes: the 33 keys of the rates file [microservices-demo:src/currencyservice/server.js#L128-L133], [microservices-demo:src/currencyservice/data/currency_conversion.json].
- Convert an amount: from the source currency to EUR, then to the target [microservices-demo:src/currencyservice/server.js#L138-L169].

The frontend only offers 6 of the 33 currencies [microservices-demo:src/frontend/main.go#L49-L56].

## What it is

- **Role:** service, internal gRPC API (inferred).
- **Exposure:** internal. Called by [frontend](frontend.md) and [checkoutservice](checkoutservice.md).

## Structure

| Path | What it does |
|---|---|
| `server.js` | gRPC server and handlers |
| `data/currency_conversion.json` | Exchange rates against EUR |
| `client.js` | Test client |

## Entry points and interfaces

gRPC `hipstershop.CurrencyService`: `GetSupportedCurrencies`, `Convert` on port 7000 [microservices-demo:protos/demo.proto#L140-L143], [microservices-demo:src/currencyservice/server.js#L182-L192].

## Dependencies

None at runtime.

## Related sources

| Source | What it holds |
|---|---|
| microservices-demo `kubernetes-manifests/currencyservice.yaml` | Deployment, Service |

## Configuration

| Env var | Purpose | Default |
|---|---|---|
| `PORT` | Listen port; no default in code | `7000` in manifest [microservices-demo:src/currencyservice/server.js#L83], [microservices-demo:kubernetes-manifests/currencyservice.yaml#L51-L52] |
| `DISABLE_PROFILER` | Turn off Cloud Profiler | `1` [microservices-demo:kubernetes-manifests/currencyservice.yaml#L53-L54] |

## Build, run and test

Docker: Node 24 build → alpine, `node server.js`, exposes 7000 [microservices-demo:src/currencyservice/Dockerfile#L43-L45]. No unit tests in CI.

## Publishes

Image `currencyservice` [microservices-demo:release/kubernetes-manifests.yaml#L282].

## Where it runs and how to observe it

Same environments as all services ([frontend](frontend.md#where-it-runs-and-how-to-observe-it)). It logs `conversion request successful` per call [microservices-demo:src/currencyservice/server.js#L162].

## Notes and gotchas

- The README says rates are "fetched from European Central Bank". The code reads a bundled JSON file, which a comment says holds ECB public data [microservices-demo:README.md#L30], [microservices-demo:src/currencyservice/server.js#L105-L112]. See [open questions](../open-questions.md).
