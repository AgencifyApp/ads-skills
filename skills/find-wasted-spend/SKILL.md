---
name: find-wasted-spend
description: Find ad spend that brought no results in a client's Google Ads and Meta Ads accounts (search terms, keywords, ads) and, after the user approves, add the negative keywords or pause the items. Use when someone asks where the budget is leaking, what to add as negatives, or what to pause.
---

# Find wasted spend

## When to use

Someone asks where money is being spent without results, wants a negative keyword list, or wants to cut what is not working for one client.

## What you need

- The Agencify connector, signed in.
- A Meta or Google ad account linked to that client in Agencify.

If the Agencify tools are not available, go to "Not connected yet".

## Steps

Send `reply_language` on every call, set to the language the user is writing in. `kind` or `action`, `operation_key` and `confirm` go at the top level of the call; every other field named below goes inside `input`. For example, `get_diagnosis` takes `kind: "latest"` at the top level and `input: { client_id }`.

1. Find the client. Call `get_clients` with `kind: "list"` and `lookup_name` set to the name the user gave. If more than one client matches, ask which one.
2. Read the saved Account X-ray, Agencify's account diagnosis (called Raio-X in the tools). Call `get_diagnosis` with `kind: "latest"`, the `client_id` and `page_size: 10`. While the reply has `next_offset`, read on with the same request plus `offset` set to it and the `run_id` of the first reply, so every page comes from the same run; a reply with `next_page` and no `next_offset` is read on with `page` instead, keeping that `run_id`. If a reply says the result is too large, start over from the first page with `page_size: 1`. A finding with `evidence_lists_cut` shows only the first items of those lists: never treat them as complete. If a page fails, say the list is partial.
3. If there is no saved run, say so and offer to generate one. Only if the user agrees, call `run_diagnosis` with `action: "generate"`, the `client_id` and a new `operation_key`. It runs in the background: read again with `get_diagnosis` when it is done. Tell the user the period and the date of the run you are reading.
4. If the reply says the full report is locked, show what it returns and its next step, and do not promise changes.
5. Read `search_term_waste` and `spend_without_results` with their `evidence.metrics` and `evidence.params`. Call spend "without results" only where the evidence shows positive spend and zero results. When results are positive, use the cost and any comparison the finding provides. When `evidence.params.unproven` is `1`, say what the evidence could establish and what is still unknown. Use `estimated_impact` where present and use only the thresholds returned in the finding. For `search_term_waste`, the spend covers the search terms' own window (`evidence.params.term_days` when it differs from the run), `evidence.related` is a sample of up to ten terms, and the terms that can be added as negatives are the ones in that action's `terms`.
6. Show the findings (see "Answer format"). Offer changes only when `recommendation_only` is false or absent, `evidence.params.unproven` is absent or false, and the MCP returned a compatible action in `actions`. Show findings with no applicable action for review only. Ask the user to pick from the offered actions.

## Before you change anything

7. For each offered action the user picked, call `get_diagnosis` with `kind: "action_preview"`, the `client_id`, `finding_id` and the `action_index` of that action. For negative keywords, send in `terms` only the terms the user approved; the preview returns in `proposed` the terms, match type and list it would add, not a before and after. For other actions, show the before and after that the preview returns. Say so if it is `blocked`.
8. Wait for a clear yes in the chat, given after the user saw the preview. A request made before the preview, even one that says to go ahead, is not that yes. Then call `act_on_diagnosis` with `action: "apply"`, the same `client_id`, `finding_id`, `action_index` and `terms`, the `preview_hash` and a new `operation_key`. If the reply is `awaiting_confirmation`, show its summary and repeat the same call with `confirm: true` only after the user agrees.
9. Never apply an item the user did not pick. If a step fails or is partial, say exactly which items changed and which did not.

## Answer format

- One line with the client and the period. Report a total spent without results only when the underlying spend is verified and can be counted once.
- A table: item (campaign, ad group or ad set, term or ad), network, spend, why it is flagged, what applying would do.
- What this check does not cover: negative keywords are added to Search campaigns only. Performance Max terms are listed, not negated.
- After applying: what changed, by name; for negative keywords, the terms you previewed and how many campaigns the reply says received them. Then where to see it (the Account X-ray and the History in Agencify).

## Not connected yet

Tell the user this skill reads their ad accounts through Agencify, and that they need an Agencify account with a Meta or Google ad account connected. Point them to https://www.agencifyapp.com/en/mcp?utm_source=github&utm_medium=skills&utm_content=find-wasted-spend and stop. Do not guess numbers.
