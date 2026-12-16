---
title: Security
summary: "No user accounts or API auth: anonymous session cookies, one public entry (frontend), plaintext gRPC inside the cluster unless Istio is used; pod hardening, optional network policies, production Cloud Armor; risks noticed in code."
sources: [microservices-demo]
updated: 2026-12-14
---

# Security

## In plain terms

Anyone can use the shop. There are no accounts and no passwords: each visitor gets an anonymous id stored in a browser cookie [microservices-demo:README.md#L27], [microservices-demo:src/frontend/middleware.go#L85-L111]. Only the website is reachable from the internet; the other services are only reachable inside the cluster [microservices-demo:kubernetes-manifests/frontend.yaml#L124-L136]. Payments and emails are simulated, so no real card is charged. Card numbers typed into the form do travel between services. Inside the cluster the services trust each other and don't check who is calling, unless the optional service mesh is switched on.

## Authentication

| Entry point | Mechanism | Source |
|---|---|---|
| Website (frontend) | None. Anonymous `shop_session-id` cookie, 48 h, a random UUID | [microservices-demo:src/frontend/middleware.go#L85-L111], [microservices-demo:src/frontend/main.go#L41-L44] |
| Internal gRPC | None. Insecure transport credentials | [microservices-demo:src/checkoutservice/main.go#L210-L220] |
| Assistant (`/bot` → shoppingassistantservice) | None. Plain HTTP inside the cluster | [microservices-demo:src/frontend/handlers.go#L464-L472] |
| Google Cloud APIs (Spanner, AlloyDB, Secret Manager, Gemini) | Google client libraries, credentials from the environment (Workload Identity suggested) | [microservices-demo:helm-chart/values.yaml#L24-L30], [microservices-demo:docs/development-guide.md#L21-L23] |

The session cookie is set without `Secure` or `HttpOnly` flags in the code read [microservices-demo:src/frontend/middleware.go#L97-L101].

## Access per API

| API | Who may call | Source |
|---|---|---|
| [Storefront web](apis/storefront-web.md) | Anyone who can reach the entry point | [microservices-demo:src/frontend/main.go#L149-L171] |
| [Shop gRPC](apis/shop-grpc.md) | Any pod in the cluster by default. With `network-policies`, only the intended callers. With Helm `authorizationPolicies`, Istio rules | [microservices-demo:kustomize/components/network-policies/network-policy-deny-all.yaml#L16-L23], [microservices-demo:helm-chart/values.yaml#L32-L42] |

## Internal and external exposure

- **External:** only the frontend, through `frontend-external`, the Istio gateway or the production Ingress ([storefront web](apis/storefront-web.md#gateway-exposure)).
- **Internal:** all other services are ClusterIP [microservices-demo:kubernetes-manifests/checkoutservice.yaml#L78-L90].
- **Production edge:** [microservices-demo:.github/release-cluster/README.md#L22-L53]
  - Cloud Armor policy `online-boutique-security-policy`, blocking XSS and Log4Shell (CVE-2021-44228/45046) patterns, with layer-7 DDoS defence and verbose logging;
  - SSL policy `online-boutique-ssl-policy`, profile COMPATIBLE, **minimum TLS 1.0**;
  - managed certificate.

## Workload hardening

- Each service runs under its own ServiceAccount [microservices-demo:kubernetes-manifests/adservice.yaml#L30], [microservices-demo:kubernetes-manifests/adservice.yaml#L86-L88].
- Pods run as non-root user 1000, with privilege escalation off, all Linux capabilities dropped and a read-only root filesystem [microservices-demo:kubernetes-manifests/frontend.yaml#L33-L46]. shoppingassistantservice has a writable root filesystem [microservices-demo:kustomize/components/shopping-assistant/shoppingassistantservice.yaml#L45].
- Images use distroless, chiseled or alpine bases pinned by digest [microservices-demo:src/checkoutservice/Dockerfile#L18], [microservices-demo:src/cartservice/src/Dockerfile#L36].
- Optional: NetworkPolicies (deny all, then allow per app), Istio sidecars and AuthorizationPolicies, seccomp `RuntimeDefault` [microservices-demo:helm-chart/values.yaml#L32-L60].

## Certificates and secrets handling

| Secret | Used by | Where it comes from |
|---|---|---|
| AlloyDB password | cartservice, productcatalogservice, shoppingassistantservice | Secret Manager, name in `ALLOYDB_SECRET_NAME` [microservices-demo:src/cartservice/src/cartstore/AlloyDBCartStore.cs#L32-L40], [microservices-demo:src/shoppingassistantservice/shoppingassistantservice.py#L35-L39] |
| `GOOGLE_API_KEY` (Gemini) | shoppingassistantservice | Plain env value in the manifest (placeholder in repo) [microservices-demo:kustomize/components/shopping-assistant/shoppingassistantservice.yaml#L51-L52] |
| `RELEASE_GCP_CREDENTIALS_JSON` / `GCP_CREDENTIALS_JSON` | release workflow | GitHub secrets [microservices-demo:.github/workflows/make-release.yaml#L68] |
| Production TLS certificate | Ingress | GKE ManagedCertificate [microservices-demo:.github/release-cluster/README.md#L62-L65] |

No Kubernetes Secrets are defined in the default manifests (inferred from the files read).

## Risks noticed

Facts from the code, for the team to judge. Each is also in [open questions](open-questions.md).

1. **SQL built from strings in the AlloyDB cart store.** `userId` and `productId` are inserted into the SQL text, and `userId` is the session cookie value [microservices-demo:src/cartservice/src/cartstore/AlloyDBCartStore.cs#L69], [microservices-demo:src/cartservice/src/cartstore/AlloyDBCartStore.cs#L81-L86], [microservices-demo:src/cartservice/src/cartstore/AlloyDBCartStore.cs#L113], [microservices-demo:src/frontend/middleware.go#L104-L105]. The Spanner store uses parameters instead [microservices-demo:src/cartservice/src/cartstore/SpannerCartStore.cs#L64].
2. **Database superuser.** The AlloyDB cart store connects as `postgres`; a TODO notes it [microservices-demo:src/cartservice/src/cartstore/AlloyDBCartStore.cs#L42-L44].
3. **Card data over plaintext gRPC** by default [microservices-demo:protos/demo.proto#L181-L186], [microservices-demo:src/checkoutservice/main.go#L210-L220].
4. **TLS 1.0 allowed** on the production SSL policy [microservices-demo:.github/release-cluster/README.md#L50-L52].
5. **Personal data in logs:** shopper email addresses are logged by checkoutservice and emailservice [microservices-demo:src/checkoutservice/main.go#L274-L276], [microservices-demo:src/emailservice/email_server.py#L110].
6. **API key as a plain env var** for the assistant [microservices-demo:kustomize/components/shopping-assistant/shoppingassistantservice.yaml#L51-L52].

Reporting vulnerabilities: see `.github/SECURITY.md` [microservices-demo:.github/SECURITY.md].

## Shared security libraries and platforms in use

None. See [platforms](platforms.md).
