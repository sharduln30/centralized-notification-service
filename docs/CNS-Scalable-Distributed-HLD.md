# Centralized Notification Service (CNS) — Scalable Distributed HLD

## Document Info
- **Based on**: Digilend Centralized Notification Service (CNS) Design Proposal
- **Purpose**: Evolve the proposed CNS into a scalable, distributed architecture
- **Date**: March 2026

---

## 1. Executive Summary

This HLD extends the CNS design proposal to address **scalability** and **distribution** while fulfilling all requirements from the PDF. The architecture introduces horizontal scaling, distributed queues, caching, multi-vendor failover, and resilience patterns to support high throughput and 99.9%+ availability.

---

## 2. Changes for Scalable Distributed Architecture

### 2.1 Client Layer (Blue Zone)

| Component | Purpose |
|-----------|---------|
| **ZipCredit** | Primary consumer of CNS API |
| **Other App Services** | Multi-tenant consumers (PayU Payments, Consumers, etc.) |

**Scalability**: Stateless clients; no session affinity required.

---

### 2.2 API & Routing Layer (Purple Zone)

| Component | Purpose | Scalability |
|-----------|---------|-------------|
| **Load Balancer** | Distribute traffic across CNS API instances | ALB/NLB with health checks |
| **CNS API** (multiple instances) | Stateless REST API; template resolution, channel routing, idempotency | Horizontal scaling; add instances behind LB |
| **Template Engine** | Versioned templates, schema validation, approval workflow | Stateless; backed by DB + Redis cache |
| **Channel Router** | Configurable routing matrix (partner × event → channels + fallback) | Config-driven; cached in Redis |
| **Redis** | Template cache, routing cache, idempotency keys | Cluster/sentinel for HA; read replicas |

**Key Additions vs Original Proposal**:
- **Load Balancer** for traffic distribution
- **Multiple CNS API instances** for horizontal scaling
- **Redis** for hot-path caching and idempotency (PDF: "Idempotency key deduplication")

---

### 2.3 Queue & Workers (Green Zone)

| Component | Purpose | Scalability |
|-----------|---------|-------------|
| **Kafka / SQS** | Distributed message queue with priority partitioning | Kafka: partitions; SQS: standard/fifo; both scale consumers |
| **Priority Levels** | CRITICAL → HIGH → NORMAL → LOW | Separate partitions/queues per priority |
| **Workers** (pool) | Consume messages, call providers, update audit | Horizontal scaling; Kafka consumer groups |
| **Dead Letter Queue** | Failed messages after retries | Separate topic/queue; replay dashboard |

**Key Additions vs Original Proposal**:
- **Worker pool** with multiple instances (consumer groups)
- **Explicit priority partitioning** for OTP/CRITICAL vs bulk LOW

**Recommendation**: Use **Kafka** for high throughput and partitioning; **SQS** for simpler ops (Phase 2 per PDF).

---

### 2.4 Provider Abstraction — Multi-Vendor Failover (Yellow Zone)

| Channel | Primary | Failover | Notes |
|---------|---------|----------|-------|
| SMS | ACL | Kaleyra | Circuit breaker; auto-failover on 5xx/timeout |
| Email | AWS SES | SendGrid | Same pattern |
| WhatsApp | WhatsApp Business API | — | Phase 3 |
| Push | FCM | APNS | Phase 3 |

**Key Additions vs Original Proposal**:
- **Circuit breakers** per provider (resilience)
- **Explicit failover** between vendors (PDF: "Auto failover across multiple vendors")
- **Rate limiting per provider** to avoid overwhelming vendors

---

### 2.5 Unified Audit & Storage (Teal Zone)

| Component | Purpose | Scalability |
|-----------|---------|-------------|
| **Unified Audit Store** | Single schema: QUEUED → SENT → DELIVERED / FAILED / BOUNCED | Partition by tenant + date; consider time-series DB |
| **Monitoring Dashboard** | Delivery rates, p50/p95/p99, alerts | Real-time; Grafana/Datadog |

**Schema (per PDF)**:
- Search by customer, application ID, partner, event type, date range, status
- Cross-channel in one query

**Scalability**: Partition audit table by `tenant_id` and `created_at`; consider read replicas for dashboards.

---

### 2.6 Scalability & Resilience (Pink Zone)

| Pattern | Purpose |
|---------|---------|
| **Horizontal Scale** | API and workers scale out; no single bottleneck |
| **Circuit Breakers** | Fail fast when provider is down; trigger failover |
| **Retry + Backoff** | Per-channel exponential backoff (SMS: 2s, 4s, 8s; Email: 5s, 15s, 45s) |
| **Schema Validation** | Template schema validation on save; no malformed templates in prod |

---

## 3. Data Flow (Simplified)

```
[ZipCredit] → [LB] → [CNS API] → [Template Engine] → [Channel Router]
                    ↓                    ↓
              [Redis Cache]      [Idempotency Check]
                    ↓
              [Kafka/SQS] (by priority)
                    ↓
              [Worker Pool] → [Provider Abstraction] → [ACL|SES|...]
                    ↓
              [Unified Audit Store] ← [Webhooks/Delivery Receipts]
                    ↓
              [DLQ] (exhausted retries)
```

---

## 4. Phase Alignment with PDF

| Phase | PDF Scope | This HLD |
|-------|-----------|----------|
| **Phase 1** | CNS API, Template Engine, Provider (ACL + SES), Unified Audit | Same + Redis cache + LB |
| **Phase 2** | Kafka/SQS, priority, retry + DLQ, idempotency, circuit breakers | Same + worker pool scaling |
| **Phase 3** | WhatsApp, Push, in-app | Same; each behind feature flag |
| **Phase 4** | Dashboard, A/B testing, multi-tenant API | Same; dashboard + metrics pipeline |

---

## 5. Implementation Checklist

- [ ] Load balancer (ALB/NLB) in front of CNS API
- [ ] CNS API: stateless, horizontally scalable
- [ ] Redis: template + routing cache, idempotency
- [ ] Kafka or SQS with priority partitions/queues
- [ ] Worker pool with consumer groups (Kafka) or parallel consumers (SQS)
- [ ] Circuit breakers per provider (e.g., Resilience4j, Hystrix)
- [ ] Retry with exponential backoff per channel
- [ ] DLQ + replay dashboard
- [ ] Audit store partitioning strategy
- [ ] Monitoring: delivery rates, p50/p95/p99, alerts

---

## 6. Diagram Source

Excalidraw elements for this HLD are stored at:
`/Users/shardul.negi/SMB-Lending/local/cns-hld-elements.json`

Use the Excalidraw MCP `create_view` tool with this file to render the diagram.
