---
title: cartservice
summary: "C# (.NET 10) gRPC service that stores each visitor's cart; the store is picked by config: in-cluster Redis by default, or Spanner, AlloyDB or memory."
sources: [microservices-demo]
updated: 2026-12-14
---

# cartservice

cartservice remembers what each visitor has put in their cart. Carts are keyed by the visitor's anonymous session id, so a cart lasts as long as the browser keeps the session cookie (48 hours) [microservices-demo:README.md#L28], [microservices-demo:src/frontend/main.go#L41]. By default carts are kept in a small Redis database inside the cluster. Google Cloud databases can be swapped in as an option.

## Responsibility

Add items, get a cart, empty a cart [microservices-demo:protos/demo.proto#L23-L27].

## What it is

- **Role:** service, internal gRPC API (inferred from the CartService gRPC implementation and a ClusterIP Service) [microservices-demo:src/cartservice/src/services/CartService.cs], [microservices-demo:kubernetes-manifests/cartservice.yaml#L70-L82].
- **Exposure:** internal. Called by [frontend](frontend.md) and [checkoutservice](checkoutservice.md).
- **Owns:** the [cart store](../data/cart-store.md), including the `redis-cart` Deployment [microservices-demo:kubernetes-manifests/cartservice.yaml#L90-L156].

## Structure

| Path | What it does |
|---|---|
| `src/Startup.cs` | Picks the cart store from config [microservices-demo:src/cartservice/src/Startup.cs#L27-L56] |
| `src/services/CartService.cs` | gRPC handlers |
| `src/services/HealthCheckService.cs` | gRPC health |
| `src/cartstore/` | `ICartStore` plus Redis, Spanner and AlloyDB implementations |
| `src/protos/Cart.proto` | Its own copy of the cart part of the contract |
| `tests/` | xUnit tests [microservices-demo:src/cartservice/tests/CartServiceTests.cs] |

## Entry points and interfaces

gRPC `hipstershop.CartService`: `AddItem`, `GetCart`, `EmptyCart` on port 7070 [microservices-demo:protos/demo.proto#L23-L27], [microservices-demo:src/cartservice/src/Dockerfile#L41-L42].

## Dependencies

One of these cart stores, chosen in this order [microservices-demo:src/cartservice/src/Startup.cs#L34-L56]:

| Condition | Store |
|---|---|
| `REDIS_ADDR` set | Redis (default manifest: `redis-cart:6379`) [microservices-demo:kubernetes-manifests/cartservice.yaml#L50-L51] |
| `SPANNER_PROJECT` or `SPANNER_CONNECTION_STRING` set | Cloud Spanner, table `CartItems` [microservices-demo:src/cartservice/src/cartstore/SpannerCartStore.cs#L25] |
| `ALLOYDB_PRIMARY_IP` set | AlloyDB (PostgreSQL); password from Secret Manager [microservices-demo:src/cartservice/src/cartstore/AlloyDBCartStore.cs#L32-L56] |
| none | In-memory (lost on restart) [microservices-demo:src/cartservice/src/Startup.cs#L51-L55] |

## Related sources

| Source | What it holds |
|---|---|
| microservices-demo `kubernetes-manifests/cartservice.yaml` | cartservice and redis-cart Deployments and Services |
| microservices-demo `kustomize/components/memorystore`, `spanner`, `alloydb` | Switch to a managed database [microservices-demo:kustomize/README.md#L76-L82] |
| microservices-demo `terraform/memorystore.tf` | Creates the Memorystore instance [microservices-demo:terraform/memorystore.tf#L16-L42] |

## Configuration

| Key | Purpose | Default |
|---|---|---|
| `REDIS_ADDR` | Redis host:port | `redis-cart:6379` |
| `SPANNER_PROJECT`, `SPANNER_CONNECTION_STRING` | Spanner | unset |
| `ALLOYDB_PRIMARY_IP`, `ALLOYDB_DATABASE_NAME`, `ALLOYDB_TABLE_NAME`, `ALLOYDB_SECRET_NAME`, `PROJECT_ID` | AlloyDB | unset [microservices-demo:src/cartservice/src/cartstore/AlloyDBCartStore.cs#L34-L58] |
| `ASPNETCORE_HTTP_PORTS` | Listen port | `7070` [microservices-demo:src/cartservice/src/Dockerfile#L42] |

## Build, run and test

- Docker: .NET 10 SDK build → `runtime-deps` chiseled image, exposes 7070 [microservices-demo:src/cartservice/src/Dockerfile#L40-L44].
- Tests: `dotnet test src/cartservice/` in CI [microservices-demo:.github/workflows/ci-pr.yaml#L60-L63].

## Publishes

Image `cartservice` [microservices-demo:release/kubernetes-manifests.yaml#L796].

## Where it runs and how to observe it

Same environments as all services ([frontend](frontend.md#where-it-runs-and-how-to-observe-it)). Logs go to stdout. The AlloyDB store logs `AddItemAsync for <userId> called` [microservices-demo:src/cartservice/src/cartstore/AlloyDBCartStore.cs#L64].

## Notes and gotchas

- The AlloyDB store builds SQL by inserting `userId` and `productId` straight into the query text [microservices-demo:src/cartservice/src/cartstore/AlloyDBCartStore.cs#L69], [microservices-demo:src/cartservice/src/cartstore/AlloyDBCartStore.cs#L81-L86], [microservices-demo:src/cartservice/src/cartstore/AlloyDBCartStore.cs#L113]. The user id comes from the session cookie. See [security](../security.md#risks-noticed).
- The AlloyDB store connects as the `postgres` superuser; a TODO says to create a separate user [microservices-demo:src/cartservice/src/cartstore/AlloyDBCartStore.cs#L42-L44].
