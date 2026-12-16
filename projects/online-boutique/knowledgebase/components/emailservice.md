---
title: emailservice
summary: "Python gRPC mock email service: accepts order-confirmation requests and only logs them; real sending is not implemented."
sources: [microservices-demo]
updated: 2026-12-14
---

# emailservice

emailservice is meant to send the order confirmation email. Today it only writes a log line saying a confirmation was requested. Real sending is not implemented [microservices-demo:README.md#L33], [microservices-demo:src/emailservice/email_server.py#L108-L124].

## Responsibility

`SendOrderConfirmation(email, order)`. In dummy mode it logs `A request to send order confirmation email to <email> has been received.` [microservices-demo:src/emailservice/email_server.py#L108-L111]. The service always starts in dummy mode [microservices-demo:src/emailservice/email_server.py#L200].

A non-dummy `EmailService` class exists, which renders `templates/confirmation.html` with Jinja2 [microservices-demo:src/emailservice/email_server.py#L45-L50], [microservices-demo:src/emailservice/email_server.py#L61-L99]. Starting it raises "non-dummy mode not implemented yet" [microservices-demo:src/emailservice/email_server.py#L124].

## What it is

- **Role:** service, internal gRPC API; a mock of an email provider (inferred).
- **Exposure:** internal. Only [checkoutservice](checkoutservice.md) calls it.

## Structure

| Path | What it does |
|---|---|
| `email_server.py` | Server, dummy and real service classes |
| `templates/confirmation.html` | Email template (unused in dummy mode) |
| `email_client.py` | Test client |
| `logger.py` | JSON logger |

## Entry points and interfaces

gRPC `hipstershop.EmailService/SendOrderConfirmation` [microservices-demo:protos/demo.proto#L199-L219]. The container listens on 8080; the Kubernetes Service exposes **port 5000** → 8080, and checkout calls `emailservice:5000` [microservices-demo:kubernetes-manifests/emailservice.yaml#L82-L83], [microservices-demo:kubernetes-manifests/checkoutservice.yaml#L63-L64].

## Dependencies

None at runtime.

## Related sources

| Source | What it holds |
|---|---|
| microservices-demo `kubernetes-manifests/emailservice.yaml` | Deployment, Service |

## Configuration

| Env var | Purpose | Default |
|---|---|---|
| `PORT` | Listen port | `8080` [microservices-demo:src/emailservice/email_server.py#L129] |
| `DISABLE_PROFILER` | Turn off Cloud Profiler | `1` [microservices-demo:kubernetes-manifests/emailservice.yaml#L52-L53] |

## Build, run and test

Docker: Python 3.14 alpine, `python email_server.py`, exposes 8080 [microservices-demo:src/emailservice/Dockerfile#L53-L54]. No tests in CI.

## Publishes

Image `emailservice` [microservices-demo:release/kubernetes-manifests.yaml#L356].

## Where it runs and how to observe it

Same environments as all services ([frontend](frontend.md#where-it-runs-and-how-to-observe-it)).

## Notes and gotchas

- Logs the shopper's email address for every order [microservices-demo:src/emailservice/email_server.py#L110]. That is personal data in logs.
- The port differs between container (8080) and Service (5000). Use the Service port when calling it.
