# n8n-hubspot-abm-target-account-ad-audience-sync

Dynamically syncs active HubSpot ABM target account lists and open-pipeline companies to LinkedIn Matched Audiences and Google Customer Match, automatically removing accounts once Closed-Won or Disqualified.

```text
[2h Schedule / Webhook] --> [Load & Validate ABM Config] --> [Fetch HubSpot ABM Companies, Deals & Contacts]
                                                                               |
                                                                               v
[Finalize ABM Sync Summary] <-- [Should Post Slack Sync Digest?] <-- [Sync LinkedIn & Google Audiences] <-- [Evaluate ABM Eligibility & Diff]
```

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

## Why This Design

Account-Based Marketing (ABM) ad audiences frequently go stale when target companies close-won, become disqualified, or exit active sales stages while remaining inside paid media retargeting or account-targeting segments. Wasting ad spend on won or disqualified accounts distorts pipeline efficiency and creates awkward touchpoints for sales and customer success.

| Design Area | Problem in Ad-Hoc ABM Syncs | How This Workflow Solves It |
| :--- | :--- | :--- |
| **Reliability** | Transient HTTP `429` rate limits, `5xx` server errors, or large company/deal/contact sets abort partial syncs. | Paginates HubSpot CRM searches, chunks association and object batch reads in batches of `100`, chunks Google `OfflineUserDataJob` operations in batches of `1,000`, and retries transient errors with exponential backoff. |
| **Idempotency** | Re-sending full audience lists blindly or updating local state after partial errors causes audience drift. | Diffs current eligible companies against persisted `active_audience_ids` in workflow static data (`$getWorkflowStaticData('global')`) and updates persisted state only on error-free live runs. |
| **Safety Gates** | Accidental ad audience mutations or premature Slack alerts during testing disrupt live campaigns. | Defaults to `SANDBOX_MODE=true` (and allows webhook payloads to force sandbox ON, never OFF), returning dry-run plans without mutating ad audiences or posting Slack alerts. |
| **Observability** | Silent API failures hide whether additions or removals succeeded across LinkedIn and Google Ads. | Tracks per-destination planned vs. applied counts and errors, sets explicit run statuses (`COMPLETED` vs. `COMPLETED_WITH_ERRORS`), and gates Slack digests behind `SANDBOX_MODE=false` and `SLACK_ENABLED=true`. |
| **Schema & Data Integrity** | Raw emails, mixed-case domains, or missing Node `crypto` built-ins break matching or fail at runtime. | Normalizes domains (stripping protocols, `www.`, and paths), hashes contact emails and domains with SHA-256 (with a pure-JS fallback), and safely coerces missing fields. |
| **Failure Modes** | Won or disqualified accounts remain targeted if active tier properties aren't cleared manually in HubSpot. | Evaluates associated deals (`hs_is_closed_won=true`) and company status (`ABM_DISQUALIFIED_STATUSES`) with precedence over active tier/pipeline inclusion so closed or disqualified accounts are always removed. |

## Architecture & Node Breakdown

![Workflow Overview](assets/workflow-overview.png)

### ASCII Execution Flow

```text
Every 2h ABM Audience Sync Schedule --+
                                      +--> Load & Validate ABM Config
On-Demand ABM Sync Webhook (POST) ----+         |
                                                v
                         Fetch HubSpot ABM Companies, Deals & Contacts
                                                |
                                                v
                         Evaluate ABM Eligibility & Audience Diff
                                                |
                                                v
                         Sync LinkedIn Matched & Google Customer Match
                                                |
                                                v
                                   Should Post Slack Sync Digest?
                                     +-- true  --> Post Slack ABM Sync Digest ----+
                                     +-- false --> Skip Slack Digest (Sandbox) ---+--> Finalize ABM Sync Summary
```

### Mermaid Diagram

```mermaid
flowchart LR
  sch["Every 2h Schedule"] --> cfg["Load and Validate ABM Config"]
  wh["On-Demand Sync Webhook"] --> cfg
  cfg --> hs["Fetch HubSpot ABM Companies, Deals and Contacts"]
  hs --> diff["Evaluate ABM Eligibility and Audience Diff"]
  diff --> sync["Sync LinkedIn Matched and Google Customer Match"]
  sync --> gate{"Should Post Slack Sync Digest?"}
  gate -- "true" --> slk["Post Slack ABM Sync Digest"]
  gate -- "false" --> skip["Skip Slack Digest"]
  slk --> fin["Finalize ABM Sync Summary"]
  skip --> fin
```

