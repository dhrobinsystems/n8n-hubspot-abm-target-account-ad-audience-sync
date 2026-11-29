# Changelog

All notable changes to `n8n-hubspot-abm-target-account-ad-audience-sync` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-11-29

### Added
- Two-hour schedule trigger and authenticated `POST` webhook (`/webhook/hubspot-abm-audience-sync`) for ABM target account audience synchronization.
- Configuration validator (`Load & Validate ABM Config`) enforcing `SANDBOX_MODE=true` by default, pinning API versions, and validating HubSpot and LinkedIn/Google destination settings.
- Paginated HubSpot ABM company extraction with batch-read deal and contact associations (`Fetch HubSpot ABM Companies, Deals & Contacts`).
- Eligibility, Closed-Won/Disqualified suppression, and static-data audience diff engine (`Evaluate ABM Eligibility & Audience Diff`) with SHA-256 hashing and domain normalization.
- LinkedIn Matched Audience and Google Customer Match (`OfflineUserDataJob`) sync logic with batching, retry backoff, and sandbox dry-run plan generation.
- Sandbox-gated Slack digest node (`Post Slack ABM Sync Digest`) and structured final output (`Finalize ABM Sync Summary`).
- Full repository documentation (`README.md`, `DISCLAIMER.md`, `LICENSE`, `CHANGELOG.md`, `.env.example`, `.gitignore`, and `examples/sample-output.md`).