# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.2] - 2026-12-30

### Changed

- Maintenance release with **no behavior changes**: the published schema is the
  same as 0.2.1. Development tooling is updated to current versions.

## [0.2.1] - 2026-12-14

### Changed

- Maintenance release with **no behavior changes**: the published schema is the
  same as 0.2.0. Development tooling is updated, and the documentation site
  moves to Astro 7 and Starlight 0.43, clearing most of its dependency
  advisories.

## [0.2.0] - 2026-11-16

### Added

- **`audit_skip_noop_generated`, the no-op skip for a table with a stored
  generated column.** PostgreSQL computes generated columns after `BEFORE`
  triggers, so `NEW` holds `NULL` there and the `audit` mixin's
  `00_audit_skip_noop` never sees such a row as unchanged: every identical
  UPDATE went through, bumped `updated_at` and wrote a new row version. Declare
  `01_audit_skip_noop_generated` on that table; it compares every other column
  by its own type's equality. The mixin does not attach it for you, so a table
  that gains a generated column must add it, and `audit_skip_noop` itself is
  unchanged, so tables without one pay nothing extra.

## [0.1.0] - 2026-06-14

### Added

- **`lenient_guc` audit parameter** (default `app.audit_lenient`). When this GUC
  is `'true'`, `audit_stamp` tolerates a missing actor and leaves
  `created_by` / `updated_by` NULL instead of raising — the opt-in for bootstrap
  seeding, where a back-fill resolves the NULLs before the `NOT NULL` tighten.

### Changed

- **`audit_stamp` now refuses actor-less writes with a clear, named error.** A
  write to an audited table with no actor GUC set previously landed `created_by`
  NULL and surfaced only as a bare `NOT NULL` violation (or silently, while the
  columns were still nullable). It now raises `audit_stamp: <actor_guc> is not
set; refusing to write to <schema>.<table>` with a hint, so a forgotten
  session / service context fails loudly at the source. Bootstrap seeding opts
  out via the new `lenient_guc` (run the seed transactions with
  `bootstrapSession: { 'app.audit_lenient': 'true' }`).

## [0.0.2] - 2026-06-13

### Added

- The documentation site now shows the released version as a badge in its
  header, linking to the matching GitHub release. The version is derived from
  the package version at build time, so it always reflects the current release.

## [0.0.1] - 2026-06-10

### Added

- **Standard schema building blocks.** Parameterized mixins — `audit`
  (created/updated timestamps + actor attribution), `audit_log` (field-level
  change history), `timestamps` (actor-free created/updated), and `soft_delete`
  — plus the `audit_stamp` / `audit_diff` / `audit_skip_noop` /
  `timestamps_stamp` trigger functions and the append-only `audit_log` table.
  Each app supplies its own identity table and actor GUC via schema-flow
  `imports` params (`user_table` / `user_pk` / `actor_guc`, defaulting to
  `users` / `user_id` / `app.actor_id`), so the package depends on no app's
  data model.
- **Bootstrap back-fill helper.** `audit_backfill_by(p_actor)` fills NULL
  `created_by` / `updated_by` left by actor-less seeds (so the post-seed
  `NOT NULL` tighten passes), attributing them to a fallback identity the app
  supplies. Call it from a `post/` script — or avoid it entirely by pre-setting
  a sentinel actor for the bootstrap.
- **End-to-end test suite.** Applies the real shipped schema through
  schema-flow `imports` + `params` against a throwaway Postgres (docker
  compose), asserting both structure and audit/timestamp/soft-delete behavior.

[Unreleased]: https://github.com/mabulu-inc/simplicity-schema-std/compare/v0.2.2...HEAD
[0.2.2]: https://github.com/mabulu-inc/simplicity-schema-std/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/mabulu-inc/simplicity-schema-std/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/mabulu-inc/simplicity-schema-std/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/mabulu-inc/simplicity-schema-std/compare/v0.0.2...v0.1.0
[0.0.2]: https://github.com/mabulu-inc/simplicity-schema-std/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/mabulu-inc/simplicity-schema-std/releases/tag/v0.0.1