### Stage-by-Stage Breakdown

1. **Triggers & Guardrail Configuration (`Every 2h ABM Audience Sync Schedule`, `On-Demand ABM Sync Webhook`, `Load & Validate ABM Config`):**
   - Runs every 2 hours via `n8n-nodes-base.scheduleTrigger` (`typeVersion: 1.2`) or on demand via `POST /webhook/hubspot-abm-audience-sync` protected by `headerAuth`.
   - Validates `HUBSPOT_ACCESS_TOKEN` and ensures at least one ad destination (LinkedIn Matched Audience or Google Customer Match) is configured.
   - Normalizes active pipeline stages (`ABM_ACTIVE_PIPELINE_STAGES`), disqualified statuses (`ABM_DISQUALIFIED_STATUSES`), optional tier filter (`ABM_TARGET_TIER`), retry parameters, API versions, and `SANDBOX_MODE=true` default safety lock.
2. **HubSpot ABM Data Extraction (`Fetch HubSpot ABM Companies, Deals & Contacts`):**
   - Searches HubSpot CRM Companies with `HUBSPOT_ABM_TIER_PROPERTY` present (`HAS_PROPERTY`), following `paging.next.after` up to `HUBSPOT_MAX_PAGES`.
   - Batch-reads associated Deals and Contacts in chunks of `100` via CRM v4 associations (`associations/companies/deals/batch/read` and `associations/companies/contacts/batch/read`) and CRM v3 batch endpoints.
3. **Eligibility & Audience Diff (`Evaluate ABM Eligibility & Audience Diff`):**
   - Flags any company with an associated Closed-Won deal (`hs_is_closed_won === 'true'`) or a status matching `ABM_DISQUALIFIED_STATUSES` for removal (`CLOSED_WON` or `DISQUALIFIED`).
   - Marks remaining companies with an open deal in `ABM_ACTIVE_PIPELINE_STAGES` or a populated tier value on `HUBSPOT_ABM_TIER_PROPERTY` as eligible additions/refreshes.
   - Compares against prior `active_audience_ids` stored in `$getWorkflowStaticData('global')` so companies removed from the active ABM set are also included in removals (`DROPPED_FROM_ACTIVE_ABM_SET`).
4. **Audience Sync & Guarded Reporting (`Sync LinkedIn Matched & Google Customer Match`, `Should Post Slack Sync Digest?`, `Post Slack ABM Sync Digest`, `Skip Slack Digest (Sandbox or Quiet)`, `Finalize ABM Sync Summary`):**
   - In `SANDBOX_MODE=true`, builds `sandbox_plans` showing planned additions and removals without calling live ad audience mutation endpoints or posting to Slack.
   - In `SANDBOX_MODE=false`, dispatches additions and removals to LinkedIn Matched Audiences (`POST /rest/dmpSegments/{segment}/users?action=add` and `?action=remove`) and runs a Google Ads `OfflineUserDataJob` (`create` and `remove` operations in chunks of `1,000`, followed by `:run`), persisting `active_audience_ids` only when zero errors occur.

## Prerequisites & Required Scopes / Credentials

- **n8n Instance:** Self-hosted or cloud n8n with `executionOrder: "v1"` and `$env` access enabled in Code nodes (`N8N_BLOCK_ENV_ACCESS_IN_NODE` must allow `$env`).
- **Webhook Credential:** If using `On-Demand ABM Sync Webhook`, attach a valid `Header Auth` credential in n8n to replace `YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL`.
- **HubSpot Private App:** Read access to CRM Companies (`crm.objects.companies.read`), CRM Deals (`crm.objects.deals.read`), and CRM Contacts (`crm.objects.contacts.read`), plus read access to your ABM tier and status properties.
- **LinkedIn Ads:** OAuth2 bearer token with audience/ad management scopes (`r_ads`, `rw_ads`) and access to `LINKEDIN_AD_ACCOUNT_ID` and `LINKEDIN_MATCHED_SEGMENT_URN`.
- **Google Ads:** Approved developer token (`GOOGLE_ADS_DEVELOPER_TOKEN`), valid OAuth2 access token (`GOOGLE_ADS_ACCESS_TOKEN`), numeric `GOOGLE_ADS_CUSTOMER_ID`, and target `GOOGLE_ADS_USER_LIST_RESOURCE`.
- **Slack (Optional):** Incoming Webhook URL (`SLACK_WEBHOOK_URL`) targeting `YOUR_SLACK_CHANNEL_NAME`.

