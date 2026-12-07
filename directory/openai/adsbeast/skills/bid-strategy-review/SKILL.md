---
name: bid-strategy-review
description: Workflow for checking whether each campaign of a client runs the right bid strategy and target, using the ADS Beast workspace server. Use this when someone asks about bidding, target CPA, target ROAS, whether to switch to maximise conversions, or why a smart bidding campaign does not spend. The workflow checks the connection with whoami, reads goals, conversion volume and learning status, compares the strategy with what the data can support, and prepares a switch with prepare_campaign_bid_strategy_change that the person confirms before execute_prepared_change.
---

# Bid strategy review

A target the data cannot support starves a campaign; no target on a
campaign with plenty of conversions leaves money on the table. This
workflow checks which case each campaign is in.

## Steps

1. Call `whoami`. Needs `read:campaigns`; a switch needs
   `write:proposals`.
2. Call `get_agency_kit` with the `client_id` for campaigns, their
   current bid strategy where it is recorded, and goals. Call
   `client_goals` for the targets.
3. Call `audit_conversion_goals` with the `client_id`. A smart bidding
   strategy learns from the primary conversions; if they are wrong, fix
   them first and stop here.
4. Call `analytics_summary` for 30 days to get conversions per campaign.
   Smart bidding with a target needs a steady flow of conversions; with
   only a handful a month a target is guesswork. Say how many there were.
5. For Meta call `meta_ads_learning_phase`: an ad set stuck in learning
   with a cost cap often needs a looser cap or more budget, not a new
   strategy.
6. For each campaign give one verdict: keep, loosen or tighten the
   target, or switch strategy, with the figures behind it.
7. Call `list_proposals` so that nothing pending is prepared twice.
8. For each switch the person agrees to: call
   `prepare_campaign_bid_strategy_change` with `campaign_id`,
   `bid_strategy` (one of `target_cpa`, `target_roas`,
   `maximize_conversions`, `maximize_conversion_value`, `lowest_cost`,
   `manual_cpc`), the matching `target_cpa` or `target_roas`, and a
   `reason`. A target CPA is in the account currency. Show the preview;
   on their yes call `execute_prepared_change`.
9. Report the state with `get_prepared_change`.

## Reporting the result

- Each campaign with its strategy, conversions in the window and the
  verdict.
- What was submitted and its state.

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
