# 🥽 AZ-305: Azure Messaging Services — Deep Dive

### Study Notes Repository — 2026 Edition

[![GitHub Pages Live](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen?logo=github)](https://marcogrimaldi29.com/az-305-messaging/)
[![marcogrimaldi29.com](https://img.shields.io/badge/Blog-marcogrimaldi29.com-blue?logo=rss)](https://marcogrimaldi29.com)
[![AZ-305 Main Notes](https://img.shields.io/badge/AZ--305-Main%20Notes-blue?logo=microsoftazure)](https://marcogrimaldi29.com/az-305-study-notes/)

> - 🎯 **Goal:** Master the four Azure Messaging services for the **AZ-305: Designing Microsoft Azure Infrastructure Solutions** exam  
> - 📅 **Notes Version:** 2026 — aligned with the [AZ-305 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305) *Skills measured as of April 17, 2026*  
> - 🧭 **Exam objectives:** Design infrastructure solutions › Design an application architecture › *Recommend a messaging architecture* and *Recommend an event-driven architecture*  
> - 🌐 **Published site:** [🥽 AZ-305: Azure Messaging Services — Deep Dive](https://marcogrimaldi29.com/az-305-messaging/)  
> - ✍️ **Author:** [Marco Grimaldi](https://www.linkedin.com/in/marco-grimaldi29/)  
> - 🔗 **Companion repos:** [📘 AZ-305 Study Notes](https://marcogrimaldi29.com/az-305-study-notes/) · [🥽 AZ-305: Azure Compute Services — Deep Dive](https://marcogrimaldi29.com/az-305-compute/) · [🥽 AZ-305: Data & Analytics Services — Deep Dive](https://marcogrimaldi29.com/az-305-data-analytics/) · [🥽 AZ-305: Migration, HA & BCDR — Deep Dive](https://marcogrimaldi29.com/az-305-bcdr/) · [📘 AZ-104 Study Notes](https://marcogrimaldi29.com/az-104-study-notes/)

---

## 📋 Services Covered

| Service | Pattern | Key Use Case |
|---------|---------|--------------|
| 📨 **Azure Service Bus** | Message queue / pub-sub | Enterprise messaging, ordered delivery, transactions |
| 📦 **Azure Storage Queues** | Simple queue | Lightweight decoupling, large backlogs, low cost |
| 🏁 **Azure Event Grid** | Event routing (push, or pull on the Standard tier) | React to state changes, serverless triggers |
| 🟩 **Azure Event Hubs** | Event streaming | High-throughput telemetry, log aggregation, Kafka |

---

## 🗂️ Repository Structure

```
az-305-messaging/
├── README.md                        ← 📍 You are here
├── index.md                         ← Site home page
├── 01-service-bus.md                ← Azure Service Bus deep dive
├── 02-storage-queues.md             ← Azure Storage Queues deep dive
├── 03-event-grid.md                 ← Azure Event Grid deep dive
├── 04-event-hubs.md                 ← Azure Event Hubs deep dive
├── 05-feature-comparison.md         ← Side-by-side comparisons & decision tables
└── 06-exam-caveats-cheatsheet.md    ← Exam traps, decision tree, quick-fire facts
```

---

## 🔑 Why This Exists

Messaging services are among the **most comparison-heavy topics** on the AZ-305 exam. The exam doesn't just ask what each service does — it presents scenarios where multiple services are plausible and asks which is the **best fit for the constraints**. Questions to ask yourself:

- Ordering guarantees required?
- Message replay / retention needed?
- Millions of events per second?
- Dead-letter queue support?
- Transactions across multiple queues?
- Cost-sensitive simple decoupling?

This repository gives you the precise differentiators to answer those questions with confidence.

---

## 📚 Official Learning Resources

| Resource | Link |
|----------|------|
| 📄 Official AZ-305 Exam Page | [AZ-305 Exam](https://learn.microsoft.com/en-us/credentials/certifications/exams/az-305/) |
| 📋 Skills Measured / Study Guide | [Official Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305) |
| 📨 Azure Service Bus Docs | [Service Bus Overview](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-overview) |
| 📦 Storage Queues Docs | [Storage Queues Overview](https://learn.microsoft.com/en-us/azure/storage/queues/storage-queues-introduction) |
| 🏁 Event Grid Docs | [Event Grid Overview](https://learn.microsoft.com/en-us/azure/event-grid/overview) |
| 🟩 Event Hubs Docs | [Event Hubs Overview](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-about) |
| 🧪 Free Practice Assessment | [Practice Assessment](https://learn.microsoft.com/en-us/credentials/certifications/exams/az-305/practice/assessment?assessment-type=practice&assessmentId=15) |

---

## ✅ Key Study Tips for Messaging Questions

- 🎯 Know the **exact message/event size limits** — they appear in scenario questions
- 🔄 Distinguish a **"message"** (a command or data the sender expects to be processed; delivered at-least-once) from an **"event"** (a lightweight notification that something happened; small payload, up to 1 MB in Event Grid)
- 💰 Know when **Storage Queues beat Service Bus** on cost/simplicity
- 📐 Know the **Event Grid vs Event Hubs** distinction: routing vs streaming
- ⚡ Memorise **throughput units, partitions, retention days** for Event Hubs
- 🔐 Know which features require **Service Bus Premium** (private endpoints and service endpoints, Geo-DR and Geo-Replication, customer-managed keys, messages up to 100 MB). Availability zones aren't one of them: they're automatic on every tier
- 📊 Know the **SLA for each service and tier** — availability scenarios depend on them

---

## 🌐 Published Website

This deep dive is hosted on **GitHub Pages** and published as a searchable website:

👉 **[🥽 AZ-305: Azure Messaging Services — Deep Dive](https://marcogrimaldi29.com/az-305-messaging/)**

The site includes full-text search, Mermaid diagram rendering, and mobile-friendly navigation, and it aims for WCAG 2.2 AA (see the [accessibility statement](.github/ACCESSIBILITY.md)).

These notes are a structured, exam-focused summary of the key messaging concepts and services, based on the skills measured in the official [Microsoft AZ-305 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305).

I also maintain study notes for other Microsoft and Azure certifications, all listed on one landing page:

👉 **[🛬 Landing Page: Study Notes](https://marcogrimaldi29.com/study-notes/)**

---

## ✍️ About the Author

These notes are maintained by **[Marco Grimaldi](https://www.linkedin.com/in/marco-grimaldi29/)** — Cloud Consultant, Language Trainer & Lifelong Learner.

📍 **Find more content at [🏠 marcogrimaldi29.com](https://marcogrimaldi29.com)**

> The website is based on my own study notes and experience, and I update it continuously. If you have any feedback, suggestions, or corrections, feel free to [reach out](https://marcogrimaldi29.com/contact/)!

---

## 📈 Analytics

This site uses **[Umami](https://umami.is/)** for privacy-friendly analytics.

---

## 🐞 Spotted a Mistake?

Azure changes fast, so if something here is wrong or out of date, please [report an issue](https://github.com/marcogrimaldi29/az-305-messaging/issues). The [contributing guide](.github/CONTRIBUTING.md) explains what makes a report quick to fix and what's out of scope.

---

## 💚 Support

If these notes helped you prepare for AZ-305, there are a couple of ways to show it: ⭐ star this repo on GitHub so other candidates can find it, or 🤝 connect with me on LinkedIn.

<p>
  <a href="https://github.com/marcogrimaldi29/az-305-messaging"><img src="https://img.shields.io/badge/Star_on_GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Star on GitHub" /></a>
  <a href="https://www.linkedin.com/in/marco-grimaldi29/"><img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2EyLjA2MiAyLjA2MiAwIDAgMS0yLjA2My0yLjA2NSAyLjA2NCAyLjA2NCAwIDEgMSAyLjA2MyAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyNSAweiIvPjwvc3ZnPg%3D%3D" alt="Connect on LinkedIn" /></a>
</p>

---

## © Credits & Acknowledgements

The **[Just the Docs](https://github.com/just-the-docs/just-the-docs)** theme is used for a clean, documentation-style layout. Licensed under [MIT](https://opensource.org/license/MIT).

Created with the help of AI. Models used: several versions of **[Claude Sonnet](https://www.anthropic.com/claude/sonnet)** and **[Claude Opus](https://www.anthropic.com/claude/opus)**. The content has been reviewed and edited by the author for accuracy and clarity, but may contain errors. Always verify against the latest [Microsoft documentation](https://learn.microsoft.com/en-us/azure/).

> *Not affiliated with or endorsed by Microsoft.*
