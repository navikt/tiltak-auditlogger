# Copilot Instructions for tiltak-auditlogger

<!-- This file captures repository-specific context.
     Nav-wide language and framework conventions are provided by installed Copilot instructions. -->

## Repository Overview

Team Tiltak owns this application. It consumes audit events from
`tiltaksgjennomforing-api` and `tiltak-refusjon-api` on the Kafka topic
`arbeidsgiver.tiltak-audit-hendelse`. Events are deserialized into `AuditEntry`
and mapped to CEF messages using `no.nav.common:audit-log`, for forwarding to
ArcSight for audit oversight. This is a Kafka consumer, not a user-facing API.

## Tech Stack

- Kotlin and Java 25, built with Maven (see `pom.xml` for versions)
- Spring Boot, Spring Kafka, and Actuator
- Jackson with Kotlin and Java Time modules
- `no.nav.common:audit-log` for CEF audit messages
- Nais (Kubernetes on GCP)

## Key Patterns

- Main code is under `src/main/kotlin/no/nav/team_tiltak/tiltak_auditlogger/`.
  Configuration is under `src/main/resources/`; tests and local test support
  are under `src/test/`.
- `AuditHendelseConsumer` consumes JSON events with the `kafka` profile.
  `AppConfig` supplies the Jackson `ObjectMapper`, with Kotlin and Java Time
  support and unknown properties ignored. Reuse this mapper.
- `AuditEntry` defines the incoming event contract. Preserve field names,
  types, and enum values unless a contract change is explicitly requested.
- `LoggAuditMelding` maps events to CEF. `READ` maps to `ACCESS`, and
  `forespørselTillatt` determines `PERMIT` or `DENY`.
- Keep audit output separate from application diagnostics. Never add raw
  payloads, person identifiers, or credentials to ordinary application logs.
  Preserve `vaskFnr` sanitization of exception messages; it is not a general
  guarantee that arbitrary text is free of personal data.
- Normal startup requires `MILJO`. The `lokal` profile and
  `LokalAuditloggerApplication` support local testing without Kafka, with a
  test-only `POST /melding` endpoint. See `README.md` for setup.

## Build and Test

- Run `mvn test` after changes; `mvn package -B` builds and runs tests.
- Existing tests use JUnit 5 with `kotlin.test` assertions such as
  `assertEquals` and `assertFalse`. Follow this style without adding a test library.
- `JsonDeserialiseringTest` covers event deserialization and sanitization of
  error messages. Extend coverage when changing either behavior, using synthetic data.

## Minimal Editing

When fixing a bug or implementing a feature, change only what is necessary.
Do not rename variables, restructure working code, or refactor beyond the task at hand.
Keep diffs small and focused so they are easy to review.
