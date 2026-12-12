---
layout: default
title: "03 — Azure Event Grid"
nav_order: 4
description: "Deep dive into Azure Event Grid for AZ-305: Designing Microsoft Azure Infrastructure Solutions — features, SKUs, integration patterns, and exam scenarios."
permalink: /03-event-grid/
mermaid: true
---

# 🏁 Azure Event Grid
{: .no_toc }

**Serverless event routing at scale — react to state changes across Azure and custom sources**
{: .fs-5 .fw-300 }

[← Back to Home](/az-305-messaging/){: .back-to-home }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Product Overview

Azure Event Grid is a **fully managed event routing service** that uses a publish/subscribe model to deliver **events** (lightweight notifications of state changes) to subscribers in near real time. Unlike Service Bus and Storage Queues — which deal with **messages** containing data to be processed — Event Grid deals with **events** that announce something has happened.

Event Grid is the backbone of **event-driven architecture** on Azure, enabling serverless triggers, reactive automation, and integration between Azure services without polling.

<figure class="diagram" markdown="1">

```mermaid
flowchart LR
    subgraph Sources["Event Sources (Publishers)"]
        BS["Blob Storage\n(BlobCreated)"]
        RG["Resource Groups\n(ResourceWriteSuccess)"]
        CT["Custom Topic\n(your application)"]
        EH["Event Hubs\n(Capture complete)"]
    end
    subgraph EG["Azure Event Grid"]
        T1["System Topic\n(Azure service events)"]
        T2["Custom Topic\n(app events)"]
        D["Event Domain\n(multi-tenant topics)"]
    end
    subgraph Handlers["Event Handlers (Subscribers)"]
        F["Azure Functions"]
        WH["Webhook / Logic Apps"]
        SB["Service Bus Queue/Topic"]
        EHO["Event Hubs"]
        SQ["Storage Queue"]
        APIM["Azure API Management"]
    end
    BS --> T1
    RG --> T1
    CT --> T2
    T1 --> F
    T1 --> WH
    T2 --> SB
    T2 --> EHO
    T2 --> SQ
```

<figcaption>Azure services and custom applications publish events to system topics, custom topics and event domains, which push them to handlers such as Azure Functions, webhooks, Logic Apps, Service Bus, Event Hubs and Storage Queues.</figcaption>
</figure>

---

## Core Concepts

### Events vs Messages

| Property | Event | Message |
|---|-------|---------|
| **Definition** | Lightweight notification of a state change | Data to be processed or transferred |
| **Payload** | Small (default max **1 MB**) | Larger (Service Bus up to 100 MB) |
| **Consumption** | Any number of subscribers react | Typically one consumer per message |
| **Examples** | BlobCreated, VM deleted, custom order placed | Order body, file content, payment details |

> ⚠️ **Exam Caveat:** Event Grid sends **events**, not full message payloads. If the scenario involves large data transfer or guaranteed processing by exactly one consumer, the answer is Service Bus or Storage Queues, not Event Grid.

### Topics

| Topic Type | Description |
|------------|-------------|
| **System Topics** | Built-in topics for Azure services (Blob, Resource Groups, Event Hubs, etc.) |
| **Custom Topics** | User-defined topics for application-generated events |
| **Partner Topics** | Events from third-party SaaS partners (e.g., Auth0, SAP, Tribal) |
| **Event Domains** | Namespace for managing thousands of topics (multi-tenant SaaS scenarios) |
| **Namespace Topics** | Standard-tier topics inside an **Event Grid namespace**; support **pull** delivery and push to Event Hubs or webhooks |

### Subscriptions
An event subscription defines:
1. **Endpoint** (handler) — where to deliver events
2. **Filter rules** — which events to receive (by type, subject prefix/suffix, or advanced JSON filter)
3. **Retry policy** — how many retries and for how long
4. **Dead-lettering** — where to send undeliverable events (a Storage Blob container)

### Delivery Guarantee

| Property | Detail |
|----------|--------|
| Delivery model | **At-least-once** |
| Ordering | NOT guaranteed |
| Retry policy | Exponential backoff, up to **24 hours** / **30 retries** |
| Dead-lettering | ✅ To a Storage Blob container (not a queue) |

> ⚠️ **Exam Caveat:** Event Grid delivers at-least-once with no ordering guarantee. Dead-lettered events go to a **Storage Blob container** — not a Service Bus DLQ.

---

## Event Schema

Events conform to a standard schema (Event Grid Schema or CloudEvents 1.0):

```json
{
  "id": "abc-123",
  "eventType": "Microsoft.Storage.BlobCreated",
  "subject": "/blobServices/default/containers/mycontainer/blobs/myfile.txt",
  "eventTime": "2026-03-01T12:00:00Z",
  "data": {
    "api": "PutBlob",
    "url": "https://mystorage.blob.core.windows.net/mycontainer/myfile.txt"
  },
  "dataVersion": "1.0"
}
```

| Field | Purpose |
|-------|---------|
| `id` | Unique event identifier |
| `eventType` | Routing and filtering key |
| `subject` | Resource path (supports prefix/suffix filters) |
| `data` | Event-specific payload (up to 1 MB total event size) |

---

## Filtering

Event Grid supports three filter types on subscriptions:

| Filter Type | Example |
|-------------|---------|
| **Event type** | `Microsoft.Storage.BlobCreated` only |
| **Subject prefix/suffix** | Subject starts with `/blobServices/default/containers/images/` |
| **Advanced filters** | JSON path comparisons (`data.size > 1000`) |

---

