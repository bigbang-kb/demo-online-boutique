---
title: shoppingassistantservice
summary: "Optional Python/Flask AI assistant: takes a room photo and a request, asks Gemini to describe the room, finds matching products by vector search in AlloyDB, and answers with suggestions."
sources: [microservices-demo]
updated: 2026-12-14
---

# shoppingassistantservice

The shopping assistant is an optional extra. A shopper uploads a photo of a room and asks for ideas. The assistant describes the room's style with Google's Gemini AI, finds products in a similar style, and suggests some [microservices-demo:kustomize/components/shopping-assistant/README.md], [microservices-demo:src/shoppingassistantservice/shoppingassistantservice.py#L62-L102]. It is not part of the default deployment.

## Responsibility

`POST /` [microservices-demo:src/shoppingassistantservice/shoppingassistantservice.py#L65-L102]:

1. Ask Gemini (`gemini-1.5-flash`) to describe the room in the image [microservices-demo:src/shoppingassistantservice/shoppingassistantservice.py#L71-L72].
2. Similarity-search the product catalogue in an AlloyDB vector store, with embeddings from `models/embedding-001` [microservices-demo:src/shoppingassistantservice/shoppingassistantservice.py#L52-L55], [microservices-demo:src/shoppingassistantservice/shoppingassistantservice.py#L88-L91].
3. Ask Gemini again to write the answer from the matches [microservices-demo:src/shoppingassistantservice/shoppingassistantservice.py#L101-L102].

## What it is

- **Role:** service, HTTP (Flask), optional (inferred from being deployed only by the `shopping-assistant` Kustomize component) [microservices-demo:kustomize/components/shopping-assistant/shoppingassistantservice.yaml].
- **Exposure:** internal. ClusterIP Service on port 80 → 8080; the [frontend](frontend.md) proxies `/bot` to it [microservices-demo:kustomize/components/shopping-assistant/shoppingassistantservice.yaml#L76-L88], [microservices-demo:src/frontend/handlers.go#L451-L497].

## Structure

One file, `shoppingassistantservice.py`, plus `requirements.in` and its Dockerfile.

## Entry points and interfaces

HTTP POST `/` on 8080, JSON in and out [microservices-demo:src/shoppingassistantservice/Dockerfile#L45-L47].

## Dependencies

- Gemini API, through LangChain `ChatGoogleGenerativeAI` [microservices-demo:src/shoppingassistantservice/shoppingassistantservice.py#L22].
- AlloyDB (`AlloyDBVectorStore`) [microservices-demo:src/shoppingassistantservice/shoppingassistantservice.py#L41-L55].
- Secret Manager, for the database password [microservices-demo:src/shoppingassistantservice/shoppingassistantservice.py#L35-L39].

## Related sources

| Source | What it holds |
|---|---|
| microservices-demo `kustomize/components/shopping-assistant/` | Deployment, Service, frontend patch (`ENABLE_ASSISTANT`), setup scripts for AlloyDB and the product table [microservices-demo:kustomize/components/shopping-assistant/kustomization.yaml#L31], [microservices-demo:kustomize/components/shopping-assistant/scripts/1_deploy_alloydb_infra.sh] |

## Configuration

| Env var | Purpose | Default |
|---|---|---|
| `GOOGLE_API_KEY` | Gemini API key; set as a plain env value in the manifest | placeholder [microservices-demo:kustomize/components/shopping-assistant/shoppingassistantservice.yaml#L51] |
| `PROJECT_ID`, `REGION` | Google Cloud project | required [microservices-demo:src/shoppingassistantservice/shoppingassistantservice.py#L27-L28] |
| `ALLOYDB_DATABASE_NAME`, `ALLOYDB_TABLE_NAME`, `ALLOYDB_CLUSTER_NAME`, `ALLOYDB_INSTANCE_NAME`, `ALLOYDB_SECRET_NAME` | Vector store | required [microservices-demo:src/shoppingassistantservice/shoppingassistantservice.py#L29-L33] |

## Build, run and test

Docker: Python 3.14 slim, exposes 8080 [microservices-demo:src/shoppingassistantservice/Dockerfile#L18], [microservices-demo:src/shoppingassistantservice/Dockerfile#L45-L47]. No tests. Needs a Google Cloud project where you have the owner role [microservices-demo:kustomize/components/shopping-assistant/README.md].

## Publishes

Image `shoppingassistantservice` [microservices-demo:skaffold.yaml#L32-L33]. It is not in `release/kubernetes-manifests.yaml`.

## Where it runs and how to observe it

Only where the `shopping-assistant` component is enabled. No environment in the sources enables it.

## Notes and gotchas

- The API key is passed as a plain environment variable, not from a Kubernetes Secret [microservices-demo:kustomize/components/shopping-assistant/shoppingassistantservice.yaml#L51-L52].
- It prints the full vector-search prompt to stdout [microservices-demo:src/shoppingassistantservice/shoppingassistantservice.py#L89].
