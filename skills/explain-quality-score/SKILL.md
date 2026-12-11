---
name: explain-quality-score
description: Explain why a client's Google Ads keywords have a low Quality Score, keyword by keyword, from the three parts Google rates (expected click rate, ad relevance and landing page experience) as read by Agencify's Account X-ray, and, after the user approves, add a new search ad written for those keywords. Use when someone asks why Quality Score is low, what drags it down, or how to raise it.
---

# Explain a low Quality Score

## When to use

Someone wants to know why the Quality Score of one client's Google keywords is low, which of the three parts is to blame, and what to do about it.

## What you need

- The Agencify connector, signed in.
- A Google Ads account with Search campaigns linked to that client in Agencify.

If the Agencify tools are not available, go to "Not connected yet".

## Steps

Send `reply_language` on every call, set to the language the user is writing in. `kind` or `action`, `operation_key` and `confirm` go at the top level of the call; every other field named below goes inside `input`. For example, `get_diagnosis` takes `kind: "latest"` at the top level and `input: { client_id }`.

1. Find the client. Call `get_clients` with `kind: "list"` and `lookup_name` set to the name the user gave. If more than one client matches, ask which one.
2. Read the saved Account X-ray, Agencify's account diagnosis (called Raio-X in the tools). Call `get_diagnosis` with `kind: "latest"`, the `client_id` and `page_size: 10`. While the reply has `next_offset`, read on with the same request plus `offset` set to it and the `run_id` of the first reply, so every page comes from the same run; a reply with `next_page` and no `next_offset` is read on with `page` instead, keeping that `run_id`. If a reply says the result is too large, start over from the first page with `page_size: 1`. A finding with `evidence_lists_cut` shows only the first items of those lists: never treat them as complete. If a page fails, say the answer is partial.
3. If there is no saved run, say so and offer to generate one. Only if the user agrees, call `run_diagnosis` with `action: "generate"`, the `client_id` and a new `operation_key`. It runs in the background: read again with `get_diagnosis` when it is done. Tell the user the period and the date of the run you are reading.
4. If the reply says the full report is locked, show what it returns and its next step, and do not promise changes.
5. Keep the findings whose kind is `low_quality_score`. Each one is a Google ad group. In its `evidence`:
   - `params.component` is the part Google rates below average on the most spend, and `expected_ctr_keywords`, `ad_relevance_keywords` and `landing_page_keywords` count the keywords weak on each part. `average_score` and `main_keyword` are there too, when known.
   - `related` lists the keywords, each with its `quality`: `score` from 1 to 10 and the three parts, each `ABOVE_AVERAGE`, `AVERAGE` or `BELOW_AVERAGE`, as Google reports them. An empty score or part was not reported: say so, do not guess it.
   - `checks`, when present, are what the X-ray saw on the landing page (whether it loads, its speed, the form, the call to action), each with a `key`, a `status` `pass` or `fail` and its numbers in `params`. The speed check (`pageSpeed`) measures how long the site took to start answering, in `params.seconds`, not how fast the whole page shows.
   - `metrics.spend` and `params.spend_share` say how much of the Google spend these keywords take.
6. Explain each part in plain words, using only Google's own ratings above. Do not add score cuts or a score of your own:
   - Expected click rate below average: the ad is less likely to be clicked for that search than others. A new ad with the keyword and a clear offer in the headlines is the fix offered here.
   - Ad relevance below average: the ad does not speak to that search. The same new ad, written for these keywords, is the fix.
   - Landing page experience below average: the page does not deliver what the search asks for, or it is slow or hard to use. Use the failed `checks` to say what. The page belongs to the user; say what to change there, and note that a new ad will promise only what the page delivers.
7. If there is no `low_quality_score` finding, say the X-ray found no ad group with a part rated below average that takes a material share of the Google spend in this period, and stop.
8. Show the explanation (see "Answer format") and ask if the user wants the new ad for each ad group.

## Before you change anything

9. For each ad group the user picked, call `get_diagnosis` with `kind: "action_preview"`, the `client_id`, `finding_id` and `action_index`. The preview writes the headlines and descriptions from the keywords and the page. Show them next to the keywords and say the current ads stay. If the user edits the text, preview again with the edited text in `search_ad`.
10. Wait for a clear yes in the chat for that ad group, given after the user saw its preview. A request made before the preview, even one that says to go ahead, is not that yes. Then call `act_on_diagnosis` with `action: "apply"`, the same `client_id`, `finding_id`, `action_index` and `search_ad` text you previewed, the `preview_hash` and a new `operation_key`. If the reply is `awaiting_confirmation`, show its summary and repeat the same call with `confirm: true` only after the user agrees.
11. Never create an ad the user did not pick. If a step fails or is partial, say exactly which ad groups got the new ad and which did not.

## Answer format

- One line with the client, the X-ray period and its date.
- Per ad group: one line with the campaign, the ad group, the average score and the part that weighs most, then a table with keyword, score, expected click rate, ad relevance, landing page experience, and spend.
- What to do for each weak part, and what Agencify can do now (the new ad) versus what the user changes on the page.
- What this check does not cover: it lists up to 10 keywords per ad group, in at most 2 ad groups (those with the most spend on weak keywords), and only keywords with a part below average. Keywords Google has not rated yet do not appear.
- After applying: the new ad, by ad group, and where to see it (the Account X-ray and the History in Agencify).

## Not connected yet

Tell the user this skill reads their ad accounts through Agencify, and that they need an Agencify account with a Google Ads account connected. Point them to https://www.agencifyapp.com/en/mcp?utm_source=github&utm_medium=skills&utm_content=explain-quality-score and stop. Do not guess numbers.
