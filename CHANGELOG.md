# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Merchant activation controls with admin authorization and tests.
- Rolling 90-day storage retention for contract instance and persistent gateway records, with
  ledger-advance tests and a documented retention limitation.
- `CODE_OF_CONDUCT.md`, bug-report and feature-request issue templates, and issue-template contact
  links.
- `CHANGELOG.md`.

### Changed

- `CONTRIBUTING.md` and `ISSUES.md` were rewritten so they describe the current contract, the
  validation command, and the actual Drips Wave process instead of an invented point scale.
- CodeQL workflow upgraded to v4.

### Fixed

- Removed the dead `nexastellar.dev` footer link in favor of the GitHub organization.
- README no longer states that a Wave application is pending.

## [0.2.0] - 2026-11-06

### Added

- Authorization-boundary and failed-operation atomicity regression tests.
- Token, order, and merchant context fields on payment and escrow events.

### Changed

- Upgraded to Soroban SDK 26.

### Fixed

- `process_payment` rejects a repeated `(merchant_id, order_id)` pair before transferring tokens, so
  client retries cannot double-charge a payer.
- CodeQL Rust analysis runs in a supported build mode.

## [0.1.0] - 2026-11-05

### Added

- Payment processing with platform-fee distribution and merchant registration.
- Buyer-funded escrow with buyer release, time-based release, and seller refund.
- Persisted merchant, payment, and escrow records with read methods.
- Local Soroban test suite, CI workflow, and documentation site.
