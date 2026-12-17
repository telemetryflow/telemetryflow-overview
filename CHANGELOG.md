<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-light.svg">
    <img src="https://github.com/telemetryflow/.github/raw/main/docs/assets/tfo-logo-light.svg" alt="TelemetryFlow Logo" width="80%">
  </picture>

  <h3>TelemetryFlow Platform - Overview Documentation</h3>

[![TFO-Platform](https://img.shields.io/badge/TFO--Platform-v2.6.0-blue.svg)](CHANGELOG.md)
[![TFO-Agent](https://img.shields.io/badge/TFO--Agent-v1.3.8-00ADD8.svg)](CHANGELOG.md)
[![TFO-Agent Flare](https://img.shields.io/badge/TFO--Agent%20Flare-v1.3.8-00ACC1.svg)](CHANGELOG.md)
[![TFO-Collector](https://img.shields.io/badge/TFO--Collector-v1.4.0-1565C0.svg)](CHANGELOG.md)
[![OTel Collector](https://img.shields.io/badge/OTel%20Collector-0.165-425CC7?logo=opentelemetry)](https://opentelemetry.io/)
[![License](https://img.shields.io/badge/license-Apache--2.0-green.svg)](LICENSE)
[![NestJS](https://img.shields.io/badge/NestJS-11.x-E0234E?logo=nestjs)](https://nestjs.com/)
[![Vue](https://img.shields.io/badge/Vue-3.5.24-4FC08D?logo=vue.js)](https://vuejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9.3-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![ClickHouse](https://img.shields.io/badge/ClickHouse-23+-FFCC00?logo=clickhouse)](https://clickhouse.com/)
[![OpenTelemetry](https://img.shields.io/badge/OTLP-100%25%20Compliant-success?logo=opentelemetry)](https://opentelemetry.io/)
[![DDD](https://img.shields.io/badge/Architecture-DDD%2FCQRS-blueviolet)](backend/)
[![RBAC](https://img.shields.io/badge/Security-5--Tier%20RBAC-red)](architecture/06-RBAC-SYSTEM-PLATFORM.md)
[![MCP Protocol](https://img.shields.io/badge/MCP-2024--11--05-purple?logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cGF0aCBkPSJNMTIgMkM2LjQ4IDIgMiA2LjQ4IDIgMTJzNC40OCAxMCAxMCAxMCAxMC00LjQ4IDEwLTEwUzE3LjUyIDIgMTIgMnoiIGZpbGw9IiNmZmYiLz48L3N2Zz4=)](https://modelcontextprotocol.io/)
[![Claude API](https://img.shields.io/badge/Claude-Opus%204%20%7C%20Sonnet%204-E1BEE7?logo=anthropic)](https://anthropic.com)

<p align="center">
  <strong>TelemetryFlow Platform</strong> is an enterprise-grade observability platform providing complete telemetry collection, storage, and visualization capabilities. 100% OpenTelemetry Protocol (OTLP) compliant with unified metrics, logs, and traces collection.
</p>

</div>

---

# Changelog

All notable changes to **TelemetryFlow Platform Overview Documentation** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.6.0] - 2026-11-22

### Added

- **Error Tracking — TFO-Sentry** documented (`Signals → APM → Error Tracking`):
  Sentry-compatible ingest gateway (DSN-authenticated, off by default), JS
  source-map symbolication, and an HMAC-verified Sentry webhook with trace-id
  correlation.
- **Valkey as the default cache/queue backend** (Redis-compatible, open-source):
  `cache-valkey` (allkeys-lru) + `queue-valkey` (noeviction, BullMQ). Redis
  remains an optional fallback (`CACHE_L2_PROVIDER=redis`).
- **TFO-Agent v1.3.8 capabilities** — deployment reporting (`tfo-agent deploy`),
  a local RUM ingestion edge (`tfo-agent rum-proxy`), **TFO-Agent Flare v1.3.8**
  (`tfo-agent flare` — redacted diagnostic bundle with auto-flare on crash), and
  PostgreSQL 14→18 DB-collector compatibility.
- **TFO-Collector v1.4.0 upgrade notes** — OpenTelemetry Collector `0.165`
  (core `0.165.0` / contrib `0.165.1` / stable pdata `v1.71.0`), gzip
  HTTP-receiver decompression, and the `X-TelemetryFlow-Agent-ID` identity alias.

### Changed

- **Doc-set version aligned to the TelemetryFlow Platform release (2.6.0)** —
  version badges + per-page `Version:` headers `1.4.0` → `2.6.0`.
- **Component versions refreshed to latest:** TFO-Agent `v1.3.8` + TFO-Agent
  Flare `v1.3.8` (OTEL SDK `v1.48.0`), TFO-Collector `v1.4.0` (OTel base Core
  `v1.71.0` / Contrib `v0.165.1`).
- **TFO-Platform v2.6.0 documented as its two components** — TFO-Backend `v2.6.0`
  + TFO-Viz `v2.6.0` (new entries in `architecture/01-SYSTEM-ARCHITECTURE.md`).

## [1.4.0] - 2026-05-14

### Summary

**Database Monitoring, Enhanced Agent & Collector, Component Registry** - Major feature release adding database monitoring with Query Analytics (QAN), 15+ agent collectors with 39+ integrations, enhanced OTEL Collector, component registry system, TFQL query language, and dual API key authentication.

**Key Highlights:**

- Database Monitoring (DBMON) with QAN: AWS RDS, MongoDB, CockroachDB, MySQL, MSSQL, Aurora (9 DB collectors)
- TFO-Agent v1.2.0: Go 1.26, OTEL SDK v1.43.0, 15+ collectors, 39+ integrations, eBPF, Docker/cAdvisor
- TFO-Collector v1.2.1: OCB-native build, OTEL Core v1.58.0, Contrib v0.152.0
- Component Registry: 3 registries (graph 260+, stat-panel 158, datatable 41) with 23 module codes
- TFQL Query Language: Unified query language for PromQL, ClickHouse SQL, Elasticsearch DSL
- 5-Tier RBAC: Super Admin, Admin, Developer, Viewer, Demo with 22+ granular permissions
- Dual API Key Authentication: `tfk-live-*` (key ID) + `tfs-secret-*` (key secret) with Argon2id hashing
- Dual v1/v2 API Endpoints: `/api/v2/` for platform APIs, `/v1/` for OTLP compatibility
- Custom OTEL Extensions: tfootlp, tfo, tfoauth, tfoidentity components

### Added

#### Database Monitoring

- AWS RDS collector with performance insights integration
- MongoDB collector with server status and replica set metrics
- CockroachDB collector with distributed SQL metrics
- MySQL collector with InnoDB and replication metrics
- MSSQL collector with SQL Server performance counters
- Aurora collector with cluster-specific metrics
- QAN (Query Analytics) dashboard with top-N queries, latency histograms, and execution statistics
- Database inventory management with auto-discovery

#### Component Registry System

- Graph Registry: 260+ graph definitions across 23 module codes
- Stat Panel Registry: 158 stat panel definitions
- DataTable Registry: 41 datatable definitions
- Unified composables: `useGraphFromRegistry`, `useStatPanelsFromRegistry`, `useDataTableFromRegistry`
- `RegistryGraphPanel.vue`: unified graph component with 3 variants (default/mini/panel), 13 chart types

#### TFQL Query Language

- Unified query language translating to PromQL, ClickHouse SQL, and Elasticsearch DSL
- Support for `k8s.*` and `container.cadvisor.*` metric prefixes
- Timezone-aware interval grouping
- Step, groupBy, and timezone parameters

#### Agent Enhancements (TFO-Agent v1.2.0)

- Go 1.26 with OTEL SDK v1.43.0
- 15+ collectors including eBPF, Docker/cAdvisor
- 39+ integrations for infrastructure monitoring
- Kubernetes: Services, Endpoints, Ingresses collection
- Timezone-aware metric rollup cascade: raw -> 1m -> 1h -> 1d

#### Collector Enhancements (TFO-Collector v1.2.1)

- OCB-native build (no excessive customization)
- OTEL Core v1.58.0, Contrib v0.152.0
- Custom extensions: tfootlp (OTLP processor), tfo (platform connector), tfoauth (API key auth), tfoidentity (tenant identity)

#### Security

- Dual API Key format: `tfk-live-*` (key ID) + `tfs-secret-*` (key secret)
- Argon2id hashing for API key secrets (replacing bcrypt)
- tfoauth extension for API key management and validation
- tfoidentity extension for tenant identity resolution

### Changed

- ClickHouse database name: `telemetry` -> `telemetryflow_db`
- Backend port: 3100 -> 3000
- NestJS version: 10.x -> 11.x
- Cache strategy: Redis DB 0, prefix `tf:cache:`, L1 In-Memory (60s) + L2 Redis (1800s)
- BullMQ queues on Redis DB 1: otlp-ingestion(10), domain-events(5), telemetry-processing(10), alerts(5), notifications(3), reports(3)
- Repository name: `telemetryflow-platform` -> `telemetryflow-platform-monolith`
- Security contact emails: `security@telemetryflow.id`, `support@telemetryflow.id`

---

## [1.1.2] - 2026-01-09

### Summary

**Documentation Repository Alignment** - Updated repository branding and documentation to accurately reflect the TelemetryFlow Platform Overview Documentation repository. Improved consistency across CONTRIBUTING, SECURITY, and CHANGELOG files.

**Key Highlights:**

- Updated branding from "TelemetryFlow Core" to "TelemetryFlow Platform - Overview Documentation"
- Aligned CONTRIBUTING.md with platform documentation standards
- Updated SECURITY.md with current version and contact information
- Cleaned up CHANGELOG to reflect documentation-specific changes

### Changed

#### CONTRIBUTING.md

- Updated project structure to reflect documentation repository layout
- Added documentation-specific contribution guidelines
- Updated development workflow for documentation contributions
- Added proper references to architecture, backend, frontend, and deployment docs

#### SECURITY.md

- Updated version to 1.1.2-CE
- Updated security contact information
- Refreshed security best practices section
- Updated last modified date to January 2026

#### CHANGELOG.md

- Restructured to focus on documentation changes
- Removed code-specific changelog entries (IAM module, test coverage, etc.)
- Added proper versioning for documentation releases

---

## [1.1.1] - 2026-01-01

### Summary

**Documentation Structure Enhancement** - Comprehensive reorganization of platform documentation with improved navigation and content structure.

**Key Highlights:**

- Reorganized documentation into clear sections (architecture, backend, frontend, deployment)
- Added 15+ module documentation files
- Enhanced shared services documentation
- Added OpenTelemetry collector documentation

### Added

#### Architecture Documentation

- [01-SYSTEM-ARCHITECTURE.md](architecture/01-SYSTEM-ARCHITECTURE.md) - High-level system architecture
- [02-DATA-FLOW.md](architecture/02-DATA-FLOW.md) - Data flow through the system
- [03-MULTI-TENANCY.md](architecture/03-MULTI-TENANCY.md) - Multi-tenancy architecture
- [04-SECURITY.md](architecture/04-SECURITY.md) - Security architecture
- [05-PERFORMANCE.md](architecture/05-PERFORMANCE.md) - Performance optimizations
- [06-RBAC-SYSTEM-PLATFORM.md](architecture/06-RBAC-SYSTEM-PLATFORM.md) - 5-Tier RBAC system

#### Backend Documentation

- [00-BACKEND-OVERVIEW.md](backend/00-BACKEND-OVERVIEW.md) - Backend architecture overview
- [01-TECH-STACK.md](backend/01-TECH-STACK.md) - Technology stack details
- [02-DDD-CQRS.md](backend/02-DDD-CQRS.md) - Domain-Driven Design & CQRS patterns
- [03-MODULE-STRUCTURE.md](backend/03-MODULE-STRUCTURE.md) - Standard module structure

#### Backend Module Documentation

- [100-core.md](backend/modules/100-core.md) - Core IAM module
- [200-auth.md](backend/modules/200-auth.md) - Authentication module
- [300-api-keys.md](backend/modules/300-api-keys.md) - API keys module
- [400-telemetry.md](backend/modules/400-telemetry.md) - Telemetry ingestion module
- [500-monitoring.md](backend/modules/500-monitoring.md) - Uptime monitoring module
- Additional module documentation (600-900 series)

#### Backend Shared Services Documentation

- Cache service documentation
- Logging service documentation
- Queue service documentation
- OpenTelemetry integration documentation

#### Frontend Documentation

- [00-FRONTEND-OVERVIEW.md](frontend/00-FRONTEND-OVERVIEW.md) - Frontend architecture overview
- [01-TECH-STACK.md](frontend/01-TECH-STACK.md) - Vue.js technology stack
- [02-MODULE-STRUCTURE.md](frontend/02-MODULE-STRUCTURE.md) - Frontend module structure
- [03-STATE-MANAGEMENT.md](frontend/03-STATE-MANAGEMENT.md) - Pinia state management
- [04-ROUTING.md](frontend/04-ROUTING.md) - Vue Router configuration
- [05-VISUALIZATION.md](frontend/05-VISUALIZATION.md) - Data visualization components

#### Deployment Documentation

- [CONFIGURATION.md](deployment/CONFIGURATION.md) - Environment configuration guide
- [DOCKER-COMPOSE.md](deployment/DOCKER-COMPOSE.md) - Docker Compose deployment
- [KUBERNETES.md](deployment/KUBERNETES.md) - Kubernetes deployment guide
- [PRODUCTION-CHECKLIST.md](deployment/PRODUCTION-CHECKLIST.md) - Production readiness checklist

#### OpenTelemetry Collector Documentation

- [tfo-otel/](tfo-otel/) - TelemetryFlow OpenTelemetry Collector configuration

### Changed

- Improved README.md with clearer navigation structure
- Enhanced cross-references between documentation sections
- Updated Mermaid diagrams for better visualization

---

## [1.1.0] - 2025-12-15

### Summary

**Initial Documentation Release** - First release of the TelemetryFlow Platform Overview Documentation repository.

**Key Highlights:**

- Complete platform overview documentation
- Architecture documentation with 35+ Mermaid diagrams
- Backend and frontend technology stack documentation
- Deployment guides for Docker and Kubernetes

### Added

#### Platform Overview

- README.md with comprehensive platform introduction
- Problem/solution documentation
- Core capabilities overview
- Technology stack summary

#### Documentation Structure

- Organized directory structure for scalable documentation
- Consistent formatting and styling across all documents
- Cross-referenced navigation between sections

#### Architecture

- System architecture diagrams
- Data flow documentation
- Multi-tenancy design patterns
- Security architecture overview
- Performance optimization guides
- 5-Tier RBAC system documentation

#### Backend

- NestJS backend architecture
- DDD/CQRS pattern implementation guides
- Module structure standards
- 15+ module documentation files

#### Frontend

- Vue.js 3.5 frontend architecture
- State management with Pinia
- Routing configuration
- Visualization component library

#### Deployment

- Docker Compose configuration
- Kubernetes deployment manifests
- Production checklist
- Environment configuration guide

### Technical Details

**Documentation Statistics:**

- Total Markdown Files: 40+
- Mermaid Diagrams: 35+
- Code Examples: 100+
- API Endpoints Documented: 50+

**Coverage:**

- Architecture: Complete system design documentation
- Backend: All 15+ modules documented
- Frontend: All major components documented
- Deployment: Docker, Kubernetes, and production guides

---

## [1.0.0] - 2025-12-01

### Summary

**Repository Creation** - Initial creation of the TelemetryFlow Platform Overview Documentation repository.

### Added

- Initial repository structure
- Apache 2.0 license
- Basic README.md placeholder
- CONTRIBUTING.md guidelines
- SECURITY.md policy

---

## Documentation Guidelines

### Versioning

This documentation repository follows semantic versioning:

- **Major (X.0.0)**: Significant restructuring or new major sections
- **Minor (0.X.0)**: New documentation files or substantial updates
- **Patch (0.0.X)**: Corrections, clarifications, and minor updates

### Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for documentation contribution guidelines.

### Security

See [SECURITY.md](SECURITY.md) for security policy and vulnerability reporting.

---

## Release Information

- **Current Version**: 2.6.0
- **Release Date**: November 22nd, 2026
- **Status**: Production Documentation
- **License**: Apache-2.0

## Related Repositories

| Repository                                                                                          | Description                  |
| --------------------------------------------------------------------------------------------------- | ---------------------------- |
| [telemetryflow-platform-monolith](https://github.com/telemetryflow/telemetryflow-platform-monolith) | Main platform implementation |
| [telemetryflow-collector](https://github.com/telemetryflow/telemetryflow-collector)                 | OpenTelemetry collector (Go) |
| [telemetryflow-agent](https://github.com/telemetryflow/telemetryflow-agent)                         | Telemetry agent (Go)         |
| [telemetryflow-go-sdk](https://github.com/telemetryflow/telemetryflow-go-sdk)                       | Go SDK for telemetry         |
| [order-service](https://github.com/telemetryflow/order-service)                                     | Example microservice         |

## Contributors

- Telemetri Data Indonesia Team

## Acknowledgments

Documentation for [TelemetryFlow Platform](https://github.com/telemetryflow/telemetryflow-platform-monolith) - Enterprise Telemetry & Observability Platform.

---

Built with love by the TelemetryFlow Team
