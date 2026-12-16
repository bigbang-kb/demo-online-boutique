---
title: Open questions
summary: "What the sources don't answer or contradict: production database, service count, currency rates, broken doc links, security risks noticed, and missing ops material."
sources: [microservices-demo]
updated: 2026-12-14
---

# Open questions

These are the things bigbang couldn't determine from the sources, and the places where the sources contradict themselves. Each is a gap worth documenting. Code owners who could answer: `@GoogleCloudPlatform/devrel-flagship-app-maintainers` [microservices-demo:.github/CODEOWNERS].

## Unknown

1. **Which cart store does production use?** The release manifests default to in-cluster Redis, and the production setup docs don't mention a database [microservices-demo:kubernetes-manifests/cartservice.yaml#L50-L51], [microservices-demo:docs/releasing/README.md#L73-L97], [microservices-demo:.github/release-cluster/README.md]. If it's `redis-cart` without a volume, carts are lost when the pod restarts (inferred).
2. **Environments aren't declared.** Local, PR preview, CI and production are inferred from workflows and docs. The T0 has no `environments` block; adding one would make the per-environment tables authoritative.
3. **Production namespace and access.** The docs name the cluster `online-boutique-release` but not the namespace, or who may deploy [microservices-demo:docs/releasing/README.md#L77-L82].
4. **How CI authenticates to Google Cloud** for PR and main deploys wasn't determined at standard depth [microservices-demo:.github/workflows/deploy-pr.yaml].
5. **No dashboards, alerts, SLOs or on-call** are defined anywhere in the repo. See [operations](operations.md).
6. **No data schema management.** There are no migrations for the Spanner or AlloyDB cart tables [microservices-demo:src/cartservice/src/cartstore/SpannerCartStore.cs#L25].
7. **Real email sending** isn't implemented ("non-dummy mode not implemented yet"). Is it planned? [microservices-demo:src/emailservice/email_server.py#L124]
8. **Where is the Helm chart published?** The release workflow packages it, but the destination wasn't read [microservices-demo:docs/releasing/README.md#L41].
9. **Proto copies.** cartservice and paymentservice carry their own copies of the contract. Are they kept in sync with `protos/demo.proto`? [microservices-demo:src/cartservice/src/protos/Cart.proto], [microservices-demo:src/paymentservice/proto/demo.proto]

## Contradictions

10. **11 or 12 services?** The README says "11 microservices" [microservices-demo:README.md#L17-L18]. The repo builds 12 images, including the optional shoppingassistantservice [microservices-demo:skaffold.yaml#L26-L49].
11. **Live or bundled exchange rates?** The README says rates are "fetched from European Central Bank" [microservices-demo:README.md#L30]. The code reads a bundled JSON file [microservices-demo:src/currencyservice/server.js#L105-L112].
12. **Missing `service-accounts` component.** The Istio README tells you to include it for AuthorizationPolicies, but no such component exists in `kustomize/components/` [microservices-demo:kustomize/components/service-mesh-istio/README.md#L160].
13. **Broken docs link.** The release-cluster README links to `/docs/releasing#10-deploy-…`; the releasing doc has no such section now [microservices-demo:.github/release-cluster/README.md#L5], [microservices-demo:docs/releasing/README.md#L73].
14. **The Kustomize README lists 12 variations, but 15 components exist.** `custom-base-url`, `shopping-assistant` and `without-loadgenerator` are missing from its list [microservices-demo:kustomize/README.md#L70-L90].

## Security risks noticed (see [security](security.md#risks-noticed))

15. AlloyDB cart store builds SQL from strings that include the session cookie value [microservices-demo:src/cartservice/src/cartstore/AlloyDBCartStore.cs#L69]. Intended for a demo?
16. AlloyDB connects as the `postgres` superuser (TODO in code) [microservices-demo:src/cartservice/src/cartstore/AlloyDBCartStore.cs#L42-L44].
17. The production SSL policy allows TLS 1.0 [microservices-demo:.github/release-cluster/README.md#L50-L52]. Deliberate?
18. Shopper email addresses are written to logs [microservices-demo:src/checkoutservice/main.go#L274-L276], [microservices-demo:src/emailservice/email_server.py#L110].

## Empty sections

- `apis/` has no OpenAPI spec. The storefront routes come from code.
- `decisions.md`: there are no ADRs.
