# Ad Spec Guard

Verified specifications and decision thresholds for paid advertising. No
account and no sign-in.

## The problem it solves

Ask any assistant for a Google search headline and you will often get 43
characters. The limit is 30. The copy reads well, nothing in the conversation
flags a problem, and the ad is rejected on upload. The same failure shows up as
a landscape image briefed for a vertical story, a campaign paused after eleven
clicks, or an A/B test called after 20 conversions against 25. The model is
remembering a number instead of looking one up. This plugin replaces recall
with lookup.

## Tools

All nine are read-only. They compute from specification tables and stated
formulas held in the server, reach no advertising account, and store nothing.

| Tool | What it answers |
| --- | --- |
| `get_platform_specs` | The specification sheet for a platform: copy limits, image formats, learning-phase windows, bidding prerequisites. |
| `validate_ad_copy` | Which drafted fields exceed the platform's hard character limit, and by how much. |
| `validate_creative_spec` | Whether an image or video meets a placement's dimensions, aspect ratio, weight and file type. |
| `check_decision_readiness` | Whether there is enough data to pause, scale, rotate a creative or switch bidding, and what is still missing. |
| `ab_test_significance` | The p-value of an A/B comparison and the traffic still needed if it is inconclusive. |
| `build_utm` | A tagged address with values normalised so they do not fragment into duplicate rows in analytics. |
| `validate_utm` | What is wrong with tagging already in place. |
| `estimate_budget_feasibility` | Whether a budget can reach a cost or return goal, without filling gaps with industry averages. |
| `check_ad_policy_preflight` | Which category and claim patterns in the copy commonly trigger policy rejection. |

Platforms covered: Google Ads, Meta, TikTok, LinkedIn, Microsoft Advertising.

## What it will not do

- It will not approve an ad. Only the platform's review decides whether an ad
  runs, and clearing the pre-check is not an approval.
- It will not invent an input. A figure you did not supply is never replaced
  by a benchmark.
- It will not answer for a platform it does not hold specifications for.

## Privacy

The server receives the arguments of the tool call and nothing else. It holds
no account, sets no cookie, issues no identifier, and writes no request to
storage. Do not send personal data in ad copy you are checking.

## Where the data comes from

Specification tables are maintained by Denha Nexus s.r.o. alongside ADS Beast,
an ad operations platform, and are transcribed from the platforms' own
published specifications. Platforms revise limits without notice, so each
answer reports its source, and figures that are operating thresholds rather
than platform rules say so.
