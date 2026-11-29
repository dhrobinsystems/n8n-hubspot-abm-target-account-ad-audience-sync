```markdown
# Disclaimer & Liability Limitation

**Repository:** `n8n-hubspot-abm-target-account-ad-audience-sync`  
**Author / Publisher:** DH Robin Systems

## Educational & Architectural Demonstration Notice

Use at your own risk. The code, workflows, scripts, configuration templates, and documentation provided in this repository (`n8n-hubspot-abm-target-account-ad-audience-sync`) are provided on an "AS IS" and "AS AVAILABLE" basis for educational and architectural demonstration purposes only, without warranties of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, accuracy, completeness, or non-infringement.

## No Liability

The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, special, consequential, or punitive damages resulting from the use, misuse, inability to use, modification, or deployment of these scripts, configurations, and workflows. This includes, without limitation, wasted ad spend, unintended audience additions or removals, inaccurate account eligibility evaluations, corrupted or overwritten CRM or reporting state, API rate-limit exhaustion, or unintended or missed notifications.

## CRM Data, Lead Routing, Audience Sync & Alerting Risks

Automating CRM queries, deal/contact associations, and ad platform audience membership carries inherent operational risks. Misconfigured filters, incorrect property mappings, stale or expired tokens, wrong segment URNs or user list IDs, bad API calls, or aggressive polling can add or remove the wrong accounts, produce wrong alerts, exhaust API rate limits, flood Slack channels, or cause accounts to be missed or mis-targeted. Always verify behavior in `SANDBOX_MODE=true` and test against staging or controlled records before running against live audiences or production environments.

## User Responsibility & Compliance

You are solely responsible for compliance with all applicable laws, regulations, internal policies, and contractual obligations, including data-protection and privacy laws (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level or team performance reporting, API rate limits and quota rules, credential and secret hygiene, and the terms of service of HubSpot, LinkedIn, Google Ads, Slack, n8n, and any other third-party platform you connect. You are also solely responsible for proper testing in a safe or staging environment before connecting any workflow or script to production environments, live CRM data, or live notification channels.

Licensed under the MIT License. See [LICENSE](LICENSE) for full license terms.