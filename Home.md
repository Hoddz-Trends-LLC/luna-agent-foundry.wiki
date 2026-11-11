# Luna Agent Foundry

Luna Agent Foundry is an open-source Claude Code plugin from Hoddz Trends LLC. It gives you a catalog of specialists you can use to design an API, turn customer feedback into a product brief, or plan a launch across teams.

| What’s included | Count |
| --- | ---: |
| Specialized AI agents | 100 |
| Reusable skills | 310 |
| Slash commands | 115 |
| Departments | 10 |

The departments are Leadership, Product, Engineering, Data, Security, Marketing, Sales, Support, Operations, and Administration.

## Install

Install [Claude Code](https://code.claude.com/docs/en/quickstart) and make sure the `claude` command is available in your terminal. The one-command install requires **Claude Code v2.1.292 or later**.

Run this in your terminal:

```bash
claude plugin install luna-agent-foundry --marketplace Hoddz-Trends-LLC/luna-agent-foundry --scope user
```

Start a new Claude Code session after installation. The plugin is free to install under the MIT license. Running its agents uses your Claude Code access and any associated plan or API usage.

## Run your first workflow

Open Claude Code from the project folder you want to work in. Pick a command below and replace the example text with your own instructions. Point to a project file when you have requirements, notes, or other context the workflow should use.

| I want to… | Type this inside Claude Code |
| --- | --- |
| Plan an AI team pilot | `/luna-agent-foundry:launch-company Plan a two-week pilot for a small B2B software company.` |
| Scope engineering work | `/luna-agent-foundry:plan-engineering Outline the engineering work for our MVP.` |
| Design an API | `/luna-agent-foundry:api-design Design a paginated orders endpoint using docs/requirements.md.` |
| Handle a customer escalation | `/luna-agent-foundry:customer-escalation Prepare a response plan for a delayed rollout.` |

You can also ask Claude to use a specialist by name. For example, say: “Use `luna-agent-foundry:software-architect` to review the proposed architecture and summarize the tradeoffs.”

## How agents, skills, and commands fit together

- **Agents** are specialists with defined responsibilities, such as reviewing a software architecture or planning a campaign.
- **Skills** provide reusable instructions for gathering inputs, drafting a deliverable, and checking the result. The catalog also includes 10 department playbooks.
- **Slash commands** give you a starting point for a specific task. There are 100 specialist commands and 15 commands for department planning and work across teams.

The bundled agents use read-only file tools. Commands and skills run under the main Claude session’s tool permissions. Review drafts and recommendations before using them to make changes or take action.

[Browse the complete catalog](https://github.com/Hoddz-Trends-LLC/luna-agent-foundry/blob/main/CATALOG.md)

## Update or uninstall

Run these commands in your terminal to refresh the marketplace and update the plugin:

```bash
claude plugin marketplace update luna-foundry
claude plugin update luna-agent-foundry@luna-foundry --scope user
```

To uninstall the plugin and remove its marketplace:

```bash
claude plugin uninstall luna-agent-foundry@luna-foundry --scope user
claude plugin marketplace remove luna-foundry
```

## Contribute or report an issue

If a workflow falls short, include the command you ran, what you expected, and what happened. Remove credentials and private project data before sharing logs or examples.

To improve an existing workflow or add one, edit `tools/workflows.txt` or the shared templates in `tools/build.py`. Run `python3 tools/build.py` to regenerate the catalog, then `python3 tools/build.py --check` to verify it. Include both the source changes and the generated files in your pull request.

- [Project repository](https://github.com/Hoddz-Trends-LLC/luna-agent-foundry)
- [Report an issue or request a workflow](https://github.com/Hoddz-Trends-LLC/luna-agent-foundry/issues)
- [MIT License](https://github.com/Hoddz-Trends-LLC/luna-agent-foundry/blob/main/LICENSE)