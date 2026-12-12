---
layout: default
title: "01 — Azure Service Bus"
nav_order: 2
description: "Deep dive into Azure Service Bus for AZ-305: Designing Microsoft Azure Infrastructure Solutions — features, SKUs, integration patterns, and exam scenarios."
permalink: /01-service-bus/
mermaid: true
---

# 📨 Azure Service Bus
{: .no_toc }

**Enterprise-grade message broker with queues, topics, and full transactional support**
{: .fs-5 .fw-300 }

[← Back to Home](/az-305-messaging/){: .back-to-home }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Product Overview

Azure Service Bus is a **fully managed enterprise message broker** that decouples applications and services. It supports two core messaging patterns:

- **Queues** — point-to-point (one sender, one receiver), FIFO optional, competitive consumers
- **Topics + Subscriptions** — publish/subscribe, one message fanned out to multiple independent subscribers via filter rules

Service Bus is the correct choice when you need **guaranteed delivery, ordering, duplicate detection, dead-lettering, or transactions** — capabilities that Storage Queues do not offer.

<figure class="diagram" markdown="1">

```mermaid
flowchart LR
    P["Producer\n(app / function)"]
    subgraph SB["Azure Service Bus Namespace"]
        direction TB
        Q["Queue\n(point-to-point)"]
        T["Topic"]
        S1["Subscription A\n(filter: region=EU)"]
        S2["Subscription B\n(filter: ALL)"]
        T --> S1
        T --> S2
    end
    C1["Consumer 1"]
    C2["Consumer 2 (competing)"]
    C3["Consumer 3"]
    P --> Q
    P --> T
    Q --> C1
    Q --> C2
    S1 --> C3
```

<figcaption>A producer sends to a queue, where competing consumers share the messages, and to a topic, whose subscriptions each filter their own copy for their own consumer.</figcaption>
</figure>

---

## Core Concepts

### Namespace
The top-level container for all Service Bus entities (queues, topics, subscriptions). A namespace maps to a **fully qualified domain name** and is the unit of billing and access control.

### Queues

| Property | Detail |
|----------|--------|
| Delivery model | **At-least-once** (PeekLock, the default) or **at-most-once** (ReceiveAndDelete). There's no exactly-once guarantee: make consumers idempotent, and use duplicate detection on the send side |
| Message ordering | FIFO guaranteed only when using **Sessions** |
| Competing consumers | ✅ Multiple receivers can pull from the same queue |
| Receive behaviour | Blocking receive (long polling over AMQP) and push-style SDK processors: consumers don't have to busy-poll |
| Max message size | **256 KB** (Basic/Standard) / **100 MB** (Premium over AMQP: the default is 1 MB per entity, raised per queue or topic) |
| Max queue size | 1–5 GB on Basic/Standard (**80 GB** with partitioning); **80 GB** on Premium. Can be changed after creation |
| Message TTL | Entity default is effectively unlimited on Standard/Premium; on **Basic** the default and maximum is **14 days** |
| Dead-letter queue | ✅ Automatic sub-queue for failed / expired messages |

### Topics & Subscriptions

| Property | Detail |
|----------|--------|
| Pattern | Publish/Subscribe (fan-out) |
| Max subscriptions per topic | 2,000 |
| Subscription filters | SQL-like filter rules, correlation filters, Boolean |
| Independent delivery | Each subscription receives its own copy of matching messages |
| Dead-letter queue | Each subscription has its own DLQ |

### Sessions
Sessions enable **first-in, first-out (FIFO) ordering** for related messages by grouping them under a `SessionId`. Only one consumer holds a session lock at a time — this is the exam-critical mechanism for ordered processing.

> ⚠️ **Exam Caveat:** Sessions are required for guaranteed ordering. A queue alone does NOT guarantee FIFO. Sessions are available on both Standard and Premium, but at-scale session handling benefits from Premium.

### Dead-Letter Queue (DLQ)
Every queue and subscription has an automatic **sub-queue** (`$DeadLetterQueue`) that receives messages when:
- Max delivery count is exceeded
- Message TTL expires (if `DeadLetteringOnMessageExpiration` is enabled)
- Subscription filter evaluation fails
- Application explicitly dead-letters a message

### Duplicate Detection
When enabled, Service Bus stores a hash of `MessageId` for a configurable **history window** (default 10 min, max 7 days) and silently discards duplicate sends.

