# Backend

[🏠 Documentation Home](../README.md) › Backend

> The NestJS backend — a DDD/CQRS monolith. Start here, then drill into the per-module and shared-service references.

## Core Guides

| Page | Description |
| ---- | ----------- |
| [Backend Overview](00-BACKEND-OVERVIEW.md) | Architecture of the NestJS backend and how modules compose |
| [Technology Stack](01-TECH-STACK.md) | NestJS 11, TypeORM, BullMQ, NATS and supporting libraries |
| [DDD & CQRS](02-DDD-CQRS.md) | Domain-Driven Design and CQRS command/query patterns |
| [Module Structure](03-MODULE-STRUCTURE.md) | The standard module layout (the "LEGO" pattern) |

## Deep References

| Section | Description |
| ------- | ----------- |
| [Business Modules](modules/README.md) | Per-module reference for all 25+ DDD modules (IAM, telemetry, monitoring, alerting, …) |
| [Shared Services](shared/README.md) | Cross-module services: cache, queue, ClickHouse, messaging, OTEL, email, logger, UI, CORS, platform |

---

[🏠 Documentation Home](../README.md) · [📑 Sitemap](../_Sidebar.md)
