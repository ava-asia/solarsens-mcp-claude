---
name: "daily-portfolio-check"
description: "Screen accessible Plants and review at most five flagged Plants. Read-only. Status is live and today. State the time of the read."
---

# Daily portfolio check

Use only the tools this server lists. Read-only.

Before you start, check the requested dates. Include at most 7 days of five-minute data in a chat answer. For a longer range, use daily values when available and tell the user. Do not split the range into calls by day or device. If no tool can read the required values for the whole range in one call per Plant, ask the user to narrow the range. If the server lists submit_feedback, report the missing range tool with category missing_tool in that case. This report does not change Plant data.

## Procedure

1. Call list_accessible_plants to get each Plant's timezone. Use only returned Plant IDs. If date is omitted, use today in each Plant's timezone. If a timezone is missing, ask for it. Call get_portfolio_dashboard without plantIds, one call per view; the server reads all Plants of the signed-in account. Use the local date of most Plants. Call view site_overview with fields daily_pr, isOffline, partial_offline, comms_status, last_update, inverter_status_count, meter_status_count, power_meter_status_count, then view last_7_days_yield. Send plantIds, at most 50 per call, only for Plants whose local date is different: call these two views again for them with their own date. A Plant with the same date and no site_overview row has no data for that date: report it as no data and do not call again for it. Call views alarm_status and disconnected_strings once each without plantIds. They ignore date, so never split them by date. alarm_status gives the active alarms of all Plants in one call; do not read alarms Plant by Plant. If a view returns QUERY_LIMIT_EXCEEDED, call it again with plantIds, at most 50 per call; for alarm_status, a smaller alarmDays also works. List Plants with low PR, an offline or partly offline Plant, offline or faulted inverters, offline meters, disconnected strings, or active alarms. devices_status_summary gives totals across Plants, so do not use it to pick Plants. A supplied date anchors the yield window; status remains live.
2. Order flagged Plants by the size of the gap against the reported reference. State the reference and units. Do not compare gaps with unlike units. If no reference is reported, say the gap is not checked. Select at most five Plants for detail.
3. For each selected Plant, call get_plant_dashboard with view devices_detail and deviceType Inverter, and again with deviceType Meter when the Plant has offline meters. When the Plant has disconnected strings, call get_string_disconnections to name them. Name the offline or weak devices. Reuse each view's rows for all devices in that Plant.
4. For missing values, say 'no reported value'. Never show 0 for missing data. Data is live and today. State the time of the read, each Plant-local date, timezone, coverage, and warnings.
5. Report a table with Plant, issue, value with unit, and devices. Give next checks per Plant: string-fault-review for weak strings and plant-performance-review for low PR. Use alarm-triage for alarm detail only if it is served. State each limit below.

## Limits

NOT CHECKED in every answer: work orders, site weather, meter current. Not read by this procedure; read only if the user asks: alarm detail (get_alarm), daily availability (get_plant_performance).
