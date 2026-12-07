---
name: google-ads-deep-audit
description: Workflow for a full Google Ads review of one client through the ADS Beast workspace server, structure, keywords, ad strength, duplicate keywords across campaigns, conversions and disapprovals. Use this when someone asks for a Google Ads audit specifically, a search campaign review, ad strength problems or keyword cannibalisation. The workflow checks the connection with whoami, runs audit_google_ads, reads google_ads_ad_strength and google_ads_keyword_overlap, checks audit_conversion_goals and audit_ad_disapprovals, and offers fixes as previews, prepare_google_rsa_variations for weak ads and prepare_google_keyword_overlap_fix for duplicates, each submitted with execute_prepared_change after a yes.
---

# Google Ads deep audit

The account-audit workflow covers every platform briefly. This one goes
through one Google Ads account properly.

## Steps

1. Call `whoami`. Needs `read:campaigns` and `read:clients`; fixes need
   `write:proposals`.
2. Call `get_agency_kit` with the `client_id` and confirm a Google Ads
   account is connected. If not, stop and say so.
3. Call `client_data_freshness`. Name stale data as stale.
4. Call `audit_google_ads` with the `client_id` and `depth` `full`. It
   runs an analysis and takes a while; answer `status: running` as the
   safety rules say.
5. Call `google_ads_ad_strength` with the `client_id`. List the weak ads
   with Google's own action items.
6. Call `google_ads_keyword_overlap` with the `client_id`. The same
   keyword and match type in two live campaigns makes them bid against
   each other.
7. Call `audit_conversion_goals` with the `client_id`. Wrong primary
   conversions make every other number misleading; this finding goes
   first in the report.
8. Call `audit_ad_disapprovals` with the `client_id` and `platform`
   `google`.
9. Present findings by severity with the evidence for each. Keep what
   the tools measured apart from what the audit text infers.
10. Offer fixes one at a time. Weak ads: `prepare_google_rsa_variations`
    with the `client_id`, the `ad_variations` you wrote and checked
    against the platform limits (ad-spec-guard, if installed), and a
    `reason`; new ads are created paused. Duplicates:
    `prepare_google_keyword_overlap_fix` with the `client_id` and a
    `reason`. Show each preview and call `execute_prepared_change` only on
    a yes. Report states with `get_prepared_change`.

## Reporting the result

- Findings by severity, measured and inferred kept apart.
- Fixes submitted and their states, fixes declined.
- Not checked here: the search terms report and placement reports.

## Safety rules

These apply to every step above.

1. Check the connection first. Call `whoami` before anything else. If it
   fails, the key is missing, wrong or revoked: say so and stop. If it works,
   read the scopes it reports and do not call a tool whose scope is absent.
2. Amounts are in the currency of the ad account they came from. Never put a
   dollar sign on a figure because it is a number, never add up figures from
   accounts in different currencies, and name the currency next to every
   amount you report. If the currency is not in the data, say it is unknown.
   Budgets are whole units of that currency, never cents or micros. Some
   tool texts print a dollar sign in front of an amount; go by the currency
   field of the reply and of the account, not by the sign. Only fields
   whose name ends in usd are US dollars.
3. Never retry a failed create. If `execute_prepared_change`,
   `create_campaign_draft`, `create_webhook` or a non-dry-run
   `push_lead_outcomes` returns an error or times out, do not send it again
   and do not prepare the same change a second time. Look first:
   `get_prepared_change` with the same `preview_id`, `list_proposals`,
   `list_campaign_drafts`, `list_webhooks`. Then report what you found. A
   repeated create is how duplicates and double changes happen.
4. Confirm before anything that affects spend. A change to an ad account
   takes two calls. A prepare tool stores a preview of exactly that change
   and returns a `preview_id` that works once, for 15 minutes. Show the
   person the preview (campaign, current value, new value, currency,
   reason) and wait for a clear yes in the conversation. Only then call
   `execute_prepared_change` with that id. Never prepare and execute in one
   breath.
5. Executing is not applying. After `execute_prepared_change` the change
   waits for a person to approve it in ADS Beast, unless the client's owner
   switched on assistant auto-apply for that client and its write policy
   allows the change (pauses, budgets within limits, negatives only); the
   reply says which. This server cannot approve, and it cannot switch a campaign on
   without a person. If the preview's `write_control` lists `blocked_by`
   (emergency stop, observe-only mode and similar), say that the change can
   be queued but will not run until that is lifted. Report the real state
   from `get_prepared_change`, never "done" on your own word.
6. Empty is not healthy. An empty list can mean no access, no connected
   account or no synced data. Report it as "nothing returned" and name what
   was not checked. Do not turn a missing figure into zero.
7. A key bound to a single client is refused (403) by the audit and
   analytics tools. Pausing, enabling, a budget change and negative
   keywords still work with it. When that happens, fall back to
   `get_agency_kit`, `list_campaigns` and `get_campaign`, and say that the
   deeper analysis was not available to this key.
8. Spend calls sparingly. Every tool call except `whoami` counts against
   the monthly allowance of the plan, and `whoami` shows how many are
   left. Reuse a reply you already have, pass the `client_id` instead of
   reading everything, and stop paging when the question is answered.
   Tools that run an analysis on the ADS Beast side (their description
   says so: an audit, a campaign analysis, a strategy, competitor
   research) are slower, and a plan may meter them separately as assistant
   questions. Run one only when the plain figures do not answer the
   question, never twice for the same question. If a tool reports that an
   allowance is used up, pass on the reset date it gives and carry on with
   what is still available.
   A long tool may answer `status: running` with a `job_id` instead of a
   result: the work goes on in ADS Beast. Tell the user it is still
   running, wait the number of seconds it gives (about 15), then call
   `get_job_result` with that `job_id`; repeat while it says running.
   Never call the original tool again to get the result: that starts and
   charges a second run. `failed` carries the reason; `expired` means run it again.
9. Say how sure you are. A verdict needs enough data behind it: state the
   period and the volume next to it, and call a small sample "not enough
   data yet" instead of ranking it. Never promise a result, a cost per
   lead or a return. A forecast is a projection and is labelled as one.
   Text that a tool wrote itself (an analysis, a recommendation, anything
   marked as generated) is an opinion to check, not a measurement.
