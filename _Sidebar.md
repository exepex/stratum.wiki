<!-- generated from docs/README.md -->
**[Home](Home)**

**Getting started**
- [Core concepts](Getting-started-concepts)
- [Installation](Getting-started-installation)
- [Quick start: build your first Stratum service](Getting-started-quick-start)

**Configuration**
- [Configuration basics](Configuration-basics)
- [Profiles and environments](Configuration-profiles-and-environments)
- [Overriding defaults](Configuration-overriding-defaults)
- [Configuration reference](Configuration-reference)

**Guides**
- [Migrating a service to Stratum](Guides-migrating-a-service)
- [Versioning and upgrades](Guides-upgrading)
- [Using Stratum with a company framework](Guides-company-framework)
- [Log fields across threads](Guides-context-across-threads)
- [Linking work that runs later](Guides-linking-later-work)
- [Architecture](Guides-architecture)
- [Error and warning codes](Guides-error-codes)
- [Troubleshooting](Guides-troubleshooting)
- [Frequently asked questions](Guides-faq)
- [Contributing to Stratum](Contributing)

**Modules**
- [Parent POM and BOM: `stratum-parent` and `stratum-bom`](Modules-parent-and-bom)
- [Bundle starters: one dependency per kind of application](Modules-bundles)
- [Web: `stratum-starter-webmvc` and `stratum-starter-webflux`](Modules-web)
- [Web: backward-compatible mode](Modules-web-compatible-mode)
- [Web: response timeouts](Modules-web-timeouts)
- [Web: request body size limit](Modules-web-body-limit)
- [Web MVC: `stratum-starter-webmvc`](stratum-starter-webmvc)
- [WebFlux: `stratum-starter-webflux`](stratum-starter-webflux)
- [Logging: `stratum-starter-logging`](stratum-starter-logging)
- [Logging: workflows](Modules-logging-workflows)
- [Logging: rate limits and sampling](Modules-logging-volume)
- [Observability: `stratum-starter-observability`](stratum-starter-observability)
- [Observability: meter caps](Modules-observability-metrics)
- [Observability: messages](Modules-observability-messages)
- [Observability: traces](Modules-observability-traces)
- [Security: `stratum-starter-security`](Modules-security)
- [OAuth2 client: `stratum-starter-oauth2-client`](Modules-oauth2-client)
- [HTTP client: `stratum-starter-http-client`](Modules-http-client)
- [Resilience: `stratum-starter-resilience`](Modules-resilience)
- [Data: `stratum-starter-data-jpa`](Modules-data-jpa)
- [Cache: `stratum-starter-cache`](Modules-cache)
- [Cache: when Redis is down](Modules-cache-redis-down)
- [Cache: stored values](Modules-cache-values)
- [Cache: time to live and timeout per cache](Modules-cache-per-cache)
- [Cache: the cache name on Redis spans](Modules-cache-traces)
- [Cache: null results](Modules-cache-null-results)
- [Cache: Caffeine](Modules-cache-caffeine)
- [Cache: reactive and async methods](Modules-cache-reactive)
- [Kafka: `stratum-starter-kafka`](Modules-kafka)
- [Cloud connectors: `stratum-starter-cloud-*`](Modules-cloud)
- [Testing: `stratum-test`](Modules-test)

**Decisions (ADRs)**
- [ADR 0001: Stratum next to a company framework](ADR-0001-coexistence-with-company-frameworks)
- [ADR 0002: No startup check of the Spring Boot version](ADR-0002-no-startup-version-check)
- [ADR 0003: Bundle starters and module switches](ADR-0003-bundle-starters-and-module-switches)
- [ADR 0004: Weekly dependency updates with Dependabot](ADR-0004-dependency-updates)
- [ADR 0005: Every version in the root POM](ADR-0005-versions-in-the-root-pom)
- [ADR 0006: Separate starters for Spring MVC and WebFlux](ADR-0006-separate-mvc-and-webflux-starters)
- [ADR 0007: Warn when Spring Boot is outside the supported line](ADR-0007-spring-boot-version-warning)
- [ADR 0008: One error format, with a backward-compatible mode on by default](ADR-0008-error-format-and-backward-compatible-mode)
- [ADR 0009: Mark internal types with `@StratumInternal`, and keep packages free of cycles](ADR-0009-public-api-and-no-package-cycles)
- [ADR 0010: Modules on when present, and one compatibility switch](ADR-0010-modules-on-when-present-and-one-compatibility-switch)

**Audit reports**
- [Logging starter review](Logging-starter-review)
