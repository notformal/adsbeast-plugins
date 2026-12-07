---
name: budget-reallocation
description: Workflow for moving budget from campaigns that waste it to campaigns that can use it, for one client in the ADS Beast workspace server. Use this when someone asks to rebalance, shift or redistribute budget, scale the winners, cut the losers in one go, or spend the same money better. The workflow checks the connection with whoami, reads goals and spend, takes candidates to cut from audit_wasted_spend and candidates to grow from analytics_growth_opportunities, keeps each move inside one ad account currency, and prepares every budget change with prepare_campaign_budget_change for the person to confirm before execute_prepared_change.
---

# Budget reallocation

Take money away where it does not return and give it where it does,
without changing the total unless the person asks for that.

## When to use

- "Move budget to what works", "rebalance this client", "scale the
  winners".
- The month's budget is fixed and results lag.

## Steps

1. Call `whoami`. The reads need `read:campaigns` and `read:clients`;
   budget changes need `write:proposals`.
2. Call `get_agency_kit` with the `client_id` for goals, accounts and the
   last 30 days per campaign. Note each account's currency.
3. Call `client_data_freshness` for the client. Stale data means the
   moves wait for a sync.
4. Call `audit_wasted_spend` with the `client_id` and `days` (30 unless
   the person names a window). These are the cut candidates.
5. Call `analytics_growth_opportunities` with the `client_id`. These are
   the grow candidates: return well above target, cost well below it, or
   budget left unused.
6. For grow candidates on Meta call `meta_ads_learning_phase`: an ad set
   still learning is not a scaling candidate yet. A budget rise of more
   than about a fifth at once can restart learning on Meta; state that as
   platform guidance, not as a measured fact about this account.
7. Pair the moves. A move takes from one campaign and gives to another in
   the same ad account currency. Never move money between accounts in
   different currencies as if it were one sum.
8. Show the plan as a table: campaign, platform, currency, current
   monthly budget, new monthly budget, the figures behind it and the
   sample size. Mark thin samples "not enough data yet" and leave them
   out of the plan.
9. Call `list_proposals` for the client so that nothing pending is
   prepared twice.
10. For each move the person agrees to, one at a time: call
    `prepare_campaign_budget_change` with `campaign_id`,
    `new_monthly_budget` and a `reason` with the figures; show the
    preview; on their yes call `execute_prepared_change`.
11. Call `get_prepared_change` for each and report the states. Offer
    `recommendation_save` for the plan so ADS Beast checks in seven days
    whether it worked.

## Reporting the result

- Total budget before and after, per currency.
- Each move with its state.
- What was left out and why.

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
