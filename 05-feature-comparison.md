---
layout: default
title: "05 — Feature Comparison"
nav_order: 6
description: "The definitive side-by-side feature comparison of Azure Service Bus, Storage Queues, Event Grid, and Event Hubs for AZ-305: Designing Microsoft Azure Infrastructure Solutions — decision tables, SLA comparison, and exam tips."
permalink: /05-feature-comparison/
mermaid: true
---

# 📊 Feature Comparison — All Four Services
{: .no_toc }

**The definitive side-by-side reference for AZ-305 scenario questions**
{: .fs-5 .fw-300 }

[← Back to Home](/az-305-messaging/){: .back-to-home }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## The Big Picture — When to Use Which

<figure class="diagram" markdown="1">

```mermaid
flowchart TD
    Q1{"Do you need\nhigh-throughput streaming\n≥ 100K events/sec?"}
    Q2{"Do you need\nto replay events?"}
    Q3{"Is this a notification\nof a state change\n(no large payload)?"}
    Q4{"Do you need ordering,\ndeadletter, or transactions?"}
    Q5{"Do you need\n> 80 GB queue storage?"}

    EH["🟩 Event Hubs"]
    EG["🏁 Event Grid"]
    SB["📨 Service Bus"]
    SQ["📦 Storage Queues"]

    Q1 -->|Yes| EH
    Q1 -->|No| Q2
    Q2 -->|Yes| EH
    Q2 -->|No| Q3
    Q3 -->|Yes| EG
    Q3 -->|No| Q4
    Q4 -->|Yes| SB
    Q4 -->|No| Q5
    Q5 -->|Yes| SQ
    Q5 -->|No| SB
```

<figcaption>Which service? Event Hubs for high-throughput streaming or replay, Event Grid for notifications of a state change, Service Bus for ordering, dead-lettering or transactions, and Storage Queues for more than 80 GB of simple queueing; otherwise Service Bus.</figcaption>
</figure>

---

## Master Comparison Table

| Feature | 📨 Service Bus | 📦 Storage Queues | 🏁 Event Grid | 🟩 Event Hubs |
|---------|-------------|-----------------|-------------|-------------|
| **Primary pattern** | Message queue / pub-sub | Simple queue | Event routing | Event streaming |
| **Message / event size** | 256 KB (Standard) / **100 MB** (Premium) | **64 KB** | **1 MB** | **1 MB** (Standard/Premium) / 256 KB (Basic) / **20 MB** (Dedicated) |
| **Max queue / topic size** | 1–80 GB | **500 TiB** per queue | N/A (push) | N/A (log-based) |
| **Throughput** | Moderate | Moderate | Up to 5 MB/s (Basic) / 40 MB/s ingress (Standard) | **Millions/sec** |
| **Ordering** | **FIFO with Sessions** | Best-effort (FIFO not guaranteed) | Not guaranteed | Per-partition only |
| **At-least-once delivery** | ✅ | ✅ | ✅ | ✅ |
| **At-most-once delivery** | ✅ (ReceiveAndDelete) | ❌ | ❌ | ❌ |
| **Exactly-once delivery** | ❌ (use idempotent consumers + duplicate detection) | ❌ | ❌ | ❌ |
| **Receive without polling** | ✅ (long polling / push SDK) | ❌ (nonblocking receive) | ✅ (push, Basic) | ❌ (consumers pull) |
| **Dead-letter queue** | ✅ Built-in | ❌ (manual) | ✅ (to Blob) | ❌ |
| **Message replay** | ❌ | ❌ | ❌ | ✅ |
| **Retention** | TTL configurable (default unlimited; Basic max 14 days) | TTL default 7 days; can be infinite (`-1`) | 24-hour retry window (Basic) / up to 7 days (Standard namespace topics) | **1–90 days** |
| **Transactions** | ✅ (within namespace) | ❌ | ❌ | ❌ |
| **Pub/Sub (fan-out)** | ✅ (Topics) | ❌ | ✅ | ✅ (consumer groups) |
| **Duplicate detection** | ✅ | ❌ | ❌ | ❌ |
| **Sessions (FIFO groups)** | ✅ | ❌ | ❌ | ❌ |
| **Kafka compatibility** | ❌ | ❌ | ❌ | ✅ |
| **Built-in archive** | ❌ | ❌ | ❌ | ✅ (Capture → Blob/ADLS) |
| **Private Endpoints** | ✅ (Premium) | ✅ | ✅ (custom topics, domains, namespaces) | ✅ (Std+) |
| **VNet integration** | ✅ (Premium) | ✅ (Storage FW) | ✅ (private endpoints; no service endpoints) | ✅ (Std+) |
| **Geo-DR** | ✅ (Premium: Geo-DR or Geo-Replication) | ✅ (GRS/RA-GRS) | ⚠️ Metadata only, Microsoft-initiated (Basic; not namespaces) | ✅ (Geo-DR Std+; Geo-Replication Premium/Dedicated) |
| **Availability Zones** | ✅ (all tiers, automatic) | ✅ (ZRS option) | ✅ (built-in) | ✅ (all tiers, automatic) |
| **SLA** | 99.9% / **99.99%** (Premium + AZ region + partitioning) | 99.9% / **99.99%** (RA-GRS read) | **99.99%** | 99.9% / **99.99%** (Dedicated) |
| **Pricing model** | Per operation / Per MU | Per operation | Per operation (per million) | Per TU / PU / CU |
| **Relative cost** | Medium | **Lowest** | Low | Medium–High |

