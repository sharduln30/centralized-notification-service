# Centralized Notification Service (CNS)

A unified, scalable notification service that replaces fragmented SMS/Email infrastructure with a single API for all channels, partners, and delivery providers.

## The Problem

Our notification infrastructure is fragmented — SMS goes through ACL Gateway, emails through AWS SES, and each partner's logic is hardcoded across multiple services. There is no delivery tracking, no retry mechanism, no unified audit trail, and adding new channels (WhatsApp, Push) means building from scratch.

Key pain points:
- **Fragile templates** — 21+ SMS templates stored as a single JSON blob; one typo breaks all SMS
- **No retries** — if ACL times out, the SMS is permanently lost
- **Binary routing** — partners get SMS *or* Email, never both, no fallback chains
- **Slow onboarding** — adding a partner takes 3-5 dev days across 4+ files
- **Single vendor lock-in** — ACL down = all SMS stops, no failover
- **No observability** — logs scattered across tables with inconsistent schemas

## High-Level Design

The HLD evolves CNS into a scalable, distributed architecture with horizontal scaling, distributed queues, caching, multi-vendor failover, and resilience patterns targeting 99.9%+ availability.

**[Open Interactive HLD in Excalidraw](https://excalidraw.com/#json=VDbOLxRbCdguuQ3gggTC2,c_xK74TtUhzfNxT47tn2tg)**

![CNS High-Level Design](diagrams/cns-hld-screenshot.png)

### Data Flow

```
[Client Services] → [Load Balancer] → [CNS API Cluster] → [Template Engine] → [Channel Router]
                                              ↓                     ↓
                                        [Redis Cache]       [Idempotency Check]
                                              ↓
                                        [Kafka/SQS] (priority partitioned)
                                              ↓
                                        [Worker Pool] → [Provider Abstraction] → [ACL | SES | WhatsApp | FCM]
                                              ↓
                                        [Unified Audit Store] ← [Webhooks / Delivery Receipts]
                                              ↓
                                        [Dead Letter Queue] (exhausted retries → replay dashboard)
```

## What CNS Delivers

| Capability | Today | With CNS |
|---|---|---|
| Partner onboarding | 3-5 days (code changes) | 1-2 hours (config + templates) |
| Add new channel | Weeks (new infrastructure) | Days (implement provider interface) |
| Add new template | Hours (code + deploy) | Minutes (API call, no deploy) |
| SMS retry | None | Exponential backoff + DLQ |
| Provider failover | None (single vendor) | Auto failover across multiple vendors |
| Delivery tracking | 3 tables, inconsistent schemas | Unified audit store, full lifecycle |
| Monitoring | Manual log grep | Real-time dashboard + alerts |

## Phased Rollout

| Phase | Deliverables | Risk Mitigation |
|---|---|---|
| **Phase 1: Foundation** | CNS API, Template Engine, Provider Abstraction (ACL + SES), Unified Audit Store, Redis cache, Load Balancer | Feature flags: old path vs CNS per notification type. Instant rollback to legacy. |
| **Phase 2: Resilience** | Kafka/SQS queue, priority levels, retry engine + DLQ, idempotency, circuit breakers, worker pool scaling | Start with SQS (managed). Direct HTTP fallback if queue has issues. |
| **Phase 3: New Channels** | WhatsApp Business API, Push (FCM/APNS), in-app notification feed, user preferences | Each channel behind its own feature flag. Roll out one at a time. |
| **Phase 4: Intelligence** | Monitoring dashboard, template A/B testing, multi-tenant API, usage metering | Incremental rollout. Dashboard first, then advanced features. |

Migration is incremental, not big-bang. Feature flags control which notifications route through CNS vs the legacy path. Rollback is instant.

## Repository Structure

```
├── README.md
├── docs/
│   ├── CNS-Design-Proposal.pdf          # Original design proposal document
│   ├── CNS-Proposal-Draft.md            # Proposal draft with detailed problem/solution analysis
│   └── CNS-Scalable-Distributed-HLD.md  # Scalable distributed HLD documentation
└── diagrams/
    ├── cns-hld.excalidraw               # Excalidraw source file (editable)
    ├── cns-hld-elements.json            # Diagram elements JSON
    └── cns-hld-screenshot.png           # HLD screenshot
```

## Documentation

- **[Design Proposal (PDF)](docs/CNS-Design-Proposal.pdf)** — Full requirements, gap analysis, and delivery plan
- **[Proposal Draft](docs/CNS-Proposal-Draft.md)** — Detailed problem breakdown, feature descriptions, and impact analysis
- **[Scalable Distributed HLD](docs/CNS-Scalable-Distributed-HLD.md)** — Architecture documentation with component details and implementation checklist
