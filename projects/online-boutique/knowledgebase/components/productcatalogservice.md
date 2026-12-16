---
title: productcatalogservice
summary: "Go gRPC service that lists, gets and searches the 9 products, read from products.json or optionally AlloyDB; has demo switches for extra latency."
sources: [microservices-demo]
updated: 2026-12-14
---

# productcatalogservice

productcatalogservice knows what the shop sells: each product's name, description, picture, price in US dollars and categories. It ships with a fixed list of 9 products [microservices-demo:README.md#L29], [microservices-demo:src/productcatalogservice/products.json].

## Responsibility

List all products, get one by id, and search by text [microservices-demo:protos/demo.proto#L71-L75].

## What it is

- **Role:** service, internal gRPC API (inferred from the gRPC server and a ClusterIP Service).
- **Exposure:** internal. Called by [frontend](frontend.md), [checkoutservice](checkoutservice.md) and [recommendationservice](recommendationservice.md).

## Structure

| Path | What it does |
|---|---|
| `server.go` | Startup, demo switches [microservices-demo:src/productcatalogservice/server.go#L85-L121] |
| `product_catalog.go` | gRPC handlers [microservices-demo:src/productcatalogservice/product_catalog.go#L41-L74] |
| `catalog_loader.go` | Loads from `products.json` or AlloyDB [microservices-demo:src/productcatalogservice/catalog_loader.go#L37-L94] |
| `products.json` | The 9 products |
| `product_catalog_test.go` | Unit tests |

## Entry points and interfaces

gRPC `hipstershop.ProductCatalogService`: `ListProducts`, `GetProduct`, `SearchProducts` on port 3550 [microservices-demo:protos/demo.proto#L71-L75], [microservices-demo:kubernetes-manifests/productcatalogservice.yaml#L48]. Search is a case-insensitive substring match on name or description [microservices-demo:src/productcatalogservice/product_catalog.go#L60-L66].

## Dependencies

None by default. Optional AlloyDB, with the password from Secret Manager [microservices-demo:src/productcatalogservice/catalog_loader.go#L88-L94].

## Products

| Name | Categories |
|---|---|
| Sunglasses | accessories |
| Tank Top | clothing, tops |
| Watch | accessories |
| Loafers | footwear |
| Hairdryer | hair, beauty |
| Candle Holder | decor, home |
| Salt & Pepper Shakers | kitchen |
| Bamboo Glass Jar | kitchen |
| Mug | kitchen |

Source: [microservices-demo:src/productcatalogservice/products.json#L5-L109].

## Related sources

| Source | What it holds |
|---|---|
| microservices-demo `kubernetes-manifests/productcatalogservice.yaml` | Deployment, Service |
| microservices-demo `kustomize/components/shopping-assistant` | Moves the catalogue into AlloyDB (with vector search) |

## Configuration

| Env var | Purpose | Default |
|---|---|---|
| `PORT` | Listen port | 3550 |
| `EXTRA_LATENCY` | Adds a delay to every call (demo of slowness) | none [microservices-demo:src/productcatalogservice/server.go#L87-L97] |
| `ALLOYDB_CLUSTER_NAME`, `ALLOYDB_INSTANCE_NAME`, `ALLOYDB_DATABASE_NAME`, `ALLOYDB_TABLE_NAME`, `ALLOYDB_SECRET_NAME`, `PROJECT_ID`, `REGION` | Load the catalogue from AlloyDB | unset [microservices-demo:src/productcatalogservice/catalog_loader.go#L88-L94] |
| `ENABLE_TRACING`, `DISABLE_PROFILER` | Observability | tracing off, profiler disabled in manifest [microservices-demo:kubernetes-manifests/productcatalogservice.yaml#L52-L53] |

## Build, run and test

- Docker: Go → distroless, exposes 3550 [microservices-demo:src/productcatalogservice/Dockerfile#L43-L44].
- `go test` runs in CI [microservices-demo:.github/workflows/ci-pr.yaml#L54-L58].

## Publishes

Image `productcatalogservice` [microservices-demo:release/kubernetes-manifests.yaml#L431].

## Where it runs and how to observe it

Same environments as all services ([frontend](frontend.md#where-it-runs-and-how-to-observe-it)).

## Notes and gotchas

- **Demo fault switch:** sending `SIGUSR1` makes it reload the catalogue file on every request, which is slow; `SIGUSR2` turns that off [microservices-demo:src/productcatalogservice/server.go#L99-L113], [microservices-demo:src/productcatalogservice/product_catalog.go#L74-L75]. Useful in observability demos; surprising otherwise.
