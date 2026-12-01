# E-Commerce Payment Service

> The payment microservice of an e-commerce clone, built with **Spring Boot 3.3** and **Java 21**. It generates hosted **payment links** through the **Stripe** and **Razorpay** payment gateways using the **Strategy design pattern**.

![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.0-brightgreen)
![Stripe](https://img.shields.io/badge/Gateway-Stripe-635bff)
![Razorpay](https://img.shields.io/badge/Gateway-Razorpay-0c2451)
![Build](https://img.shields.io/badge/Build-Maven-red)

---

## Table of Contents

1. [Overview](#1-overview)
2. [Features](#2-features)
3. [Tech Stack](#3-tech-stack)
4. [System Architecture](#4-system-architecture)
5. [Project Structure](#5-project-structure)
6. [Data Model](#6-data-model)
7. [API Reference](#7-api-reference)
8. [Flow Diagrams](#8-flow-diagrams)
9. [Design Document](#9-design-document)
10. [Configuration](#10-configuration)
11. [Getting Started](#11-getting-started)
12. [Testing](#12-testing)
13. [Author](#13-author)

---

## 1. Overview

This service owns the **payment initiation** step of the e-commerce platform:

- it accepts a payment request (customer details, order id and amount),
- it hands the request to a payment gateway through a common `PaymentGateway` interface,
- it returns a **payment link** (a URL on a page hosted by the gateway) where the customer completes the payment,
- it exposes a **webhook endpoint** that receives event notifications posted by Stripe.

Two gateways are implemented, **Stripe** and **Razorpay**. A small chooser class decides which one handles a request, so the controller and service layers do not depend on a specific provider.

---

## 2. Features

| Area | Capability |
|------|------------|
| Payment link generation | `POST /payments/getPayLink` returns a gateway-hosted payment URL for an order |
| Multiple gateways | `StripePaymentGateway` and `RazorpayPaymentGateway` behind one `PaymentGateway` interface |
| Gateway selection | `PaymentGatewayStrategyChooser` returns the gateway to use (currently Stripe) |
| Stripe flow | Creates a Stripe **Price** (USD) and a Stripe **Payment Link** with a redirect after completion |
| Razorpay flow | Creates a Razorpay **Payment Link** (INR) with SMS and email notification, reminders and partial payment settings |
| Webhook intake | `POST /stripe-webhook` receives Stripe event payloads and prints them to the console |
| Configuration | Gateway keys read from `application.properties` |
| Logging | SLF4J logging (Lombok `@Slf4j`) in both gateway classes |

---

## 3. Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Java 21 |
| Framework | Spring Boot 3.3.0 (Web) |
| Payment SDKs | `stripe-java` 25.12.0, `razorpay-java` 1.4.6 |
| Utilities | Lombok, Spring DevTools |
| Testing | JUnit 5, Spring Boot Test |
| Build | Maven (wrapper included) |

---

## 4. System Architecture

### 4.1 Where this service fits

```mermaid
flowchart LR
    Client["Client / calling service<br/>(for example an order flow)"] -- "POST /payments/getPayLink" --> PS

    subgraph Platform["E-Commerce Microservices"]
        PS["Payment Service<br/>(this repo, default port 8080)"]
    end

    STRIPE["Stripe API<br/>Price + Payment Link"]
    RZP["Razorpay API<br/>Payment Link"]
    CUST["Customer browser"]

    PS -- "default gateway" --> STRIPE
    PS -- "alternate gateway" --> RZP
    PS -- "payment link URL" --> Client
    Client -- "share link" --> CUST
    CUST -- "pays on hosted page" --> STRIPE
    STRIPE -- "POST /stripe-webhook" --> PS
```

### 4.2 Internal layered architecture

```mermaid
flowchart TB
    subgraph Web["Web layer"]
        PC["PaymentController<br/>/payments/**"]
        WC["StripWebhookController<br/>/stripe-webhook"]
    end

    subgraph Service["Service layer"]
        PSV["PaymentService"]
    end

    subgraph Strategy["Gateway strategy layer"]
        CH["PaymentGatewayStrategyChooser"]
        PG{{"PaymentGateway"}}
        SG["StripePaymentGateway"]
        RG["RazorpayPaymentGateway"]
    end

    subgraph Config["Configuration"]
        RC["RazorpayConfig<br/>RazorpayClient bean"]
        PROPS["application.properties<br/>gateway keys"]
    end

    PC --> PSV
    PSV --> CH
    CH --> PG
    PG -.-> SG
    PG -.-> RG
    SG --> StripeAPI["Stripe API"]
    RG --> RZPAPI["Razorpay API"]
    RC --> RG
    PROPS --> RC
    PROPS --> SG
    StripeAPI -. "events" .-> WC
```

### 4.3 Strategy pattern

`PaymentService` calls `PaymentGatewayStrategyChooser.getPaymentGateway()` and uses whatever `PaymentGateway` comes back. Each gateway implements the same single method, `generatePayLink`.

```mermaid
classDiagram
    class PaymentController {
        +initiatePayment(InitiatePaymentRequestDTO) String
    }
    class PaymentService {
        +initiatePayment(name, email, phoneNumber, orderId, amount) String
    }
    class PaymentGatewayStrategyChooser {
        +getPaymentGateway() PaymentGateway
    }
    class PaymentGateway {
        <<interface>>
        +generatePayLink(name, email, phoneNumber, orderId, amount) String
    }
    class StripePaymentGateway {
        -String stripApiSecret
        +generatePayLink(...) String
        -createPrice(amount, orderId) Price
    }
    class RazorpayPaymentGateway {
        -RazorpayClient razorpay
        +generatePayLink(...) String
    }
    class StripWebhookController {
        +receiveWebhookEvents(String) void
    }

    PaymentController --> PaymentService
    PaymentService --> PaymentGatewayStrategyChooser
    PaymentGatewayStrategyChooser --> PaymentGateway
    PaymentGateway <|.. StripePaymentGateway
    PaymentGateway <|.. RazorpayPaymentGateway
```

### 4.4 Package responsibilities

| Package | Responsibility |
|---------|----------------|
| `controllers` | REST endpoints (`PaymentController`, `StripWebhookController`) |
| `services` | `PaymentService`, the business entry point for payment initiation |
| `paymentGateway` | `PaymentGateway` interface, the two gateway implementations and the chooser |
| `configuration` | `RazorpayConfig`, which creates the `RazorpayClient` bean |
| `dtos` | `InitiatePaymentRequestDTO`, the request body of the pay-link API |

---

## 5. Project Structure

```text
PaymentService
├── pom.xml
├── mvnw / mvnw.cmd
└── src
    ├── main
    │   ├── java/com/ecommerce/paymentservice
    │   │   ├── PaymentServiceApplication.java
    │   │   ├── configuration
    │   │   │   └── RazorpayConfig.java
    │   │   ├── controllers
    │   │   │   ├── PaymentController.java
    │   │   │   └── StripWebhookController.java
    │   │   ├── dtos
    │   │   │   └── InitiatePaymentRequestDTO.java
    │   │   ├── paymentGateway
    │   │   │   ├── PaymentGateway.java
    │   │   │   ├── PaymentGatewayStrategyChooser.java
    │   │   │   ├── StripePaymentGateway.java
    │   │   │   └── RazorpayPaymentGateway.java
    │   │   └── services
    │   │       └── PaymentService.java
    │   └── resources
    │       └── application.properties
    └── test/java/com/ecommerce/paymentservice
        └── PaymentServiceApplicationTests.java
```

---

## 6. Data Model

This service does **not use a database**. It keeps no entities of its own, and payment state lives with the gateways (Stripe and Razorpay). The only data structure is the request object.

### 6.1 Request object

```mermaid
classDiagram
    class InitiatePaymentRequestDTO {
        -String name
        -String email
        -String phoneNumber
        -Long amount
        -String orderId
    }
```

| Field | Type | Meaning |
|-------|------|---------|
| `name` | `String` | Customer name |
| `email` | `String` | Customer email |
| `phoneNumber` | `String` | Customer phone number |
| `amount` | `Long` | Amount to collect, in the smallest currency unit |
| `orderId` | `String` | Identifier of the order being paid for |

### 6.2 How the request fields are used by each gateway

| Request field | Stripe | Razorpay |
|---------------|--------|----------|
| `amount` | Unit amount of the created Price | `amount` of the payment link |
| `orderId` | Name of the Price's product | `reference_id` and the text of the link description |
| `email` | Not sent | `customer.email` |
| `name`, `phoneNumber` | Not sent | `customer` block of the payment link |
| Currency | `usd` | `INR` |

---

## 7. API Reference

Base URL: `http://localhost:8080` (the port is not set in `application.properties`, so Spring Boot's default applies).

### 7.1 Endpoint summary

| Method | Endpoint | Purpose | Request body | Response |
|--------|----------|---------|--------------|----------|
| `POST` | `/payments/getPayLink` | Generate a payment link for an order | `InitiatePaymentRequestDTO` (JSON) | Payment link URL as plain text |
| `POST` | `/stripe-webhook` | Receive Stripe event notifications | Raw event payload (text) | Empty `200` response |

### 7.2 Request and response objects

**`InitiatePaymentRequestDTO` (request body of `/payments/getPayLink`)**
```json
{
  "name": "Manoj Singh",
  "email": "customer@example.com",
  "phoneNumber": "9999999999",
  "amount": 5000,
  "orderId": "ORD-1001"
}
```

**Response (plain text)**
```text
https://buy.stripe.com/test_xxxxxxxxxxxx
```

**Webhook request** is the JSON event that Stripe posts (for example `checkout.session.completed`). The controller reads it as a raw `String` and prints it to the console.

### 7.3 Examples

**Generate a payment link**
```bash
curl -X POST http://localhost:8080/payments/getPayLink \
  -H "Content-Type: application/json" \
  -d '{"name":"Manoj Singh","email":"customer@example.com","phoneNumber":"9999999999","amount":5000,"orderId":"ORD-1001"}'
```

**Send a sample event to the webhook**
```bash
curl -X POST http://localhost:8080/stripe-webhook \
  -H "Content-Type: application/json" \
  -d '{"type":"checkout.session.completed","data":{"object":{"id":"cs_test_123"}}}'
```

### 7.4 Error behaviour

`PaymentController` has no exception handler of its own. When a gateway call fails, the gateway class logs the error and throws a `RuntimeException`, so Spring Boot's default error response (HTTP `500`) is returned to the caller.

---

## 8. Flow Diagrams

### 8.1 Generate pay link (Stripe, the active gateway)

```mermaid
sequenceDiagram
    autonumber
    actor C as Client
    participant PC as PaymentController
    participant PS as PaymentService
    participant CH as PaymentGatewayStrategyChooser
    participant SG as StripePaymentGateway
    participant ST as Stripe API

    C->>PC: POST /payments/getPayLink {name, email, phoneNumber, amount, orderId}
    PC->>PS: initiatePayment(name, email, phoneNumber, orderId, amount)
    PS->>CH: getPaymentGateway()
    CH-->>PS: StripePaymentGateway
    PS->>SG: generatePayLink(...)
    SG->>SG: set Stripe.apiKey from stripe.api.secret
    SG->>ST: Price.create(usd, unitAmount = amount, product name = orderId)
    ST-->>SG: Price (id)
    SG->>ST: PaymentLink.create(line item = price id, quantity 1, redirect after completion)
    ST-->>SG: PaymentLink (url)
    SG-->>PS: payment link URL
    PS-->>PC: payment link URL
    PC-->>C: 200 payment link URL
```

### 8.2 Generate pay link (Razorpay implementation)

```mermaid
sequenceDiagram
    autonumber
    participant PS as PaymentService
    participant RG as RazorpayPaymentGateway
    participant RC as RazorpayClient (bean)
    participant RZ as Razorpay API

    PS->>RG: generatePayLink(name, email, phoneNumber, orderId, amount)
    RG->>RG: build JSON request (amount, INR, reference_id, customer, notify, callback)
    RG->>RC: paymentLink.create(request)
    RC->>RZ: create payment link
    RZ-->>RC: PaymentLink
    RC-->>RG: PaymentLink
    RG->>RG: read short_url
    RG-->>PS: short URL
```

### 8.3 Gateway selection

```mermaid
flowchart TD
    A(["PaymentService.initiatePayment"]) --> B["PaymentGatewayStrategyChooser.getPaymentGateway"]
    B --> C{"Which gateway<br/>does the chooser return?"}
    C -- "Stripe (current)" --> D["StripePaymentGateway.generatePayLink"]
    C -- "Razorpay (alternate line in chooser)" --> E["RazorpayPaymentGateway.generatePayLink"]
    D --> F(["Payment link URL"])
    E --> F
```

### 8.4 Stripe pay-link creation flowchart

```mermaid
flowchart TD
    A(["generatePayLink"]) --> B["Set Stripe.apiKey"]
    B --> C["createPrice<br/>currency usd, unit amount, product name = orderId"]
    C --> D{"Price created?"}
    D -- No --> E1["Log error<br/>throw RuntimeException"]
    D -- Yes --> F["Build PaymentLinkCreateParams<br/>line item + redirect after completion"]
    F --> G["PaymentLink.create"]
    G --> H{"Link created?"}
    H -- No --> E2["Log error<br/>throw RuntimeException"]
    H -- Yes --> OK(["Return payment link URL"])
```

### 8.5 End-to-end payment journey

```mermaid
flowchart LR
    S1["1. Client calls<br/>/payments/getPayLink"] --> S2["2. Service creates<br/>link at the gateway"]
    S2 --> S3["3. Link URL returned<br/>to the client"]
    S3 --> S4["4. Customer opens the link<br/>on the gateway page"]
    S4 --> S5["5. Customer pays"]
    S5 --> S6["6. Customer is redirected<br/>after completion"]
    S5 --> S7["7. Stripe posts an event to<br/>/stripe-webhook"]
    S7 --> S8["8. Service prints the<br/>event payload"]
```

### 8.6 Webhook intake

```mermaid
sequenceDiagram
    autonumber
    participant ST as Stripe
    participant WC as StripWebhookController
    participant LOG as Console

    ST->>WC: POST /stripe-webhook (event JSON)
    WC->>LOG: System.out.println(event)
    WC-->>ST: 200 OK
```

---

## 9. Design Document

### 9.1 Goals

- Give the platform a single place to start a payment for an order.
- Keep the controller and service independent of any payment provider, using a common `PaymentGateway` interface.
- Support more than one provider (Stripe and Razorpay) through the same call.
- Use hosted payment links so card details are collected on the gateway's page.

### 9.2 Scope of this version

- The service creates payment links and receives Stripe webhook events.
- Payment records are held by the gateways. The service has no database.
- The Stripe webhook controller prints the received payload to the console.
- The gateway to use is decided inside `PaymentGatewayStrategyChooser`; it currently returns `StripePaymentGateway`, and the Razorpay line is commented out there.
- Authentication and authorisation are not part of this service.

### 9.3 Key design decisions

| # | Decision | Rationale | Trade-off |
|---|----------|-----------|-----------|
| 1 | **Strategy pattern** (`PaymentGateway` interface) | A new provider is added by writing one more implementation | One extra class per provider |
| 2 | **Chooser class** (`PaymentGatewayStrategyChooser`) | The choice of provider sits in one place | The choice is made in code |
| 3 | **Hosted payment links** | The gateway hosts the payment page and handles the payment details | The customer leaves the application to pay |
| 4 | **No local persistence** | Keeps the service stateless and simple | Payment status is available only from the gateways |
| 5 | **Gateway SDKs** (`stripe-java`, `razorpay-java`) | Typed builders and clients for the provider APIs | Two provider dependencies |
| 6 | **`RazorpayClient` as a Spring bean** | Created once from configuration and injected where needed | Needs the key and secret at startup |
| 7 | **Single request DTO for every gateway** | The caller sends the same body whichever provider is active | Each gateway uses only the fields it needs |
| 8 | **Keys from `application.properties`** | Simple configuration through `@Value` | Keys live in the properties file |
| 9 | **Webhook as a separate controller** | Inbound provider events are kept apart from outbound payment calls | Webhook handling is minimal |

### 9.4 Gateway comparison

| Aspect | Stripe (`StripePaymentGateway`) | Razorpay (`RazorpayPaymentGateway`) |
|--------|--------------------------------|-------------------------------------|
| SDK | `com.stripe:stripe-java` | `com.razorpay:razorpay-java` |
| Currency | `usd` | `INR` |
| API calls | 1. create Price 2. create Payment Link | 1. create Payment Link |
| Link returned | `PaymentLink.getUrl()` | `short_url` of the payment link |
| Order reference | Price product name = `orderId` | `reference_id` = `orderId` |
| After payment | Redirect to a URL set in code | `callback_url` with method `get` |
| Customer notification | Handled by Stripe | `notify.sms` and `notify.email` set to `true`, reminders enabled |
| Partial payment | Not configured | `accept_partial` is `true`, minimum first partial amount 100 |
| Credentials | `stripe.api.secret` (assigned to `Stripe.apiKey` on each call) | `razorpay.client.key` and `razorpay.client.secret` (used to build the client bean) |
| Event intake | `/stripe-webhook` | Not implemented |

### 9.5 Extending with another gateway

```mermaid
flowchart LR
    I{{"PaymentGateway<br/>generatePayLink"}} --> S["StripePaymentGateway"]
    I --> R["RazorpayPaymentGateway"]
    I --> N["Any further gateway<br/>implements the same method"]
    CH["PaymentGatewayStrategyChooser"] --> I
```

### 9.6 Non-functional considerations

| Concern | Current state |
|---------|---------------|
| Scalability | Stateless service, so several instances can run side by side |
| Availability | Depends on the Stripe or Razorpay API being reachable |
| Security | Hosted payment pages keep card entry on the gateway; provider keys come from configuration |
| Observability | SLF4J error logs in the gateway classes; webhook payloads printed to the console |
| Testability | Interface-based gateways; a context-load test (`PaymentServiceApplicationTests`) |

---

## 10. Configuration

`src/main/resources/application.properties`

| Property | Purpose |
|----------|---------|
| `spring.application.name` | Service name (`PaymentService`) |
| `razorpay.client.key` | Razorpay API key id (used by `RazorpayConfig`) |
| `razorpay.client.secret` | Razorpay API key secret (used by `RazorpayConfig`) |
| `stripe.api.secret` | Stripe secret API key (used by `StripePaymentGateway`) |
| `server.port` | Not set, so the Spring Boot default `8080` applies |

Values set in code:

| Item | Value |
|------|-------|
| Stripe currency | `usd` |
| Stripe redirect after completion | A fixed URL in `StripePaymentGateway` |
| Razorpay currency | `INR` |
| Razorpay callback | A fixed URL in `RazorpayPaymentGateway`, method `get` |
| Razorpay partial payment | Accepted, first minimum partial amount `100` |
| Razorpay expiry | `expire_by` epoch timestamp set in `RazorpayPaymentGateway` |

---

## 11. Getting Started

### 11.1 Prerequisites

- Java 21
- Maven 3.8+ (or the included `./mvnw`)
- A **Stripe** account with a secret API key (test mode keys are available from the Stripe dashboard)
- A **Razorpay** account with a key id and secret (test mode keys are available from the Razorpay dashboard)
- Internet access to reach the Stripe and Razorpay APIs

### 11.2 Configure the keys

Fill in `src/main/resources/application.properties`:

```properties
spring.application.name=PaymentService

razorpay.client.key=<your-razorpay-key-id>
razorpay.client.secret=<your-razorpay-key-secret>

stripe.api.secret=<your-stripe-secret-key>
```

The application builds the `RazorpayClient` bean at startup, so the two Razorpay properties are read when the application starts.

### 11.3 Build and run

```bash
# 1. Clone
git clone https://github.com/Manoj-RD-Singh/<repository-name>.git
cd <repository-name>

# 2. Run (starts on port 8080)
./mvnw spring-boot:run

# or build a jar
./mvnw clean package
java -jar target/PaymentService-0.0.1-SNAPSHOT.jar
```

### 11.4 Receive Stripe events locally (optional)

Stripe can deliver events to the webhook endpoint. One way to forward test events to a local run is the Stripe CLI:

```bash
stripe listen --forward-to localhost:8080/stripe-webhook
```

Each event appears in the console output of the service.

---

## 12. Testing

### 12.1 Automated tests

| Test class | Style | What it covers |
|------------|-------|----------------|
| `PaymentServiceApplicationTests` | Context test (`@SpringBootTest`) | The application context loads |

Run them with:

```bash
./mvnw test
```

### 12.2 Manual API test order

1. Start the application.
2. `POST /payments/getPayLink` with the sample body from section 7.2. The response is a Stripe payment link URL.
3. Open the URL in a browser and complete a test payment.
4. Check that the browser is redirected after completion.
5. With a Stripe event forwarded to `/stripe-webhook` (section 11.4), check that the event payload is printed in the console.

### 12.3 Test flow

```mermaid
flowchart LR
    T1["Start service"] --> T2["POST /payments/getPayLink"]
    T2 --> T3["Receive payment link URL"]
    T3 --> T4["Open link and pay with a test card"]
    T4 --> T5["Redirect after completion"]
    T4 --> T6["Stripe event reaches /stripe-webhook"]
    T6 --> T7["Payload printed in console"]
```

---

## 13. Author

**Manoj Singh** · [GitHub: Manoj-RD-Singh](https://github.com/Manoj-RD-Singh)

Part of the *E-Commerce Clone* microservices project.
