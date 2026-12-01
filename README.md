## Hi there, I'm Amrit Ray 👋

Backend & Distributed Systems developer focused on **Java 21**, **Spring Boot**, **Spring Cloud**, and **Microservices Architecture**.

### 🛠️ Tech Stack
- **Languages & Frameworks:** Java 21, Spring Boot, Spring Cloud (Gateway, Eureka, OpenFeign), Resilience4j
- **Data & Persistence:** MySQL 8.4, Spring Data JPA, Pessimistic & Optimistic Locking, Transactional Outbox
- **Infrastructure & Tools:** Docker, Docker Compose, Maven, JUnit 5

### 🚀 Featured Project: Data Center Hardware Allocation & Escrow Lease Platform
A 5-service **Spring Boot / Spring Cloud** microservices platform with 3 isolated **MySQL 8.4** databases (`catalog_slot_db`, `compliance_db`, `allocation_lease_db`):
- **Orchestrated Saga & Auto-Compensation:** Multi-step hardware allocation (`Availability -> Compliance (>65% domestic sourcing & grid voltage) -> Slot Lock -> 20/50/30 Escrow Lease -> Confirm`) with automatic slot-unlock compensation on downstream failure.
- **Resilience4j Circuit Breakers:** Isolates `4xx` business rejections from `5xx` infrastructure outages (`CLOSED -> OPEN -> HALF_OPEN`) with structured `503` fallbacks.
- **3-Layer Concurrency Control:** `PESSIMISTIC_WRITE` row locks (`SELECT ... FOR UPDATE`), `@Version` optimistic locking, and 15-minute TTL reservation locks with scheduled expiry.
- **Transactional Outbox & Operations Console:** Exponential-backoff retry relay for guaranteed eventual slot release across outages, paired with a live Operations Console UI.

<!--
**Amritray01/AmritRay01** profile README
-->
