# ADS Beast

Work with your own ADS Beast advertising workspace from Claude: audit ad
accounts, find wasted spend, check conversion tracking and budget pace,
compare platforms, review leads with their attribution, and prepare campaign
changes that a person approves.

## Connecting

The plugin connects to `https://adsbeast.pro/api/mcp/workspace` and signs in
with OAuth. On first use Claude opens the ADS Beast sign-in page; a workspace
owner or admin approves the connection on the consent screen. Nothing needs to
be copied or stored on your machine.

The connection belongs to one workspace. It can read only, or read and propose
changes. It can be revoked at any time in ADS Beast under API Keys, Connected
assistants.

## How changes work

A change takes two calls. The first stores a preview of exactly that change,
valid for 15 minutes and usable once. The second submits that preview and
nothing else. Unless the client opted in to automatic changes of that kind, a
person then approves it in ADS Beast. A new campaign is always created paused.

## Which AI model writes the answers

Some tools return text written by an AI model: audit summaries, ad copy,
reports, forecasts and analysis. That text is not written by Claude. ADS Beast,
built and operated by Denha Nexus s.r.o., sends the request through its own
model gateway: first to open-weight models it hosts itself, and if they are
unavailable to one of these providers: DeepSeek, Moonshot AI (Kimi), Google
Gemini, Groq, xAI, Cerebras or Anthropic. Tools that only read data from your
workspace or ad accounts return it without passing it to a model.
## Skills

Account audit, wasted-spend hunt, search terms and negatives, campaign launch,
budget pacing, weekly report, conversion tracking check, lead pipeline review,
creative fatigue check, cross-platform comparison, competitor ads review, and
a connection guide.

## Links

- Website: https://adsbeast.pro
- Support: https://adsbeast.pro/en/support, support@adsbeast.pro
- Privacy policy: https://adsbeast.pro/privacy
- Terms: https://adsbeast.pro/terms

Built and operated by Denha Nexus s.r.o., Bratislava, Slovakia.
