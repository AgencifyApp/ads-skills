---
name: track-budget-pacing
description: Project where a client's Google Ads and Meta Ads spend will close the month at today's pace, compare it with the monthly cap the user gives, work out the daily budget needed to land on it, and, after the user approves, set the new daily budget of each campaign. Use when someone asks about budget pacing, whether a client will overspend or underspend this month, or how much to adjust per day.
---

# Track budget pacing

## When to use

Someone asks where a client's spend will close the month, whether it will go over or under the monthly cap, or how much to change the daily budgets.

## What you need

- The Agencify connector, signed in.
- A Meta or Google ad account linked to that client in Agencify, with active campaigns.
- The client's monthly cap. Agencify does not store it, so the user gives it.

If the Agencify tools are not available, go to "Not connected yet".

## Steps

Send `reply_language` on every call, set to the language the user is writing in. `kind`, `level` or `mode`, `operation_key` and `detail` go at the top level of the call; every other field named below goes inside `input`. For example, `get_clients` takes `kind: "list"` and `detail: "full"` at the top level and `input: { search }`, and `list_campaigns` takes `level: "campaigns"` at the top level and `input: { client_id, status, page_size }`.

1. Find the client. Call `get_clients` with `kind: "list"` and `lookup_name` set to the name the user gave. If more than one client matches, ask which one.
2. Read the month projection. Call `get_clients` with `kind: "list"`, `search` set to the client's exact name and `detail: "full"`. Without the full detail the projection comes back empty. Take the client with the id from step 1 and read its `budget_projection`.
3. If there is no projection, or `budget_projection_loading` is true, say the projection is not ready for this client and stop. Do not estimate spend.
4. From the projection, use: the month (`period`, with the days left including today), the spend so far (`actualSpend`), the active daily budget (`activeDailyBudget`) and the spend projected for the end of the month (`projectedSpend`), in its currency. `platformSummaries` has the same per network. If `hasMixedCurrencies` is true, work per network, each in its own currency. If `deliveryStopped` is present, say the active budgets spent nothing since that day, so the projection is only the spend so far. If `actualSpend` is 0 while `activeDailyBudget` is above 0 and `period.daysElapsedIncludingToday` is more than 1, say the month's spend may not be saved yet, so the projected close may be low, and do not plan budgets from it or show the daily amount it would give.
5. Ask for the monthly cap if the user did not give it, per network when the currencies differ. Never assume one.
6. Work out, and show the arithmetic: room left = cap minus spend so far; daily budget to land on the cap = room left divided by the days left including today; daily change = that amount minus the active daily budget; projected close minus cap. If the room left is zero or less, say the cap is already reached. Do not add margins or rules of your own.
7. Show the result (see "Answer format") and ask if the user wants to change the daily budgets.

## Before you change anything

8. Call `list_campaigns` with `level: "campaigns"`, the `client_id`, `status: "active"` and `page_size: 100`. While the reply's `pagination` has a `next_page`, read that page with the same filters, so the split covers every active campaign. If a page fails, say the list is partial and do not propose new budgets. Keep the campaigns with their own `daily_budget`. A campaign without one, with its budget in ad sets or a lifetime budget, is listed as not changed here.
8a. For Google, read each campaign's `shared_budget`. A status of `individual` means the campaign has its own budget. For `shared`, group campaigns by the full `shared_budget.id`, which includes the Google account. If the field is missing or its status is `unknown`, say the saved data could not establish sharing and leave that Google budget out of the change. Use the budget ID to establish sharing even when different campaigns have equal daily amounts.
9. Add the daily budgets of step 8 per network and compare with that network's `activeDailyBudget` in `platformSummaries`. The two read different things: the projection also counts budgets set in ad sets and tests not yet in the campaign list, and the list leaves out a network whose connection needs attention. Never add one to the other. Budgets you cannot change here stay as they are: the projection's amount minus the listed total. If that is below zero, the saved data disagree: show both numbers and do not propose budgets for that network. Otherwise propose the new daily budgets so the listed total becomes the daily budget to land on the cap minus the budgets that stay: split that change by current daily budget within each network and currency. Count a shared budget once in both the daily baseline and the proposed split. If the saved projection counted the same budget on multiple campaigns, remove the repeated amounts before working out the daily change. If the saved amounts in a shared group disagree, leave that group out and explain why. If the daily baseline cannot be reconciled, say which part of the cap cannot be planned from the saved data. If any new daily budget would be zero or less, say the cap cannot be reached by lowering daily budgets alone, and stop. Show the campaign or shared group, network, current and new daily amounts, currency and new total per day. Name the campaigns you can see in each shared group and say the adjustment also moves any other campaigns using that budget. Say that each change runs as soon as it is sent, with no second check.
10. Wait for a clear yes in the chat to that exact list, given after the user saw it. A request made before the list, even one that says to go ahead, is not that yes, and neither is a reply that only changes amounts or drops a budget: show the revised list and ask again. Then call `update_campaign` with `mode: "budget"`, the `client_id`, the `campaign_id`, the `new_budget` and a new `operation_key`, once per approved individual budget and using one campaign per approved shared budget ID.
11. Never change a campaign or an amount the user did not approve. If a reply is not complete or has warnings, say which campaigns changed and which did not, and do not repeat a change with another key.

## Answer format

- One line with the client, the month, the days left and the currency.
- A table per network and in total: spend so far, active daily budget, projected close, cap, room left, daily budget to land on the cap, daily change.
- One sentence: over or under the cap, and by how much.
- What this check does not cover: Agencify does not store the monthly cap, so the result depends on the cap the user gives. The projection is the saved one and is not refreshed from Meta or Google here.
- After changing: each campaign with its old and new daily budget, and where to see it (Campaigns and the History in Agencify).

## Not connected yet

Tell the user this skill reads their ad accounts through Agencify, and that they need an Agencify account with a Meta or Google ad account connected. Point them to https://www.agencifyapp.com/en/mcp?utm_source=github&utm_medium=skills&utm_content=track-budget-pacing and stop. Do not guess numbers.