> ⚠️ **Exam Caveat:** Duplicate detection can only be **enabled or disabled when the queue or topic is created**. The history window (20 seconds to 7 days) can be changed later, but turning the feature on for an existing entity means creating a new one and forwarding to it.

---

## SKU Tiers

| Feature | Basic | Standard | Premium |
|---------|-------|----------|---------|
| **Price model** | Per operation | Per operation | Fixed hourly (Messaging Units) |
| **Queues** | ✅ | ✅ | ✅ |
| **Topics & Subscriptions** | ❌ | ✅ | ✅ |
| **Sessions (FIFO)** | ❌ | ✅ | ✅ |
| **Duplicate detection** | ❌ | ✅ | ✅ |
| **Dead-letter queue** | ✅ (queues only) | ✅ | ✅ |
| **Scheduled messages** | ❌ | ✅ | ✅ |
| **Transactions** | ❌ | ✅ | ✅ |
| **Max message size** | 256 KB | 256 KB | **100 MB** |
| **VNet Service Endpoints** | ❌ | ❌ | ✅ |
| **Private Endpoints** | ❌ | ❌ | ✅ |
| **Geo-Disaster Recovery** | ❌ | ❌ | ✅ |
| **Geo-Replication** | ❌ | ❌ | ✅ |
| **Availability Zones** | ✅ (automatic) | ✅ (automatic) | ✅ (automatic) |
| **Partitioning** | Per entity (16 partitions) | Per entity (16 partitions) | Per namespace (1, 2 or 4), set at creation |
| **Event Grid integration** | ❌ | ❌ | ✅ |
| **Dedicated resources** | ❌ | ❌ | ✅ (Messaging Units) |
| **Customer-managed keys** | ❌ | ❌ | ✅ |

> ⚠️ **Exam Caveat — Most Tested SKU Gaps:**
> - Topics require **Standard or Premium** (Basic has queues only)
> - VNet integration and Private Endpoints require **Premium**
> - Geo-DR and Geo-Replication require **Premium**
> - Large messages (>256 KB) require **Premium**
> - Availability zones are **not** a Premium differentiator: every tier is zone-redundant automatically, at no extra cost, in regions that have zones

---

## Messaging Units (Premium)

Premium namespaces are provisioned in **Messaging Units (MUs)** — dedicated compute and memory. MUs can be scaled up/down without downtime.

| MUs | Relative Throughput |
|-----|---------------------|
| 1 MU | Baseline |
| 2 MU | ~2× |
| 4 MU | ~4× |
| 8 MU | ~8× |
| 16 MU | ~16× |

**Auto-scaling** is available via Azure Monitor autoscale rules on the namespace.

---

## SLA

| SKU | Uptime SLA |
|-----|-----------|
| Basic | **99.9%** |
| Standard | **99.9%** |
| Premium | **99.9%** / **99.99%** (in a region with availability zones, with partitioning) |

> ⚠️ **Exam Caveat:** Microsoft's reliability guidance says the higher Service Bus SLA needs **all three** of: the **Premium** tier, a region **with availability zones**, and **partitioning**. Zone redundancy itself is automatic, so there's nothing to turn on. Partitioning is chosen when you create a Premium namespace and can't be added later. Check the figures against the current [SLA for Online Services](https://aka.ms/CSLA).

---

## Security

| Mechanism | Notes |
|-----------|-------|
| **Shared Access Signatures (SAS)** | Default auth; namespace or entity-level keys |
| **Microsoft Entra ID (RBAC)** | Preferred for managed identities and applications |
| **Managed Identity** | Assign `Azure Service Bus Data Sender/Receiver` roles |
| **Private Endpoints** | Premium only; keeps traffic on VNet backbone |
| **Customer-managed keys (CMK)** | Premium only; bring-your-own key via Azure Key Vault |
| **TLS in transit** | TLS 1.2+ enforced |

### Built-in RBAC Roles

| Role | Permissions |
|------|-------------|
| `Azure Service Bus Data Owner` | Full control |
| `Azure Service Bus Data Sender` | Send messages |
| `Azure Service Bus Data Receiver` | Receive/peek messages |

---

## Advanced Features

### Scheduled Messages
Messages can be enqueued with a future delivery time using `ScheduledEnqueueTimeUtc`. Useful for delayed processing without external schedulers.

