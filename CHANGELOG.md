# Changelog

Notable changes to Guided Intake are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions match the scoped app's version.

## [Unreleased]

### Added

- MIT license, contributing guide, security policy and issue and PR templates
- Project landing page in `docs/` for GitHub Pages
- Install instructions in the README

### Changed

- The README is now a short overview. The full administration guide moved to [`docs/manual.md`](docs/manual.md).

## [0.0.1] - 2026-11-07

### Added

- First release of the scoped app `x_312586_gintake`:
  - Intake profiles, criteria library, profile criteria, intake sessions and intake responses
  - Guided Intake Scripted REST API (`/api/x_312586_gintake/v1/intake`)
  - Admin, criteria steward and reviewer roles, with field-level protection for scoring and submit fields
  - Readiness scoring, transcript retention policies and the follow-up event
