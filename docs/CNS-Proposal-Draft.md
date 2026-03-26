# Centralized Notification Service (CNS) -- Proposal

## Overview

Today, our notification infrastructure is fragmented. SMS goes through ACL Gateway, emails go through AWS SES, and each partner's notification logic is hardcoded across multiple services with tightly coupled routing. We have basic logging for SMS and Email (application ID, phone number, message body, documents, and timestamps), but there is no delivery status tracking, no unified cross-channel view, no retry or replay mechanism, and no way to add new channels like WhatsApp or Push without building from scratch.

We propose building a **Centralized Notification Service (CNS)** -- a single, unified service that all notifications flow through, regardless of channel or partner. CNS will own template management, channel routing, delivery, retries, auditing, and monitoring. Every service that needs to send a notification will call one API instead of directly wiring into ACL or SES.

---

## What's Broken Today

**Known gaps in the current setup:**

- One of the SMS templates (UDYAM) has an incorrect field name in the config, causing the SMS to silently not send. This went unnoticed because there is no schema validation on template configurations -- any typo in the JSON config can break a notification without any alert.
- The template resolution logic is tightly coupled, so a change for one partner can unintentionally affect another partner's SMS content. There is no isolation between partner templates. For example, a BharatPe disbursal SMS might show "PhonePe" in the message, or a Swiggy signing-docs SMS might include a document link meant for a different partner — because template variables are resolved in a shared, sequential flow without per-partner boundaries.

**Fragile template management:**

- All 21+ SMS templates are stored as a single JSON blob in one DB config row. One misplaced comma or quote in a DB update breaks ALL SMS for the entire tenant. There is no version history, no rollback, no approval workflow, and no way to preview a template before it goes live.
- DLT registration IDs (required by TRAI) are embedded in this same JSON with no expiry tracking. Some IDs are reused across multiple templates. There is no alert when a DLT registration is about to expire.

**No retry, no recovery:**

- The SMS sending flow makes a synchronous HTTP call to ACL. If ACL times out or returns an error, the SMS is permanently lost -- no retry, no dead-letter queue.
- The email sending flow has minimal retry logic with no exponential backoff and no DLQ. It largely relies on AWS SDK defaults.
- If ACL goes down during a batch operation (e.g., bulk disbursal day), there is no mechanism to replay failed messages. Recovery requires someone to manually query audit tables, identify failures, and write ad-hoc scripts to re-trigger them.

**Binary channel routing:**

- The channel notification config maps each partner to either SMS or Email -- never both. PhonePe, BharatPe, PayTM, and GPay only get SMS. Meesho, Swiggy, and PayU only get email. There is no way to send both, and no fallback chain (e.g., "try SMS first, if undelivered after 5 minutes, send WhatsApp").

**Slow partner onboarding:**

- Adding a new partner requires code changes across multiple services (new switch cases for SMS, new switch cases for email, new constants, new template files, and DB config entries). This takes 3-5 developer days across multiple modules and a full deployment cycle.

**Scattered observability:**

- We do have basic SMS and Email logs today -- SMS logs capture application ID, phone number, text body, documents, and sent timestamp; Email logs capture subject, body, attachments, and sent time. However, these logs are spread across separate tables with different schemas. There is no delivery status tracking (sent vs delivered vs failed vs bounced), no unified cross-channel view, no real-time monitoring dashboard, no delivery rate alerts, and no way to search notifications across channels by customer or application.

**Single vendor, single point of failure:**

- We are locked into ACL as the sole SMS provider and AWS SES as the sole email provider. If ACL goes down, all SMS stops with no automatic failover. There is no ability to run multiple vendors per channel for redundancy, cost optimization, or performance-based routing.

**Missing channels:**

- WhatsApp (98% open rate vs 20% for email), Push Notifications, and In-App notifications are not implemented at all. Adding any of these today would require building new infrastructure from scratch because there is no abstraction layer.

---

## What We Will Build

The Centralized Notification Service sits between our application services and the delivery providers. Instead of each service calling ACL or SES directly, they call a single CNS API. CNS handles everything from there -- template resolution, channel routing, queuing, delivery, retries, and auditing.

**Unified API:** A single REST/gRPC endpoint that accepts a notification request: template ID, recipient, variables, priority, and an idempotency key. Callers don't need to know which channel or provider will be used -- CNS figures that out. The API supports both synchronous mode (for OTPs that need immediate delivery confirmation) and asynchronous mode (for transactional notifications that can be queued).

**Template Engine:** Replaces the fragile single-JSON-blob approach for SMS templates and the scattered email template files. Each template becomes an independent, versioned record in a template registry with a full CRUD API. Schema validation runs on every save -- it checks that required fields exist, that variable placeholders in the body match the declared variables list, and that DLT registration IDs are in valid format. Templates go through an approval workflow (Draft -> Review -> Approved -> Active) and can be previewed with sample data before deployment. Rolling back to a previous version is one click. The blast radius of a bad template is limited to that single template -- it cannot break anything else.

**Channel Router:** Replaces the current binary channel config with a configurable routing matrix. For each combination of partner and event type, you define an ordered list of channels with fallback rules. For example: PhonePe disbursal could be configured as SMS (primary), with WhatsApp as fallback if SMS is undelivered after 5 minutes. This is pure configuration -- no code changes needed.

**Priority Queue:** Notifications are enqueued into a Kafka/SQS-based priority queue with four levels -- CRITICAL (OTP, Doc Sign OTP), HIGH (Loan Disbursal, Sanction Letter), NORMAL (Welcome Letter, MITC, Utilization Advice), and LOW (Marketing, Udyam Certificate, Retro Documents). This ensures OTPs are never delayed by a bulk document send. Rate limiting per provider prevents ACL or SES from being overwhelmed.

