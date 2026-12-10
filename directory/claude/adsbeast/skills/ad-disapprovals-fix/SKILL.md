---
name: ad-disapprovals-fix
description: Workflow for finding ads the platforms rejected and replacing them with compliant ones, using the ADS Beast workspace server. Use this when someone asks why ads are disapproved, limited or not running, sees a policy warning, or wants rejected ads rewritten. The workflow checks the connection with whoami, lists rejections with audit_ad_disapprovals, explains each policy reason, drafts a compliant replacement, checks its length and wording, and prepares the new ad with prepare_ad_create for the person to confirm before execute_prepared_change.
---

# Ad disapprovals fix

A rejected ad does not spend, and a campaign full of them does not
deliver. Find them, explain why, and replace them.

## Steps

1. Call `whoami`. Needs `read:campaigns`; a new ad needs
   `write:proposals`.
2. Call `audit_ad_disapprovals` with the `client_id`. Each row has the
   platform's reason and policy code.
3. Group them by reason. Explain each reason in plain words, from the
   policy code the platform gave. Do not guess at a policy that the
   reply does not name.
4. For each ad worth replacing, write a compliant version. Check every
   headline and description against the platform limits with the
   ad-spec-guard tools if available, and run `creative_copy_humanize`
   with `surface` `ad_copy` on the text.
5. Show the replacement next to the rejected ad and get a yes.
6. Call `prepare_ad_create` with the `campaign_id`, a `name`, the
   `headlines` and `descriptions` (Google) or `headline` and `body`
   (Meta), the `final_url` and a `reason`. Show the preview; on a yes
   call `execute_prepared_change`.
7. Report the state with `get_prepared_change`. The rejected ad itself
   is left as it is; the platform keeps it rejected.

## Reporting the result

- Rejections by reason, with counts.
- Replacements submitted and their states.
- Rejections that need an account-level fix (verification, payment,
  business information) and so cannot be solved with new copy.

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
