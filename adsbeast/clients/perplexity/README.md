# ADS Beast with Perplexity

Perplexity has no skill file format. Its apps can add a remote MCP server as
a custom connector:

1. Open **Plugins** in the sidebar, then **Add custom** > **Connector** >
   **Add MCP connector**.
2. Name: `ADS Beast`. URL: `https://adsbeast.pro/api/mcp/workspace`.
3. Under **Advanced**, choose OAuth authentication. ADS Beast supports OAuth
   sign-in with dynamic client registration, so you sign in to your ADS Beast
   account instead of pasting a key.
4. Optionally add a second connector for `https://adsbeast.pro/api/mcp`
   (ad-spec-guard, no sign-in).

To follow a workflow, paste the text of a skill from
`../../skills/<name>/SKILL.md` into the instructions of a Perplexity Space.

We followed Perplexity's help article for the Mac app on 2026-11-22. Which
plans may add custom connectors is decided by Perplexity; we have not
tested every plan.
