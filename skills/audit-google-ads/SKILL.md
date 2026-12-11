---
name: audit-google-ads
description: Audit a client's Google Ads account from Agencify's Account X-ray and a live check of conversion tracking, grouped by area with the money at stake, then apply the fixes the user picks, one by one, after a preview and a yes. Use when someone asks for a Google Ads audit, a health check of a Google account, or what is wrong with a client's Google campaigns.
---

# Audit a Google Ads account

## When to use

Someone wants a full review of one client's Google Ads account: what is wasting money, what is holding results back, whether conversions are measured, and what to fix first.

## What you need

- The Agencify connector, signed in.
- A Google Ads account linked to that client in Agencify.

If the Agencify tools are not available, go to "Not connected yet".

## Steps

Send `reply_language` on every call, set to the language the user is writing in. `kind` or `action`, `operation_key` and `confirm` go at the top level of the call; every other field named below goes inside `input`. For example, `get_diagnosis` takes `kind: "latest"` at the top level and `input: { client_id }`.

1. Find the client. Call `get_clients` with `kind: "list"` and `lookup_name` set to the name the user gave. If more than one client matches, ask which one.
2. Read the saved Account X-ray, Agencify's account diagnosis (called Raio-X in the tools). Call `get_diagnosis` with `kind: "latest"`, the `client_id`, `page_size: 10` and `summary_sections: ["goal", "spendBreakdown", "moneyAtRisk"]`, the parts of the run's summary this skill reads. A connection that refuses `summary_sections` is read again without it. While the reply has `next_offset`, read on with the same request plus `offset` set to it and the `run_id` of the first reply, so every page comes from the same run; a reply with `next_page` and no `next_offset` is read on with `page` instead, keeping that `run_id`. If a reply says the result is too large, start over from the first page with `page_size: 1`. A finding with `evidence_lists_cut` shows only the first items of those lists: never treat them as complete. If a page fails, say the audit is partial.
3. If there is no saved run, say so and offer to generate one. Only if the user agrees, call `run_diagnosis` with `action: "generate"`, the `client_id` and a new `operation_key`. It runs in the background: read again with `get_diagnosis` when it is done. Tell the user the period and the date of the run you are reading.
4. If the reply says the full report is locked, show what it returns and its next step, and do not promise changes.
5. Check that conversions are measured. Call `lookup_assets` with `kind: "conversion_audit"` and the `client_id`. Use the `google` block of the reply (its `status` and `conversion_actions`) and the `verdicts` whose `network` is `google`. If the Google status is `not_linked`, tell the user no Google Ads account is linked to this client and stop. If it is `partial` or `unavailable`, say which part could not be read, from `unavailable` and `unavailable_reasons`. If the reply has `truncated: true`, say which lists came cut (`truncated_parts`) and do not treat them as complete. A verdict `all_good` has no `network` and covers both networks. Show any `user_notices` of the reply to the user.
6. Keep only the findings whose `platform` is `google`. Group them by area, keeping the X-ray's order (`rank`) inside each area:
   - Measurement: `tracking_gap`, `conversion_quality`, plus the conversion verdicts from step 5.
   - Wasted spend: `spend_without_results`, `search_term_waste`, `brand_leak`, `segment_waste`.
   - Keywords and Quality Score: `keyword_intent`, `keyword_expansion`, `low_quality_score`.
   - Ads and assets: `ad_page_mismatch`, `rank_lost_impressions`, `search_assets_missing`.
   - Budget and bidding: `limited_by_budget`, `winner_to_scale`, `cost_spread`, `bid_target_constrained`.
   - Landing pages: `landing_page_broken`, `landing_page_friction`, `landing_conversion_gap`.
   - Anything else under "Other findings".
7. Judge each finding only by what the X-ray already computed: the numbers in its `evidence` (`metrics`, `params`), its `estimated_impact`, and the client's goal when there is one (`summary.goal` in the run, and `goal_status` in a finding's `params`). Do not add thresholds, benchmarks or a score of your own.
8. For the account picture, use the Google part of the run's `summary.spendBreakdown.byPlatform` for the period's spend, on target, above target and no results. If the split is missing, say so; if `spendBreakdown` is named in `run.summary_sections_omitted`, say it could not be read in this reply, not that it is missing. The same holds for `goal` and `moneyAtRisk`. Report `estimated_impact` per finding as a 30-day estimate, with its direction (`save` or `gain`), currency and any additional results. Keep these estimates separate. If you show `summary.moneyAtRisk`, label it as the client's total across networks for the run period.
9. A finding with `recommendation_only: true` or with no `actions` is something the user does in Google Ads; say so and do not offer to apply it.
10. Show the audit (see "Answer format") and ask which findings to apply. Do not apply anything yet.

## Before you change anything

11. For each finding the user picked, call `get_diagnosis` with `kind: "action_preview"`, the `client_id`, `finding_id` and `action_index`. For negative keywords, send in `terms` only the terms the user approved. For a new search ad, the preview writes the text; if the user edits it, preview again with the edited text in `search_ad`. For new assets, the preview returns them in `googleAssets.proposed`. For negative keywords, it returns the terms, match type and list it would add in `proposed`; for other changes, the before and after. Show what it returns, and say so if it is `blocked`.
12. Wait for a clear yes in the chat for that finding, given after the user saw its preview. A request made before the preview, even one that says to go ahead, is not that yes. Then call `act_on_diagnosis` with `action: "apply"`, the same `client_id`, `finding_id`, `action_index`, `terms`, `search_ad` or `google_assets` you previewed (for assets, the ones in `googleAssets.proposed` or the user's edited version), the `preview_hash` and a new `operation_key`. If the reply is `awaiting_confirmation`, show its summary and repeat the same call with `confirm: true` only after the user agrees.
13. Apply one finding at a time, in the order the user chose. Never apply a finding the user did not pick. If a step fails or is partial, say exactly which findings changed and which did not.

## Answer format

- One line with the client, the X-ray period and its date, the Google spend in the period, and the client's goal (or that no goal is set, so findings are judged against the account's own history and similar campaigns).
- Measurement first, by name: each conversion verdict and tracking finding. If conversions are not measured well, say the other numbers may be off.
- One short table per area: item (campaign, ad group, keyword or term), what the data shows, money at stake, and what applying would do or "do it in Google Ads".
- A closing line with the three Google findings the X-ray ranks highest.
- What this audit does not cover: there is no single 0 to 100 score, on purpose; each finding stands on its own numbers. It covers what the X-ray found in its period, so a problem it did not find does not appear, and campaigns left out of the run (`data_coverage`) are named.
- After applying: what changed, by name, and where to see it (the Account X-ray and the History in Agencify).

## Not connected yet

Tell the user this skill reads their ad accounts through Agencify, and that they need an Agencify account with a Google Ads account connected. Point them to https://www.agencifyapp.com/en/mcp?utm_source=github&utm_medium=skills&utm_content=audit-google-ads and stop. Do not guess numbers.
