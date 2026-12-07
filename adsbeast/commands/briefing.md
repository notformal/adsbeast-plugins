---
description: What needs a person today across the workspace
---

Give me the morning briefing: $ARGUMENTS

Before the first tool call, load the morning-briefing skill of the ADS Beast plugin (in Claude Code its name is adsbeast:morning-briefing) and read it in full. Then follow its steps in order; do not make up your own sequence of calls. The first call is `whoami` on the adsbeast server, once, to check the connection. Report amounts in the currency of the ad account, do not repeat a create or an execute call that failed, answer a `status: running` reply by telling the user it is still running and calling `get_job_result` with its `job_id` after the wait it states (never the original tool again), and show the preview and ask for confirmation before any change is submitted.
