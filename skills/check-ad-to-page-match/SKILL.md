---
name: check-ad-to-page-match
description: Check whether a client's landing pages deliver what their Google Ads and Meta Ads promise, page by page, from what Agencify's Account X-ray read on each page, and, after the user approves, add a new ad version written to match the page. Use when someone asks if the page keeps the ad's promise, why clicks do not convert on a page, or whether ad and landing page say the same thing.
---

# Check that the page keeps the ad's promise

## When to use

Someone wants to know if the page an ad sends people to says what the ad promised, for one client, and wants an ad that matches the page when it does not.

## What you need

- The Agencify connector, signed in.
- A Meta or Google ad account linked to that client in Agencify.

If the Agencify tools are not available, go to "Not connected yet".

## Steps

Send `reply_language` on every call, set to the language the user is writing in. `kind` or `action`, `operation_key` and `confirm` go at the top level of the call; every other field named below goes inside `input`. For example, `get_diagnosis` takes `kind: "latest"` at the top level and `input: { client_id }`.

1. Find the client. Call `get_clients` with `kind: "list"` and `lookup_name` set to the name the user gave. If more than one client matches, ask which one.
2. Read the saved Account X-ray, Agencify's account diagnosis (called Raio-X in the tools). Call `get_diagnosis` with `kind: "latest"`, the `client_id`, `page_size: 10` and `summary_sections: ["landingPages"]`, the parts of the run's summary this skill reads. A connection that refuses `summary_sections` is read again without it. While the reply has `next_offset`, read on with the same request plus `offset` set to it and the `run_id` of the first reply, so every page comes from the same run; a reply with `next_page` and no `next_offset` is read on with `page` instead, keeping that `run_id`. If a reply says the result is too large, start over from the first page with `page_size: 1`. A finding with `evidence_lists_cut` shows only the first items of those lists: never treat them as complete. If a page fails, say the check is partial.
3. If there is no saved run, say so and offer to generate one. Only if the user agrees, call `run_diagnosis` with `action: "generate"`, the `client_id` and a new `operation_key`. It runs in the background: read again with `get_diagnosis` when it is done. Tell the user the period and the date of the run you are reading.
4. If the reply says the full report is locked, show what it returns and its next step, and do not promise changes.
5. List the pages the run read, from `summary.landingPages.pages` in the run: `host` and `path`, `result`, and in `checks` the one whose `id` is `promise_match` (`passed`, `failed` or `skipped`). When a page has `address`, its `match` says whether the page address fits the ad's promise. A page with `result` `not_read` was not read: say so with its `reason`, and do not judge it. If `landingPages` is named in `run.summary_sections_omitted`, the pages could not be read in this reply: say so, and do not say the run read no page.
6. Keep the findings whose kind is `ad_page_mismatch`. Each one names the ad (`evidence.entityName`), and in `evidence.params` it gives `ad_promise` (what the ad says), `page_opening` (what the page opens with), `page_host`, and the totals that reached that page from all its ads (`page_spend`, `page_clicks`, `page_results`, `ads_to_page`). Use these words and numbers as they are. Do not add thresholds or a score of your own.
7. If there is no `ad_page_mismatch` finding, at least one page was read and every read page passed `promise_match`, say the pages keep the ads' promise in this period, and stop.
8. Show the result (see "Answer format") and ask which ads should get a new version that matches the page.

## Before you change anything

9. For each ad the user picked, call `get_diagnosis` with `kind: "action_preview"`, the `client_id`, `finding_id` and `action_index`. The preview writes the new text from the page: for Meta it returns the current and proposed headline and primary text (`adVariant.current` and `adVariant.proposed`), and for Google Search only the proposed headlines and descriptions (`searchAd`). Show the current text when the preview has it, the proposed text and the page opening side by side. If the user edits the text, preview again with the edited text in `ad_variant` (Meta) or `search_ad` (Google).
10. Wait for a clear yes in the chat for that ad, given after the user saw its preview. A request made before the preview, even one that says to go ahead, is not that yes. Then call `act_on_diagnosis` with `action: "apply"`, the same `client_id`, `finding_id`, `action_index`, the same `ad_variant` or `search_ad` text you previewed, the `preview_hash` and a new `operation_key`. If the reply is `awaiting_confirmation`, show its summary and repeat the same call with `confirm: true` only after the user agrees.
11. The new ad is added next to the current one, which keeps running, so the next X-ray compares both. Never create an ad the user did not pick. If a step fails or is partial, say exactly which ads were created and which were not.

## Answer format

- One line with the client, the X-ray period and its date, and how many pages were read.
- A table, one row per page: page, the ad a finding names and how many ads send people there (`ads_to_page`), what the ad promises, what the page opens with, the page's total spend and results from all its ads where a finding gives them, and the verdict (keeps the promise, does not, or not read and why).
- For each mismatch, one sentence on what the person clicking expects and what they find.
- What this check covers: the ad text against the page's heading and first screen, as the X-ray read them in its period. It does not read the whole page.
- After applying: the new ad, with the ID the reply gives and the ad it was made from, and where to see it (the Account X-ray and the History in Agencify).

## Not connected yet

Tell the user this skill reads their ad accounts through Agencify, and that they need an Agencify account with a Meta or Google ad account connected. Point them to https://www.agencifyapp.com/en/mcp?utm_source=github&utm_medium=skills&utm_content=check-ad-to-page-match and stop. Do not guess numbers.
