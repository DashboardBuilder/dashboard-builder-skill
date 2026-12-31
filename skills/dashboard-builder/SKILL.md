---
name: dashboard-builder
description: Use the Dashboard Builder connector for any chart, graph, plot, dashboard, KPI, report or question about the user's own business data, such as sales, revenue, orders, profit, customers, products or invoices, by month, region or any other field. Use it even when the request does not mention Dashboard Builder, for example "create a donut chart sales vs month" or "show me a dashboard of my sales".
---

# Dashboard Builder

The user keeps their business data in Dashboard Builder (cloud.dashboardbuilder.net) and has connected it to Claude through the Dashboard Builder connector. When they ask for a chart, a dashboard or a number from their data, the answer comes from that connector, not from Claude's own drawing tools and never from made-up figures.

## What to do

1. Use the Dashboard Builder connector's tools. If they are not loaded yet, search for them (for example "Dashboard Builder create_chart").
2. For one chart ("donut chart of sales by month", "bar chart of revenue by region"), call `create_chart` with `chart_type` and the user's own words as `request`. It finds the right table and columns by itself.
3. For a dashboard ("create a dashboard", "full dashboard of my sales"), call `create_dashboard` with a title and the user's words as `request`.
4. For a question ("what were total sales in 2016?", "top 5 countries by profit"), call `list_data_sources`, `get_table_schema`, then `query_data` with a read-only SELECT.
5. The chart is shown in the chat and saved in the user's Dashboard Builder account. After it appears, reply in one or two sentences; don't repeat the numbers or redraw the chart.

## Don't

- Don't ask the user for figures, a file or a spreadsheet: the data is already in Dashboard Builder.
- Don't draw the chart yourself (HTML, SVG, a chart widget or an artifact), and never use sample or placeholder data.
- Don't change the chart type the user asked for; Dashboard Builder handles how it is drawn.

## When the connector can't be used

- If a tool says no data is connected, tell the user to open https://cloud.dashboardbuilder.net/, go to **Add to MCP client**, and pick the dashboards the AI may use under **Data for the AI**.
- If a tool asks which table to use, show the user the choices it lists and ask, or pick the clearly best one.
- If the Dashboard Builder tools are not available at all in this chat, say so and ask the user to add or turn on the Dashboard Builder connector (setup is under **Add to MCP client** at https://cloud.dashboardbuilder.net/). Don't fall back to sample data.
