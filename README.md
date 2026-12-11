# Olie Flow AI — Olie plugin for Claude

Run your [Olie](https://olie.ai) workspace from Claude. Olie is a platform where teams run their processes as funnels (pipelines) of cards: sales, support, onboarding, operations. This plugin connects Claude to your workspace and teaches it how Olie works, so you can ask in plain language and get the right result on the first try.

## What you can do

- **Design funnels**: "Set up a sales funnel with lead, meeting, proposal and closing, plus Won/Lost statuses."
- **Work with cards**: create, find, move between steps, change tags, assignees and forecast dates, answer custom form fields, post notes.
- **Write documentation**: create and edit notebook ("Caderno") pages on cards, customers and contacts.
- **Daily briefing**: "What do I have today?", overdue cards, funnel metrics, time tracking.

## What is inside

| Component | Description |
|---|---|
| MCP connector `olie-flow-ai` | Remote server `https://api.olie.ai/mcp/management` (OAuth 2.1 with PKCE and dynamic client registration). |
| Skill `olie-fundamentals` | Data model, identifiers, error handling and safety rules. |
| Skill `designing-funnels` | Build and change funnels, steps, statuses, tags, checklists and restrictions. |
| Skill `working-with-cards` | Create, search, update and move cards; forms; customers and contacts. |
| Skill `olie-notebooks` | Read and edit notebook pages with block-level edits. |
| Skill `daily-briefing` | Personal agenda, funnel metrics, card history and time tracking. |

## Install

### Claude Code

```
/plugin marketplace add olie-ai/claude-plugin
/plugin install olie-flow-ai@olie
```

Then run `/mcp`, select `olie-flow-ai` and sign in.

### Claude (web, desktop) and Cowork

Install **Olie Flow AI** from the plugin directory. On first use, sign in to Olie and choose the workspace you want to connect.

## Requirements

- An Olie account ([olie.ai](https://olie.ai)) with permission to connect AI apps in your workspace.
- Each connection is bound to one workspace. To use another workspace, reconnect and choose it on the consent screen.

## Data handling

- The plugin itself contains only instructions (skills) and the connector address. It runs no local code and sends data nowhere else.
- All requests go to `https://api.olie.ai` over HTTPS, authenticated with an OAuth token bound to the workspace you chose. Access tokens last 15 days and refresh tokens 30 days; you can revoke access in Olie at any time.
- Claude sees only what your Olie permissions allow. Data is processed under the [Olie privacy policy](https://olie.ai/privacy-policy) and [terms of service](https://olie.ai/terms-of-service).

## Support

- Documentation: [docs.olie.ai](https://docs.olie.ai/guides/mcp/installation)
- Contact: [olie.ai/contact](https://olie.ai/contact)

## Em português

O plugin Olie Flow AI conecta o Claude à sua empresa na Olie e ensina o Claude a trabalhar com funis, cards, formulários e Cadernos. Instale pelo diretório de plugins do Claude (ou pelo marketplace `olie-ai/claude-plugin` no Claude Code), faça login na Olie e escolha a empresa. Depois é só pedir: "monta um funil de vendas", "o que tenho pra hoje?", "move o card VND-12 para Proposta".

## License

[MIT](LICENSE)
