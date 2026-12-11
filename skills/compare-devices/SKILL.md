---
name: compare-devices
description: Compare a client's cost per result on mobile and desktop in Google Ads and Meta Ads, against the client's own goal, and, when Agencify found a device wasting money on Meta and the user approves, exclude that device. Use when someone asks how mobile compares with desktop, which device brings cheaper leads or sales, or whether to stop showing ads on one device.
---

# Compare devices

## When to use

Someone asks how a client's results on mobile compare with desktop, which device brings cheaper results, or whether to exclude a device.

## What you need

- The Agencify connector, signed in.
- A Meta or Google ad account linked to that client in Agencify.

If the Agencify tools are not available, go to "Not connected yet".

## Steps

Send `reply_language` on every call, set to the language the user is writing in. `kind` or `action`, `operation_key` and `confirm` go at the top level of the call; every other field named below goes inside `input`. For example, `get_diagnosis` takes `kind: "latest"` at the top level and `input: { client_id }`.

1. Find the client. Call `get_clients` with `kind: "list"` and `lookup_name` set to the name the user gave. If more than one client matches, ask which one.
2. Read the saved Account X-ray, Agencify's account diagnosis (called Raio-X in the tools). Call `get_diagnosis` with `kind: "latest"`, the `client_id`, `page_size: 10` and `summary_sections: ["segmentSplit"]`, the parts of the run's summary this skill reads. A connection that refuses `summary_sections` is read again without it. While the reply has `next_offset`, read on with the same request plus `offset` set to it and the `run_id` of the first reply, so every page comes from the same run; a reply with `next_page` and no `next_offset` is read on with `page` instead, keeping that `run_id`. If a reply says the result is too large, start over from the first page with `page_size: 1`. A finding with `evidence_lists_cut` shows only the first items of those lists: never treat them as complete. If a page fails, say the list is partial.
3. If there is no saved run, say so and offer to generate one. Only if the user agrees, call `run_diagnosis` with `action: "generate"`, the `client_id` and a new `operation_key`. It runs in the background: read again with `get_diagnosis` when it is done. Tell the user the period and the date of the run you are reading.
4. If the reply says the full report is locked, show what it returns and its next step, and do not promise changes.
5. In the run's `summary`, open `segmentSplit` and keep the entries of `dimensions` whose `dimension` is `device`. There is one per network and result type. Each has the average cost per result of that network and one row per device with spend, share of spend, results, cost per click, cost per result, and the Account X-ray verdict (`cheaper` or `costlier` than the average) with its confidence. A row without a verdict had no clear difference or too little data: say so. Do not call a device better or worse by thresholds of your own.
6. If `segmentSplit` is named in `run.summary_sections_omitted`, the comparison could not be read in this reply: say so, do not say there is no comparison, and stop. If there is no device entry, say the Account X-ray has no device comparison for this period, which can happen when only one device spent, one device took almost all the spend, or there was too little data, and stop. Do not estimate the split.
7. Read the client's goal. Call `get_clients` with `kind: "goal"` and the `client_id`. If the goal is a cost per lead or per acquisition with a target, say which devices are above or below it. A ROAS goal cannot be compared here, because the split has no revenue per device.
8. Look for findings whose kind is `segment_waste` and whose `evidence` has `params.dimension` set to `device`. Each one is a device that cost more per result than the other devices of the same ad sets (Meta) or campaigns (Google), with the cost it would have had (`expected_cost_per_result`); say its network from `platform`. When its `actions` offer to exclude that device, tell the user: only a Meta finding does. A Google one is advice the user follows in Google Ads. No other finding excludes a device.
9. Show the comparison (see "Answer format"). Offer the exclusion only when step 8 found one, and ask before going on.

## Before you change anything

10. If the user wants the exclusion, call `get_diagnosis` with `kind: "action_preview"`, the `client_id`, `finding_id` and the `action_index` of the exclusion. Show the ad set it changes, the devices before and after, and the side effects it lists, such as a smaller reach.
11. Wait for a clear yes in the chat, given after the user saw the preview. A request made before the preview, even one that says to go ahead, is not that yes. Then call `act_on_diagnosis` with `action: "apply"`, the same `client_id`, `finding_id` and `action_index`, the `preview_hash` and a new `operation_key`. If the reply is `awaiting_confirmation`, show its summary and repeat the same call with `confirm: true` only after the user agrees.
12. Never exclude a device the user did not approve. If a step fails or is partial, say exactly what changed and what did not.

## Answer format

- One line with the client, the period of the run and the client's goal, or that there is none.
- A table per network: device, spend, share of spend, results, cost per result, cost per click, the Account X-ray verdict, and above or below the goal.
- One sentence with the conclusion the Account X-ray reached, if any.
- What this check does not cover: it needs at least two devices with spend in the period. Excluding a device is offered only on Meta, only for desktop and one ad set at a time, when the Account X-ray found the waste; on Meta a tablet counts as mobile.
- After applying: what changed, by name, and where to see it (the Account X-ray and the History in Agencify).

## Not connected yet

Tell the user this skill reads their ad accounts through Agencify, and that they need an Agencify account with a Meta or Google ad account connected. Point them to https://www.agencifyapp.com/en/mcp?utm_source=github&utm_medium=skills&utm_content=compare-devices and stop. Do not guess numbers.
