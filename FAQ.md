<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/montbaga/agent-customs/images/faq-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/montbaga/agent-customs/images/faq-light.svg">
  <img src="https://raw.githubusercontent.com/wiki/montbaga/agent-customs/images/faq-dark.svg" alt="FAQ: data, keys, accuracy and the guard" width="100%">
</picture>

## Does what I inspect leave my browser?

No. The rules run in your browser, and Agent Customs has no server. Only if you turn on the AI double-check, or chat with the officer, does text go to the AI service you picked, through your own key vault.

## Do I need an AI key?

No. All five checks and the guard work without one. A key is only needed for the AI double-check and for chatting with the officer.

## Where is my AI key kept?

In the key vault, a separate site (`agent-customs-vault.github.io`). The desk page only ever sees a stand-in key. The vault also removes your key from any error message an AI service sends back.

## Can the AI double-check make a verdict softer?

No. It can only make a verdict stricter. Rules decide first, and the AI can raise a verdict but never lower it.

## Does it change Cognizant's kit?

No. The guard plugs into the kit's engine with one call (`installCustomsGuard(booted.engine)`) and leaves the kit's code as it is.

## What can it inspect?

- Open Agentic Web sites (an agent network address, `agent-manifest.json` or a `.network.json` file)
- MCP servers (`server.json` or `mcp.json`)
- A2A agent cards (`.well-known/agent.json`)

## How accurate is it?

It is measured and published. On the benchmark it blocks or holds 87 of 98 attacks (88.8%) and blocks 0 of 61 honest controls. It is also tested against 870 real MCP servers and A2A cards. Run `npm test` and `npm run bench` to check the numbers yourself. Details are in [PAPER.md](https://github.com/montbaga/agent-customs/blob/main/PAPER.md).

No checker is perfect. Treat a verdict as strong advice, not a guarantee.

## What does the guard do on my site?

- It keeps denied partners out.
- It asks the visitor before risky steps.
- It keeps card numbers, passwords and keys from going to a partner, whatever the wording.
- It plants a secret marker in the assistant's instructions. If a partner gets the assistant to leak it, the visitor sees a notice and can report the partner.

## Is it free?

Yes. Apache 2.0 license, no account, and no analytics or tracking code. See the [privacy page](https://montbaga.github.io/agent-customs/privacy.html).

## How do I report a bug?

Open an [issue](https://github.com/montbaga/agent-customs/issues). For a security problem, say so in the title and leave out working attack details until it is fixed.
