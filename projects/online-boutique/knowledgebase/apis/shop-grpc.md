---
title: Shop gRPC API
summary: "The internal gRPC contract in protos/demo.proto (package hipstershop): 9 services, their operations, owners, callers and main message types."
sources: [microservices-demo]
updated: 2026-12-14
---

# Shop gRPC API

This is the contract the services use to talk to each other. It is internal: shoppers never call it, only the services inside the cluster do. Everything is defined in one file, `protos/demo.proto` [microservices-demo:protos/demo.proto].

## Overview

- **Style:** gRPC with Protocol Buffers v3, package `hipstershop` [microservices-demo:protos/demo.proto#L15-L19].
- **Auth:** none. Clients connect with insecure (plaintext) credentials [microservices-demo:src/checkoutservice/main.go#L210-L220]. See [security](../security.md).
- **Version:** unversioned, single file.
- **Health:** each service also implements `grpc.health.v1.Health` [microservices-demo:protos/grpc/health/v1/health.proto].

## Operations

| Service / method | Purpose | Owner | Called by |
|---|---|---|---|
| `CartService/AddItem`, `GetCart`, `EmptyCart` | Cart per user id | [cartservice](../components/cartservice.md) | frontend, checkoutservice |
| `RecommendationService/ListRecommendations` | Up to 5 product ids | [recommendationservice](../components/recommendationservice.md) | frontend |
| `ProductCatalogService/ListProducts`, `GetProduct`, `SearchProducts` | Catalogue | [productcatalogservice](../components/productcatalogservice.md) | frontend, checkoutservice, recommendationservice |
| `ShippingService/GetQuote`, `ShipOrder` | Shipping cost, tracking id | [shippingservice](../components/shippingservice.md) | frontend, checkoutservice |
| `CurrencyService/GetSupportedCurrencies`, `Convert` | Currency conversion | [currencyservice](../components/currencyservice.md) | frontend, checkoutservice |
| `PaymentService/Charge` | Mock card charge | [paymentservice](../components/paymentservice.md) | checkoutservice |
| `EmailService/SendOrderConfirmation` | Mock confirmation email | [emailservice](../components/emailservice.md) | checkoutservice |
| `CheckoutService/PlaceOrder` | Place an order | [checkoutservice](../components/checkoutservice.md) | frontend |
| `AdService/GetAds` | Text ads by keyword | [adservice](../components/adservice.md) | frontend |

Definitions: [microservices-demo:protos/demo.proto#L23-L27], [microservices-demo:protos/demo.proto#L56-L58], [microservices-demo:protos/demo.proto#L71-L75], [microservices-demo:protos/demo.proto#L107-L110], [microservices-demo:protos/demo.proto#L140-L143], [microservices-demo:protos/demo.proto#L177-L179], [microservices-demo:protos/demo.proto#L199-L201], [microservices-demo:protos/demo.proto#L224-L226], [microservices-demo:protos/demo.proto#L243-L245]. Callers: [microservices-demo:src/frontend/main.go#L141-L147], [microservices-demo:src/checkoutservice/main.go#L111-L123], [microservices-demo:src/recommendationservice/recommendation_server.py#L73].

## Addresses (default manifests)

| Service | Address |
|---|---|
| cartservice | `cartservice:7070` |
| productcatalogservice | `productcatalogservice:3550` |
| currencyservice | `currencyservice:7000` |
| shippingservice | `shippingservice:50051` |
| paymentservice | `paymentservice:50051` |
| emailservice | `emailservice:5000` |
| checkoutservice | `checkoutservice:5050` |
| recommendationservice | `recommendationservice:8080` |
| adservice | `adservice:9555` |

Source: [microservices-demo:kubernetes-manifests/frontend.yaml#L69-L84], [microservices-demo:kubernetes-manifests/checkoutservice.yaml#L57-L68].

## Main models

- **Money:** `currency_code` (ISO 4217), `units` (int64), `nanos` (int32, 10⁻⁹ units, same sign as units) [microservices-demo:protos/demo.proto#L145-L161].
- **Product:** id, name, description, picture, `price_usd`, categories [microservices-demo:protos/demo.proto#L77-L87].
- **Address:** street, city, state, country, `zip_code` (int32) [microservices-demo:protos/demo.proto#L130-L136].
- **CreditCardInfo:** number, CVV, expiry year and month [microservices-demo:protos/demo.proto#L181-L186].
- **PlaceOrderRequest:** user_id, user_currency, address, email, credit_card [microservices-demo:protos/demo.proto#L228-L235].
- **OrderResult:** order_id, shipping_tracking_id, shipping_cost, shipping_address, items [microservices-demo:protos/demo.proto#L208-L214].

## Consumers

Only services in this repo. No external callers are configured.

## Differences between spec and implementation

- cartservice uses its own `src/protos/Cart.proto`, and paymentservice its own copy under `proto/`, instead of the root file [microservices-demo:src/cartservice/src/protos/Cart.proto], [microservices-demo:src/paymentservice/proto/demo.proto]. Whether the copies match the root contract was not checked (standard depth).
- `RecommendationService` receives `user_id` but ignores it [microservices-demo:src/recommendationservice/recommendation_server.py#L70-L86].
