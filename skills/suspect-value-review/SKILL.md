---
name: "suspect-value-review"
description: "Trace a portfolio, Plant, or device value that looks wrong to the Plant, device, and telemetry key it comes from. Read-only. Compares the readings of one device with each other and with its own history. A suspect value is not a confirmed fault."
---

# Suspect value review

Use only the tools this server lists. Read-only.

Before you start, check the requested dates. Include at most 7 days of five-minute data in a chat answer. For a longer range, use daily values when available and tell the user. Do not split the range into calls by day or device. If no tool can read the required values for the whole range in one call per Plant, ask the user to narrow the range. If the server lists submit_feedback, report the missing range tool with category missing_tool in that case. This report does not change Plant data.

## Procedure

1. Name the value: the metric, its unit, the time, and where the user saw it. For a portfolio value, call get_portfolio_dashboard with view site_overview, fields naming the matching column, sort by that column high to low, and limit 5. The top rows are the Plants that make up the value; state each Plant's value. If rowCount is less than total, say that some Plants have no row. For a Plant or device value, skip this step.
2. Find the Plant: search_plants if the user names one, else list_accessible_plants. Use only a returned Plant ID. If exactly one result name is the same as the user's Plant name (any letter case), use it. If the user gives only the end of a Plant code, for example P043 or PR043, and not a full code such as NORTH-P043: search with the digits only, for example 043. If codes with different prefixes contain those digits, show all of them and ask. No match: stop and say so. Several matches: ask the user. If a tool returns the FORBIDDEN error, stop and say so; do not try another Plant ID.
3. Times: a clock time with no zone is Plant time. If the user names a zone, change the time to Plant time and state the two times. SG is UTC+8. VN is UTC+7.
4. Call get_plant_dashboard with view production_status for the Plant. Then call it with view devices_detail and the deviceType of the devices that report the value, for example Inverter. If the tool lists allowedValues for deviceType, call again with one of them. Read each device's row as returned.
5. Compare each device's readings with each other. A reading is suspect when it cannot be true together with the others: AC power above zero while every phase voltage or every phase current is 0; power while the run state is standby, off, or not running; power or yield before sunrise or after sunset in Plant time; yield above capacity times hours. Name the device, the readings, and their values with units. A null or '-' is no reported value, not 0.
6. Find the device: list_devices, with nameQuery when the user names a device. nameQuery matches the name and the label; letter case, spaces, and separators are ignored. Use only a returned device ID. Exactly one match: use it. No match: call list_devices again without nameQuery and use the devices with a similar name or label as candidates. No match or more than one: show the name, label, and type of each candidate and ask the user before you read data. Do not select a device only because its name is similar. In the answer, state the device name and label.
7. For one suspect device, call query_device_telemetry for the day and the day before at 60m, from 00:00 to the next day 00:00 in Plant time, with the key of the suspect reading. Plant fields and device keys differ, for example active_power and Active Power. A key with status no_points is not proof that the device has no data. If the reply gives a suggestion, call again with that key and state both keys. State the key you used. Look for the same exact value for hours, a value at night, or a value that does not follow the day. If the other devices in the Plant showed the same readings, say so; read history for one only.
8. For missing rows or null values, say 'no reported value'. Never show 0 for missing data. A value is 0 only when the source returns 0.
9. Report the value, the Plants and devices it comes from, the suspect readings with units and times, the key, and what the history shows. Say the value is suspect, not confirmed. Say Plant and portfolio totals include the value as reported. Give possible causes, such as a wrong register mapping or a stuck value, as hypotheses only, with next checks. State coverage, warnings, and each limit below.

## Limits

NOT CHECKED in every answer: logger register mapping, site inspection, work orders. Not read by this procedure; read only if the user asks: alarm history (list_alarms).
