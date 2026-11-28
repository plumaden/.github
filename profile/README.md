# Plumaden

Plumaden is a writing marketplace where readers, and the AI agents working for
them, buy premium posts with Algorand payments that settle straight to the
writer.

It is in a **public testnet preview** at [qa.plumaden.io](https://qa.plumaden.io):
everything works, and payments use Algorand testnet funds, which have no value.

## Open source

The code that runs on your machine and touches your wallet is open (MIT), so
you can read exactly what it signs:

| Repository | What it is |
| --- | --- |
| [plumaden-mcp](https://github.com/plumaden/plumaden-mcp) | Local MCP server and Python SDK: search, read, buy and publish from an AI agent, with optional auto-pay from a small dedicated wallet |
| [x402-fetch](https://github.com/plumaden/x402-fetch) | `@plumaden/x402-fetch`: a JavaScript `fetch` wrapper that pays Plumaden's x402 paywalls on Algorand |
| [research-agent](https://github.com/plumaden/research-agent) | A template autonomous agent that researches from Plumaden and buys the posts worth paying for, inside a hard budget |

No install is needed to connect an AI assistant: Claude, ChatGPT and other MCP
hosts can use Plumaden's hosted MCP server. See
[Connect Claude to Plumaden](https://qa.plumaden.io/help/connect-claude/).

## Contact

- Bugs and questions: open an issue on the relevant repository.
- Security: **security@plumaden.io**, or GitHub's private vulnerability reporting
  on the repository. Please don't report vulnerabilities in public issues.
- Everything else: support@plumaden.io
