---
layout: default
title: "06 — Exam Caveats & Cheatsheet"
nav_order: 7
description: "Last-minute review for AZ-305: Designing Microsoft Azure Infrastructure Solutions — the most common exam traps, must-memorise numbers, and a quick-reference decision tree for Azure Messaging services."
permalink: /06-exam-caveats-cheatsheet/
mermaid: true
---

# 🎯 Exam Caveats & Quick-Reference Cheatsheet
{: .no_toc }

**Last-minute review — exam traps, decision trees, and must-memorise numbers**
{: .fs-5 .fw-300 }

[← Back to Home](/az-305-messaging/){: .back-to-home }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## ⚠️ The Most Dangerous Exam Traps

These are the distractors and edge cases that most frequently appear in AZ-305 scenario questions. Know these cold.

### Trap 1 — "Ordering" does NOT mean Service Bus alone
> ❌ "Use a Service Bus queue for guaranteed ordering"  
> ✅ Guaranteed FIFO requires **Service Bus Queue + Sessions**

A plain Service Bus queue does not guarantee FIFO. Sessions are the enabling feature. If the exam omits Sessions in an "ordering required" scenario, Service Bus without Sessions is a wrong answer.

---

### Trap 2 — Dead-letter queue is NOT a Storage Queue feature
> ❌ "Use Storage Queues — they have built-in dead-lettering"  
> ✅ Storage Queues have **no built-in DLQ**

Dead-lettering must be implemented manually in application code (e.g., move to a separate queue after N failed attempts). The Azure Functions runtime does this for you via the `{queuename}-poison` queue, but that is an SDK behaviour, not a platform feature.

---

### Trap 3 — Service Bus Topics require Standard or Premium
> ❌ "Configure a Service Bus Basic namespace with topics"  
> ✅ Topics and Subscriptions require **Standard or Premium**

Basic SKU only supports **queues**. If the scenario mentions pub/sub or fan-out, the answer cannot be Service Bus Basic.

---

### Trap 4 — Event Grid is for events, not large messages
> ❌ "Use Event Grid to transfer 5 MB order payloads to consumers"  
> ✅ Event Grid has a **1 MB max event size** — it sends notifications, not large data payloads

For large payloads, use **Claim-Check pattern**: store the payload in Blob storage, send a reference event via Event Grid, consumer fetches payload directly.

---

### Trap 5 — Event Hubs is the only service with replay
> ❌ "Use Service Bus to replay messages after a processing bug"  
> ✅ Only **Event Hubs** supports consumer offset reset and event replay

Service Bus messages are deleted once settled. Event Hubs retains the log for 1–90 days and consumers can rewind their offset.

---

### Trap 6 — Geo-DR replicates metadata, not messages
> ❌ "Service Bus Geo-DR ensures no messages are lost during regional failure"  
> ✅ Service Bus and Event Hubs Geo-DR replicate **metadata only** (entity definitions)

Messages in flight on the primary are **not** replicated. When messages or events must survive a regional outage, use **Geo-Replication**, which replicates metadata **and** data: Service Bus Premium, or Event Hubs Premium or Dedicated. For zero message loss, choose **synchronous** replication (RPO 0, at the cost of higher latency). Service Bus can't use Geo-DR and Geo-Replication on the same namespace.

---

### Trap 7 — Partition count is immutable in Event Hubs Basic and Standard
> ❌ "After launch we can increase partitions on our Standard event hub if throughput grows"  
> ✅ In Basic and Standard, partition count is **fixed at creation**. Only **Premium and Dedicated** can add partitions later, and none of the tiers can remove them

Plan partitions upfront based on expected parallelism. On Basic and Standard, more partitions means creating a new Event Hub. On Premium and Dedicated, adding partitions changes the partition-key mapping, so per-key ordering isn't preserved across the change.

---

### Trap 8 — SLA 99.99% without Premium SKU is only Event Grid
> Service Bus: 99.99% requires **Premium** in a region **with availability zones**, **with partitioning**  
> Event Hubs: 99.99% requires **Dedicated cluster**  
> Storage Queues: 99.99% read-only via **RA-GRS** (not write)  
> Event Grid: **99.99% on all tiers** — no Premium required

---

### Trap 9 — Private Endpoints for Storage Queues don't require premium
> ❌ "Private endpoints for Storage Queues require a Premium storage tier"  
> ✅ Private endpoints on Azure Storage (including queues) are available on **all storage tiers**

