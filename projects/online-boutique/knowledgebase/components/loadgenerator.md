---
title: loadgenerator
summary: "Python/Locust traffic generator that simulates 10 shoppers browsing, adding to cart and checking out against the frontend; not part of the product."
sources: [microservices-demo]
updated: 2026-12-14
---

# loadgenerator

The load generator pretends to be shoppers. It keeps clicking through the shop, so there is always traffic for demos of monitoring, tracing and scaling [microservices-demo:README.md#L37]. It is a test tool, not part of the shop. Production deletes it [microservices-demo:docs/releasing/README.md#L90-L95].

## Responsibility

Simulate users with weighted tasks [microservices-demo:src/loadgenerator/locustfile.py#L78-L92]:

| Task | Weight | What it does |
|---|---|---|
| browseProduct | 10 | Open a random product page |
| viewCart | 3 | Open the cart |
| setCurrency | 2 | Switch to EUR, USD, JPY, CAD, GBP or TRY |
| addToCart | 2 | Add a random product, quantity 1–10 |
| index | 1 | Open the home page |
| checkout | 1 | Add to cart, then place an order with fake details and a fake VISA number |

Each simulated user waits 1–10 seconds between tasks [microservices-demo:src/loadgenerator/locustfile.py#L92]. Product ids are hard-coded [microservices-demo:src/loadgenerator/locustfile.py#L23-L32].

## What it is

- **Role:** other: traffic generator (inferred from the README description and Locust) [microservices-demo:README.md#L37].
- **Exposure:** none. No Service; it only calls the [frontend](frontend.md).

## Structure

`locustfile.py` (the scenarios), `Dockerfile`, `requirements.in` (Locust, Faker).

## Entry points and interfaces

`locust --host="http://${FRONTEND_ADDR}" --headless -u "${USERS:-10}" -r "${RATE:-1}"` [microservices-demo:src/loadgenerator/Dockerfile#L52].

## Dependencies

[frontend](frontend.md) over HTTP. A `busybox` init container waits until the frontend answers [microservices-demo:kubernetes-manifests/loadgenerator.yaml#L67-L70].

## Related sources

| Source | What it holds |
|---|---|
| microservices-demo `kubernetes-manifests/loadgenerator.yaml` | Deployment, ServiceAccount |
| microservices-demo `kustomize/components/without-loadgenerator` | Removes it |
| microservices-demo `skaffold.yaml` | Built as a separate Skaffold config [microservices-demo:skaffold.yaml#L97-L107] |

## Configuration

| Env var | Purpose | Default |
|---|---|---|
| `FRONTEND_ADDR` | Target | `frontend:80` |
| `USERS` | Simulated users | `10` |
| `RATE` | Users started per second | `1` |

Source: [microservices-demo:kubernetes-manifests/loadgenerator.yaml#L82-L87].

## Build, run and test

Docker: Python 3.14 alpine [microservices-demo:src/loadgenerator/Dockerfile#L18].

## Publishes

Image `loadgenerator` [microservices-demo:release/kubernetes-manifests.yaml#L744].

## Where it runs and how to observe it

Local, PR preview and CI deployments, wherever the default manifests run. Removed in production [microservices-demo:docs/releasing/README.md#L90-L95].
