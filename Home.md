<!-- generated from docs/README.md -->
# Stratum documentation

Welcome. This is the home of the Stratum documentation. The [project README](Project-README) gives the
overview; these pages give the detail: how to set Stratum up, how to configure each part of it, and
how to use it day to day. The same pages are copied into the
[Stratum wiki](https://github.com/exepex/stratum/wiki), which also holds the audit reports. Edit
them in the repository's `docs/` folder, not in the wiki
([how the copy works](Contributing#the-wiki)).

> [!NOTE]
> Stratum is under construction: some modules are built, some partly built and some only planned. Each
> module page's status line says whether it describes built or **planned** behaviour; planned behaviour is
> the design target and may change in a later release. The `groupId` is `io.github.exepex.stratum`
> ([ADR 0018](ADR-0018-group-id-io-github-exepex)).
>
> Examples use the latest released version, `0.2.0`. These pages describe Stratum's `main` branch, which
> may hold changes made after 0.2.0: the [0.2.0 release notes](Releases-0.2.0) say what 0.2.0
> contains, and [Using a snapshot](Getting-started-installation#using-a-snapshot) shows how to try
> the latest published snapshot of `main`, `0.3.0-SNAPSHOT`.

## Where to start

| If you are... | Read, in this order |
| --- | --- |
| New to Spring Boot or to microservices | [Core concepts](Getting-started-concepts) → [Quick start](Getting-started-quick-start) → [Configuration basics](Configuration-basics) |
| An experienced Spring developer | [Quick start](Getting-started-quick-start) → [Overriding defaults](Configuration-overriding-defaults) → the module pages you need |
| Moving an existing service to Stratum | [Installation](Getting-started-installation) → [Stratum as your parent POM](Getting-started-with-stratum-parent) or [Stratum as a dependency](Getting-started-with-stratum-bom) → [Migrating a service](Guides-migrating-a-service) |
| Already using your company's framework | [Installation](Getting-started-installation) → [Stratum as a dependency](Getting-started-with-stratum-bom) → [Using Stratum with a company framework](Guides-company-framework) |
| Looking up one property | [Configuration reference](Configuration-reference) |

## Getting started

| Page | What it covers |
| --- | --- |
| [Core concepts](Getting-started-concepts) | Starters, beans, auto-configuration, properties and profiles, explained from the beginning, plus a glossary. |
| [Installation](Getting-started-installation) | Adding Stratum to a service: parent POM or BOM, choosing starters, checking that it works. |
| [Stratum as your parent POM](Getting-started-with-stratum-parent) | The complete `pom.xml` of a microservice with `stratum-microservice-parent` as the parent, `stratum-parent` for other kinds of application, and what each parent sets for you. |
| [Stratum as a dependency, under another parent](Getting-started-with-stratum-bom) | Complete `pom.xml` examples under `spring-boot-starter-parent` and under a company parent, the properties to set, what you lose without `stratum-parent`, and an older Spring Boot in the parent. |
| [Quick start](Getting-started-quick-start) | Build a small but complete service step by step: REST API, logs, tracing, a downstream call, tests. |

## Configuration

| Page | What it covers |
| --- | --- |
| [Configuration basics](Configuration-basics) | YAML and properties side by side, property names, types (durations, sizes, lists, maps), environment variables, validation, IDE completion. |
| [Profiles and environments](Configuration-profiles-and-environments) | Per-environment settings, which source wins, keeping secrets out of files. |
| [Overriding defaults](Configuration-overriding-defaults) | Changing values, customizers, replacing beans, switching modules off. |
| [Shared settings](Configuration-shared-settings) | The service's name and environment, the instance ID, the Spring Boot keys Stratum gives a default, a complete example. |
| [Configuration reference](Configuration-reference) | Every `stratum.*` key with its type, default and description, generated from the code, by module and group, with a link to each module's page. |

## Modules

Each module page follows the same layout so you always know where to look:
**what it does → add it → what you get → properties → examples → customize → switch off → troubleshoot.**

| Module | Page |
| --- | --- |
| Parent POMs and BOM | [parent-and-bom.md](Modules-parent-and-bom) |
| Bundle starters (one dependency per kind of application) | [bundles.md](Modules-bundles) |
| Web, for Spring MVC and WebFlux (errors, request logs, correlation IDs, timeouts, body limits) | [web.md](Modules-web) |
| Web backward-compatible mode, which keeps existing consumers' error bodies | [web-compatible-mode.md](Modules-web-compatible-mode) |
| Web response timeouts, for Spring MVC and WebFlux | [web-timeouts.md](Modules-web-timeouts) |
| Web request body size limit, for Spring MVC and WebFlux | [web-body-limit.md](Modules-web-body-limit) |
| Web answers to database failures: `503` for a busy database, `409` for a data conflict | [web-database-errors.md](Modules-web-database-errors) |
| Web request log line: headers, token claims and switching it off | [web-request-log.md](Modules-web-request-log) |
| Web MVC (error responses for Spring MVC services) | [stratum-starter-webmvc/README.md](stratum-starter-webmvc) |
| WebFlux (error responses for reactive services) | [stratum-starter-webflux/README.md](stratum-starter-webflux) |
| Logging | [stratum-starter-logging/README.md](stratum-starter-logging) |
| Logging workflows (named business work in logs, metrics and traces) | [logging-workflows.md](Modules-logging-workflows) |
| Logging rate limits and sampling (each logger's lines per second, kept DEBUG and INFO lines) | [logging-volume.md](Modules-logging-volume) |
| Observability (metrics, tracing, health) | [stratum-starter-observability/README.md](stratum-starter-observability) |
| Observability meter caps (total meters, HTTP client hosts, the `uri` tag) | [observability-metrics.md](Modules-observability-metrics) |
| Observability of Kafka, RabbitMQ and JMS messages | [observability-messages.md](Modules-observability-messages) |
| Observability traces (correlation ID, baggage, URLs on spans, errors on spans, span size, dropped spans, health probes, sampling and tail sampling) | [observability-traces.md](Modules-observability-traces) |
| Observing a service's stack: JWT access tokens, PostgreSQL, Redis, JMS, and counting active users | [observability-service-stack.md](Modules-observability-service-stack) |
| Observability known gaps, and which backends (OTLP HTTP and gRPC, Prometheus, Zipkin) are tested | [observability-known-gaps.md](Modules-observability-known-gaps) |
| Security (resource server, JWT) | [security.md](Modules-security) |
| OAuth2 client (the service's own tokens for the HTTP client) | [oauth2-client.md](Modules-oauth2-client) |
| HTTP client | [http-client.md](Modules-http-client), [auth and mTLS](Modules-http-client-auth), [errors](Modules-http-client-errors), [mocked clients](Modules-http-client-mocks), [retries and the circuit breaker](Modules-http-client-resilience), [clients Stratum did not build](Modules-http-client-own-clients), [headers and interceptors](Modules-http-client-headers), [call log and meters](Modules-http-client-observability), [streaming](Modules-http-client-streaming) |
| Resilience | [resilience.md](Modules-resilience) |
| Data (JPA, JDBC, connection pool, transactions) | [data-jpa.md](Modules-data-jpa), [jdbc.md](Modules-jdbc), [data.md](Modules-data) (the JDBC boundary every data starter shares), [statement time limits](Modules-data-statement-limits), [TLS check](Modules-data-tls-check), [PostgreSQL login limit](Modules-data-login-limit), [query spans](Modules-data-query-spans), [named pools](Modules-data-named-pools) and [repositories on a pool](Modules-data-named-pools#repositories-on-a-pool) |
| Cache | [cache.md](Modules-cache) |
| Cache when Redis is down | [cache-redis-down.md](Modules-cache-redis-down) |
| Cache stored values | [cache-values.md](Modules-cache-values) |
| Cache time to live and timeout per cache | [cache-per-cache.md](Modules-cache-per-cache) |
| Cache name on Redis spans | [cache-traces.md](Modules-cache-traces) |
| Cache null results | [cache-null-results.md](Modules-cache-null-results) |
| Cache in Caffeine | [cache-caffeine.md](Modules-cache-caffeine) |
| Cache reactive and async methods | [cache-reactive.md](Modules-cache-reactive) |
| Kafka | [kafka.md](Modules-kafka) |
| Cloud connectors | [cloud.md](Modules-cloud) |
| Testing (`stratum-test`) | [test.md](Modules-test) |

## Guides

| Page | What it covers |
| --- | --- |
| [Migrating a service](Guides-migrating-a-service) | Moving an existing Spring Boot service onto Stratum, one concern at a time. |
| [Versioning and upgrades](Guides-upgrading) | How Stratum versions work, what an upgrade involves, the compatibility table. |
| [Using Stratum with a company framework](Guides-company-framework) | Keeping your company's parent and framework, which bean wins, turning off overlapping modules, forking Stratum under the company parent. |
| [Log fields across threads](Guides-context-across-threads) | Which log fields follow a request to `@Async` methods, executors, event listeners, Reactor and virtual threads, and what your own threads need. |
| [Linking work that runs later](Guides-linking-later-work) | When a job's trace and correlation ID should link to the API request that caused it, and how to link work a request saves for later. |
| [Architecture](Guides-architecture) | How Stratum is built inside: repository layout, how defaults are applied, module rules. |
| [What your caller learns](Guides-what-your-caller-learns) | The status and code a caller gets for each failure Stratum answers, whether it sends the request again, whether the work may be done, what jobs and listeners see, and timeouts in a chain of services. |
| [Error and warning codes](Guides-error-codes) | What Stratum's codes look like, the internal and external error objects, using codes in your service, and every code with its fix. |
| [Troubleshooting](Guides-troubleshooting) | Finding out what Stratum configured, and fixes for common problems. |
| [FAQ](Guides-faq) | Short answers to common questions. |
| [Release notes for 0.3.0](Releases-0.3.0) | Not released yet: the changes made on `main` since 0.2.0, with the steps to migrate. |
| [Release notes for 0.2.0](Releases-0.2.0) | What 0.2.0 changed since 0.1.0, with the steps to migrate. |
| [Release notes for 0.1.0](Releases-0.1.0) | What Stratum's first release contains, the modules left out of it and its known gaps. |

## Architecture decisions

| Record | What it decides |
| --- | --- |
| [ADR 0001: Stratum next to a company framework](ADR-0001-coexistence-with-company-frameworks) | The parent sets the Spring Boot version, a company's bean wins over Stratum's, and a fork under the company parent is supported but not recommended. |
| [ADR 0002: No startup check of the Spring Boot version](ADR-0002-no-startup-version-check) | Replaces the startup version check of ADR 0001: the parent POM alone decides the Spring Boot version. |
| [ADR 0003: Bundle starters and module switches](ADR-0003-bundle-starters-and-module-switches) | One bundle starter per kind of application instead of parents, and every module off until `stratum.<module>.enabled=true`. Replaced in part by ADR 0010. Also replaced in part by ADR 0019. |
| [ADR 0004: Weekly dependency updates with Dependabot](ADR-0004-dependency-updates) | Dependabot opens grouped upgrade pull requests every week, Spring upgrades together, each one runs the full build and the owner merges it. |
| [ADR 0005: Every version in the root POM](ADR-0005-versions-in-the-root-pom) | Replaces two parts of ADR 0004: the root `pom.xml` inherits Spring Boot's parent and sets every version Stratum chooses, so no version is copied by hand. |
| [ADR 0006: Separate starters for Spring MVC and WebFlux](ADR-0006-separate-mvc-and-webflux-starters) | `stratum-starter-webmvc` and `stratum-starter-webflux` share one library and one set of `stratum.web.*` keys, and a new reactive microservice bundle brings WebFlux. |
| [ADR 0007: Warn when Spring Boot is outside the supported line](ADR-0007-spring-boot-version-warning) | Amends ADR 0002: Stratum logs one `SX-CORE-1005` warning at startup for an unsupported Spring Boot version, and never stops the service. |
| [ADR 0008: One error format, with a backward-compatible mode on by default](ADR-0008-error-format-and-backward-compatible-mode) | RFC 9457 Problem Details is the standard; `stratum.web.backward-compatible` is `true` by default so running services keep their consumers' error bodies and get no new limits, and the mode is permanent and frozen. Replaced in part by ADR 0010: the switch is now `stratum.backward-compatible`, `false` by default. |
| [ADR 0009: Mark internal types with `@StratumInternal`, and keep packages free of cycles](ADR-0009-public-api-and-no-package-cycles) | Every public type a service must not use carries `@StratumInternal`, a type without it is API, an API type exposes only API types, no class moves, and no package ever depends on another in a cycle. |
| [ADR 0010: Modules on when present, and one compatibility switch](ADR-0010-modules-on-when-present-and-one-compatibility-switch) | Replaces parts of ADR 0003, 0006 and 0008, and brings back a step of ADR 0001: every module is on when its starter is on the classpath, a service turns one off with `stratum.<module>.enabled=false`, and one `stratum.backward-compatible` switch in `stratum-core`, `false` by default, protects only external contracts. Both decisions are built: decision 1 in item 2a, decision 2 in item 2b. |
| [ADR 0011: HTTP client starters on Spring HTTP interfaces, with one Stratum block per client](ADR-0011-http-client-starters) | Each client is a `@StratumClient` interface with its own `stratum.http-client.clients.<name>` block and its own pool; Resilience4j is the only retry layer, with fixed retry and breaker rules; safe defaults (8s total, 2s pool wait, 5-minute connection lifetime); token relay fails closed. Changes ST-ENG-34, ST-SEC-03 and ST-ENG-51. Mostly built; the open items are #308, #262 and #269. |
| [ADR 0012: Changes to the HTTP client starters found while building them](ADR-0012-http-client-changes-found-while-building) | Replaces three parts of ADR 0011: the key is `interfaces`, a list; `MockClient` lives in the HTTP client starter; and `stratumHttpClients.restClient(name)` sends each call once, with retry from a `resilience(name)` wrapper. Replaced in part by ADR 0014. |
| [ADR 0013: Retry and circuit breaker keys for the HTTP client starters](ADR-0013-http-client-retry-and-circuit-breaker-keys) | Replaces the `retries`, `retry-delay` and `circuit-breaker` keys of ADR 0011 with the `retry` and `circuit-breaker` groups, named as in Spring and Resilience4j, under `defaults` and each client; what is retried and counted stays fixed. |
| [ADR 0014: A client's RestClient and RestTemplate are beans that retry and guard their calls](ADR-0014-http-client-beans-that-retry) | Replaces ADR 0012 decision 3 and ADR 0011's `resilience(name)`: each client is a `RestClient` and a `RestTemplate` bean, injected by `@Qualifier("<name>")`, whose calls retry and are guarded by the client's settings within `total-timeout`; a call with a body is sent once; a client with its own engine gets `settings(name)` only, its retry and breaker in #262. |
| [ADR 0015: A limit on the request body an HTTP client interceptor reads](ADR-0015-http-client-interceptor-body-limit) | `OutgoingRequest.body()` reads at most `interceptor-body-limit` (1 MiB by default, 1 B to 1 GiB, in both modes); a larger body fails before sending with `SX-HTTPC-0005`, not retried and ignored by the circuit breaker. |
| [ADR 0016: The HTTP client's call log key, its redaction signal and its meters](ADR-0016-http-client-call-log-and-meters) | Adds the key `call-log` (`errors`, `all`, `none`); the logging starter tells the client starter its redaction runs through a marker bean, so the line carries the masked `url` only then; Stratum's own meters per client, with the pool-full counter of #237. |
| [ADR 0017: A limit on the body of a successful answer an HTTP client reads](ADR-0017-http-client-response-body-limit) | A client reads at most `response-body-limit` of a successful answer (32 MB by default, `-1` for none, otherwise 1 B to 1 GiB, in both modes); a larger one fails with `SX-HTTPC-0006`, not retried and counted as a success by the circuit breaker; an `InputStream` download is not limited. |
| [ADR 0018: The Maven groupId is `io.github.exepex.stratum`; Java packages stay under `com.exepex.stratum`](ADR-0018-group-id-io-github-exepex) | The domain `exepex.com` is lost, so Stratum cannot prove `com.exepex` on Maven Central and a third party could claim it; every artifact moves to `io.github.exepex.stratum`, verified through the GitHub organisation `exepex`, and the Java packages do not change. |
| [ADR 0019: One parent per kind of application, which brings its bundle; one BOM](ADR-0019-one-parent-per-kind-of-application) | Replaces ADR 0003 decision 3: a parent per kind of application, such as `stratum-microservice-parent`, inherits `stratum-parent` and brings that kind's bundle, `stratum-test` and `spring-boot-starter-test`, so a new microservice writes only `<parent>`; `stratum-bom` stays the one BOM. |
| [ADR 0020: Version numbers and releases](ADR-0020-version-numbers-and-releases) | What a minor and a patch release may change before 1.0, `main` on the next minor's `-SNAPSHOT`, fixes forward with a patch branch only for an urgent security fix, the owner tags and releases, and at most one planned release a month because of Maven Central's publishing limits. |
| [ADR 0021: Publish to Maven Central only when the owner runs it](ADR-0021-publish-only-when-the-owner-runs-it) | Replaces ADR 0020's statement that each push to `main` deploys a snapshot: the Publish workflow runs only for a tag `v<version>` the owner creates, or when the owner runs it on `main` or a `release/*` branch. |
| [ADR 0022: The routing data source is Stratum's only primary bean](ADR-0022-routing-data-source-is-the-only-primary) | Narrows ADR 0001 decision 2 for one bean: with repositories mapped to named pools, `stratumRoutingDataSource` is the one primary `DataSource`, and a service's own data source or primary `DataSource` stops startup with `SX-DATA-1007` instead of making Stratum back off. |

## Contributing

| Page | What it covers |
| --- | --- |
| [Contributing guide](Contributing) | How to propose a change, when a new starter makes sense, the checklist every starter must meet. |

## Conventions used in these pages

- **Planned** marks behaviour that is designed but not built yet.
- Every configuration example is shown in **YAML** (`application.yml`) and **properties**
  (`application.properties`). Use whichever your service uses; they are equivalent.
- Every setting can also be set in Java code, through the module's customizer or builder, for services whose
  configuration files would grow too large. **Planned:** each module page will show this once the module's Java
  API is designed.
- Durations are written like `5s`, `200ms` or `10m`. Sizes are written like `10MB`.
- `<name>` in a property key means "a name you choose", for example the name of a downstream service.

---
_Copied from [docs/README.md](https://github.com/exepex/stratum/blob/main/docs/README.md); edit it there, not in the wiki._
