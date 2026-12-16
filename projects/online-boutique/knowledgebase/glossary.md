---
title: Glossary
summary: "Project names (hipstershop, Cymbal Shops, redis-cart) and the technical terms used across the knowledge base, explained for non-engineers."
sources: [microservices-demo]
updated: 2026-12-14
---

# Glossary

| Term | Meaning | Where it appears |
|---|---|---|
| Online Boutique | The name of this demo shop | [microservices-demo:README.md#L6] |
| hipstershop | The project's old internal name, still the gRPC package and Java package | [microservices-demo:protos/demo.proto#L17] |
| Cymbal Shops | Google Cloud's fictitious company; an optional branding of the shop. Production runs at cymbal-shops.retail.cymbal.dev | [microservices-demo:kustomize/components/cymbal-branding/README.md], [microservices-demo:docs/releasing/README.md#L97] |
| redis-cart | The in-cluster Redis database holding carts | [microservices-demo:kubernetes-manifests/cartservice.yaml#L90-L156] |
| Session id | The anonymous id in the `shop_session-id` cookie; used as the user id | [microservices-demo:src/frontend/middleware.go#L85-L111] |
| Golden user journey | Deploying the default config on a kind cluster; must always work | [microservices-demo:docs/product-requirements.md#L13-L21] |
| Microservice | A small program that does one job and talks to the others over the network | [architecture](architecture.md) |
| gRPC | A way for programs to call each other over the network with typed messages, defined in `.proto` files | [microservices-demo:protos/demo.proto] |
| Protocol Buffers (proto) | The format gRPC messages are defined in | [microservices-demo:protos/demo.proto] |
| Kubernetes | Software that runs and restarts containers across machines | [infrastructure](infrastructure.md) |
| GKE / Autopilot | Google's managed Kubernetes; in Autopilot mode Google also manages the machines | [microservices-demo:terraform/main.tf#L45-L46] |
| Container image | A packaged program with everything it needs to run | [build and deploy](build-and-deploy.md) |
| Kustomize component | An optional add-on to the deployment, switched on by listing it | [microservices-demo:kustomize/README.md#L1-L3] |
| Helm chart | Another packaging of the deployment, with settings in `values.yaml` | [microservices-demo:helm-chart/values.yaml] |
| Skaffold | A tool that builds all images and deploys them in one command | [microservices-demo:docs/development-guide.md#L9] |
| Service mesh / Istio | A layer that encrypts and controls traffic between services | [microservices-demo:kustomize/components/service-mesh-istio/README.md#L1-L3] |
| LoadBalancer | A Kubernetes Service type that gets a public IP address | [microservices-demo:kubernetes-manifests/frontend.yaml#L124-L136] |
| ClusterIP | A Kubernetes Service reachable only inside the cluster | [microservices-demo:kubernetes-manifests/checkoutservice.yaml#L84] |
| NetworkPolicy | A firewall rule between pods | [microservices-demo:kustomize/components/network-policies/README.md] |
| Mock | A stand-in that behaves as if real but does nothing real (payment, shipping, email) | [microservices-demo:README.md#L31-L33] |
| Locust | A load-testing tool that simulates users | [microservices-demo:src/loadgenerator/locustfile.py#L18] |
| OpenTelemetry (OTel) | A standard for collecting traces and metrics | [microservices-demo:src/checkoutservice/main.go#L38-L42] |
| Memorystore, Spanner, AlloyDB | Google-managed databases (Redis, globally distributed SQL, PostgreSQL) | [microservices-demo:kustomize/README.md#L76-L82] |
| Gemini | Google's AI model, used by the optional assistant | [microservices-demo:src/shoppingassistantservice/shoppingassistantservice.py#L72] |
| PR preview | A temporary copy of the shop deployed for a pull request | [microservices-demo:.github/workflows/deploy-pr.yaml#L15] |
| ADR | Architecture decision record; none in this repo | [decisions](decisions.md) |
