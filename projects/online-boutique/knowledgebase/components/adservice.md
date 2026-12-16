---
title: adservice
summary: "Java gRPC service that returns text ads for given category keywords from a hard-coded list of 7 ads, or 2 random ads when nothing matches."
sources: [microservices-demo]
updated: 2026-12-14
---

# adservice

adservice supplies the small text adverts shown on product pages, such as "Mug for sale. Buy two, get third one for free". The ads are fixed in the code and matched to the product's category [microservices-demo:README.md#L36], [microservices-demo:src/adservice/src/main/java/hipstershop/AdService.java#L149-L193].

## Responsibility

`GetAds(context_keys)`: for each keyword, return the ads in that category. If there are no keywords or no match, return 2 random ads [microservices-demo:src/adservice/src/main/java/hipstershop/AdService.java#L94-L136], [microservices-demo:src/adservice/src/main/java/hipstershop/AdService.java#L46].

| Category | Ad |
|---|---|
| clothing | Tank top, 20% off |
| accessories | Watch, buy one get second free |
| footwear | Loafers, buy one get second free |
| hair | Hairdryer, 50% off |
| decor | Candle holder, 30% off |
| kitchen | Bamboo glass jar 10% off; Mug buy two get third free |

Source: [microservices-demo:src/adservice/src/main/java/hipstershop/AdService.java#L150-L192].

## What it is

- **Role:** service, internal gRPC API (inferred).
- **Exposure:** internal. Only [frontend](frontend.md) calls it, passing the product's categories [microservices-demo:src/frontend/handlers.go#L199].

## Structure

| Path | What it does |
|---|---|
| `src/main/java/hipstershop/AdService.java` | Server, handler, ad list |
| `src/main/java/hipstershop/AdServiceClient.java` | Test client |
| `src/main/resources/log4j2.xml` | Logging config |
| `build.gradle` | Gradle build, Java 21 [microservices-demo:src/adservice/build.gradle#L23] |

## Entry points and interfaces

gRPC `hipstershop.AdService/GetAds` on port 9555 [microservices-demo:protos/demo.proto#L243-L262], [microservices-demo:src/adservice/src/main/java/hipstershop/AdService.java#L54].

## Dependencies

None at runtime. Libraries: grpc-java, Guava, Log4j 2, Jackson [microservices-demo:src/adservice/build.gradle#L47].

## Related sources

| Source | What it holds |
|---|---|
| microservices-demo `kubernetes-manifests/adservice.yaml` | Deployment, Service, ServiceAccount |

## Configuration

| Env var | Purpose | Default |
|---|---|---|
| `PORT` | Listen port | `9555` [microservices-demo:src/adservice/src/main/java/hipstershop/AdService.java#L54] |

## Build, run and test

Docker: Temurin 25 JDK build → Temurin 25 JRE alpine, exposes 9555 [microservices-demo:src/adservice/Dockerfile#L18], [microservices-demo:src/adservice/Dockerfile#L31], [microservices-demo:src/adservice/Dockerfile#L43-L44]. No tests in CI.

## Publishes

Image `adservice` [microservices-demo:release/kubernetes-manifests.yaml#L52].

## Where it runs and how to observe it

Same environments as all services ([frontend](frontend.md#where-it-runs-and-how-to-observe-it)). Logs `received ad request (context_words=…)` [microservices-demo:src/adservice/src/main/java/hipstershop/AdService.java#L98]. It has the largest memory request of the services, 180Mi [microservices-demo:kubernetes-manifests/adservice.yaml#L54-L58].

## Notes and gotchas

- The build targets Java 21 (`sourceCompatibility`) but runs on a Java 25 runtime image [microservices-demo:src/adservice/build.gradle#L23], [microservices-demo:src/adservice/Dockerfile#L31].
