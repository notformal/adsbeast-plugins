# ADS Beast with OpenClaw

OpenClaw reads skills in the same `SKILL.md` format (a folder per skill with
`name` and `description` in the frontmatter). It looks in `<workspace>/skills`,
`<workspace>/.agents/skills` and `~/.agents/skills`, among other places.

The Codex installer already copies the skills to `~/.agents/skills`, so the
same script works for OpenClaw:

```bash
bash adsbeast/clients/codex/install.sh --skills-dir ~/.agents/skills
```

For one workspace only, point `--skills-dir` at `<workspace>/skills`. The
script also adds the servers to `~/.codex/config.toml`; if you do not use
Codex, pass `--config /dev/null`.

The skills call tools on the ADS Beast workspace server
(`https://adsbeast.pro/api/mcp/workspace`, header
`Authorization: Bearer <your absk_ key>`). Connect that server in OpenClaw
the way your version connects remote MCP servers; we have not tested an
OpenClaw MCP setup ourselves, so we do not ship a config file for it.