## SKU / Tiers

| Feature | Basic | Standard |
|---------|-------|----------|
| **Resources** | Custom topics, system topics, partner topics, domains | **Event Grid namespace**: namespace topics and the **MQTT broker** (MQTT v3.1.1 and v5) |
| **Delivery** | **Push** to webhooks and Azure services (Functions, Service Bus, Storage Queues, Event Hubs, Hybrid Connections) | **Pull** over HTTP, or **push** to Event Hubs and webhooks |
| **Azure system events and partner events** | ✅ | ❌ |
| **Throughput** | Up to 5 MB/s | Up to 40 MB/s ingress, 80 MB/s egress |
| **Retention** | 1 day | Up to 7 days on namespace topics |
| **Scale and billing** | Billed per operation | Throughput units (TUs), with autoscale |
| **Private endpoints** | ✅ Custom topics and domains (not system topics) | ✅ |

> ⚠️ **Exam Caveat:** Event Grid has **two** tiers, Basic and Standard. There's no Premium tier, and private endpoints don't need Standard. **Basic** is the classic push model, and it's the only tier for Azure **system events** (BlobCreated, resource changes) and partner events. **Standard** is the **Event Grid namespace**, which adds the MQTT broker, pull delivery and higher throughput — the exam may distinguish between these two resource models.

---

## SLA

| Resource | Uptime SLA |
|----------|-----------|
| Custom Topics | **99.99%** |
| System Topics | **99.99%** |
| Event Domains | **99.99%** |

> Event Grid has a higher baseline SLA (**99.99%**) than Service Bus Standard (**99.9%**) without requiring a premium tier.

---

## Security

| Mechanism | Notes |
|-----------|-------|
| **Access keys** | Shared key for publishing to custom topics |
| **SAS tokens** | Time-limited publish tokens |
| **Microsoft Entra ID** | Preferred for event publishing from managed identities |
| **Webhook validation** | Event Grid validates webhook endpoints via a handshake before delivering events |
| **Private Endpoints** | Custom topics and domains (Basic) and namespaces (Standard); not system topics |
| **IP filtering** | Restrict inbound events to specific IP ranges on topics, domains and namespaces |
| **Managed Identity for delivery** | Event Grid can deliver events using a managed identity to downstream handlers |

---

## Integration with Azure Services

| Event Source | Events Published |
|-------------|-----------------|
| Azure Blob Storage | BlobCreated, BlobDeleted, BlobTierChanged |
| Azure Resource Manager | Resource write/delete success/failure |
| Azure Container Registry | Image pushed, image deleted, chart pushed |
| Azure Event Hubs | Capture file created |
| Azure IoT Hub | Device created, device deleted, telemetry |
| Azure Machine Learning | Run completed, model registered |
| Azure Maps | Geofence events |
| Azure Service Bus (**Premium only**) | Active or dead-letter messages available with no listeners, plus periodic notifications while messages are waiting |

---

## Event-Driven Architecture Patterns

The study guide asks you to *"Recommend an event-driven architecture"*. On Azure that decision usually comes down to these choices:

| Design question | Event Grid | Event Hubs |
|-----------------|-----------|-----------|
| What kind of events? | **Discrete** events: each one is a fact that something happened (BlobCreated, OrderPlaced) | A **stream** of related events analysed in sequence (telemetry, clickstream, logs) |
| How do consumers get them? | **Push** to handlers (Basic), or **pull** from namespace topics (Standard) | **Pull**: consumers read the partitioned log at their own pace |
| Can consumers go back in time? | No replay | **Replay** from any offset within retention |
| Typical handler | Azure Functions, Logic Apps, webhooks, Service Bus / Storage queue | Stream Analytics, Databricks, Functions, Kafka consumers |

Common patterns to recognise in scenarios:

- **Reactive automation:** Azure resource events (system topics) trigger Functions or Logic Apps with no polling.
- **Fan-out:** one event goes to many independent subscribers, each with its own filters.
- **Claim-Check:** keep large payloads in Blob Storage and send only a reference in the event (Event Grid caps events at 1 MB).
- **Event Grid → queue buffering:** route events to a Service Bus or Storage queue when the handler needs load levelling, retries under its own control, or ordered processing.
- **Streaming ingestion + notification:** Event Hubs ingests the stream, and Event Grid announces when Capture writes a file.

For the side-by-side decision table, see [05 — Feature Comparison § Events](/az-305-messaging/05-feature-comparison/#events-event-grid-vs-event-hubs).

---

## Common Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Trigger a Function when a blob is uploaded | **Event Grid system topic** (BlobCreated → Function) |
| React to Azure resource changes (e.g., VM deleted) | **Event Grid** (Resource Group system topic) |
| Route different events to different handlers | **Event Grid** with subscription filters |
| Fan-out one event to many subscribers | **Event Grid** topic with multiple subscriptions |
| Guaranteed ordering of events required | **NOT Event Grid** → use Service Bus with Sessions |
| Event payload > 1 MB | **NOT Event Grid** → use Service Bus or Event Hubs |
| Multi-tenant SaaS app sending per-customer events | **Event Domains** |
| IoT devices need publish-subscribe over MQTT | **Event Grid Standard** (namespace MQTT broker) |
| Consumers must pull events at their own pace | **Event Grid Standard** (namespace topics, pull delivery) |
| High-throughput telemetry stream (millions/sec) | **NOT Event Grid** → use **Event Hubs** |
| Audit all resource changes across a subscription | **Event Grid** (Azure Resource Manager system topic → Storage) |
