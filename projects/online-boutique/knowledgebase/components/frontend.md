---
title: frontend
summary: "Go web server that renders the shop's HTML pages, gives each visitor an anonymous session cookie, and calls the other services over gRPC; the only public entry point."
sources: [microservices-demo]
updated: 2026-12-14
---

# frontend

The frontend is the website itself: the pages a shopper sees and clicks. It has no data of its own. For every page it asks the other services for products, prices, the cart, recommendations and ads, then renders the result as HTML [microservices-demo:README.md#L27]. It is the only part of the shop reachable from the internet.

## Responsibility

- Serve the shop's pages and forms [microservices-demo:src/frontend/main.go#L149-L163].
- Give each visitor an anonymous session id; there is no sign-up or login [microservices-demo:src/frontend/middleware.go#L85-L111].
- Remember the visitor's currency choice [microservices-demo:src/frontend/handlers.go#L499-L523].
- Validate checkout input and hand the order to [checkoutservice](checkoutservice.md) [microservices-demo:src/frontend/handlers.go#L320-L370].

## What it is

- **Role:** frontend (inferred from its HTTP routes and HTML templates) [microservices-demo:src/frontend/main.go#L149-L163], [microservices-demo:src/frontend/handlers.go#L392].
- **Exposure:** external (inferred from the `frontend-external` Service of type LoadBalancer, port 80 → 8080) [microservices-demo:kubernetes-manifests/frontend.yaml#L124-L136].

## Structure

| Path | What it does |
|---|---|
| `main.go` | Startup, env vars, gRPC connections, routes [microservices-demo:src/frontend/main.go#L91-L172] |
| `handlers.go` | One handler per page or action |
| `rpc.go` | Thin wrappers around the gRPC calls |
| `middleware.go` | Request logging and the session cookie [microservices-demo:src/frontend/middleware.go#L85-L111] |
| `validator/` | Checks form input (has unit tests) [microservices-demo:src/frontend/validator/validator.go] |
| `money/` | Money arithmetic on the proto `Money` type |
| `templates/`, `static/` | HTML templates, CSS, images |
| `packaging_info.go` | Optional call to an external packaging service |

## Entry points and interfaces

HTTP on port 8080 [microservices-demo:src/frontend/main.go#L39]. Full list: [storefront web API](../apis/storefront-web.md).

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | Home page with products |
| GET | `/product/{id}` | Product page, with recommendations and an ad |
| GET / POST | `/cart` | View the cart / add an item |
| POST | `/cart/empty` | Empty the cart |
| POST | `/cart/checkout` | Place an order |
| POST | `/setCurrency` | Change display currency |
| GET | `/logout` | End the session |
| GET | `/assistant`, POST `/bot` | AI assistant page and chat proxy (optional) |
| GET | `/_healthz` | Health check |

Source: [microservices-demo:src/frontend/main.go#L150-L163].

## Dependencies

- gRPC: [productcatalogservice](productcatalogservice.md), [currencyservice](currencyservice.md), [cartservice](cartservice.md), [recommendationservice](recommendationservice.md), [shippingservice](shippingservice.md), [checkoutservice](checkoutservice.md), [adservice](adservice.md) [microservices-demo:src/frontend/main.go#L141-L147].
- HTTP: [shoppingassistantservice](shoppingassistantservice.md) at `/bot` [microservices-demo:src/frontend/handlers.go#L451-L497].
- Libraries: gorilla/mux, logrus, OpenTelemetry [microservices-demo:src/frontend/go.mod].

## Related sources

| Source | What it holds for this component |
|---|---|
| microservices-demo `kubernetes-manifests/frontend.yaml` | Deployment, Services `frontend` and `frontend-external` |
| microservices-demo `helm-chart/templates/frontend.yaml` | Helm template |
| microservices-demo `kustomize/components/*` | Options that change the frontend: branding, base URL, non-public, single session, Istio gateway, assistant |
| microservices-demo `.github/release-cluster/` | Production ingress, certificate and Cloud Armor |

## Configuration

| Env var | Purpose | Default |
|---|---|---|
| `PORT` | Listen port | `8080` [microservices-demo:src/frontend/main.go#L127-L130] |
| `LISTEN_ADDR` | Listen address | empty (all) [microservices-demo:src/frontend/main.go#L131] |
| `BASE_URL` | Path prefix for every route | empty [microservices-demo:src/frontend/main.go#L111] |
| `PRODUCT_CATALOG_SERVICE_ADDR`, `CURRENCY_SERVICE_ADDR`, `CART_SERVICE_ADDR`, `RECOMMENDATION_SERVICE_ADDR`, `CHECKOUT_SERVICE_ADDR`, `SHIPPING_SERVICE_ADDR`, `AD_SERVICE_ADDR`, `SHOPPING_ASSISTANT_SERVICE_ADDR` | Service addresses; required | see manifest [microservices-demo:kubernetes-manifests/frontend.yaml#L69-L84] |
| `ENABLE_TRACING`, `COLLECTOR_SERVICE_ADDR` | OpenTelemetry tracing | off [microservices-demo:src/frontend/main.go#L113-L118] |
| `ENABLE_PROFILER` | Cloud Profiler | `0` [microservices-demo:kubernetes-manifests/frontend.yaml#L89-L90] |
| `ENABLE_SINGLE_SHARED_SESSION` | Everyone shares one session id | off [microservices-demo:src/frontend/middleware.go#L90-L92] |
| `CYMBAL_BRANDING`, `ENABLE_ASSISTANT`, `FRONTEND_MESSAGE`, `ENV_PLATFORM`, `PACKAGING_SERVICE_URL` | Optional display features | commented out [microservices-demo:kubernetes-manifests/frontend.yaml#L87-L99] |

## Build, run and test

- Docker: Go 1.27 build → `gcr.io/distroless/static`, exposes 8080 [microservices-demo:src/frontend/Dockerfile#L43-L44].
- Tests: `go test` in `src/frontend/validator` runs in CI [microservices-demo:.github/workflows/ci-pr.yaml#L54-L58].
- Locally: `skaffold dev`, then `kubectl port-forward deployment/frontend 8080:8080` [microservices-demo:docs/development-guide.md#L112-L120].

## Publishes

Image `frontend`, in releases `us-central1-docker.pkg.dev/online-boutique-ci/microservices-demo/frontend:<version>` [microservices-demo:release/kubernetes-manifests.yaml#L505].

## Where it runs and how to observe it

| Environment | Cluster / namespace | Deployed by | Public route |
|---|---|---|---|
| Local | local cluster | `skaffold run` [microservices-demo:docs/development-guide.md#L112] | port-forward to `localhost:8080` |
| PR preview | `prs-gke-cluster` / `pr<N>` | deploy-pr workflow [microservices-demo:.github/workflows/deploy-pr.yaml#L116] | `frontend-external` IP, posted on the PR [microservices-demo:.github/workflows/deploy-pr.yaml#L138-L174] |
| Production | `online-boutique-release` | `kubectl apply -f release/kubernetes-manifests.yaml` [microservices-demo:docs/releasing/README.md#L84-L88] | cymbal-shops.retail.cymbal.dev via GKE Ingress; `frontend-external` removed [microservices-demo:docs/releasing/README.md#L90-L97] |

**Logs:** JSON on stdout, fields `timestamp`, `severity`, `message` [microservices-demo:src/frontend/main.go#L93-L103]. No log, dashboard or alert systems are configured in the T0.

## Notes and gotchas

- Health probes send a fake session cookie (`x-readiness-probe`, `x-liveness-probe`) so probes don't create sessions [microservices-demo:kubernetes-manifests/frontend.yaml#L50-L65].
- `robots.txt` disallows all crawling [microservices-demo:src/frontend/main.go#L160].
- The `/bot` handler prints the full assistant response to stdout with `fmt.Printf` [microservices-demo:src/frontend/handlers.go#L484-L485].