Of the other services, only Service Bus needs its Premium tier for private endpoints. Event Hubs supports them from Standard up (not Basic), and Event Grid supports them on custom topics, domains and namespaces (not system topics).

---

### Trap 10 — Event Hubs Capture is NOT available on Basic
> ❌ "Use Event Hubs Basic with Capture to archive the stream"  
> ✅ Capture requires **Standard, Premium, or Dedicated**

Basic Event Hubs supports only 1 consumer group and 1-day retention with no Capture feature.

---

### Trap 11 — Transactions in Service Bus are namespace-scoped
> ❌ "Use Service Bus transactions to atomically write to two namespaces"  
> ✅ Transactions work only **within a single namespace**

Cross-namespace atomic operations require saga patterns or compensating transactions at the application level.

---

### Trap 12 — Storage Queue message TTL can be set to infinite (`-1`)
> A TTL of `-1` on a Storage Queue message means it **never expires**. Most candidates assume 7 days is the hard maximum, but 7 days is only the **default**: any positive TTL, or infinite TTL, is valid.

---

### Trap 13 — Storage Queues can't long-poll or push
> ❌ "Use Storage Queues so consumers can wait for messages without polling"  
> ✅ Storage Queue receives are **nonblocking**: an empty queue returns immediately

Long polling (a blocking receive) and push-style processors are **Service Bus** features. With Storage Queues, the consumer, or the Azure Functions queue trigger, polls on an interval.

---

### Trap 14 — Availability zones aren't a premium feature
> ❌ "Upgrade to Service Bus Premium to make the namespace zone-redundant"  
> ✅ Service Bus and Event Hubs are **zone-redundant automatically on every tier** in regions with availability zones, at no extra cost

The one exception is an **Event Hubs Dedicated** cluster: you request zone redundancy at creation, with at least **3 CUs**. What Premium adds for resilience is **Geo-DR / Geo-Replication** across regions (and, for Service Bus, the higher SLA with partitioning).

---

## 📋 Must-Memorise Numbers

### Message & Event Size Limits

| Service | Max Size | Memory Hook |
|---------|---------|-------------|
| Storage Queues | **64 KB** | "Sixty-four is tiny" |
| Event Grid | **1 MB** | "Grid = grid paper = small" |
| Event Hubs | **1 MB** (Standard/Premium; Basic 256 KB, Dedicated 20 MB) | "Same as Grid" |
| Service Bus Standard | **256 KB** | "Four times Storage Queue" |
| Service Bus Premium | **100 MB** | "One hundred — largest" |

### Retention Periods

| Service | Retention |
|---------|-----------|
| Storage Queues | Default 7 days; any positive TTL or infinite (`-1`) |
| Service Bus | Configurable; default unlimited (Basic: 14 days max) |
| Event Grid | 24-hour retry window (Basic); up to 7 days on namespace topics (Standard) |
| Event Hubs Standard | **1–7 days** |
| Event Hubs Premium/Dedicated | **1–90 days** |

### SLA Values

| Service / Tier | SLA |
|---------------|-----|
| Service Bus Basic / Standard | **99.9%** |
| Service Bus Premium + AZ region + partitioning | **99.99%** |
| Storage Queues LRS/GRS | **99.9%** |
| Storage Queues RA-GRS (read) | **99.99%** |
| Event Grid (all tiers) | **99.99%** |
| Event Hubs Basic / Standard | **99.9%** |
| Event Hubs Premium | **99.95%** |
| Event Hubs Dedicated | **99.99%** |

### Consumer Limits

| Service | Consumer Groups / Subscriptions |
|---------|--------------------------------|
| Service Bus | Up to **2,000 subscriptions** per topic |
| Event Hubs Basic | **1** consumer group |
| Event Hubs Standard | **20** consumer groups |
| Event Hubs Premium | **100** consumer groups |
| Event Hubs Dedicated | **1,000** consumer groups |

### Partition Limits

| Service | Max Partitions (per event hub) | Add partitions later? |
|---------|---------------|---------------|
| Event Hubs Basic | **32** | ❌ |
| Event Hubs Standard | **32** | ❌ |
| Event Hubs Premium | **100** (and 200 per PU across the namespace) | ✅ Increase only |
| Event Hubs Dedicated | **1,024** (and 2,000 per CU) | ✅ Increase only |

---

## ⚡ Decision Tree — Choosing the Right Service

<figure class="diagram" markdown="1">

