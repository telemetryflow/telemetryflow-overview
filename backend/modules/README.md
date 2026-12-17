# Backend Business Modules

[🏠 Documentation Home](../../README.md) › [Backend](../README.md) › Modules

> Per-module reference for the platform's DDD/CQRS business modules. Each module owns its Domain, Application, Infrastructure and Presentation layers.

| Code | Module | Description |
| ---- | ------ | ----------- |
| 100 | [Core](100-core.md) | IAM & multi-tenancy foundation (users, roles, permissions, tenancy) |
| 200 | [Auth](200-auth.md) | Authentication & authorization (JWT, MFA, sessions) |
| 300 | [API Keys](300-api-keys.md) | Dual-key API authentication (Argon2id-hashed) |
| 400 | [Telemetry](400-telemetry.md) | OTLP ingestion engine (metrics, logs, traces) |
| 500 | [Monitoring](500-monitoring.md) | Uptime checks and monitoring |
| 600 | [Alerts](600-alerts.md) | Alert engine, rules and evaluation |
| 700 | [SSO](700-sso.md) | Single Sign-On (OAuth/SAML/OIDC providers) |
| 800 | [Audit](800-audit.md) | Immutable audit logging to ClickHouse |
| 900 | [Dashboard](900-dashboard.md) | Dashboard management |
| 1000 | [Subscription](1000-subscription.md) | Subscription & plan-based feature gating |
| 1100 | [Agents](1100-agents.md) | Agent management and registration |
| 1200 | [Status Page](1200-status-page.md) | Public status pages |
| 1300 | [Export](1300-export.md) | Data export |
| 1400 | [Query Builder](1400-query-builder.md) | Visual query builder (TFQL) |
| 1500 | [Retention Policy](1500-retention-policy.md) | Per-signal data retention / TTL |
| 1600 | [Error Tracking](1600-error-tracking.md) | Error Tracking (TFO-Sentry) — Sentry-compatible ingest |

---

[🏠 Documentation Home](../../README.md) · [Backend](../README.md) · [📑 Sitemap](../../_Sidebar.md)
