---
name: mine-search-terms
description: Find the Google Ads searches that already brought results, plus related ideas, that are worth turning into keywords for a client, and, after the user approves, add them to the ad group. Use when someone asks which search terms should become keywords, how to expand keywords from what converted, or to add the best searches as keywords.
---

# Mine search terms for new keywords

## When to use

Someone wants to know which searches of a client's Google Ads should become keywords, or asks to add the best ones.

## What you need

- The Agencify connector, signed in.
- A Google Ads account linked to that client in Agencify, with Search campaigns.

If the Agencify tools are not available, go to "Not connected yet".

## Steps

Send `reply_language` on every call, set to the language the user is writing in. `kind` or `action`, `operation_key` and `confirm` go at the top level of the call; every other field named below goes inside `input`. For example, `get_diagnosis` takes `kind: "latest"` at the top level and `input: { client_id }`.

1. Find the client. Call `get_clients` with `kind: "list"` and `lookup_name` set to the name the user gave. If more than one client matches, ask which one.
2. Read the saved Account X-ray, Agencify's account diagnosis (called Raio-X in the tools). Call `get_diagnosis` with `kind: "latest"`, the `client_id` and `page_size: 10`. While the reply has `next_offset`, read on with the same request plus `offset` set to it and the `run_id` of the first reply, so every page comes from the same run; a reply with `next_page` and no `next_offset` is read on with `page` instead, keeping that `run_id`. If a reply says the result is too large, start over from the first page with `page_size: 1`. A finding with `evidence_lists_cut` shows only the first items of those lists: never treat them as complete. If a page fails, say the list is partial.
3. If there is no saved run, say so and offer to generate one. Only if the user agrees, call `run_diagnosis` with `action: "generate"`, the `client_id` and a new `operation_key`. It runs in the background: read again with `get_diagnosis` when it is done. Tell the user the period and the date of the run you are reading.
4. If the reply says the full report is locked, show what it returns and its next step, and do not promise changes.
5. Keep the findings whose kind is `keyword_expansion`. Each one is a Search campaign with the keywords Agencify proposes for one ad group: searches that already brought results, which go in exact match, and related ideas from Google's Keyword Planner, which go in phrase match with their monthly searches. Use the spend and results in each finding's `evidence` (the `related` list has them per keyword) and the keywords in its `add_keywords` action. Do not pick or drop keywords by thresholds of your own.
6. If no finding has that kind, say the Account X-ray found no search worth turning into a keyword in this period, and stop. Do not list searches from other findings as if they were suggestions.
7. Show the list (see "Answer format") and ask which ad groups to add the keywords to.

## Before you change anything

8. Each finding adds its whole keyword list to one ad group; single keywords cannot be picked. Take the index of the finding's `add_keywords` action. For each finding the user picked, call `get_diagnosis` with `kind: "action_preview"`, the `client_id`, `finding_id` and that `action_index`. Show the ad group, the campaign and each keyword with its match type and its state in the preview: new, already a keyword, or already a negative.
9. Wait for a clear yes in the chat, given after the user saw the preview. A request made before the preview, even one that says to go ahead, is not that yes. Then call `act_on_diagnosis` with `action: "apply"`, the same `client_id`, `finding_id` and `action_index`, the `preview_hash` and a new `operation_key`. If the reply is `awaiting_confirmation`, show its summary and repeat the same call with `confirm: true` only after the user agrees.
10. Never apply a finding the user did not pick. If a step fails or is partial, say exactly which keywords were added and which were not.

## Answer format

- One line with the client, the period of the run and how many keywords are proposed.
- A table per ad group: keyword, where it comes from (a search that brought results, or a Keyword Planner idea), match type, spend and results in the period, monthly searches for ideas.
- What this check does not cover: Google Search campaigns only, and only when the Account X-ray finished reading the search intent. The full search terms report is not returned. No result is promised; the next Account X-ray measures the campaign after the change.
- After applying: which keywords were added, to which ad group, and where to see it (the Account X-ray and the History in Agencify).

## Not connected yet

Tell the user this skill reads their ad accounts through Agencify, and that they need an Agencify account with a Google Ads account connected. Point them to https://www.agencifyapp.com/en/mcp?utm_source=github&utm_medium=skills&utm_content=mine-search-terms and stop. Do not guess numbers.
