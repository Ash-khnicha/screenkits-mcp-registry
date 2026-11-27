# ScreenKits MCP connector

ScreenKits helps designers and product teams research real mobile app interfaces. Find apps by name or category, browse screenshots in flow order, and compare UI patterns.

## Connect

Use `https://screenkits.app/api/mcp` as the remote Streamable HTTP endpoint. Complete browser sign-in with a verified ScreenKits account and approve read access. Clients that prompt for client registration should use automatic registration. Follow the [connection guide](https://screenkits.app/mcp/) for your client.

A free ScreenKits account can use the free catalog with 15 tool calls per day, 40 per week and 100 per month, including up to 30 screenshots per month. Use `get_usage` to check your allowance.

- `search_apps` finds accessible apps by name or category.
- `list_screens` lists screen metadata in flow order.
- `get_screenshot` returns a screenshot from an accessible app.
- `get_usage` checks your current allowance and reset times.

Try asking: “Find a fitness app in my ScreenKits library and show me its first onboarding screen.”

[Connection guide](https://screenkits.app/mcp/) · [Privacy](https://screenkits.app/privacy/) · [Terms and support](https://screenkits.app/terms/)

This repository contains connector configuration and documentation. ScreenKits service use and third-party screenshots are governed by the linked terms.
