# 🚀 Hyperscale Microservices Platform (Spring Boot + Kafka)

A **highly optimized, hyperscale-ready microservices platform** built using **Spring Boot**, **Apache Kafka**, and modern **system design techniques**.  
This project focuses on **performance, scalability, fault tolerance, and clean architecture** – not just CRUD APIs.

The platform simulates a **real-time commerce + payment system** similar to what large-scale companies (e-commerce, food delivery, fintech) use in production.

---

## 🎯 Objectives

- Design a **true microservices architecture** (no fake modular monolith)
- Use **event-driven communication** with Kafka
- Apply **core system design patterns**:
  - API Gateway, CQRS, Saga, Circuit Breaker, Event Sourcing (selective), Caching, Sharding-ready, Idempotency, Rate Limiting, Observability, etc.
- Make the application **cloud-native, containerized, and horizontally scalable**
- Deploy on **free or low-cost platforms** (Render/Fly.io/Railway + Upstash + Neon + MongoDB Atlas)

---

## 🧩 Domain Overview – "Real-Time Order & Payment Platform"

The system models a simplified version of:

- 🛒 Users browsing products
- 📦 Creating and managing orders
- 💳 Processing payments
- 📉 Updating inventory
- 📲 Sending real-time notifications
- 📊 Streaming events to analytics

---

## 🏗️ Microservices

Each microservice is **independently deployable** and has its **own database**.

- **API Gateway Service**
  - Single entry point, routing, auth, rate limiting, request logging

- **Auth Service**
  - User registration, login, JWT issuing, token validation

- **User Service**
  - Profile management, user preferences, account settings

- **Product Service**
  - Product catalog, search, pricing, availability

- **Order Service**
  - Order creation, status transitions, coordination of Saga for order lifecycle

- **Payment Service**
  - Payment authorization, capture, refund, payment status

- **Inventory Service**
  - Stock reservation, decrement, restocking

- **Notification Service**
  - Email/SMS/Push for order status, payment success/failure

- **Analytics Service**
  - Consumes all domain events, builds aggregated views (orders per day, revenue, failures, etc.)

- **Config & Discovery**
  - Config Server & Service Registry (e.g., Spring Cloud Config + Eureka/Consul)

---

## 🧠 System Design Techniques Used

### Architecture & Communication
- Microservices Architecture
- Event-Driven Architecture (Kafka)
- Asynchronous Communication
- CQRS (Command Query Responsibility Segregation) in selected flows
- API Gateway Pattern
- Database-per-service

### Reliability & Resilience
- Circuit Breakers (Resilience4j)
- Retries with Exponential Backoff
- Timeouts & Fallbacks
- Dead Letter Queues (DLQ) in Kafka
- Idempotent Consumers & Producers
- Outbox Pattern (optional)

### Scalability & Performance
- Horizontal scaling with stateless services
- Kafka partitioning & consumer groups
- Caching with Redis (read-heavy flows)
- Pagination & indexing
- Sharding-ready database design
- Async processing for heavy workflows

### Data Consistency & Workflow
- Saga Pattern for distributed transactions (Order–Payment–Inventory)
- Event Sourcing (for selective flows, e.g., order state transitions)
- Eventually consistent read models for Analytics

### Security & Observability
- JWT-based security
- Role-based access control (RBAC)
- Centralized logging (JSON logs)
- Distributed tracing (Zipkin/Jaeger)
- Metrics (Prometheus) & Dashboards (Grafana)
- Correlation IDs for tracing a request across services

---

## ⚙️ Tech Stack

| Aspect          | Technology                               |
|-----------------|-------------------------------------------|
| Language        | Java 17+                                 |
| Framework       | Spring Boot, Spring Cloud                 |
| Messaging       | Apache Kafka                              |
| API Gateway     | Spring Cloud Gateway                      |
| Security        | Spring Security + JWT                     |
| Databases       | PostgreSQL, MongoDB                       |
| Caching         | Redis                                     |
| Config/Discovery| Spring Cloud Config, Eureka/Consul        |
| Containers      | Docker, Docker Compose                    |
| Observability   | Zipkin/Jaeger, Prometheus, Grafana        |
| CI/CD           | GitHub Actions (optional)                 |
| Cloud Hosting   | Render / Fly.io / Railway                 |
| Kafka Cloud     | Upstash Kafka                             |
| DB Cloud        | Neon (Postgres), MongoDB Atlas            |

---

## 🧬 High-Level Architecture

```text
           ┌───────────────────┐
           │   Client (Web/Mobile) 
           └─────────┬─────────┘
                     │
             ┌───────▼────────┐
             │   API Gateway   │  ← Rate Limiting, Auth, Routing
             └───────┬────────┘
   ┌─────────────────┼───────────────────────────┐
   │                 │                           │
┌──▼───┐         ┌───▼────┐                 ┌────▼─────┐
│ Auth │         │ Order  │                 │ Product  │
└──┬───┘         └───┬────┘                 └────┬─────┘
   │                 │                           │
   │            ┌────▼────┐                 ┌────▼───────┐
   │            │ Payment │                 │ Inventory  │
   │            └────┬────┘                 └────┬───────┘
   │                 │                           │
   │                 └────────────┬──────────────┘
   │                              │
   │                        ┌─────▼───────┐
   │                        │  Kafka Bus  │  ← Topics + DLQs
   │                        └─────┬───────┘
   │                              │
   │              ┌───────────────┼───────────────┐
   │          ┌───▼───────┐  ┌────▼─────────┐ ┌───▼─────────┐
   │          │ Notification│ │  Analytics  │ │ Other Consumers
   │          └─────────────┘  └────────────┘ └──────────────┘
   │
   │    Observability: Metrics + Logs + Traces across all services
   ▼
Monitoring Stack (Prometheus, Grafana, Zipkin/Jaeger)



🔄 Core Kafka Event Flows
Event Name	Producer	Consumers
USER_REGISTERED	Auth Service	Notification, Analytics
ORDER_CREATED	Order Service	Payment, Analytics
PAYMENT_AUTHORIZED	Payment Service	Order, Inventory, Analytics
PAYMENT_FAILED	Payment Service	Order, Notification
INVENTORY_RESERVED	Inventory Service	Order, Analytics
ORDER_CONFIRMED	Order Service	Notification, Analytics