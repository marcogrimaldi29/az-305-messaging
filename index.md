---
layout: home
title: AZ-305 Azure Messaging Services Deep Dive
nav_order: 1
description: "Study notes for AZ-305: Designing Microsoft Azure Infrastructure Solutions — deep dive into Azure Messaging services (Service Bus, Storage Queues, Event Grid, Event Hubs) with feature comparisons, exam tips, and decision trees."
permalink: /
mermaid: true
---

# 🥽 AZ-305: Azure Messaging Services — Deep Dive
{: .no_toc }

**Study Notes & Exam Prep — 2026 Edition**
{: .fs-5 .fw-300 }

[![marcogrimaldi29.com](https://img.shields.io/badge/Blog-marcogrimaldi29.com-blue?logo=rss)](https://marcogrimaldi29.com)
[![AZ-305 Study Notes](https://img.shields.io/badge/AZ--305-Study%20Notes-blue?logo=microsoftazure)](https://marcogrimaldi29.com/az-305-study-notes/)

[Start Studying →](/az-305-messaging/01-service-bus/){: .btn .home-btn .home-btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[View on GitHub](https://github.com/marcogrimaldi29/az-305-messaging){: .btn .home-btn .fs-5 .mb-4 .mb-md-0 }

> - 🎯 **Purpose:** Deep-dive study notes covering the four core Azure Messaging services tested in the **AZ-305: Designing Microsoft Azure Infrastructure Solutions** exam.  
> - 📅 **Version:** 2026 — aligned with the [AZ-305 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305) *Skills measured as of April 17, 2026*  
> - ✍️ **Author:** [Marco Grimaldi](https://www.linkedin.com/in/marco-grimaldi29/)  
> - 🌐 **Published:** [🥽 AZ-305: Azure Messaging Services — Deep Dive](https://marcogrimaldi29.com/az-305-messaging/)
> - 🔗 **Companion repos:** [📘 AZ-305 Study Notes](https://marcogrimaldi29.com/az-305-study-notes/) · [🥽 AZ-305: Azure Compute Services — Deep Dive](https://marcogrimaldi29.com/az-305-compute/) · [🥽 AZ-305: Data & Analytics Services — Deep Dive](https://marcogrimaldi29.com/az-305-data-analytics/) · [🥽 AZ-305: Migration, HA & BCDR — Deep Dive](https://marcogrimaldi29.com/az-305-bcdr/) · [📘 AZ-104 Study Notes](https://marcogrimaldi29.com/az-104-study-notes/)

---

## 🗺️ What's in This Repository?

This companion repository to the [AZ-305 Study Notes](https://marcogrimaldi29.com/az-305-study-notes/) zooms into **Azure Messaging** — one of the most comparison-heavy topic clusters on the exam — with the depth needed to answer *"which service and why?"* questions confidently.

| File | Coverage | Open |
|------|----------|------|
| [📨 01 — Azure Service Bus](01-service-bus.md) | Queues, Topics, Sessions, Dead-lettering, SKUs, SLAs | [Read →](01-service-bus.md){: .btn .home-btn aria-label="Read 01 — Azure Service Bus" } |
| [📦 02 — Azure Storage Queues](02-storage-queues.md) | AT-LEAST-ONCE, visibility timeout, limits, integration | [Read →](02-storage-queues.md){: .btn .home-btn aria-label="Read 02 — Azure Storage Queues" } |
| [🏁 03 — Azure Event Grid](03-event-grid.md) | Event routing, topics, domains, filters, delivery | [Read →](03-event-grid.md){: .btn .home-btn aria-label="Read 03 — Azure Event Grid" } |
| [🟩 04 — Azure Event Hubs](04-event-hubs.md) | Partitions, consumer groups, Capture, Kafka, SKUs | [Read →](04-event-hubs.md){: .btn .home-btn aria-label="Read 04 — Azure Event Hubs" } |
| [📊 05 — Feature Comparison](05-feature-comparison.md) | Side-by-side tables: delivery, ordering, replay, limits | [Read →](05-feature-comparison.md){: .btn .home-btn aria-label="Read 05 — Feature Comparison" } |
| [🎯 06 — Exam Caveats & Cheatsheet](06-exam-caveats-cheatsheet.md) | Decision trees, exam traps, quick-fire facts | [Read →](06-exam-caveats-cheatsheet.md){: .btn .home-btn aria-label="Read 06 — Exam Caveats & Cheatsheet" } |

---

## 🔑 Why Messaging Matters for AZ-305

In the study guide (*Skills measured as of April 17, 2026*), messaging is tested **by name** in the infrastructure domain, and it supports skills in two other domains:

| Exam domain (weight) | Skill measured | Where it's covered |
|----------------------|----------------|--------------------|
| **Design infrastructure solutions (30–35%)** › Design an application architecture | *Recommend a messaging architecture* | [01 — Service Bus](01-service-bus.md), [02 — Storage Queues](02-storage-queues.md), [05 — Feature Comparison](05-feature-comparison.md#messaging-architecture-vs-event-driven-architecture) |
| **Design infrastructure solutions (30–35%)** › Design an application architecture | *Recommend an event-driven architecture* | [03 — Event Grid](03-event-grid.md), [04 — Event Hubs](04-event-hubs.md), [05 — Feature Comparison](05-feature-comparison.md#events-event-grid-vs-event-hubs) |
| **Design data storage solutions (20–25%)** › Design data integration | *Recommend a solution for data integration* · *Recommend a solution for data analysis* | [04 — Event Hubs](04-event-hubs.md): ingestion, Capture to ADLS Gen2, Stream Analytics input |
| **Design business continuity solutions (15–20%)** | *Recommend a recovery solution for Azure and hybrid workloads that meets recovery objectives* · *Recommend a high availability solution for semi-structured and unstructured data* | [05 — Geo-Redundancy & DR](05-feature-comparison.md#geo-redundancy--disaster-recovery): zone redundancy, Geo-DR (metadata only) vs Geo-Replication (metadata and data), GRS for queues |

> 💡 The Azure Well-Architected Framework isn't a skill area in its own right, but its reliability and cost guidance is a useful lens for these questions: async messaging for resilience, and tier selection for cost.

> ⚠️ The exam frequently presents **scenario-based questions** where multiple services *could* work — knowing the precise differentiators (message size limits, ordering guarantees, replay capability, dead-letter support) is what separates a correct answer from a plausible distractor.

---

## ⚡ Quick Navigation

| I need to know… | Go to |
|-----------------|-------|
| When to use Service Bus vs Storage Queues | [05 — Feature Comparison § Queues](05-feature-comparison.md#queues-service-bus-vs-storage-queues) |
| When to use Event Grid vs Event Hubs | [05 — Feature Comparison § Events](05-feature-comparison.md#events-event-grid-vs-event-hubs) |
| All four services side by side | [05 — Feature Comparison](05-feature-comparison.md) |
| Last-minute exam traps & decision tree | [06 — Exam Caveats](06-exam-caveats-cheatsheet.md) |
| Service Bus SKU differences | [01 — Service Bus § SKUs](01-service-bus.md#sku-tiers) |
| Event Hubs throughput units & partitions | [04 — Event Hubs § Capacity](04-event-hubs.md#capacity-model) |

---

## 📈 Analytics

This site uses **[Umami](https://umami.is/)** for privacy-friendly analytics.

---

## © Credits & Acknowledgements

The **[Just the Docs](https://github.com/just-the-docs/just-the-docs)** theme is used for a clean, documentation-style layout. Licensed under [MIT](https://opensource.org/license/MIT).

Created with the help of AI. Models used: several versions of **[Claude Sonnet](https://www.anthropic.com/claude/sonnet)** and **[Claude Opus](https://www.anthropic.com/claude/opus)**. The content has been reviewed and edited by the author for accuracy and clarity, but may contain errors. Always verify against the latest [Microsoft documentation](https://learn.microsoft.com/en-us/azure/).

> *Not affiliated with or endorsed by Microsoft.*