### Message Deferral
A consumer can **defer** a message (remove from active queue, keep by sequence number) and retrieve it later. Unlike DLQ, deferred messages stay in the main queue.

### Transactions
Service Bus supports **atomic transactions** across operations within the same namespace:
- Send to multiple queues/topics
- Receive + send (atomic transfer)
- Up to 100 operations per transaction

> ⚠️ **Exam Caveat:** Transactions are scoped to a **single namespace** — you cannot atomically write across two different Service Bus namespaces.

### Geo-Disaster Recovery (Geo-DR)
Premium only. Pairs a **primary** and **secondary** namespace in different regions. Metadata (queues, topics, subscriptions) replicates asynchronously. On failover, the secondary namespace's FQDN alias takes over.

> ⚠️ **Exam Caveat:** Geo-DR replicates **metadata only** — messages in flight on the primary are NOT replicated. When messages must survive a regional outage, use **Geo-Replication** instead.

### Geo-Replication
Premium only. Continuously replicates **metadata and data** from the primary region to a secondary region: entities and their configuration, the messages in them, and every message state and property change. The secondary is a hot standby that clients can't read from or write to until it's promoted.

| Aspect | Detail |
|--------|--------|
| **Secondary regions** | One (currently) |
| **Replication modes** | **Synchronous**: committed in both regions before the client gets an acknowledgment, so RPO is 0, but latency is higher and the namespace depends on both regions. **Asynchronous**: lower latency, with a configurable maximum replication lag (publishers are throttled when it's reached) |
| **Promotion** | Always customer-initiated, never automatic. **Planned** waits for replication to catch up (the namespace is read-only meanwhile); **forced** is immediate and can lose or duplicate recent messages |
| **Endpoint** | The same namespace hostname — no alias and no connection string change. Promotion repoints it to the new primary |
| **Limitations** | Can't be combined with Geo-DR on the same namespace. Large messages aren't supported yet, so the 100 MB Premium message size doesn't apply |
| **Cost** | Messaging Units in every region, plus a charge per GB replicated |

> ⚠️ **Exam Caveat:** Microsoft recommends Geo-Replication over Geo-DR for most disaster recovery scenarios. If a scenario requires **no message loss** during a regional failover, the answer is Service Bus Premium with Geo-Replication in **synchronous** mode.

### Message Lock (Peek-Lock)
The default receive mode. The broker locks the message for a configurable lock duration (max 5 minutes). The consumer must either `Complete` (delete), `Abandon` (re-enqueue), `DeadLetter`, or `Defer` before the lock expires.

---

## Integration Patterns

<figure class="diagram" markdown="1">

```mermaid
flowchart TD
    A["Competing Consumers\n(Scale-out workers)"] --> Q["Service Bus Queue"]
    B["Pub/Sub Fan-out"] --> T["Service Bus Topic"]
    T --> S1["Subscription: Order Service"]
    T --> S2["Subscription: Audit Service"]
    T --> S3["Subscription: Notification Service"]
    C["Ordered FIFO Processing"] --> QS["Queue + Sessions"]
    D["Saga / Workflow"] --> TX["Transactions across entities"]
```

<figcaption>Service Bus patterns: competing consumers read from a queue, pub/sub fan-out gives each service its own topic subscription, ordered FIFO processing uses a queue with sessions, and sagas use transactions across entities.</figcaption>
</figure>

---

## Common Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Guaranteed FIFO message ordering | Service Bus Queue **with Sessions** |
| Fan-out to multiple independent consumers | Service Bus **Topic + Subscriptions** |
| Atomic send across multiple queues | Service Bus **Transactions** (same namespace) |
| Message larger than 256 KB | Service Bus **Premium** |
| Isolate Service Bus from public internet | Service Bus Premium + **Private Endpoint** |
| No message loss during a regional outage | Service Bus Premium + **Geo-Replication** (synchronous) |
| Replay messages after consumer failure | Service Bus does **not** support replay — use Event Hubs |
| Dead-letter failed messages automatically | Service Bus **Dead-Letter Queue** |
| Duplicate sends must be silently dropped | Service Bus **Duplicate Detection** |
| Start a receiver only when messages arrive and nobody is listening | Service Bus **Premium** + **Event Grid** events (`ActiveMessagesAvailableWithNoListeners`) |