```mermaid
flowchart TD
    Start(["Start: What is the\nprimary requirement?"])

    Start --> A{"Stream of events\nat massive scale?"}
    A -->|Yes| B{"Need Kafka compat\nor event replay?"}
    B -->|Yes| EH["🟩 Event Hubs"]
    B -->|No| EH2["🟩 Event Hubs\n(still best fit)"]

    A -->|No| C{"React to Azure\nservice state changes?"}
    C -->|Yes| EG["🏁 Event Grid\n(System Topic)"]

    C -->|No| D{"Custom notifications /\nserverless triggers?"}
    D -->|Yes| EG2["🏁 Event Grid\n(Custom Topic)"]

    D -->|No| E{"Need ordering, DLQ,\ntransactions, or fan-out?"}
    E -->|Yes| SB["📨 Service Bus"]

    E -->|No| F{"Very cheap,\n> 80 GB, simple?"}
    F -->|Yes| SQ["📦 Storage Queues"]
    F -->|No| SB2["📨 Service Bus\n(still a fine choice)"]
```

<figcaption>Decision tree: Event Hubs for event streams at massive scale, Event Grid for Azure service state changes (system topic) or custom notifications and serverless triggers (custom topic), Service Bus for ordering, dead-lettering, transactions or fan-out, and Storage Queues for very cheap, simple queues over 80 GB; otherwise Service Bus.</figcaption>
</figure>

---

## 🃏 Flash Card — One-Line Definitions

| Service | One-Line Definition |
|---------|-------------------|
| **Service Bus** | Enterprise message broker: guaranteed delivery, ordering (Sessions), transactions, pub/sub |
| **Storage Queues** | Cheap, simple, massive-scale queue built on Storage; no DLQ, no ordering, no transactions |
| **Event Grid** | Serverless event **router**: react to state changes across Azure services; 99.99% SLA by default |
| **Event Hubs** | High-throughput event **stream**: ingest millions/sec, replay from offset, Kafka-compatible |

---

## 🔑 Feature Lock-In Summary

| If the exam says… | The answer is… |
|------------------|---------------|
| Guaranteed FIFO ordering | Service Bus + **Sessions** |
| Dead-letter failed messages | **Service Bus** |
| Replay events after failure | **Event Hubs** |
| Millions of events per second | **Event Hubs** |
| Archive stream to Data Lake | **Event Hubs Capture** |
| Kafka without code changes | **Event Hubs** |
| React to BlobCreated / VM deleted | **Event Grid** |
| Fan-out to different backends | **Event Grid** or Service Bus Topics |
| Queue > 80 GB | **Storage Queues** |
| Lowest cost queue, no special features | **Storage Queues** |
| Private endpoint, no premium cost | **Storage Queues** (Storage account); also Event Hubs Standard and Event Grid custom topics |
| 99.99% SLA, no premium fee | **Event Grid** |
| 99.99% SLA on Service Bus | **Premium** in an AZ region, **with partitioning** |
| Receive without polling (long polling / push) | **Service Bus** (not Storage Queues) |
| 99.99% SLA on Event Hubs | **Dedicated** |
| Atomic write across queues | **Service Bus Transactions** (same namespace) |
| Large messages > 256 KB | **Service Bus Premium** |
| No message loss in a regional outage | **Service Bus Premium Geo-Replication** (synchronous) |
| Event data must survive a regional outage | **Event Hubs Geo-Replication** (Premium or Dedicated) |
| Add partitions to a live event hub | **Event Hubs Premium or Dedicated** |
| > 90-day event retention | ❌ None natively — archive to Blob via Capture |

---

## ✅ Final Exam Checklist

Before sitting the exam, verify you can answer these without hesitation:

- [ ] Which study guide objectives test messaging? (*Design infrastructure solutions › Design an application architecture*: recommend a **messaging** architecture and an **event-driven** architecture)
- [ ] What feature enables FIFO in Service Bus?
- [ ] What SKU tiers support Service Bus Topics?
- [ ] Which services support private endpoints without a premium tier?
- [ ] Which is the only service that supports event replay?
- [ ] What is the max message size in Storage Queues?
- [ ] What does Event Hubs Capture output to, and in what format?
- [ ] What does Service Bus Geo-DR replicate, and what does Geo-Replication add?
- [ ] Which service has 99.99% SLA on all tiers?
- [ ] Which Event Hubs tier supports Kafka?
- [ ] Which Event Hubs tiers can add partitions after creation, and what does that do to ordering?
- [ ] What is the max event size in Event Grid?
- [ ] What is the maximum retention period for Event Hubs?
