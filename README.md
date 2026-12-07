# ADS Beast plugins

Connect an AI assistant to [ADS Beast](https://adsbeast.pro), an ad operations
platform for agencies and in-house teams. Maintained by Denha Nexus s.r.o.

This repository holds no server code. It holds what an assistant needs to use
two hosted MCP servers well: manifests for each client, and workflow skills
that tell the assistant which tools to call, in what order, and where to stop
and ask.

| Plugin | Server | What it does | Account |
| --- | --- | --- | --- |
| [adsbeast](./adsbeast) | `https://adsbeast.pro/api/mcp/workspace` | Your own workspace: account audits, analytics, campaigns, leads with attribution, alerts, reports, campaign drafts, and changes that run only from a preview you approved. | Yes |
| [ad-spec-guard](./ad-spec-guard) | `https://adsbeast.pro/api/mcp` | Ad platform character limits, creative specs, statistical gates before pausing or scaling, UTM tagging, policy pre-checks. | No |

Both servers speak MCP over streamable HTTP.

## Install

| Client | How |
| --- | --- |
| Claude Code | `/plugin marketplace add notformal/adsbeast-plugins`, then `/plugin install adsbeast@adsbeast-plugins` and `/plugin install ad-spec-guard@adsbeast-plugins` |
| Codex CLI | `codex plugin marketplace add notformal/adsbeast-plugins`, then `codex plugin add adsbeast@adsbeast-plugins`, then the key: `codex mcp add adsbeast --url https://adsbeast.pro/api/mcp/workspace --bearer-token-env-var ADSBEAST_API_KEY` and set `ADSBEAST_API_KEY` ([details](./CONNECTING.md#codex-cli)). Or clone and run `adsbeast/clients/codex/install.sh` (`install.ps1` on Windows) |
| Cursor | Copy [`adsbeast/clients/cursor/mcp.json`](./adsbeast/clients/cursor/mcp.json) into `~/.cursor/mcp.json` |
| Gemini CLI | `gemini extensions install https://github.com/notformal/adsbeast-plugins` |
| Windsurf | Copy [`adsbeast/clients/windsurf/mcp_config.json`](./adsbeast/clients/windsurf/mcp_config.json) into `~/.codeium/windsurf/mcp_config.json` |
| Anything else | See [CONNECTING.md](./CONNECTING.md) |

Details, variations and troubleshooting for each client are in
[CONNECTING.md](./CONNECTING.md).

Where this is not available yet: the plugins are not listed in the ChatGPT app
directory or in the Claude connector directory. In ChatGPT and in Claude on the
web they cannot be added from a catalogue today.

## Tool groups of the workspace server

The workspace server serves <!-- generated:tool-count -->225<!-- /generated --> tools. The table shows the groups the
workflows below rely on; the full, current list is the server's own, and
`tools/list` answers without a key.

| Group | Examples | Writes |
| --- | --- | --- |
| Diagnostics | `whoami` | no |
| Clients | `list_clients`, `get_client`, `get_agency_kit` | no |
| Campaigns | `list_campaigns`, `get_campaign`, `campaign_dashboard_summary`, `campaign_analyze` | no |
| Audits | `audit_account`, `audit_google_ads`, `audit_meta_ads`, `audit_wasted_spend`, `audit_tracking`, `audit_conversion_goals`, `audit_campaign_portfolio` | no |
| Analytics | `analytics_summary`, `analytics_compare_periods`, `analytics_attribution`, `analytics_forecast`, `client_goals`, `client_data_freshness` | no |
| Creatives | `creative_fatigue_report`, `meta_ads_learning_phase`, `google_ads_ad_strength` | no |
| Competitors | `competitor_list`, `competitor_site_analyze`, `competitor_search_intel`, `competitor_ads_research` | no |
| Changes, in two steps | `prepare_campaign_pause`, `prepare_campaign_budget_change`, `prepare_negative_keywords_add`, `prepare_campaign_draft_publish`, then `execute_prepared_change` and `get_prepared_change` | only from a stored preview |
| Proposals | `list_proposals`, `reject_proposal` | reject only |
| Campaign drafts | `list_campaign_types`, `create_campaign_draft`, `update_campaign_draft`, `get_campaign_draft`, `list_campaign_drafts`, `campaign_draft_publish_check` | drafts only |
| Leads | `get_new_leads`, `get_lead`, `lead_pipeline_stats`, `update_lead`, `move_lead_stage` | yes |
| Conversion outcomes | `lead_outcome_contract`, `push_lead_outcomes` | yes, dry run by default |
| Alerts, tasks, reports | `list_alerts`, `alerts_unread_count`, `list_tasks`, `list_reports` | no |
| Outreach | `list_outreach_campaigns`, `outreach_campaign_check`, `list_offer_packs` | no |
| Webhooks | `list_webhooks`, `list_webhook_events`, `create_webhook` | yes |

## Workflow skills

Shipped in [`adsbeast/skills`](./adsbeast/skills). Each one starts by checking
the connection and ends by saying what it could not check.

| Skill | Use it for |
| --- | --- |
| `account-audit` | A health check of one client's account |
| `wasted-spend-hunt` | Campaigns that spend and do not return |
| `search-terms-negatives` | Turning a search terms export into negative keywords |
| `campaign-launch` | Building a campaign as a draft: preview, confirm, draft |
| `budget-pacing-check` | Whether budgets last the period |
| `weekly-report` | A factual weekly status for one client |
| `conversion-tracking-check` | Whether results are being counted |
| `lead-pipeline-review` | Lead quality, stuck leads, writing outcomes back |
| `creative-fatigue-check` | Ads the audience has seen too often, on Meta and TikTok |
| `cross-platform-comparison` | Platforms side by side on cost per result and return |
| `competitor-ads-review` | What competitors advertise, observed and inferred kept apart |
| `paused-campaign-launch` | Putting a finished Google or Meta draft into the account, paused |
| `budget-reallocation` | Moving budget from waste to campaigns that can use it |
| `bid-strategy-review` | Whether each campaign runs the right bid strategy and target |
| `google-ads-deep-audit` | A full Google Ads review: ad strength, duplicate keywords, conversions |
| `meta-ads-deep-audit` | A full Meta review: pixel, learning phase, placements, fatigue |
| `ad-disapprovals-fix` | Rejected ads, why, and compliant replacements |
| `kpi-goal-check` | Goals against reality and campaigns about to miss them |
| `morning-briefing` | What needs a person today across the workspace |
| `campaign-diagnosis` | Why one campaign got worse on one KPI |
| `ad-copy-refresh` | New ad copy added to a live campaign as a new ad |
| `lead-outcome-sync` | Sending CRM outcomes back so platforms learn from sales |
| `portfolio-review` | Every client at once for the agency owner |
| `client-report-send` | Writing a client report and emailing it on request |
| `seo-aeo-visibility` | Search positions and mentions in AI answers |
| `connect-adsbeast` | A tool answered 401 or 403 |

In Claude Code, Cursor and Gemini CLI the same workflows are commands, for
example `/adsbeast:audit`, `/adsbeast:launch` and `/adsbeast:launch-paused`.

Every tool call counts against the monthly allowance of the plan, and
`whoami` reports how many calls are left. The skills are written to ask
for what a question needs and no more.

## Plans and limits

<!-- generated:plans -->
Every limit the server enforces, per plan. Counters restart on the 1st of the month (UTC).
No plan has overage charges or automatic top-ups: at a limit the tool says so and names the reset date.
No plan limits ad platforms or campaigns.

| Plan | Tool calls a month | Assistant questions a month | Reports a month | Clients | People | Ad accounts | Published landing pages |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Free (no card, no time limit) | 100 | 15 | 3 | 1 | 1 | 1 | 0 |
| Connector | 2,000 | 300 | 10 | 3 | 1 | no cap | 3 |
| Starter | 10,000 | no cap | no cap | 5 | 2 | no cap | 10 |
| Agency | 100,000 | no cap | no cap | 50 | 10 | no cap | 50 |
| Enterprise | no cap | no cap | no cap | 999 | 100 | no cap | 500 |
<!-- /generated -->

## Authentication

The workspace server takes a scoped API key, `Authorization: Bearer absk_...`
(`X-API-Key` also works). An admin creates the key in ADS Beast under API
Keys; it is shown once. The key belongs to one organization and carries
scopes such as `read:campaigns` or `write:leads`. An area the key does not
name is unreachable. `whoami` reports what a key carries.

Sign-in without a key (OAuth 2.1 with PKCE) is implemented on the server, but
the discovery documents are not reachable on the production domain yet, so
clients that insist on OAuth cannot connect today. Use a key.

Ad Spec Guard needs no authentication.

## Security model

- Read tools and write tools are separate, and every tool declares whether it
  is read-only or destructive.
- A change to an ad account runs only from a stored preview. A prepare
  tool saves exactly what would change and returns a preview id that works
  once, for 15 minutes. `execute_prepared_change` takes that id and nothing
  else, so what runs cannot differ from what was shown. A preview is
  refused if the campaign changed in the meantime.
- After that the change waits for a person to approve it in ADS Beast,
  unless the client's own write policy applies that kind of change
  automatically. Switching a campaign on always waits for a person.
- A new campaign is created paused.
- An integration key cannot approve, roll back, or reach billing, settings
  and platform credentials. A key bound to a single client can prepare a
  pause, an enable, a budget change and negative keywords; the audit and
  analytics tools refuse it.
- Writing lead outcomes defaults to a dry run.
- A key can be bound to a single client, and can be revoked at any time under
  API Keys.
- Keys are never part of this repository. Every config here reads the key
  from an environment variable or from the client's own secret store.

## What the platform covers

ADS Beast reads campaigns from Google Ads, Meta, TikTok, LinkedIn and
Microsoft Advertising accounts that you connect. Its Google Ads API access is
at the Basic level; an application for Standard access is pending.

## Pricing

Ad Spec Guard is free. The workspace server is part of an ADS Beast account;
plans and their MCP allowances are on https://adsbeast.pro/pricing.

## Support and legal

- Issues: https://github.com/notformal/adsbeast-plugins/issues
- Privacy: https://adsbeast.pro/privacy
- Terms: https://adsbeast.pro/terms

## Licence

MIT. See [LICENSE](./LICENSE).
