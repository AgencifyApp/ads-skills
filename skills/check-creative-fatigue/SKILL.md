---
name: check-creative-fatigue
description: Find the Meta ads of a client that are wearing out, by how much each one got worse against its own best weeks and against the other ads, and, after the user approves, pause the ones that have other active ads to take over. Use when someone asks which ads or creatives are tired, which ones dropped, or to pause the ads that stopped working.
---

# Check creative fatigue

## When to use

Someone asks which ads of a client are wearing out, which creatives dropped, or wants to pause the ones that are no longer working.

## What you need

- The Agencify connector, signed in.
- A Meta ad account linked to that client in Agencify.

If the Agencify tools are not available, go to "Not connected yet".

## Steps

Send `reply_language` on every call, set to the language the user is writing in. `kind` or `action`, `operation_key` and `confirm` go at the top level of the call; every other field named below goes inside `input`. For example, `get_diagnosis` takes `kind: "latest"` at the top level and `input: { client_id }`.

1. Find the client. Call `get_clients` with `kind: "list"` and `lookup_name` set to the name the user gave. If more than one client matches, ask which one.
2. Read the saved Account X-ray, Agencify's account diagnosis (called Raio-X in the tools). Call `get_diagnosis` with `kind: "latest"`, the `client_id` and `page_size: 10`. While the reply has `next_offset`, read on with the same request plus `offset` set to it and the `run_id` of the first reply, so every page comes from the same run; a reply with `next_page` and no `next_offset` is read on with `page` instead, keeping that `run_id`. If a reply says the result is too large, start over from the first page with `page_size: 1`. A finding with `evidence_lists_cut` shows only the first items of those lists: never treat them as complete. If a page fails, say the list is partial.
3. If there is no saved run, say so and offer to generate one. Only if the user agrees, call `run_diagnosis` with `action: "generate"`, the `client_id` and a new `operation_key`. It runs in the background: read again with `get_diagnosis` when it is done. Tell the user the period and the date of the run you are reading.
4. If the reply says the full report is locked, show what it returns and its next step, and do not promise changes.
5. Keep the findings whose kind is `creative_fatigue`. Each one is a Meta ad whose results got worse against its own best weeks. Read in its `evidence`: the ad, ad set and campaign names; in `params`, the metric that got worse (`fatigue_metric`), how much worse in percent (`worsening`), how the other ads of the same scope moved (`peers_worsening`), the frequency, and, when the client has a goal, `goal_status` against it. Do not call an ad tired, or not tired, by thresholds of your own: the Account X-ray already decided.
6. If no finding has that kind, say the Account X-ray found no ad wearing out in this period, and stop.
7. Check each finding's `actions`. A `pause_entity` action is offered only when the ad set keeps other active ads; when it is missing, say the ad is the only one delivering in its ad set or already meets the client's goal, and show the other actions it offers instead (a new variation or a test with the campaign's other ads).
8. Show the list (see "Answer format") and ask which ads to pause.

## Before you change anything

9. For each ad the user picked that has a `pause_entity` action, call `get_diagnosis` with `kind: "action_preview"`, the `client_id`, `finding_id` and that `action_index`. Show the ad, its status before and after, and any side effect the preview lists.
10. Wait for a clear yes in the chat, given after the user saw the preview. A request made before the preview, even one that says to go ahead, is not that yes, and neither is a reply that only picks or drops ads: show what is left and ask again. Then call `act_on_diagnosis` with `action: "apply"`, the same `client_id`, `finding_id` and `action_index`, the `preview_hash` and a new `operation_key`. If the reply is `awaiting_confirmation`, show its summary and repeat the same call with `confirm: true` only after the user agrees.
11. Never pause an ad the user did not pick, and never pause one without a `pause_entity` action. If a step fails or is partial, say exactly which ads were paused and which were not.

## Answer format

- One line with the client, the period of the run and how many ads are wearing out.
- A table: ad, ad set, campaign, the metric that got worse and by how much, how the other ads moved, frequency, the client's goal when there is one, and whether it can be paused here.
- What this check does not cover: Meta ads only; Google ads are not checked. The full weekly series of each ad is not returned, only the comparison the Account X-ray made.
- After pausing: which ads were paused, by name, and where to see it (the Account X-ray and the History in Agencify).

## Not connected yet

Tell the user this skill reads their ad accounts through Agencify, and that they need an Agencify account with a Meta ad account connected. Point them to https://www.agencifyapp.com/en/mcp?utm_source=github&utm_medium=skills&utm_content=check-creative-fatigue and stop. Do not guess numbers.