**Retry Engine with Dead Letter Queue:** Each channel gets a configurable retry policy with exponential backoff (e.g., SMS: 2s, 4s, 8s; Email: 5s, 15s, 45s). After exhausting retries, the message moves to a Dead Letter Queue. A DLQ dashboard lets operations review failed messages with full context and replay them individually or in bulk with one click. This replaces the current approach of "SMS lost, hope nobody notices."

**Unified Audit Store:** A single table with a single schema for all channels. Every notification is tracked through its full lifecycle: QUEUED -> SENT -> DELIVERED -> FAILED -> BOUNCED. Delivery receipts from ACL webhooks, SES notifications, and WhatsApp read receipts all flow into the same store. You can search by customer, application ID, partner, event type, date range, or status -- across all channels in one query.

**Provider Abstraction with Multi-Vendor Support:** Each delivery provider (ACL for SMS, AWS SES for email, WhatsApp Business API, FCM for push) implements a common provider interface. The rest of CNS doesn't know or care which provider is being used. Critically, CNS supports **multiple vendors per channel simultaneously** -- for example, ACL + Kaleyra for SMS, or AWS SES + SendGrid for email. This enables automatic failover if a primary vendor goes down, cost-based or performance-based routing between vendors, and the ability to add or swap providers without touching any business logic, templates, routing, or audit.

**Monitoring Dashboard:** Real-time delivery rates by channel, partner, and template. Automatic alerts when delivery rates drop below a threshold (e.g., "SMS delivery rate dropped below 95% in last 15 minutes"). Latency percentiles (p50, p95, p99) and per-channel cost tracking.

---

## What Difference It Will Make

### Development Velocity

| What | Today | With CNS | Improvement |
|---|---|---|---|
| Onboard new partner | 3-5 days (code across 4+ files) | 1-2 hours (config + templates) | ~90% faster |
| Add new channel | Weeks (new infrastructure) | Days (implement provider interface) | ~80% faster |
| Add new template | Hours (code change + deployment) | Minutes (API call, no deployment) | ~95% faster |
| Bug risk on partner changes | High (switch-case fall-through) | Near-zero (config-driven) | Eliminated |
| Code to maintain | ~2,100 lines across 4 files | ~500 lines (provider impls) | ~75% less |

### Reliability

| What | Today | With CNS | Improvement |
|---|---|---|---|
| SMS retry | None | Exponential backoff (3 retries) | 0 -> 3 retries |
| Email retry | Basic retry, no backoff | Exponential backoff + DLQ | Robust |
| Failed notification recovery | Manual DB queries + scripts | One-click replay from DLQ | Automated |
| Duplicate prevention | None | Idempotency key deduplication | Guaranteed |
| Provider failover | None (single vendor per channel) | Auto failover across multiple vendors | Automated |
| Multi-vendor support | Locked to ACL (SMS) + SES (Email) | Multiple vendors per channel (e.g., ACL + Kaleyra, SES + SendGrid) | Redundancy + cost optimization |
| Template blast radius | 1 error breaks ALL SMS | 1 error affects 1 template | Isolated |

### Observability

| What | Today | With CNS | Improvement |
|---|---|---|---|
| Delivery tracking | 3 tables, inconsistent schemas | Unified audit store, full lifecycle | Single source of truth |
| Monitoring | Manual log grep | Real-time dashboard + alerts | Proactive |
| Search | SQL across tables | Full-text by customer/partner/event | Instant |
| Compliance audit | Manual data gathering | One-click reports | Hours -> seconds |
| Cost tracking | None | Per-channel, per-partner breakdown | New capability |

---

## How We Will Deliver It

| Phase | What We Deliver | How We Mitigate Risk |
|---|---|---|
| **Phase 1: Foundation** | CNS API, Template Engine, Provider Abstraction (ACL + SES), Unified Audit Store, address known template gaps | Feature flags: old path vs CNS per notification type. Both coexist. Instant rollback to legacy. |
| **Phase 2: Resilience** | Kafka/SQS queue, priority levels, retry engine + DLQ, idempotency, circuit breakers | Start with SQS (managed service). Direct HTTP fallback if queue has issues. |
| **Phase 3: New Channels** | WhatsApp Business API, Push (FCM/APNS), in-app notification feed, user preference management | Each channel behind its own feature flag. Roll out one at a time. |
| **Phase 4: Intelligence** | Monitoring dashboard, template A/B testing, multi-tenant API, usage metering | Incremental rollout. Dashboard first, then advanced features. |

The migration is incremental, not big-bang. Callers migrate one-by-one. Feature flags control which notifications route through CNS vs the legacy path. If anything goes wrong, rollback is instant -- CNS simply delegates back to the existing SMS and email services.

---

## Future: Expanding CNS Beyond SMB Lending

CNS is designed multi-tenant from Day 1. Once stable internally, it opens up two expansion paths:

- **Cross-BU adoption:** Other PayU business units (PayU Payments, LazyPay) can consume CNS via API instead of building their own notification infrastructure. Shared infrastructure, reduced duplication.
- **Partner self-service:** Our lending partners (Swiggy, Meesho, PhonePe, BharatPe) can use CNS for their own customer communications through a self-service portal with their own templates, analytics, and webhook configurations.

This is not part of the initial delivery scope -- it's the long-term vision that the multi-tenant architecture enables from Day 1 without additional rework later.
