# Logging starter review

Decisions from the review of `stratum-starter-logging`, made by Aashish on 2026-11-02. Three
independent judges (Sonnet, Opus and Fable) checked the plan before any building.

This page records what was decided and why. ADRs and agent rules live in the repository. Open work is
tracked in GitHub issues.

**Status:** all decided. One PR is open: #114 moves `LoggingContextConstants`. The rest is to be
built one PR at a time.

## Principles that came out of this review

- **Follow existing standards** (ECS, OpenTelemetry, Spring Boot keys) before inventing our own.
- **Check every decision against eight parameters:** speed, throughput, log volume, memory and leaks,
  data leaks, security, maintainability and scalability.
- **Starter boundaries:**
  - A starter never changes its behaviour based on another starter's settings.
  - Each starter's switch controls only that starter.
  - The starter that owns a unit of work (request, message, job) cleans the log context when that
    work ends.
- **Few keys:**
  - Use Spring Boot's key where one exists.
  - Every new key has a safe default, so most teams set only `stratum.logging.enabled=true`.
- **Fix now only what blocks** (a data leak, an attack path, a real harm to security, scale or
  maintainability). Anything else becomes a GitHub issue.
- **Inside approved work, agents fix review findings without asking.** They ask only about a
  default, a key, a public API or a contract.

## Log format and field names

| Topic | Decision |
| --- | --- |
| Log keys | camelCase, the names the libraries write: `traceId`, `spanId`, `correlationId`. Workflow fields become `workflow`, `rootWorkflow` and `workflowId`. Stratum renames no library field. |
| Error code | Keep `error.code`, the ECS standard name. It is a separate dotted key that Elastic merges into `error`. |
| Metrics and traces | One `workflow.` group, following OpenTelemetry: tags `workflow.name` and `workflow.root`, span attribute `workflow.id`. |
| Planned ECS rename of the trace IDs | Dropped |
| Size limit | `max-field-length` stays human-readable (`16KB`, `1MB`). Text is English only for now, so one character is one byte. |
| Instance ID | See below. |

### Instance ID

- **Default:** a random 10-character ID (lowercase letters and digits, `SecureRandom`) for each
  running copy. A clash between two copies of the same service is about 1 in 70 million at 10,000
  copies.
- **Override:** Spring Boot's `management.opentelemetry.resource-attributes.service.instance.id`. No
  new Stratum key.
- **Where it appears:** every log format, and metrics and traces as `service.instance.id`.
- **When it is made:** only while logging or observability is on.
- **Where the copy runs** (region, zone, host, pod) is added by the platform, through OpenTelemetry's
  standard sources.

## Masking

### Field-aware masking

| Kind of field | Examples | Treatment |
| --- | --- | --- |
| Known safe | `@timestamp`, `log.*`, `service.*`, `traceId`, `httpMethod`, `httpRoute`, `userAgent`, device fields | Not masked, so they cost nothing. |
| Known by name | `password`, `email`, `cardNumber`, `phone` | Masked by name. |
| Free text | `message`, `error.message`, stack-trace message lines, `httpPath`, `httpQuery`, unknown fields | Full content search: secrets, cards, emails, IBANs and phones. |

An unknown field always counts as free text.

### Detection rules

- **Phone numbers:** found with one linear pattern, `+` then 8 to 15 digits. The libphonenumber
  dependency is removed. This closes a CPU attack through caller headers: today an 8 KB header costs
  milliseconds per line.
- **Names are matched by word:** `card_cvv`, `dbPwd` and `userPin` are masked. Names that only
  describe a secret stay visible when they end in an "about" word (`count`, `type`, `length`, `size`,
  `expiry`, `expires`, `enabled`, `required`, `consent`, `rotated`); for example `tokenCount`. The
  built-in list is based on a published reference (OWASP, PCI).
- **Stack traces:** only message lines are checked (the first line, `Caused by:` and `Suppressed:`).
  Lines that start with `at …` and `... N more` are skipped.

### Limits and safety

- A `toString()` that throws writes `[REDACTION_FAILED]` for that one value. The rest of the line is
  still written.
- Lists and maps keep at most `stratum.logging.max-elements` entries: default 10, hard maximum 20.
  After that comes a marker such as `"...[190 more]"`.
- Teams add their own names in `stratum.logging.redaction.extra-keys`. To keep a field out of logs,
  use Lombok's `@ToString.Exclude`.

### Plain text and unmasked outputs

- `format=text` (unmasked) requires `stratum.logging.allow-unmasked-text=true`, or startup stops.
  JSON is always masked. The profile check is removed.
- At startup, Stratum writes one fake secret through every output. Any output that comes back
  unmasked is named in a WARN. This covers an empty Boot format key, a custom formatter and a team's
  own Logback file.

## Sensitive data during incidents (planned; needs an ADR)

- Normal logs are always masked.
- Masked values carry a keyed fingerprint (`****.com#7f3a`) when a key is set.
- Unmasking is a last resort, and it is allowed only when all of these hold:
  - it is off unless the team allows it;
  - it is turned on through an Actuator endpoint, protected by the team's own security;
  - each turn-on needs a reason, such as an incident ID;
  - it lasts 15 minutes by default, longer only on request, and never more than 1 day (fixed in
    code);
  - it switches off by itself, and can be switched off by hand;
  - every on and off is recorded.
- One `SENSITIVE` destination, a separate file. Each field's data class is configured and written as
  `dataClass`. Further routing happens in the log collector.
- The key is required only when unmasking is allowed. Without it, startup fails.
- **Open:**
  - calls without a logged-in user, #110;
  - the fingerprint and file design details, to be settled in the ADR.

## Workflows

- Workflows stay in the logging starter. They use Micrometer's standard Observation API.
- Timing and tracing are on by default. A team turns them off with Spring Boot's
  `management.observations.enable.stratum.workflow=false`.
- A workflow that never finishes stays open. Each remote call needs its own timeout, in its module
  (HTTP client, database, Kafka). Observability shows workflows that run too long.

## Module boundaries

- `stratum.logging.enabled` controls everything the logging starter does, including the workflow
  field carrier, which today runs even when the module is off.
- The servlet request cleanup moves to the webmvc starter and runs under the web switch only.
  - Without the web module, a team removes its own fields with `MDC.putCloseable`.
- `LoggingContextConstants` moves from `core.error` to `core.logging` (PR #114).

## Deferred to GitHub issues

- #110 Unmasking switch called without a logged-in user
- #111 The service MDC field accessor can stop working (lazy init, context close)
- #112 Masking hook for logstash-logback-encoder

## Measured during the review (rough, warm, single thread)

| Case | Cost |
| --- | --- |
| Normal INFO line, all values masked | about 14 µs |
| Stack trace | about 0.6 to 0.8 ms |
| User-Agent of 512 characters packed with phone-like numbers | about 0.64 ms per line |
| 16 KB message with such numbers | about 14 ms |