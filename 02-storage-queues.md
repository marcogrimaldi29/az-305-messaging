---
layout: default
title: "02 — Azure Storage Queues"
nav_order: 3
description: "Deep dive into Azure Storage Queues for AZ-305: Designing Microsoft Azure Infrastructure Solutions — features, SKUs, integration patterns, and exam scenarios."
permalink: /02-storage-queues/
mermaid: true
---

# 📦 Azure Storage Queues
{: .no_toc }

**Simple, massively scalable queue storage for decoupled workloads — at minimal cost**
{: .fs-5 .fw-300 }

[← Back to Home](/az-305-messaging/){: .back-to-home }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Product Overview

Azure Storage Queues (Azure Queue Storage) are a **queue service that's part of an Azure Storage account**, with its own endpoint (`https://<account>.queue.core.windows.net`). They provide a simple REST-accessible message queue for asynchronous communication between application components. Storage Queues are the right choice when you need a **cheap, durable, simple queue** and do not require enterprise messaging features like ordering, transactions, dead-lettering, or topics.

Storage Queues are part of the **Azure Storage account** — the same account that hosts Blob containers, File shares, and Tables — meaning there is no separate resource to provision.

<figure class="diagram" markdown="1">

```mermaid
flowchart LR
    A["Producer\n(Web App / Function)"]
    subgraph SA["Azure Storage Account"]
        Q["Storage Queue\n(up to 500 TiB)"]
    end
    B1["Consumer 1\n(competing)"]
    B2["Consumer 2\n(competing)"]
    A -->|"Enqueue (REST / SDK)"| Q
    Q -->|"Dequeue + visibility timeout"| B1
    Q -->|"Dequeue + visibility timeout"| B2
```

<figcaption>A producer enqueues messages over REST or the SDK into a queue in a storage account, and competing consumers dequeue them under a visibility timeout.</figcaption>
</figure>

---

## Core Concepts

