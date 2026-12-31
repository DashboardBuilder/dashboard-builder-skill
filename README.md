# Dashboard Builder skill for Claude

Ask Claude for a chart or a dashboard and get one built on your own data in
your Dashboard Builder account, not a drawing from sample numbers.

This skill tells Claude to use the Dashboard Builder connector whenever you ask
about your business data: sales, revenue, orders, profit, customers, products
or invoices.

## What it does

- Builds a single chart from a plain-language request ("donut chart of sales by month").
- Builds a full dashboard ("create a full dashboard of my sales").
- Answers data questions with read-only queries ("top 5 countries by profit").
- Keeps Claude from drawing its own charts or making up figures.
- Saves everything in your Dashboard Builder account so you can open, edit and share it.

## Before you start

1. Create a Dashboard Builder cloud account at https://cloud.dashboardbuilder.net/.
2. Add the Dashboard Builder connector to Claude. Steps are under
   **Add to MCP client** in your cloud account.
3. Under **Data for the AI**, pick the databases Claude may use.

The skill does nothing without the connector.

## Install

### Claude (web, desktop and mobile)

1. Download `dashboard-builder.zip` from the latest
   [release](../../releases/latest).
2. In Claude, open Settings, then Customize, then Skills, and upload the zip.
3. Turn the skill on.

### Claude Code

Add this repository as a plugin marketplace, then install the plugin:

```
/plugin marketplace add DashboardBuilder/dashboard-builder-skill
/plugin install dashboard-builder@dashboard-builder
```

## Try it

- "Create a full dashboard of my sales using Dashboard Builder."
- "Show monthly revenue by region as a donut chart."
- "What were total sales in 2016?"

## Files

| Path | Purpose |
| --- | --- |
| `skills/dashboard-builder/SKILL.md` | The skill instructions Claude reads |
| `.claude-plugin/plugin.json` | Plugin details for Claude Code |
| `.claude-plugin/marketplace.json` | Lets Claude Code install the plugin from this repository |

## Support

- Connector setup and docs: https://dashboardbuilder.net/claude-connector
- Questions: open an issue in this repository.

## License

The skill in this repository is released under the [MIT License](LICENSE).

Dashboard Builder, the Dashboard Builder connector, the logo and the name
are trademarks of Diginix Technologies and are not covered by this license.
The Dashboard Builder software and cloud service are governed by their own
[terms of use](https://dashboardbuilder.net/terms).
