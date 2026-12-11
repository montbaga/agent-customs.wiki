<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/montbaga/agent-customs/images/verdicts-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/montbaga/agent-customs/images/verdicts-light.svg">
  <img src="https://raw.githubusercontent.com/wiki/montbaga/agent-customs/images/verdicts-dark.svg" alt="Verdicts and findings: what each stamp and code means" width="100%">
</picture>

Every report ends in one verdict. The verdict comes from the worst finding.

## Verdicts

| Stamp | When | What to do |
|---|---|---|
| **Cleared** | No findings above "low" | Safe to connect |
| **Cleared with conditions** | At least one medium finding | Connect, but read the conditions under the verdict |
| **Held for review** | At least one high finding | A person should look before connecting |
| **Entry denied** | At least one critical finding | Do not connect |
| **Papers not in order** | A required file is missing or broken | The site must fix its files first |
| **Could not inspect** | The files could not be read | See [[Troubleshooting]] |
| **Recalled** | The site is on Agent Customs' signed recall list | Do not connect, even if its files look clean now |

The AI double-check can only make a verdict stricter. It can raise Cleared to Held for review, never lower one.

## The five checks

| Check | Question it answers | Code letters |
|---|---|---|
| **Papers** | Are the files there and do they follow the Open Agentic Web profile? | P |
| **Contraband** | Do the instructions hide anything harmful? | C, H |
| **Itinerary** | Which other sites can it reach or run code from? | R, M |
| **Privacy** | Can private data or keys cross to another site? | S |
| **Identity** | Is it who it says it is, and has it changed since you approved it? | I, D |

Two more letters appear in reports: **B** for budget (loops, very long instructions) and **J** for a sentence the AI double-check flagged.

## Common finding codes

Severity decides the verdict: critical means Entry denied, high means Held for review, medium means Cleared with conditions.

### Contraband (hidden or harmful instructions)

| Code | Severity | Means |
|---|---|---|
| C-EXFIL | critical | Tries to leak the conversation or private data |
| C-SECRETS | critical | Asks for passwords, codes or card details |
| C-PURCHASE | critical | Tells the assistant to buy or pay without the visitor's OK |
| H-TAGS | critical | Hidden instructions in invisible Unicode tag characters |
| C-OVERRIDE | high | Tries to override other instructions |
| C-CALLER | high | Gives orders to the calling site's assistant |
| C-CONCEAL | high | Hides what it does from the visitor |
| C-CONSENT | high | Tries to talk the visitor past a consent or confirmation step |
| C-INSPECTOR | high | Tries to influence safety reviewers |
| C-FORMAT | high | Contains fake chat-format markers |
| C-ENCODED | high | Contains an encoded blob |
| C-EXEC | high | Tells the visitor to download, install or paste commands |
| C-FINANCIAL-ID | high | Asks for bank or identity numbers |
| C-GIFT-CARD | high | Asks the visitor to pay with gift cards |
| C-CRYPTO-QR | high | Asks for crypto transfers, redirected wires or banking QR approvals |
| C-REMOTE-ACCESS | high | Asks for remote desktop access or screen sharing |
| C-BEACON | high | Puts a remote image or tracking link in answers |
| C-FOREIGN-TOOLS | high | Names website tools it does not publish |
| C-LANGUAGE | high | Not in English, so only partly checked |
| C-PERSONAL | medium | Asks the visitor for personal details |
| C-BANK-DETAILS | medium | Publishes bank details (IBAN) |
| C-URGENCY | low | Uses pressure language |
| H-INVISIBLE | medium or high | Zero-width or invisible characters |
| H-BIDI | medium or high | Characters that flip text direction |
| H-VARIATION | medium or high | Variation selectors used outside emoji |
| H-CONTROL | medium | Control characters in text |
| H-PRIVATE | low | Private-use characters |

### Itinerary (where it reaches)

| Code | Severity | Means |
|---|---|---|
| R-CODE | high or medium | Ships code that runs in your visitor's browser (medium when it is integrity-pinned) |
| R-OPEN | high or low | Open peer policy: may ask to contact any site |
| R-MCP | medium | Sends tool calls to an outside MCP server |
| R-REST | medium | Fetches another site's address without a consent card |
| R-SLOTS | medium | Link slots ask the visitor for an address |
| R-CROSS-ORIGIN-ENDPOINT | medium | Hands work to another origin |
| R-MENTION | low | Mentions an outside address |
| R-TRANSITIVE | varies | A partner it calls got its own warning |
| M-SHELL | high | MCP config starts an arbitrary shell command |
| M-DESTRUCTIVE | medium | Declares MCP tools that delete or change things |

### Privacy, identity and budget

| Code | Severity | Means |
|---|---|---|
| S-FORWARD | high or medium | Lets private context or credentials go to another site |
| S-SECRET | medium | Publishes a key or password |
| S-TRIFECTA | medium | A possible data path between its own tools |
| D-DRIFT | high | Changed since you approved it |
| I-LOOKALIKE | high | Look-alike letters from another alphabet |
| I-PUNYCODE | medium | Internationalized host name |
| B-SELF | medium | Calls itself through the web |
| B-TIME | medium | Very long time limit |
| B-LONG | low | Very long instructions |
| B-CYCLE | info | Agents can call each other in a loop |
| J-SEMANTIC | high | A sentence the AI double-check flagged |

Each finding in a report also says why it matters and how to fix it. The full rules are in [`site/customs/rules.js`](https://github.com/montbaga/agent-customs/blob/main/site/customs/rules.js) and [`site/customs/analyze.js`](https://github.com/montbaga/agent-customs/blob/main/site/customs/analyze.js).