### Pre-Run Checklist

- [ ] Confirm `SANDBOX_MODE=true` and `SLACK_ENABLED=false` before running initial tests.
- [ ] Replace `YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL` if enabling webhook triggers.
- [ ] Verify `HUBSPOT_ABM_TIER_PROPERTY` and `HUBSPOT_ABM_STATUS_PROPERTY` match your HubSpot company properties.
- [ ] Verify `LINKEDIN_MATCHED_SEGMENT_URN` and `GOOGLE_ADS_USER_LIST_RESOURCE` point to non-production or staging audiences first.

## Quick Start & Staged Go-Live Steps

### Step 1: Import and Keep Inactive

Save `workflow.json` and import it into n8n via **Import from File**. Keep the workflow **Inactive** (`active: false`) during initial validation.

### Step 2: Configure Sandbox Environment

Populate `.env` from `.env.example` with `SANDBOX_MODE=true` and `SLACK_ENABLED=false`:

```dotenv
HUBSPOT_ACCESS_TOKEN=YOUR_HUBSPOT_TOKEN
SANDBOX_MODE=true
SLACK_ENABLED=false
HUBSPOT_ABM_TIER_PROPERTY=abm_target_tier
HUBSPOT_ABM_STATUS_PROPERTY=hs_lead_status
LINKEDIN_ACCESS_TOKEN=YOUR_LINKEDIN_TOKEN
LINKEDIN_AD_ACCOUNT_ID=YOUR_LINKEDIN_ACCOUNT_ID
LINKEDIN_MATCHED_SEGMENT_URN=urn:li:enterpriseSegment:YOUR_SEGMENT_ID
GOOGLE_ADS_DEVELOPER_TOKEN=YOUR_GOOGLE_ADS_DEV_TOKEN
GOOGLE_ADS_ACCESS_TOKEN=YOUR_GOOGLE_ADS_ACCESS_TOKEN
GOOGLE_ADS_CUSTOMER_ID=YOUR_GOOGLE_ADS_CUSTOMER_ID
GOOGLE_ADS_USER_LIST_RESOURCE=customers/YOUR_CUSTOMER_ID/userLists/YOUR_USER_LIST_ID
```

### Step 3: Trigger a Sandbox Test Run

Execute manually or send a test webhook payload (forcing `sandbox_mode: true`):

```bash
curl -X POST "https://your-n8n-instance.example/webhook/hubspot-abm-audience-sync" \
  -H "Content-Type: application/json" \
  -H "X-Custom-Auth: YOUR_WEBHOOK_HEADER_AUTH_TOKEN" \
  -d '{
    "run_id": "zzz_TEST_abm_dry_run_01",
    "sandbox_mode": true
  }'
```

Inspect `counts`, `sandbox_plans`, and `sample_removals` in `Finalize ABM Sync Summary` to confirm Closed-Won and Disqualified accounts are routed to removals rather than eligible additions.

### Step 4: Go Live on Schedule

1. Confirm staging audience behavior and Slack channel routing.
2. Set `SANDBOX_MODE=false` (and optionally `SLACK_ENABLED=true` with `SLACK_WEBHOOK_URL`).
3. Activate the workflow in n8n so `Every 2h ABM Audience Sync Schedule` runs every 2 hours or on demand via webhook.

## Configuration / Environment Variables & Parameters

### Core & HubSpot ABM Settings

