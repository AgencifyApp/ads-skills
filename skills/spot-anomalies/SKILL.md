---
name: spot-anomalies
description: Check every client's Google Ads and Meta Ads accounts for today's jumps in spend or cost per result, drops in results, and unusual impressions or clicks, as found by Agencify's account watch against each account's own recent days, without changing any campaign. Use when someone asks whether anything spiked or dropped today, if any account is behaving strangely, or for a quick check across all accounts.
---

# Spot anomalies

## When to use

Someone asks whether spend or cost jumped, or results dropped, in any account today, or wants a quick check of all accounts for anything unusual.

## What you need

- The Agencify connector, signed in.
- Meta or Google ad accounts linked to clients in Agencify, with the account watch on.

If the Agencify tools are not available, go to "Not connected yet".

## Steps

Send `reply_language` on every call, set to the language the user is writing in. `kind` or `action`, `operation_key` and `confirm` go at the top level of the call; every other field named below goes inside `input`. For example, `get_billing` takes `kind: "account_alerts"` at the top level and `input: { status }`.

1. Cover every account unless the user names a client. If they do, call `get_clients` with `kind: "list"` and `lookup_name` set to that name, and ask which one if more than one matches.
2. Read the open alerts of the account watch, Agencify's check of each ad account against its own last seven days at the same hour. Call `get_billing` with `kind: "account_alerts"`, `status: "open"`, and the `client_id` only if the user named a client. While the reply has a `nextOffset` that is not null, read again with `offset` set to it. If a page fails, say the list is partial.
3. From the reply, note `lastCheckedAt` (when the watch last checked) and `watchedAccounts` (how many accounts it watches). If `watchedAccounts` is 0, say the watch has no accounts to check and stop.
4. Keep the alerts whose `kind` is one of these, each compared with what the account usually does by this hour. The numbers are inside each alert's `evidence`, with the currency in `evidence.currency`:
   - `spend_spike`: spend today (`todaySpendMinor`) against the expected spend by now (`expectedSpendMinor`), with results and cost per result when the watch has them.
   - `cost_spike`: cost per result today (`todayCostPerResultMinor`) against the usual one (`baselineCostPerResultMinor`).
   - `results_drop`: no results today (`todayResults`) where some were expected (`expectedResults`), with the spend so far (`todaySpendMinor`). It has no expected spend.
   - `metric_anomaly`: impressions or clicks (`metric`) far from the expected count (`observed` against `expected`).
   Each alert names the client (`clientName`), the network (`adNetwork`), the ad account (`adAccountName`), the campaign (`campaignName`) or ad set (`entityName`) when there is one, and when it opened (`openedAt`). A name can be empty: then use the ID next to it. Values whose name ends in `Minor` are in the smallest unit of the currency: convert them with the currency's decimals (two for most currencies).
5. Show the change as the alert gives it: today and expected. The alert has no ready difference: work it out from those two values, in money or in count as the metric is, and in percent only when the expected value is above zero. Use only the fields the alert's kind has. Do not add thresholds of your own and do not call something a jump if the watch did not flag it.
6. If an alert has `accountCheck`, the watch could not read that account recently (for example, it needs to be reconnected): say its numbers may be old.
7. Other open alerts go in one line per client at the end, by kind. For `low_balance`, give the balance (`balanceMinor`) and the level that opened it (`thresholdMinor`). For `no_delivery`, give the spend today (`todaySpendMinor`) against the expected spend by now (`expectedSpendMinor`). For any other kind (such as a blocked account or a failed payment), name it. If the reply has `user_notices`, show them to the user.
8. If no alert of step 4 is open, say the watch found no jump or drop in the accounts it watches, and when it last checked. Do not guess numbers.

## Before you change anything

These steps change no campaign. They still change data in Agencify, so each one waits for a yes. A request made before you explain the step, even one that says to go ahead, is not that yes.

9. To check again now: first show the saved alerts as in steps 2 to 8, so the user decides with them in view. Then say that it reads every watched account again, opens or closes alerts, sends no message, and can run once every ten minutes. Only if the user agrees, call `manage_balance_alert` with `action: "check_accounts"` and a new `operation_key`. Then read the alerts again as in step 2. If the reply says to wait, say until when.
10. Cost per click is not checked by the watch. If the user wants it, ask for the client and the network, and say that it fetches the daily numbers from Meta or Google. Only if the user agrees, call `refresh_data` with `kind: "metric_series"`, the `client_id`, `ad_network`, `date_start` seven days before today, `date_end` today, `granularity: "daily"`, `metrics: ["cpc"]` and a new `operation_key`. Show each day's cost per click and today's against the average of the seven days before, in money and percent. Say that today is not over yet. Do not call it a jump by a threshold of your own: give the numbers and let the user judge.
11. If a step fails or is partial, say what was read and what was not.

## Answer format

- One line: how many accounts the watch covers, when it last checked, and how many jumps or drops are open.
- A table: client, network, account or campaign, what changed (spend, cost per result, results, impressions or clicks), today, expected, difference, since when.
- One line per client with other open alerts, if any.
- What this check does not cover: cost per click is not part of the watch, so it is compared only on request, one client and network at a time. The watch compares each account with its own recent days, not with a goal. Nothing here pauses or changes a campaign.

## Not connected yet

Tell the user this skill reads their ad accounts through Agencify, and that they need an Agencify account with a Meta or Google ad account connected. Point them to https://www.agencifyapp.com/en/mcp?utm_source=github&utm_medium=skills&utm_content=spot-anomalies and stop. Do not guess numbers.
