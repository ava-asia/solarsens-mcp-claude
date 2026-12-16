---
name: "daily-portfolio-check"
description: "Screen accessible Plants and review at most five flagged Plants. Read-only. Status is live and today. State the time of the read."
---

# Daily portfolio check

Use only the tools this server lists. Read-only.

## Procedure

1. Call list_accessible_plants. Use only returned Plant IDs. If date is omitted, use today in each Plant's timezone. If a timezone is missing, ask for it. Group Plants by date within the plantIds limit. Call get_portfolio_dashboard for each group with view site_overview and fields daily_pr, isOffline, partial_offline, comms_status, last_update, inverter_status_count, meter_status_count, power_meter_status_count; then with views last_7_days_yield, alarm_status, and disconnected_strings. List Plants with low PR, an offline or partly offline Plant, offline or faulted inverters, offline meters, disconnected strings, or active alarms. devices_status_summary gives totals across Plants, so do not use it to pick Plants. A supplied date anchors the yield window; status remains live.
2. Order flagged Plants by the size of the gap against the reported reference. State the reference and units. Do not compare gaps with unlike units. If no reference is reported, say the gap is not checked. Select at most five Plants for detail.
3. For each selected Plant, call get_plant_dashboard with view devices_detail and deviceType Inverter, and again with deviceType Meter when the Plant has offline meters. When the Plant has disconnected strings, call get_string_disconnections to name them. Name the offline or weak devices. Reuse each view's rows for all devices in that Plant.
4. For missing values, say 'no reported value'. Never show 0 for missing data. Data is live and today. State the time of the read, each Plant-local date, timezone, coverage, and warnings.
5. Report a table with Plant, issue, value with unit, and devices. Give next checks per Plant: string-fault-review for weak strings and plant-performance-review for low PR. Use alarm-triage for alarm detail only if it is served. State each limit below.

## Limits

NOT CHECKED in every answer: work orders, site weather, meter current. Not read by this procedure; read only if the user asks: alarm detail (get_alarm), daily availability (get_plant_daily_performance).