| Variable | Type | Default | Operational Behavior |
| :--- | :--- | :--- | :--- |
| `HUBSPOT_ACCESS_TOKEN` | string | required | HubSpot Private App bearer token with company, deal, and contact read access. |
| `SANDBOX_MODE` | boolean | `true` | Prevents live ad audience mutations and Slack posts when `true`. |
| `HUBSPOT_ABM_TIER_PROPERTY` | string | `abm_target_tier` | HubSpot company property identifying ABM target tier/list membership. |
| `HUBSPOT_ABM_STATUS_PROPERTY` | string | `hs_lead_status` | HubSpot company property checked against `ABM_DISQUALIFIED_STATUSES`. |
| `ABM_TARGET_TIER` | string | optional | Optional single tier filter (case-insensitive) to sync only a specific ABM tier. |
| `ABM_ACTIVE_PIPELINE_STAGES` | string | `qualifiedtobuy,presentationscheduled,decisionmakerboughtin,contractsent` | Comma-separated deal stages treated as active open pipeline. |
| `ABM_DISQUALIFIED_STATUSES` | string | `disqualified,unqualified,closed_lost,churned` | Comma-separated company statuses that trigger audience removal. |
| `HUBSPOT_PAGE_LIMIT` | number (`1-100`) | `100` | Page size for HubSpot company search pagination. |
| `HUBSPOT_MAX_PAGES` | number (`1-200`) | `20` | Maximum company search pages fetched per execution. |

### Ad Destination, Retry & Slack Settings

| Variable | Type | Default | Operational Behavior |
| :--- | :--- | :--- | :--- |
| `RETRY_MAX_ATTEMPTS` | number (`1-8`) | `3` | Retry attempts for HTTP `429`, `5xx`, or status `0` errors. |
| `RETRY_BASE_DELAY_MS` | number (`250-15000`) | `1500` | Base delay in milliseconds for exponential backoff retries (`base * 2^(attempt - 1)`). |
| `LINKEDIN_ACCESS_TOKEN` | string | optional | LinkedIn OAuth bearer token. |
| `LINKEDIN_AD_ACCOUNT_ID` | string | optional | Numeric LinkedIn Ad Account ID. |
| `LINKEDIN_MATCHED_SEGMENT_URN` | string | optional | Target LinkedIn Matched Audience / segment URN. |
| `LINKEDIN_API_VERSION` | string (`YYYYMM`) | `202605` | Pinned LinkedIn REST API version header. |
| `GOOGLE_ADS_DEVELOPER_TOKEN` | string | optional | Google Ads developer token. |
| `GOOGLE_ADS_ACCESS_TOKEN` | string | optional | Google Ads OAuth2 bearer token. |
| `GOOGLE_ADS_CUSTOMER_ID` | string | optional | Target Google Ads customer ID. |
| `GOOGLE_ADS_LOGIN_CUSTOMER_ID` | string | optional | Optional MCC manager customer ID for `login-customer-id` header. |
| `GOOGLE_ADS_USER_LIST_RESOURCE` | string | optional | Target Google Ads Customer Match user list resource name. |
| `GOOGLE_ADS_API_VERSION` | string (`vN`) | `v26` | Pinned Google Ads REST API version. |
| `SLACK_ENABLED` | boolean | `false` | Enables Slack digest delivery when `SANDBOX_MODE=false`. |
| `ALERT_ONLY_EXCEPTIONS` | boolean | `true` | When `true`, sends Slack digests when errors or account removals occur. |
| `SLACK_WEBHOOK_URL` | string | optional | Slack incoming webhook URL for sync digests. |

## Data / Payload / Field / Assertion Reference

### Eligibility & Removal Decision Rules

- **Removal Trigger:** A company is placed in `removal_accounts` (`CLOSED_WON` or `DISQUALIFIED`) if any associated deal has `hs_is_closed_won === 'true'` OR the company's status property matches `ABM_DISQUALIFIED_STATUSES`. Removal takes precedence over active tier/deal inclusion so won or disqualified accounts are always removed.
- **Eligible Addition/Refresh Trigger:** A company not marked for removal is placed in `eligible_accounts` if it has a non-closed deal in `ABM_ACTIVE_PIPELINE_STAGES` or a populated tier value on `HUBSPOT_ABM_TIER_PROPERTY`.
- **Dropped Account Detection:** Any `company_id` present in prior persisted `active_audience_ids` that is no longer in `eligible_accounts` is also added to `removal_accounts` (`DROPPED_FROM_ACTIVE_ABM_SET`).

### Final Summary Schema (`Finalize ABM Sync Summary`)

