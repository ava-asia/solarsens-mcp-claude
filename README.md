# SolarSENS plugin for Claude

Use Claude to check monitoring data and request DataHub exports for the
Plants your SolarSENS account can access. The plugin includes six Skills
for common checks and one setup Skill.

## What the plugin does

- Connects Claude to one remote MCP server, `https://ops.solarsens.co/mcp`,
  over Streamable HTTP. There is no local code, hook, or script in this plugin.
- Signs you in with OAuth 2.1 (authorization code with PKCE) through
  `avaasia.cloudflareaccess.com`, the Cloudflare sign-in page that AVA
  operates. The plugin never sees or stores your SolarSENS password.
- Reads monitoring data without changing Plant settings or measurements.
  The plugin cannot control equipment, acknowledge alarms or create work orders.
- Can start a DataHub export and check its status. If your client supports
  notifications, you can subscribe to export results or daily string updates.
  If feedback is available, you can also send a problem report to the
  SolarSENS team.

## Tools

The server lists tools to identify the connected account, list and search
Plants and Portfolios, read Plant and device catalogs, read daily performance,
five-minute and daily values, alarms, work orders, dashboards, charts, and
device telemetry. The current list and each argument are documented at
<https://ai.solarsens.co/>.

## Export data

Ask Claude to export daily or five-minute readings. Check the Plants, dates
and interval before you confirm. Save the job ID so you can ask Claude to
check the status later.

SolarSENS creates a file and stores it for download. The link works for
24 hours. **Keep the link private.** Anyone with the link can download the
file until the link expires. An export notification contains the job result
without the download link. Ask Claude to check the job ID to get the link.

## Skills

| Skill | Use it when |
| --- | --- |
| `plant-performance-review` | Daily performance ratio triage for one Plant and one day |
| `string-fault-review` | Find weak strings for one Plant and one day |
| `daily-portfolio-check` | Screen all accessible Plants and review flagged ones |
| `alarm-triage` | Review active alarms for one Plant against telemetry |
| `missing-value-check` | Explain a blank, zero, old, or missing value |
| `suspect-value-review` | Trace a value that looks impossible, such as power before sunrise, to its Plant, device, and telemetry key |
| `setup` | After install: check sign-in and Plant access, and get three checks to start with |

The monitoring Skills report missing readings separately from measured zeros.

## Data handling

Claude exchanges your requests and monitoring results with
`ops.solarsens.co`. Sign-in goes through `avaasia.cloudflareaccess.com`.
AVA operates both services. Export files can contain sensitive Plant data.
Share them only with authorized recipients. See the
[privacy policy](https://docs.solarsens.co/plugin/privacy/) and
[terms](https://docs.solarsens.co/plugin/terms/). Support:
<https://docs.solarsens.co/plugin/support/>.

## Getting access

A SolarSENS account linked for MCP sign-in is required. Ask your AVA contact
or <support@solarsens.co>.

## Maintenance

This repository holds the published plugin bundle only. The Skills are rendered
from the SolarSENS MCP source project. Each release updates the Skills,
icon, MCP connection and plugin version. Make changes to these files in
the source project. Maintain this README and the license here.
