# ADS Beast with Grok (xAI API)

Grok has no plugin or skill package format. The xAI Responses API can call a
remote MCP server as a tool, so the ADS Beast workspace server is passed in
the request, and a skill is passed as the system message.

```bash
curl https://api.x.ai/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $XAI_API_KEY" \
  -d @request.json
```

`request.json` is in this folder. Replace the model name with one your xAI
account offers and put your ADS Beast key (it starts with `absk_`) in the
`authorization` field, or build the body in code from the
`ADSBEAST_API_KEY` environment variable. Never commit the key.

To use a workflow, paste the text of a skill from `../../skills/<name>/SKILL.md`
(everything after the second `---`) as the `system` message. The safety rules
at the end of each skill are part of the workflow; keep them.

Field names were checked against the xAI "Remote MCP tools" guide on
2026-11-22. xAI does not support `require_approval` here, so the ADS Beast
rule still holds: a change runs only from a stored preview and waits for a
person to approve it in ADS Beast.
