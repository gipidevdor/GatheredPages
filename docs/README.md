# Gathered Pages documentation

| Task | Guide |
| --- | --- |
| Try the forum | [Quick start](../README.md#quick-start) |
| Deploy it | [Deployment](DEPLOYMENT.md) |
| Check or repair an installation | [Doctor](ops/doctor.md) |
| Back up or upgrade | [Backups](ops/backup-and-restore.md) · [Upgrades](ops/upgrade.md) |
| Change the code | [Contributing](../CONTRIBUTING.md) · [Architecture](../ARCHITECTURE.md) |
| Improve the documentation | [Writing guide](WRITING.md) |
| Measure performance | [Performance guide](PERFORMANCE.md) · [Benchmarks](../benchmarks/README.md) |
| Assess release readiness | [Criteria](../ROADMAP.md#release-readiness) · [Dated review](release/readiness-review.md) |

Guides describe the current system. [ADRs](adr/README.md) record decisions;
[quality reviews](QUALITY_PROGRAM.md) and [operator evidence](ops/evidence)
record what was verified on a given date. Historical references may name retired
migrations: use the [current migration map](../migrations/README.md) for the
installed schema.

Use **Gathered Pages** in prose and keep the existing technical identifiers.
See [naming](BRANDING.md), [governance](../GOVERNANCE.md) and
[contribution rules](../CONTRIBUTING.md) when changing the documentation.

## Understand the system

| Document | What it covers |
| --- | --- |
| [Name and mark](BRANDING.md) | Gathered Pages identity, installation names and technical identifiers |
| [Architecture](../ARCHITECTURE.md) | The SSR-first modular monolith and its boundaries |
| [Database transport](adr/0174-mojo-pg-is-the-runtime-stored-function-transport.md) | Mojo::Pg transport, transaction ownership, notifications and maintainer fixtures |
| [Subsystems](architecture) | Bootstrap, presentation, web access, per-area workflow boundaries, operational profiles and partition lifecycle |
| [Composer drafts](architecture/composer-drafts.md) | Private thread/reply drafts, native Save/Preview, progressive autosave, publication and retention contracts |
| [Events](../EVENTS.md) | Event envelope and delivery contracts |
| [Outbox lifecycle](OUTBOX_LIFECYCLE.md) | Transactional outbox, retries, and dead letters |
| [Realtime](realtime.md) | Realtime as an enhancement boundary |
| [View models](VIEW_MODELS.md) | SSR view models between controllers and templates |
| [Internationalisation](i18n.md) | Locale negotiation and translation boundaries |
| [Architecture decisions](adr) | Architecture decision records |

The [ADR index](adr/README.md) lists every decision. For the broader design,
start with [foundational architecture](adr/0049-foundational-architecture.md),
[workflow contracts](adr/0091-executable-architecture-contract.md) and
[engineering invariants](adr/0093-verifiable-engineering-invariants.md).
The [layer map](../ARCHITECTURE.md#layer-map) describes the current module layout.

## Use the product

| Document | What it covers |
| --- | --- |
| [MVP](MVP.md) | Every route that is traversable today |
| [Product flows](PRODUCT_FLOWS.md) | Product workflows present in the repository |
| [Product backlog](PRODUCT_BACKLOG.md) | Implemented features and proposed priorities, with acceptance criteria |
| [API](../API.md) | API posture: JSON responses today, versioning rules for later |
| [Passkeys registration](passkeys-registration.md) | Passkey registration, login, revocation and account lifecycle |

## Deploy and operate

| Document | What it covers |
| --- | --- |
| [Deployment](DEPLOYMENT.md) · [Deployment evidence](DEPLOYMENT_EVIDENCE.md) | Running Gathered Pages behind a reverse proxy, and the evidence gate |
| [Observability](OBSERVABILITY.md) | Health, logs, and metrics |
| [PostgreSQL reliability](POSTGRESQL_RELIABILITY.md) | PostgreSQL 16–18 audit, feature matrix, implementation decisions and verification |
| [Migrations](../migrations/README.md) | Current baseline and migration rules |
| [Postgres diagnostics](ops/postgres-diagnostics.md) | Optional SQL cost statistics and read-only lock, vacuum, freeze, WAL and checkpoint diagnostics |
| [Reactor backend](ops/reactor-backend.md) | Declared versus actual event-loop reactor |
| [Scheduled jobs](ops/scheduled-jobs.md) | Hourly retention/orphan cleanup command |
| [Dead letters](ops/dead-letters.md) | Inspect, keep, or purge exhausted outbox messages |
| [Search rebuild](ops/search-rebuild.md) | Rebuild the search index; tell a lagging indexer from a stalled one |
| [Partition maintenance](ops/partition-maintenance.md) | Rolling monthly log partitions: the daily timer, migrate's window step, conflicts |
| [SQL api role](ops/sql-api-role.md) | Separate migration credentials and a runtime login restricted to the function API |
| [Reload and restart](ops/reload-and-restart.md) | Restart services or resize the worker pool |
| [Unix daemons](ops/unix-daemons.md) | Service lifecycle, signal handling, file permissions and native supervisor acceptance checks |
| [Backup and restore](ops/backup-and-restore.md) | Create, verify and restore backups; point-in-time recovery |
| [Doctor](ops/doctor.md) | Check an installation and act on each result |
| [Upgrade](ops/upgrade.md) | The upgrade in three commands, ending with `gpforum doctor --upgrade` |
| [Mail check](ops/mail-check.md) | Identity mail transport dry-run / SMTP probe |
| [Console and CLI](ops/console-and-cli.md) | Choose between the command line and admin console |
| [Staging drills](ops/staging-drills.md) | Throwaway migrate / dump / attachments / deploy checklist |
| [Staging host](ops/staging-host.md) | Bring up and verify staging behind TLS |
| [Stress load](ops/stress-load.md) | Concurrent HTTP stress profiles against a base URL |
| [Private beta checklist](ops/private-beta-checklist.md) | Print the private-beta readiness checklist |
| [Evidence](ops/evidence) | Dated local and staging evidence |
| [Evidence validation](ops/evidence-validate.md) | Validate operator-captured evidence JSON before archiving it |
| [Readiness review](release/readiness-review.md) | Latest go / no-go review |

## Performance

| Document | What it covers |
| --- | --- |
| [Performance](PERFORMANCE.md) | Query budgets, caching, profiling, tuning and reproducible evidence |
| [SQL functions performance](architecture/sql-functions-performance.md) | Stored-function architecture and historical DBIx comparison; current transport uses Mojo::Pg |
| [Migration baseline, November 2026](architecture/migration-baseline-2026-11.md) | Current fresh-database baseline, schema equivalence and validation |
| [Migration baseline 1.0](architecture/migration-baseline-1.0.md) | Historical comparison of the earlier 1.0 baseline with the 0.x chain |
| [OS runtime enforcement](OS_RUNTIME_ENFORCEMENT.md) · [Evidence](OS_RUNTIME_EVIDENCE.md) | Runtime enforcement of the OS contract, and its evidence |

## Security and correctness

| Document | What it covers |
| --- | --- |
| [Threat model](THREAT_MODEL.md) | Assets, actors, trust boundaries, and the mitigation and test at each |
| [ASVS 5.0](security/asvs-5.0.md) | OWASP ASVS 5.0.0 requirements, evidence and remaining gaps |
| [Engineering correctness](ENGINEERING_CORRECTNESS.md) | Engineering correctness freeze |
| [Audit](audit) | Audits of transactional correctness, failure modes, and the email lifecycle |
| [CPAN license review](CPAN_LICENSE_REVIEW.md) | Dependency license gate |

## Interface

| Document | What it covers |
| --- | --- |
| [UI system](UI_SYSTEM.md) · [Design system](ui/design-system.md) | SSR design system built from Mojolicious partials |
| [UI accessibility](UI_ACCESSIBILITY.md) · [Accessibility](ui/accessibility.md) | WCAG 2.2 AA guidelines |
| [Functional coverage](ui/functional-coverage.md) | Interface entry points, feature manifest and PostgreSQL coverage gate |
| [Theming](../THEMING.md) | Themes and design tokens |
