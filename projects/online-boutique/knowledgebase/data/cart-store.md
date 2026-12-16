---
title: Cart store
summary: "Where shopping carts are kept: in-cluster Redis (redis-cart) by default, or Memorystore, Spanner (CartItems table) or AlloyDB; owned by cartservice. No migrations in the repo."
sources: [microservices-demo]
updated: 2026-12-14
---

# Cart store

The cart store is the shop's only data that changes while it runs: what each visitor has put in their cart. Products, ads and exchange rates are fixed files in the code. By default carts live in a small Redis database in the same cluster. It has no persistent volume defined in the manifest (inferred), so carts are temporary [microservices-demo:kubernetes-manifests/cartservice.yaml#L90-L156].

## Overview

- **Owner:** [cartservice](../components/cartservice.md), the only reader and writer.
- **Engine:** picked by configuration [microservices-demo:src/cartservice/src/Startup.cs#L34-L56]:

| Option | Engine | How it is enabled |
|---|---|---|
| Default | Redis `redis:alpine`, Deployment and Service `redis-cart` on 6379 | `REDIS_ADDR=redis-cart:6379` [microservices-demo:kubernetes-manifests/cartservice.yaml#L50-L51], [microservices-demo:kubernetes-manifests/cartservice.yaml#L118-L120] |
| Memorystore | Google-managed Redis | `memorystore` component, Terraform `memorystore = true` [microservices-demo:terraform/memorystore.tf#L16-L42] |
| Spanner | Cloud Spanner | `spanner` component [microservices-demo:kustomize/README.md#L78-L79] |
| AlloyDB | AlloyDB (PostgreSQL) | `alloydb` component [microservices-demo:kustomize/README.md#L80-L82] |
| None set | In-process memory | no store configured [microservices-demo:src/cartservice/src/Startup.cs#L51-L55] |

- **Schema management:** no migrations or DDL in the repo. Spanner and AlloyDB tables are created outside the app (the component READMEs; not read in detail).

## Tables

| Engine | Table / key | Columns |
|---|---|---|
| Spanner | `CartItems` | userId, productId, quantity [microservices-demo:src/cartservice/src/cartstore/SpannerCartStore.cs#L25], [microservices-demo:src/cartservice/src/cartstore/SpannerCartStore.cs#L64] |
| AlloyDB | name from `ALLOYDB_TABLE_NAME` | userId, productId, quantity; unique on (userId, productId) [microservices-demo:src/cartservice/src/cartstore/AlloyDBCartStore.cs#L81-L86] |
| Redis | one entry per user id (inferred from the `ICartStore` interface; key format not read) | the cart |

## ER diagram

```mermaid
erDiagram
  CART_ITEMS {
    string userId PK
    string productId PK
    int quantity
  }
```

`userId` is the visitor's session id [microservices-demo:src/frontend/handlers.go#L362]. `productId` refers to a product in [productcatalogservice](../components/productcatalogservice.md). There is no foreign key: products aren't in this database.

## Migration history

None in the repo.

## Access

| Component | Reads | Writes |
|---|---|---|
| cartservice | yes | yes |

## Other data in the shop (read-only files)

| Data | File |
|---|---|
| Products | [microservices-demo:src/productcatalogservice/products.json] |
| Exchange rates | [microservices-demo:src/currencyservice/data/currency_conversion.json] |
| Ads | hard-coded [microservices-demo:src/adservice/src/main/java/hipstershop/AdService.java#L149-L193] |
| Products with embeddings (assistant only) | AlloyDB table, loaded by `kustomize/components/shopping-assistant/scripts/2_create_populate_alloydb_tables.sh` |