---

## Queues: Service Bus vs Storage Queues
{: #queues-service-bus-vs-storage-queues }

Use this table when a scenario describes a **queue-based** decoupling need:

| Decision Factor | Choose Service Bus | Choose Storage Queues |
|----------------|-------------------|----------------------|
| Message ordering (FIFO) required | ✅ (Sessions) | ❌ |
| Dead-letter queue needed | ✅ | ❌ |
| Duplicate detection needed | ✅ | ❌ |
| Transactions across queue operations | ✅ | ❌ |
| Message > 64 KB | ✅ | ❌ |
| Fan-out (pub/sub) needed | ✅ (Topics) | ❌ |
| Receive without polling (long polling / push) | ✅ | ❌ (nonblocking receive only) |
| At-most-once delivery option | ✅ (ReceiveAndDelete) | ❌ |
| Queue > 80 GB | ❌ | ✅ |
| Lowest cost acceptable | ❌ | ✅ |
| REST-only consumer (legacy) | ✅ | ✅ |
| Server-side log of all queue transactions | ❌ | ✅ (Storage logging) |

---

## Events: Event Grid vs Event Hubs
{: #events-event-grid-vs-event-hubs }

Use this table when a scenario describes an **event-driven** or **streaming** need:

| Decision Factor | Choose Event Grid | Choose Event Hubs |
|----------------|------------------|------------------|
| Reacting to Azure resource changes | ✅ | ❌ |
| Low-volume discrete events (notifications) | ✅ | Overkill |
| High-throughput stream (>1M events/sec) | ❌ | ✅ |
| Replay events after failure | ❌ | ✅ |
| Long-term retention (>7 days) | ❌ | ✅ (up to 90 days) |
| Multiple independent stream readers | ✅ (subscriptions) | ✅ (consumer groups) |
| Kafka-compatible producers | ❌ | ✅ |
| Archive stream to ADLS Gen2 | ❌ | ✅ (Capture) |
| IoT telemetry ingestion at scale | ❌ | ✅ |
| Trigger serverless function on state change | ✅ | ✅ (both work, EG simpler) |

---

## Messaging Architecture vs Event-Driven Architecture
{: #messaging-architecture-vs-event-driven-architecture }

The study guide lists two separate skills under *Design infrastructure solutions › Design an application architecture*: **"Recommend a messaging architecture"** and **"Recommend an event-driven architecture"**. Read the scenario for which one it's asking about:

| Question to ask | Messaging architecture → Service Bus / Storage Queues | Event-driven architecture → Event Grid / Event Hubs |
|-----------------|------------------------------------------------------|-----------------------------------------------------|
| What does the sender send? | A **command** or unit of work ("process this order") | A **fact** that something happened ("order placed", "blob created") |
| What does the sender expect? | That the message gets **processed**, usually by one consumer | Nothing: any number of subscribers can react, or none |
| Delivery style | Consumer **pulls** and settles each message (lock / lease) | **Push** to handlers (Event Grid) or **pull** from a log (Event Hubs) |
| Ordering | FIFO with Service Bus **Sessions** | Not guaranteed (Event Grid); per partition (Event Hubs) |
| Reprocessing | Dead-letter queue, then resubmit | **Replay** from an offset (Event Hubs only) |
| Typical patterns | Load levelling, competing consumers, pub/sub with topics, transactions, sagas | Reactive automation, fan-out, streaming ingestion, Claim-Check |

> 💡 Real designs often combine them: Event Grid announces that a blob arrived, and a Service Bus queue buffers the work so workers can process it reliably.

---

## SLA Comparison

| Service | Tier | SLA |
|---------|------|-----|
| Service Bus | Basic / Standard | 99.9% |
| Service Bus | Premium + AZ region + partitioning | **99.99%** |
| Storage Queues | Standard (LRS/GRS) | 99.9% |
| Storage Queues | Standard (RA-GRS, read) | **99.99%** (read) |
| Event Grid | All (Custom / System Topics) | **99.99%** |
| Event Hubs | Basic / Standard | 99.9% |
| Event Hubs | Premium | 99.95% |
| Event Hubs | Dedicated | **99.99%** |

> ⚠️ **Exam Caveat:** Event Grid has the **highest baseline SLA (99.99%)** of the four services at no premium tier cost. Service Bus and Event Hubs require the top-tier SKU to reach 99.99%.

---

## Message / Event Size Limits

| Service | Max Size |
|---------|---------|
| Storage Queues | **64 KB** ← smallest |
| Event Grid | **1 MB** |
| Event Hubs | **1 MB** (Standard and Premium); 256 KB (Basic); **20 MB** (Dedicated) |
| Service Bus Standard | **256 KB** |
| Service Bus Premium | **100 MB** ← largest |

> ⚠️ **Exam Caveat — Classic Trap:** If a scenario says *"messages up to 1 MB"*, both Event Grid and Event Hubs support this, but they serve entirely different patterns. If the scenario says *"messages up to 50 MB"*, only **Service Bus Premium** qualifies (Event Hubs Dedicated stops at 20 MB).

---

## Retention / Replay

| Service | Retention | Replay? |
|---------|-----------|---------|
| Storage Queues | TTL default 7 days, can be infinite (messages deleted by the consumer after processing) | ❌ |
| Service Bus | TTL configurable; default unlimited, Basic max 14 days (messages deleted on settlement) | ❌ |
| Event Grid | Basic: 24-hour retry window. Standard: up to 7 days on namespace topics | ❌ |
| Event Hubs | 1–90 days (log-based, not deleted on read) | ✅ |

---

## Private Networking & Isolation

| Service | Private Endpoint | VNet Service Endpoint | IP Firewall |
|---------|-----------------|----------------------|-------------|
| Service Bus | ✅ Premium | ✅ Premium | ✅ All tiers |
| Storage Queues | ✅ All tiers | ✅ All tiers | ✅ All tiers |
| Event Grid | ✅ Custom topics, domains and namespaces (not system topics) | ❌ | ✅ All tiers |
| Event Hubs | ✅ Standard/Premium/Dedicated | ✅ Standard/Premium/Dedicated | ✅ Standard/Premium/Dedicated |

> ⚠️ **Exam Caveat:** Storage Queues have private endpoint support on **all tiers** (it's a Storage account feature). Event Hubs supports private endpoints from **Standard** up (not Basic), and Event Grid supports them on custom topics, domains and namespaces (not system topics). Only **Service Bus** needs its **Premium** tier for private endpoints.

---

## Geo-Redundancy & Disaster Recovery
{: #geo-redundancy--disaster-recovery }

| Service | Built-in Geo-Redundancy | Active-Active | Notes |
|---------|------------------------|---------------|-------|
| Storage Queues | ✅ GRS/RA-GRS | ❌ | Replicates queue data |
| Service Bus | ✅ Geo-DR or Geo-Replication (Premium) | ❌ (secondary is a hot standby) | Geo-DR: metadata only. Geo-Replication: metadata **and messages** |
| Event Grid | ⚠️ Metadata only, to the paired region (custom topics, domains and system topics; not namespaces) | ❌ | Best-effort, Microsoft-initiated failover; event data isn't replicated |
| Event Hubs | ✅ Geo-DR (Std+), Geo-Replication (Premium/Dedicated) | ❌ (secondary is a hot standby) | Geo-DR: metadata only. Geo-Replication: metadata, **events** and consumer offsets |

> ⚠️ **Exam Caveat:** Event Grid's geo-disaster recovery costs nothing and needs no setup, but it's **best effort**: Microsoft decides when to fail over to the paired region, only **metadata** is replicated, and namespaces (Standard tier) aren't covered. Service Bus and Event Hubs **Geo-DR** replicate **metadata only**, not in-flight messages. To replicate the messages or events too, use **Geo-Replication** (Service Bus Premium, Event Hubs Premium or Dedicated), which you promote yourself during an outage.

---

## Authentication & RBAC Roles Quick Reference

| Service | Key Roles |
|---------|-----------|
| Service Bus | `Azure Service Bus Data Owner`, `Data Sender`, `Data Receiver` |
| Storage Queues | `Storage Queue Data Contributor`, `Message Sender`, `Message Processor` |
| Event Grid | `EventGrid Contributor`, `EventGrid Data Sender` |
| Event Hubs | `Azure Event Hubs Data Owner`, `Data Sender`, `Data Receiver` |
