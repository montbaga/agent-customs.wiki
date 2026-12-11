<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/montbaga/agent-customs/images/home-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/montbaga/agent-customs/images/home-light.svg">
  <img src="https://raw.githubusercontent.com/wiki/montbaga/agent-customs/images/home-dark.svg" alt="Agent Customs wiki: passport control for AI agents" width="100%">
</picture>

Agent Customs checks other sites' AI agents before your assistant trusts them, and guards your assistant while they run. It is free, open source (Apache 2.0) and works with sites built with Cognizant's `agentify-website` kit, MCP servers and A2A agent cards.

## Start here

| I want to... | Go to |
|---|---|
| Check a site before I trust it | The [inspection desk](https://montbaga.github.io/agent-customs/): paste its address and press Inspect |
| Protect my own agentic site | [Add it to your site](https://github.com/montbaga/agent-customs#add-it-to-your-site): one line, two lines, npm or a copied folder |
| See it work on a real site | The [practice site, Main Street Guide](https://montbaga.github.io/agent-customs/practice/) |
| Check from a terminal, a pull request or my AI tools | [Command line, MCP server, GitHub Action, extension](https://github.com/montbaga/agent-customs#run-it-anywhere-command-line-mcp-server-github-action-browser-extension) |
| Understand a report | [[Verdicts and findings]] |
| Fix an error message | [[Troubleshooting]] |
| Get a signed stamp for my site | [[Get your site listed]] |
| Quick answers | [[FAQ]] |

## How it works

1. **Inspect.** The desk reads a site's public files and runs five checks.
2. **Stamp.** You get a verdict: Cleared, Cleared with conditions, Held for review or Entry denied.
3. **Guard.** Inside your own assistant, the guard keeps denied partners out, asks the visitor before risky steps, and keeps card numbers and passwords from going to a partner, whatever the wording.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/montbaga/agent-customs/main/docs/images/five-checks-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/montbaga/agent-customs/main/docs/images/five-checks-light.svg">
  <img src="https://raw.githubusercontent.com/montbaga/agent-customs/main/docs/images/five-checks-dark.svg" alt="The five checks: Papers, Contraband, Itinerary, Privacy and Identity" width="100%">
</picture>

## Where things live

| What | Where |
|---|---|
| Source code | This repository |
| npm package | [`agent-customs`](https://www.npmjs.com/package/agent-customs) |
| Test sites to practice on | [Test range](https://agent-customs-range.github.io/) |
| Key vault for AI keys | [agent-customs-vault.github.io](https://agent-customs-vault.github.io/), a separate site so the desk never holds your key |
| How it is built | [ARCHITECTURE.md](https://github.com/montbaga/agent-customs/blob/main/ARCHITECTURE.md) |
| How well it works, with numbers | [PAPER.md](https://github.com/montbaga/agent-customs/blob/main/PAPER.md) |

The README is the source of truth for install code and version numbers. This wiki explains and links to it, so it does not go out of date.
