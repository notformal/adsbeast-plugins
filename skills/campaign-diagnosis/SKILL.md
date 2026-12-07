---
name: campaign-diagnosis
description: Workflow for finding why one campaign got worse on one KPI, using the ADS Beast workspace server. Use this when someone asks why cost per lead jumped, why CTR fell, why a campaign stopped converting, why ROAS dropped, or why a campaign does not spend its budget. The workflow checks the connection with whoami, compares periods with analytics_compare_periods, runs campaign_diagnose for the named problem, checks tracking, alerts, creative fatigue and learning, and separates measured causes from guesses before suggesting a change.
---

# Campaign diagnosis

One campaign, one problem, the likely causes in order.

## Steps

1. Call `whoami`. Needs `read:campaigns`.
2. Find the campaign with `campaign_search` or `list_campaigns`, then
   `get_campaign` for its settings and currency.
3. Call `analytics_compare_periods` with the `client_id`,
   `current_days` and `previous_days` (7 and 7 unless the person names a
   window). It shows what changed and by how much.
4. Call `campaign_diagnose` with the `campaign_id` and `problem`: one of
   `high_cpa`, `low_ctr`, `zero_conversions`, `low_roas`, `high_cpc`,
   `budget_underuse`.
5. Rule out measurement first: `audit_tracking` with the `client_id`. A
   drop to zero conversions overnight is more often a broken tag than a
   broken campaign.
6. Check `list_alerts` with the `campaign_id` and, on Meta or TikTok,
   `creative_fatigue_report`; on Meta also `meta_ads_learning_phase`.
7. Rank the causes. For each say whether it is measured (a number from a
   tool) or inferred (the diagnosis text). Text a tool wrote is an
   opinion to check.
8. Suggest one change and the workflow that makes it, for example
   budget-reallocation or ad-copy-refresh. Do not prepare a change in
   this workflow without the person asking.

## Reporting the result

- What changed between the periods, with the volumes.
- The causes in order, measured and inferred kept apart.
- What was not checked.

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
