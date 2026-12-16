---
title: recommendationservice
summary: "Python gRPC service that returns up to 5 random products the shopper isn't already looking at, using the product catalogue."
sources: [microservices-demo]
updated: 2026-12-14
---

# recommendationservice

recommendationservice suggests other products to look at. Despite the name it doesn't learn from behaviour: it picks up to five products at random, leaving out the ones the shopper is already viewing or has in the cart [microservices-demo:README.md#L35], [microservices-demo:src/recommendationservice/recommendation_server.py#L70-L86].

## Responsibility

`ListRecommendations(user_id, product_ids)`: fetch all products from [productcatalogservice](productcatalogservice.md), drop the given ids, return a random sample of at most 5 [microservices-demo:src/recommendationservice/recommendation_server.py#L70-L86]. `user_id` is not used.

## What it is

- **Role:** service, internal gRPC API (inferred).
- **Exposure:** internal. Only [frontend](frontend.md) calls it.

## Structure

| Path | What it does |
|---|---|
| `recommendation_server.py` | Server and handler |
| `client.py` | Test client |
| `logger.py` | JSON logger |

## Entry points and interfaces

gRPC `hipstershop.RecommendationService/ListRecommendations` on port 8080 [microservices-demo:protos/demo.proto#L56-L67], [microservices-demo:src/recommendationservice/recommendation_server.py#L130].

## Dependencies

[productcatalogservice](productcatalogservice.md) via `PRODUCT_CATALOG_SERVICE_ADDR`. It refuses to start without it [microservices-demo:src/recommendationservice/recommendation_server.py#L131-L133].

## Related sources

| Source | What it holds |
|---|---|
| microservices-demo `kubernetes-manifests/recommendationservice.yaml` | Deployment, Service |

## Configuration

| Env var | Purpose | Default |
|---|---|---|
| `PORT` | Listen port | `8080` |
| `PRODUCT_CATALOG_SERVICE_ADDR` | Catalogue address; required | `productcatalogservice:3550` [microservices-demo:kubernetes-manifests/recommendationservice.yaml#L60-L61] |
| `DISABLE_PROFILER` | Turn off Cloud Profiler | `1` |

## Build, run and test

Docker: Python 3.14 alpine, exposes 8080 [microservices-demo:src/recommendationservice/Dockerfile#L53-L55]. No tests in CI.

## Publishes

Image `recommendationservice` [microservices-demo:release/kubernetes-manifests.yaml#L632].

## Where it runs and how to observe it

Same environments as all services ([frontend](frontend.md#where-it-runs-and-how-to-observe-it)). Logs `[Recv ListRecommendations] product_ids=…` [microservices-demo:src/recommendationservice/recommendation_server.py#L82].
