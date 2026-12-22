# aiwals plugin for ChatGPT

Describe a job. ChatGPT designs the agent, checks it and saves it as a private draft in your [aiwals](https://aiwals.com) workspace. It can also search the aiwals knowledge bases you allow and answer with the source.

## Before you start

You need an aiwals account and a workspace where your role is owner, admin or developer. The Free plan is enough.

## Connect

You sign in to aiwals, choose a workspace and what ChatGPT may do, then press Allow. There is no key to copy.

If your ChatGPT plan allows custom connectors, you can add the server yourself with this address:

```
https://mcp.aiwals.com/mcp
```

Steps for ChatGPT and other AI apps: [aiwals.com/mcp](https://aiwals.com/mcp)

## Use

Just ask, for example:

- "Build an agent that answers support emails and asks me before any refund."
- "Which ready-made aiwals agents could help a dental clinic?"
- "Look in my aiwals knowledge base: what is our returns policy?"

## What it cannot do

- Run, change, publish or delete an agent. You test and publish the draft in aiwals.
- See the passwords, keys or settings of your connected accounts.
- Open a knowledge base you did not allow, or change your documents.

## What is in this repository

| Path | What it is |
|---|---|
| `.codex-plugin/plugin.json` | Name, description and review details |
| `.mcp.json` | The address and sign-in of the aiwals MCP server |
| `skills/build-agent/SKILL.md` | How ChatGPT plans, checks and saves an agent |

It connects to `https://mcp.aiwals.com/mcp`, run by aiwals. The plugin itself contains no code that runs.

## Help and privacy

- [Contact aiwals](https://aiwals.com/contact)
- [Privacy policy](https://aiwals.com/privacy)
- [Terms of service](https://aiwals.com/terms)

## License

[MIT](LICENSE)
