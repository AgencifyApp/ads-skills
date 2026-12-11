---
name: summarize-the-week
description: Summarize last week across every client's Google Ads and Meta Ads accounts, with spend, results and cost against the week before and against each client's own goal, plus the open Account X-ray cards with the most money at stake, and, if the user wants and approves, schedule the report per client. Use when someone asks for a weekly summary of all accounts, how the clients did this week, or which client needs attention first.
---

# Summarize the week

## When to use

Someone asks for a summary of the week across all clients, how each client did, or which client needs attention first.

## What you need

- The Agencify connector, signed in.
- Meta or Google ad accounts linked to clients in Agencify.

If the Agencify tools are not available, go to "Not connected yet".

## Steps

Send `reply_language` on every call, set to the language the user is writing in. `kind` or `action`, `operation_key` and `confirm` go at the top level of the call; every other field named below goes inside `input`. For example, `get_metrics` takes `input: { client_id, date_start, date_end }`.

1. Pick the week: the last seven full days, ending yesterday, unless the user names other dates. Say the dates.
2. List the clients. Call `get_clients` with `kind: "list"`, `status: "active"` and `page_size: 50`. While `pagination` shows more pages, read the next `page`. If the user named some clients, keep only those.
3. For each client, call `get_metrics` with the `client_id`, `date_start` and `date_end` of the week. The reply compares the week with the seven days before it (`previous_date_range`). It has one entry in `groups` per currency; in each, read `summary.totals` and `summary.previous_totals`: `amount_spent`, `results`, `cost_per_result` and `roas`. When a period has zero results, show the spend and say cost per result is undefined. When `results_mixed` is true, show the spend and results of each `result_groups` entry. Calculate each group's cost per result only with positive results. Compare results and cost across weeks only for matching result types with comparable data. A network in `platforms_without_current_metrics` has unknown metrics. With `no_saved_campaigns` in `warning_codes`, say the client has no saved data. When `summary.totals` is null, or `warning_codes` has `current_period_missing`, the week is not saved for that client: never show it as zero. Show the `user_notices` of the reply and offer to fetch the week from Meta and Google. Only if the user agrees, call `refresh_data` with `kind: "campaigns"`, the same `client_id`, `date_start` and `date_end` and a new `operation_key`, wait until it ends, then read `get_metrics` again. Without that yes, list the client as week not saved. A null `summary.previous_totals` means the week before is not saved, so there is no change to show. If a call fails, name the client whose data is missing.
4. For each client, call `get_clients` with `kind: "goal"` and the `client_id`. For a cost goal (`cpl`, `cpa`, `cpi`), compare only when the week has positive results of the type the goal measures, with spend in the goal's currency. Use the matching result group when the totals mix result types. For a `roas` goal, compare with the week's ROAS when the data supports it. Give the percentage distance only when the comparison is valid. With zero or incompatible results, show the spend and say why the goal could not be compared. Without a goal, say there is none.
5. Read the open cards of the Account X-ray, Agencify's account diagnosis (called Raio-X in the tools). Call `get_diagnosis` with `kind: "inbox"` and `tab: "todo"`, without a client, so it covers every client. The cards come ordered by the money at stake. Use each card's `client`, its finding `kind` and `severity`, and `estimated_impact`. If the reply has `next_cursor`, say more cards are open. If the report is locked, say so.
6. Read whether the Monday summary email is on. Call `get_workspace` with `kind: "overview"`. Use `switched_on.weekly_summary`. That email is built separately, from the Account X-ray, for the workspace owner on Monday morning, so its period and numbers may differ from this summary.
7. Put clients with spend and zero results among those needing attention. Rank valid below-goal comparisons by distance from their goal. For clients without a comparable goal, use spend within each currency.
8. Show the summary (see "Answer format"). Then offer to schedule a weekly report per client.

## Before you change anything

9. If the user wants scheduled reports, call `get_options` with `kind: "schedule"`. Its creation schema has the accepted values. Ask for what the user did not give: which clients, how often (every 7 days for weekly), the start date, the send time and timezone, email or WhatsApp, the recipients, and the networks. Never assume a recipient, a time or a timezone.
10. Show the list of schedules to create: client, how often, first send date and time with timezone, channel, recipients and networks. Say each one is saved as soon as it is sent and sends nothing now.
11. Wait for a clear yes in the chat to that exact list, given after the user saw it. A request made before the list, even one that says to go ahead, is not that yes, and neither is a reply that only picks or drops clients: show what is left and ask again. Then call `save_schedule` with `action: "create"`, the `client_id`, `report_type: "ads"`, `frequency_days`, `start_date`, `start_time`, `timezone`, `channel`, `target_emails` or `target_phone`, `ad_networks_filter` and a new `operation_key`, once per client of the approved list.
12. Never create a schedule the user did not approve. If one fails, say which clients have a schedule and which do not.

## Answer format

- One line with the week's dates, how many clients, and whether the Monday summary email is on.
- A table: client, spend this week and the week before, results, cost per result or ROAS, change against the week before, goal and distance to it, in each client's currency.
- The open cards with the most money at stake: client, what it is about, money at stake.
- One sentence: which client needs attention first and why, from the numbers above.
- What this check does not cover: the numbers are the saved ones; a week that is not saved is fetched from Meta or Google only after the user agrees. The Monday summary email may differ, because it is built separately from the Account X-ray. Currencies are never added together.
- After scheduling: each client with its schedule and next send date, and where to see it (Reports in Agencify).

## Not connected yet

Tell the user this skill reads their ad accounts through Agencify, and that they need an Agencify account with a Meta or Google ad account connected. Point them to https://www.agencifyapp.com/en/mcp?utm_source=github&utm_medium=skills&utm_content=summarize-the-week and stop. Do not guess numbers.
