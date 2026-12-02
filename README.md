# AgentRouter for OpenClaw

Give your OpenClaw agent access to [thousands of API tools](https://www.agentrouter.to/tools?utm_source=clawhub&utm_medium=plugin) through one account. Ask it to research a market, find leads, check search rankings, or plan a short-form video. The plugin includes a hosted MCP connection and four research skills.

## Install and connect

Install the plugin in OpenClaw:

```sh
openclaw plugins install clawhub:@pageonelab/agentrouter
```

If the CLI asks for capability consent, review the hosted MCP connection and bundled skills, then repeat the install command with `--accept-capabilities`.

Open **Settings → Plugins → AgentRouter → Sign in** in the OpenClaw Control UI. Sign in to AgentRouter in your browser and approve access to read tool information and run tools. OpenClaw stores the connection for your Gateway.

Try asking: “Find a tool that checks US Google rankings for ‘frontend hosting’. Show me its price and input fields. Stop before running the search.”

Discovery and price checks are free. Paid runs use your AgentRouter balance. Ask for the receipt to see the settled cost. Tool inputs go to AgentRouter and the selected provider. Add funds in your [AgentRouter wallet](https://www.agentrouter.to/settings/wallet?utm_source=clawhub&utm_medium=plugin).

## Included skills

| Skill | Try asking |
| --- | --- |
| [Competitor brief](skills/competitor-brief/SKILL.md) | Where do Vercel and Netlify rank for “frontend hosting” on US Google desktop? Link the ranking pages. |
| [Growth teardown](skills/growth-teardown/SKILL.md) | Where does a product like Plausible find buyers? Show the evidence and one channel worth testing. |
| [Job shortlist](skills/job-shortlist/SKILL.md) | Find three open developer relations roles that accept applicants in Toronto. Link the original postings. |
| [UGC teardown](skills/ugc-teardown/SKILL.md) | Here’s the transcript for a skincare Reel. Suggest two hooks and a 15-second shoot plan. |

[AgentRouter MCP setup](https://docs.agentrouter.to/integrations/mcp?utm_source=clawhub&utm_medium=plugin) · [Research examples](https://docs.agentrouter.to/examples?utm_source=clawhub&utm_medium=plugin)
