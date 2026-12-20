# Hexa-Pulse

### Distributed Event-Driven Messaging Infrastructure

[![CI](https://github.com/DenizBitmez/hexa-pulse/actions/workflows/ci.yml/badge.svg)](https://github.com/DenizBitmez/hexa-pulse/actions/workflows/ci.yml)
![Java 21](https://img.shields.io/badge/Java-21-orange.svg)
![Spring Boot 3.2](https://img.shields.io/badge/Spring_Boot-3.2-6DB33F.svg)
![gRPC](https://img.shields.io/badge/gRPC-Protobuf-244C5A.svg)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-Event--Driven-231F20.svg)
![Redis](https://img.shields.io/badge/Redis-Session_Sync-DC382D.svg)
![ElasticSearch](https://img.shields.io/badge/ElasticSearch-Full--Text_Search-005571.svg)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Manifests-326CE5.svg)

---

## Overview

**Hexa-Pulse** is a distributed messaging infrastructure built with a stateless microservices architecture on **Java 21** and **Spring Boot 3.2**. It combines **Java 21 Virtual Threads**, **gRPC/Protobuf**, **Netty non-blocking sockets**, **Apache Kafka**, **Redis**, and **ElasticSearch** to decouple message ingestion, real-time delivery, presence tracking, and full-text search.

---

## Architecture

```mermaid
graph TD
    User(["Client"]) -- "TCP Socket (5222)" --> Netty["Messaging Service (Netty)"]
    User -- "gRPC (9090)" --> Gateway["Gateway Service (Virtual Threads)"]
    Gateway -- "JWT Validation" --> Auth["Auth Service"]
    Gateway -- "Publish Events" --> Kafka{"Apache Kafka"}
    Kafka -- "Deliver" --> Netty
    Kafka -- "Index" --> Search["Search Service"]
    Search -- "Query" --> ES[("ElasticSearch")]
    Gateway & Netty -- "Session / Presence" --> Redis[("Redis")]
```

### Core Services

| Service | Tech Stack | Responsibility |
| :--- | :--- | :--- |
| **Gateway (`apps/gateway-service`)** | Spring Boot 3.2, gRPC/Protobuf, Virtual Threads, Kafka | High-concurrency gRPC ingestion, simulated E2EE layer, and Kafka event publishing. |
| **Messaging (`apps/messaging-service`)** | Netty 4, Kafka Consumer, Redis | Manages persistent TCP/XMPP-style socket connections (`:5222`) and real-time message delivery. |
| **Auth (`apps/auth-service`)** | Spring Boot, JJWT, Redis | Stateless JWT issuance and Redis-backed session/presence tracking. |
| **Search (`apps/search-service`)** | Spring Boot, ElasticSearch, Kafka | Consumes message events asynchronously and provides full-text search APIs. |

---

## Infrastructure & Observability

- **Local Orchestration:** `docker-compose.yml` and `docker-compose-dev.yml` for one-command multi-service startup.
- **Kubernetes Manifests (`infra/k8s/`):** Namespace definitions, service deployments (`auth`, `gateway`, `messaging`, `search`, `kafka`, `redis`, `elasticsearch`), Ingress, and Horizontal Pod Autoscaler (`hpa.yaml`).
- **Metrics & Monitoring (`infra/monitoring/`):** Spring Boot Actuator + Micrometer Prometheus endpoints scraped by pre-configured Prometheus and Grafana provisioning files.

---

## Getting Started

### Prerequisites
- Docker & Docker Compose
- Java 21 (for local Maven builds)
- Python 3.x (for the socket test client)

### Run Locally with Docker Compose
```bash
git clone https://github.com/DenizBitmez/hexa-pulse.git
cd hexa-pulse
docker compose up --build -d
docker ps
```

### Verify Flows

1. **Connect a Socket Client (Port `5222`):**
   ```bash
   python test_client.py
   ```
2. **Request a JWT Token:**
   ```bash
   curl -X POST http://localhost:8081/auth/login \
     -H "Content-Type: application/json" \
     -d '{"userId": "sender123"}'
   ```
3. **Search Indexed Messages:**
   ```bash
   curl "http://localhost:8082/search/messages?query=hello"
   ```

---

## Roadmap

- [x] **Multi-Service CI Pipeline:** Automated parallel Maven & Protobuf builds via GitHub Actions.
- [x] **Kubernetes Manifests & HPA:** Base cluster manifests under `infra/k8s/`.
- [x] **Observability Setup:** Actuator, Prometheus scrape config, and Grafana datasource provisioning.
- [ ] **Automated Integration Tests & Benchmarks:** Testcontainers suite and reproducible k6/JMeter throughput benchmarks.
- [ ] **Istio Service Mesh:** mTLS and traffic policy configuration.
- [ ] **Binary Socket Framing:** Custom Protobuf framing over raw Netty sockets.

---

## License
Licensed under the Apache License 2.0 — see [LICENSE](LICENSE) for details.