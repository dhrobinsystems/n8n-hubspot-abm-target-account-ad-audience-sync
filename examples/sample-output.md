# Sample Output (`SANDBOX_MODE=true`)

Sanitized output emitted at `Finalize ABM Sync Summary` during a sandbox test run:

```json
{
  "run_id": "abm_2026-11-29T07-00-00-000Z",
  "generated_at": "2026-11-29T07:00:02.115Z",
  "sandbox_mode": true,
  "mode": "SANDBOX_MODE",
  "status": "COMPLETED",
  "counts": {
    "eligible_active_accounts": 2,
    "removed_or_disqualified_accounts": 2,
    "skipped_accounts": 1,
    "total_errors": 0
  },
  "destinations": {
    "linkedin_matched_audience": {
      "enabled": true,
      "planned_adds": 2,
      "planned_removes": 2,
      "applied_adds": 0,
      "applied_removes": 0,
      "errors": []
    },
    "google_customer_match": {
      "enabled": true,
      "planned_adds": 2,
      "planned_removes": 2,
      "applied_adds": 0,
      "applied_removes": 0,
      "errors": []
    }
  },
  "sandbox_plans": [
    {
      "channel": "linkedin_matched_audience",
      "segment_urn": "urn:li:enterpriseSegment:YOUR_SEGMENT_ID",
      "add_count": 2,
      "remove_count": 2,
      "sample_add": {
        "companyName": "zzz_TEST_Northstar_Logistics",
        "companyWebsiteDomain": "zzz-test-northstar.example.invalid"
      },
      "sample_remove": {
        "companyName": "zzz_TEST_Apex_Fabrication",
        "companyWebsiteDomain": "zzz-test-apex.example.invalid"
      }
    },
    {
      "channel": "google_customer_match",
      "user_list_resource": "customers/YOUR_CUSTOMER_ID/userLists/YOUR_USER_LIST_ID",
      "add_ops_count": 2,
      "remove_ops_count": 2,
      "sample_add_op": {
        "create": {
          "userIdentifiers": [
            {
              "hashedEmail": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
            }
          ]
        }
      },
      "sample_remove_op": {
        "remove": {
          "userIdentifiers": [
            {
              "hashedEmail": "8f434346648f6b96df89dda901c5176b10a6d83961dd3c1ac88b59b2dc327aa4"
            }
          ]
        }
      }
    }
  ],
  "sample_removals": [
    {
      "company_id": "80000000001",
      "company_name": "zzz_TEST_Apex_Fabrication",
      "reason": "CLOSED_WON"
    },
    {
      "company_id": "80000000002",
      "company_name": "zzz_TEST_Meridian_Supply",
      "reason": "DISQUALIFIED"
    }
  ],
  "errors": [],
  "should_notify_slack": false,
  "slack_posted": false
}