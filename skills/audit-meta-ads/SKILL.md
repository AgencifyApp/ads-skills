---
name: audit-meta-ads
description: Audit a client's Meta Ads account (Facebook and Instagram) from Agencify's Account X-ray and a live check of the pixel and the events each campaign optimizes for, grouped by area with the money at stake, then apply the fixes the user picks, one by one, after a preview and a yes. Use when someone asks for a Meta Ads audit, a health check of a Facebook or Instagram ad account, or what is wrong with a client's Meta campaigns.
---

# Audit a Meta Ads account

## When to use

Someone wants a full review of one client's Meta Ads account: what is wasting money, which ads are wearing out, whether the pixel sends the events the campaigns optimize for, and what to fix first.

## What you need

- The Agencify connector, signed in.
- A Meta ad account linked to that client in Agencify.

If the Agencify tools are not available, go to "Not connected yet".

## Steps

Send `reply_language` on every call, set to the language the user is writing in. `kind` or `action`, `operation_key` and `confirm` go at the top level of the call; every other field named below goes inside `input`. For example, `get_diagnosis` takes `kind: "latest"` at the top level and `input: { client_id }`.

1. Find the client. Call `get_clients` with `kind: "list"` and `lookup_name` set to the name the user gave. If more than one client matches, ask which one.
2. Read the saved Account X-ray, Agencify's account diagnosis (called Raio-X in the tools). Call `get_diagnosis` with `kind: "latest"`, the `client_id`, `page_size: 10` and `summary_sections: ["goal", "spendBreakdown", "moneyAtRisk"]`, the parts of the run's summary this skill reads. A connection that refuses `summary_sections` is read again without it. While the reply has `next_offset`, read on with the same request plus `offset` set to it and the `run_id` of the first reply, so every page comes from the same run; a reply with `next_page` and no `next_offset` is read on with `page` instead, keeping that `run_id`. If a reply says the result is too large, start over from the first page with `page_size: 1`. A finding with `evidence_lists_cut` shows only the first items of those lists: never treat them as complete. If a page fails, say the audit is partial.
3. If there is no saved run, say so and offer to generate one. Only if the user agrees, call `run_diagnosis` with `action: "generate"`, the `client_id` and a new `operation_key`. It runs in the background: read again with `get_diagnosis` when it is done. Tell the user the period and the date of the run you are reading.
4. If the reply says the full report is locked, show what it returns and its next step, and do not promise changes.
5. Check the pixel and the events. Call `lookup_assets` with `kind: "conversion_audit"` and the `client_id`. Use the `meta` block of the reply (its `status`, `pixels` with last event and events received, and `campaigns` with the event each one optimizes for) and the `verdicts` whose `network` is `meta`. If the Meta status is `not_linked`, tell the user no Meta ad account is linked to this client and stop. If it is `partial` or `unavailable`, say which part could not be read, from `unavailable` and `unavailable_reasons`. If the reply has `truncated: true`, say which lists came cut (`truncated_parts`) and do not treat them as complete. A verdict `all_good` has no `network` and covers both networks. Show any `user_notices` of the reply to the user.
6. Keep only the findings whose `platform` is `meta`. Group them by area, keeping the X-ray's order (`rank`) inside each area:
   - Measurement: `tracking_gap`, plus the pixel and event verdicts from step 5.
   - Wasted spend: `spend_without_results`, `segment_waste`, `landing_drop`, `click_bait_ad`.
   - Creatives: `creative_fatigue`, `video_hook_weak`, `isolated_winning_ad`, `ad_delivery_concentration`, `ad_page_mismatch`.
   - Audiences and structure: `audience_overlap_risk`, `learning_fragmentation`, `audience_problem`, `warm_audience_saturation`, `segment_opportunity`, `lookalike_opportunity`.
   - Budget: `budget_concentration`, `winner_to_scale`, `cost_spread`, `goal_gap`.
   - Landing pages: `landing_page_broken`, `landing_page_friction`, `landing_conversion_gap`.
   - Anything else under "Other findings".
7. Judge each finding only by what the X-ray already computed: the numbers in its `evidence` (`metrics`, `params`), its `estimated_impact`, and the client's goal when there is one (`summary.goal` in the run, and `goal_status` in a finding's `params`). Do not add thresholds, benchmarks or a score of your own.
8. For the account picture, use the Meta part of the run's `summary.spendBreakdown.byPlatform` for the period's spend, on target, above target and no results. If the split is missing, say so; if `spendBreakdown` is named in `run.summary_sections_omitted`, say it could not be read in this reply, not that it is missing. The same holds for `goal` and `moneyAtRisk`. Report `estimated_impact` per finding as a 30-day estimate, with its direction (`save` or `gain`), currency and any additional results. Keep these estimates separate. If you show `summary.moneyAtRisk`, label it as the client's total across networks for the run period.
9. A finding with `recommendation_only: true` or with no `actions` is something the user does in Meta Ads Manager; say so and do not offer to apply it.
10. Show the audit (see "Answer format") and ask which findings to apply. Do not apply anything yet.

## Before you change anything

11. For each finding the user picked, call `get_diagnosis` with `kind: "action_preview"`, the `client_id`, `finding_id` and `action_index`. For a new ad version, the preview writes the text in `adVariant.proposed`, next to the current one in `adVariant.current`; if the user edits it, preview again with the edited text in `ad_variant`. Show the before and after that the preview returns, and say so if it is `blocked`.
12. Wait for a clear yes in the chat for that finding, given after the user saw its preview. A request made before the preview, even one that says to go ahead, is not that yes. Then call `act_on_diagnosis` with `action: "apply"`, the same `client_id`, `finding_id`, `action_index` and `ad_variant` you previewed, the `preview_hash` and a new `operation_key`. If the reply is `awaiting_confirmation`, show its summary and repeat the same call with `confirm: true` only after the user agrees.
13. Apply one finding at a time, in the order the user chose. Never apply a finding the user did not pick. If a step fails or is partial, say exactly which findings changed and which did not.

## Answer format

- One line with the client, the X-ray period and its date, the Meta spend in the period, and the client's goal (or that no goal is set, so findings are judged against the account's own history and similar ad sets).
- Measurement first, by name: each pixel, when it last sent an event, the events each campaign optimizes for, and every verdict. If an optimized event is silent, say the other numbers may be off.
- One short table per area: item (campaign, ad set or ad), what the data shows, money at stake, and what applying would do or "do it in Ads Manager".
- A closing line with the three Meta findings the X-ray ranks highest.
- What this audit does not cover: it does not run an audience overlap analysis between ad sets (overlap appears only when the X-ray flagged it), and the pixel check says whether events arrive and which event each campaign optimizes for; it does not grade the pixel setup itself. There is no single 0 to 100 score, on purpose. It covers what the X-ray found in its period, and campaigns left out of the run (`data_coverage`) are named.
- After applying: what changed, by name, and where to see it (the Account X-ray and the History in Agencify).

## Not connected yet

Tell the user this skill reads their ad accounts through Agencify, and that they need an Agencify account with a Meta ad account connected. Point them to https://www.agencifyapp.com/en/mcp?utm_source=github&utm_medium=skills&utm_content=audit-meta-ads and stop. Do not guess numbers.
