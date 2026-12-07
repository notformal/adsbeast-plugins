---
name: paused-campaign-launch
description: Workflow for putting a new Google Ads or Meta campaign into the ad account in PAUSED state from a draft, using the ADS Beast workspace server. Use this when someone asks to launch a campaign paused, push a draft to the account without spending, or get a campaign ready for review inside Google Ads or Meta. The workflow checks the connection with whoami, finds or builds the draft, rehearses the publish with campaign_draft_publish_check, prepares it with prepare_campaign_draft_publish, shows the preview and submits it with execute_prepared_change. The campaign is created paused; switching it on is a separate preview made with prepare_campaign_enable, and enabling always waits for a person.
---

# Paused campaign launch

Get a finished draft into the ad account without spending a cent of the
account currency. The campaign lands paused. Turning it on is a second,
separate decision that a person approves in ADS Beast.

## When to use

- "Launch it paused", "push the draft to Google Ads", "put it in Meta
  but do not start it".
- A draft from the campaign-launch workflow is ready and the person wants
  to see it inside the platform before it spends.

Publishing from the conversation works for Google Ads and Meta drafts.
For TikTok, LinkedIn and Microsoft the draft stays in the ADS Beast
builder and is published from there; say so instead of trying.

## Steps

1. Call `whoami`. Publishing needs `read:proposals` and
   `write:proposals` next to `read:campaigns`.
2. Find the draft. Call `list_campaign_drafts` for the client, then
   `get_campaign_draft` with the `draft_id`. If there is no draft yet, run
   the campaign-launch workflow first and come back.
3. Read the validation in `get_campaign_draft`. `problems` block
   publishing and must be fixed with `update_campaign_draft`; `warnings`
   do not block but are shown to the person. `launch_blockers` are shown
   word for word.
4. Call `campaign_draft_publish_check` with the `client_id` and the
   draft id as `build_id`. It reads the live account and lists what the
   publish would create. Show that list. Anything it could not check is
   named as not checked.
5. Ask for a clear yes to create the campaign paused.
6. Call `prepare_campaign_draft_publish` with the same `client_id`,
   `build_id` and a `reason`. Show the preview: platform, account,
   campaign name, daily budget with the account currency, and that it is
   created paused.
7. On a second yes, call `execute_prepared_change` once with the
   `preview_id`.
8. Call `get_prepared_change` and report the state. When it is executed,
   the reply names the campaign id on the platform.
9. Only if the person asks to start it: call `prepare_campaign_enable`
   with the ADS Beast `campaign_id` and a `reason`, show that preview, and
   submit it with `execute_prepared_change` on their yes. Tell them a
   person approves enabling in ADS Beast whatever the client's write
   policy says.

## Reporting the result

- The draft, what was created, and the platform campaign id when known.
- The state of each submitted preview.
- What was not checked by the rehearsal.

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