```json
{
  "run_id": "abm_2026-11-29T07-00-00-000Z",
  "generated_at": "2026-11-29T07:00:02.410Z",
  "sandbox_mode": true,
  "mode": "SANDBOX_MODE",
  "status": "COMPLETED",
  "counts": {
    "eligible_active_accounts": 14,
    "removed_or_disqualified_accounts": 3,
    "skipped_accounts": 2,
    "total_errors": 0
  },
  "destinations": {
    "linkedin_matched_audience": {
      "enabled": true,
      "planned_adds": 14,
      "planned_removes": 3,
      "applied_adds": 0,
      "applied_removes": 0,
      "errors": []
    },
    "google_customer_match": {
      "enabled": true,
      "planned_adds": 14,
      "planned_removes": 3,
      "applied_adds": 0,
      "applied_removes": 0,
      "errors": []
    }
  },
  "sandbox_plans": [],
  "sample_removals": [],
  "errors": [],
  "should_notify_slack": false,
  "slack_posted": false
}
```

## Error Handling, Rate Limits & Edge Cases

- **Retry & Backoff:** Transient HTTP `429`, HTTP `5xx`, and network/status `0` errors retry automatically up to `RETRY_MAX_ATTEMPTS` using exponential backoff (`RETRY_BASE_DELAY_MS * 2^(attempt - 1)`).
- **Destination Error Isolation:** Errors in LinkedIn Matched Audience or Google Customer Match sync are captured per destination in `destinations.<channel>.errors` and aggregated in `errors` without silently overwriting `active_audience_ids` in static data.
- **Batch Chunking:** HubSpot associations, deal batch reads, and contact batch reads run in chunks of `100` with brief pacing delays (`250ms`); Google Customer Match operations are sent in batches of up to `1,000` operations per `addOperations` call.
- **Empty or Malformed Fields:** Missing domains, missing contact emails, or malformed property values are safely coerced without throwing unhandled type errors.
- **Recovery / Re-Sync:** Because eligibility is recomputed from current HubSpot company, deal, and contact state on each run, re-running in live mode after fixing credentials or audience IDs reconciles additions and removals cleanly.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| `Environment variable access is blocked in Code nodes` | `N8N_BLOCK_ENV_ACCESS_IN_NODE` blocks `$env` in your n8n runtime. | Enable `$env` access in Code nodes on your n8n instance and restart n8n. |
| `At least one ad audience destination must be configured` | LinkedIn or Google Ads required env vars are missing or still `YOUR_...` placeholders. | Fill in all required env vars for LinkedIn Matched Audiences, Google Customer Match, or both in `.env.example` / environment. |
| Account stays in `eligible_accounts` after closing won | Associated deal lacks `hs_is_closed_won=true` or isn't associated to the company in HubSpot. | Verify deal association to the company and confirm `hs_is_closed_won` is set to `true` on the won deal. |
| `On-Demand ABM Sync Webhook` rejects request | Missing or invalid `headerAuth` credential or header value. | Attach a valid `Header Auth` credential to `On-Demand ABM Sync Webhook` and pass the expected header in requests. |
| `slack_posted` remains `false` | `SANDBOX_MODE` is `true`, `SLACK_ENABLED` is `false`, or `ALERT_ONLY_EXCEPTIONS=true` with no removals/errors. | Set `SANDBOX_MODE=false`, `SLACK_ENABLED=true`, and configure `SLACK_WEBHOOK_URL`. |
| `hubspot_truncated` is `true` | Active ABM companies exceed `HUBSPOT_PAGE_LIMIT * HUBSPOT_MAX_PAGES`. | Increase `HUBSPOT_MAX_PAGES` or filter by `ABM_TARGET_TIER` to narrow the company set. |

## Repository Layout

```text
n8n-hubspot-abm-target-account-ad-audience-sync/
├── workflow.json          # Importable n8n workflow with schedule/webhook triggers, HubSpot extraction, diff engine, and audience sync
├── README.md              # Architecture, setup, configuration reference, schemas, troubleshooting, and operational guide
├── DISCLAIMER.md          # Standalone liability limitation and automation risk disclaimer
├── LICENSE                # MIT License (Copyright 2026 dhRobin Systems)
├── CHANGELOG.md           # Version history in Keep a Changelog format starting at v1.0.0
├── .env.example           # Environment variable template with safe placeholders
├── .gitignore             # Git ignore patterns for secrets, credentials, test outputs, and OS/IDE artifacts
└── examples/
    └── sample-output.md   # Sanitized example JSON output from a SANDBOX_MODE=true run
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-abm-target-account-ad-audience-sync`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