### Queue
A Storage Queue is a flat list of messages stored in a storage account. A single queue can hold **up to 500 TiB**, and a storage account can hold an unlimited number of queues (up to the account's capacity limit).

### Message

| Property | Detail |
|----------|--------|
| Format | UTF-8 text (often Base64-encoded binary) |
| Max message size | **64 KB** (48 KB of payload when Base64-encoded) |
| TTL | **7 days** by default; any positive value, or `-1` so the message never expires (API version 2017-07-29 or later) |
| Delivery model | **At-least-once** (no exactly-once without application logic) |
| Ordering | **Best-effort FIFO** — NOT guaranteed |

> ⚠️ **Exam Caveat:** Storage Queues guarantee **at-least-once** delivery, NOT exactly-once. Message ordering is approximate. If your scenario requires guaranteed FIFO, use **Service Bus with Sessions**. If duplicate sends must be dropped automatically, use **Service Bus duplicate detection**. No Azure queue gives true exactly-once processing, so consumers should be idempotent.

### Visibility Timeout
When a consumer dequeues a message, it becomes **invisible** to other consumers for the duration of the **visibility timeout** (default 30 seconds, max 7 days). If the consumer does not delete the message before the timeout expires, the message becomes visible again and can be picked up by another consumer — this enables competing consumer patterns.

### Poison Message Handling
Storage Queues track a `DequeueCount` property. Applications must implement their own logic to detect and handle poison messages (e.g., move to a separate "dead-letter" queue after `DequeueCount > threshold`).

> ⚠️ **Exam Caveat:** Storage Queues have **no built-in dead-letter queue**. If the scenario mentions automatic DLQ handling, the answer is **Azure Service Bus**, not Storage Queues.

### Polling (No Long Polling, No Push)
Receive operations are **nonblocking**: if the queue is empty, the call returns immediately. There's no long polling and no push API, so consumers poll on an interval (with back-off) or let a host such as the Azure Functions queue trigger do the polling for them.

> ⚠️ **Exam Caveat:** If a scenario needs consumers to receive messages **without polling** (a blocking or long-polling receive, or push-style delivery), the answer is **Azure Service Bus**, not Storage Queues.

### Scheduled Delivery
A message can be enqueued with an initial **visibility timeout**, so it only becomes visible to consumers after a delay. This is the Storage Queues equivalent of Service Bus scheduled messages.

---

## Limits & Quotas

| Parameter | Limit |
|-----------|-------|
| Max message size | **64 KB** |
| Message TTL | Default **7 days**; any positive value or `-1` (never expires) |
| Max size of a single queue | **500 TiB** |
| Max messages returned per batch dequeue | **32** |
| Visibility timeout range | 1 second – 7 days |
| Max storage account queues | Unlimited |
| Target throughput per queue | Up to **2,000 messages/second** (1 KiB messages) |
| Max request rate per storage account | **20,000 messages/second** (1 KiB messages) |

---

## SLA

| Tier | Uptime SLA |
|------|-----------|
| Standard (LRS/GRS) | **99.9%** read + write |
| Standard (RA-GRS) | **99.99%** read (from secondary) / **99.9%** write |
| Premium (not available for queues) | N/A |

> ⚠️ **Exam Caveat:** Azure Storage Queues exist only in **Standard** storage accounts. There is no premium Queue Storage tier.

---

## Security

| Mechanism | Notes |
|-----------|-------|
| **Storage Account Keys** | Full access to all storage services in the account |
| **Shared Access Signatures (SAS)** | Scoped, time-limited tokens for queue operations |
| **Microsoft Entra ID (RBAC)** | Preferred; assign built-in roles |
| **Storage Firewall / VNet rules** | Restrict access to specific VNets / IPs |
| **Private Endpoints** | ✅ Available via `Microsoft.Storage/storageAccounts` private link |
| **Encryption at rest** | AES-256 by default; CMK supported via Key Vault |

### Built-in RBAC Roles

| Role | Permissions |
|------|-------------|
| `Storage Queue Data Contributor` | Read, write, delete queues and messages |
| `Storage Queue Data Reader` | Read queues and messages |
| `Storage Queue Data Message Sender` | Send messages to queues |
| `Storage Queue Data Message Processor` | Receive and delete messages |

---

## Integration

### Azure Functions Trigger
Storage Queues integrate natively with **Azure Functions** via the `QueueTrigger` binding. The runtime handles dequeue, visibility timeout renewal, and poison message detection (moves to `{queuename}-poison` after 5 failures by default).

### Azure Logic Apps
Logic Apps has a built-in Storage Queue connector for polling and sending messages.

### Azure Monitor Alerts
You can alert on `ApproximateMessageCount` to detect growing backlogs.

---

## When Storage Queues Beat Service Bus

| Requirement | Storage Queues | Service Bus |
|-------------|---------------|-------------|
| Need > 80 GB queue storage | ✅ (500 TiB per queue) | ❌ (max 80 GB) |
| Server-side log of every queue transaction | ✅ (storage logging) | ❌ |
| Track processing progress inside the message | ✅ (in-place update message) | Limited |
| Lowest possible cost | ✅ | ❌ (more expensive) |
| Simple polling from legacy code | ✅ (plain REST) | REST/AMQP |
| No requirement for ordering/transactions | ✅ | Overkill |

---

## Common Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Cheap simple queue, no ordering required | Azure **Storage Queues** |
| Queue must hold >80 GB of messages | Azure **Storage Queues** |
| Need dead-letter queue automatically | Azure **Service Bus** (not Storage Queues) |
| Need guaranteed FIFO ordering | Azure **Service Bus with Sessions** |
| Message > 64 KB | Azure **Service Bus** (Standard: 256 KB, Premium: 100 MB) |
| Transactions across queue operations | Azure **Service Bus** |
| Simple trigger for Azure Functions, lowest cost | Azure **Storage Queue trigger** |
| Consumers must receive without polling (long polling / push) | Azure **Service Bus** (Storage Queues receive is nonblocking) |
