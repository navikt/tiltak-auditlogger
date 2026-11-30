## Kotlin

- Follow the existing JUnit 5 and `kotlin.test` assertion style. Do not require
  Kotest or a new test dependency.
- Check that changes to JSON handling reuse the mapper configured in `AppConfig`
  and preserve Kotlin, Java Time, and unknown-property handling.

## Audit event compatibility

- Flag changes to `AuditEntry` field names, types, required fields, or `EventType`
  values that could break events from the producer applications.
- Preserve CEF mappings, including `READ` to `ACCESS` and
  `forespørselTillatt` to `PERMIT` or `DENY`, unless the PR explicitly changes them.
- Request regression tests for changed deserialization, sanitization, or CEF
  mapping behavior. Use synthetic test data.
- Review changes to Kafka consumption and exception handling for lost audit
  events or duplicate processing. Do not assume retry or dead-letter handling exists.

## Norwegian text (all `.md` and user-facing strings)

- Use Norwegian bokmål for user-facing text
- Avoid unnecessary anglicisms when good Norwegian alternatives exist

## Security

- No secrets, tokens, or credentials in code
- No raw audit payloads or person identifiers in ordinary application logs
- Preserve exception-message sanitization with `vaskFnr`; flag new error paths
  that could expose payload contents. Do not treat this helper as a general PII filter.
- Flag changes that expose the local test endpoint outside test support
- GitHub Actions pinned to full SHA with version comment

## Over-editing

Flag changes where the diff is disproportionate to the stated goal:

- Renamed variables or parameters not related to the fix
- Restructured working code without justification
- Added refactoring outside the PR scope
