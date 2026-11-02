# Stratum wiki

Stratum is an SDK on Spring Boot 4.1 and Java 25 that gives microservices ready-made logging,
observability, web, security and more. What it is, how to use it, and every module's settings are in
the repository: [README](https://github.com/exepex/stratum#readme) ·
[Documentation](https://github.com/exepex/stratum/tree/main/docs).

## What this wiki holds

The design discussions and decisions from module reviews: what was found, the options, and what the
owner decided and why.

- **Not here:** accepted architecture decisions (ADRs) and agent rules. They live in the repository,
  change only through reviewed pull requests, and are versioned with the code:
  [ADRs](https://github.com/exepex/stratum/tree/main/docs/adr) ·
  [Agent rules](https://github.com/exepex/stratum/blob/main/AGENTS.md).
- **Not here:** open work. It is tracked as [GitHub issues](https://github.com/exepex/stratum/issues).

## Module reviews

| Module | Status | Decisions |
| --- | --- | --- |
| Core | Done | Merged PRs #80 to #106 |
| Logging starter | Decided, being built | Logging starter review (page to follow) |
| Web (MVC and WebFlux) | Next | — |
| Observability | Planned | — |
| Test support | Planned | — |