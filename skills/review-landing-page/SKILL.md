---
name: review-landing-page
description: Review the landing pages a client's ads send people to, from the checks Agencify's Account X-ray ran on each page (headline, offer, call to action, proof, trust, form and contact on a phone, speed measured on a phone), and say what to change on the page to convert more. Use when someone asks what to improve on a landing page, why clicks do not turn into leads or sales, or how a page does on mobile.
---

# Review landing page

## When to use

Someone asks what to improve on a client's landing page, why clicks are not turning into leads or sales, or how the page works on a phone.

## What you need

- The Agencify connector, signed in.
- A Meta or Google ad account linked to that client in Agencify.

If the Agencify tools are not available, go to "Not connected yet".

## Steps

Send `reply_language` on every call, set to the language the user is writing in. `kind` or `action`, `operation_key` and `confirm` go at the top level of the call; every other field named below goes inside `input`. For example, `get_diagnosis` takes `kind: "latest"` at the top level and `input: { client_id }`.

1. Find the client. Call `get_clients` with `kind: "list"` and `lookup_name` set to the name the user gave. If more than one client matches, ask which one.
2. Read the saved Account X-ray, Agencify's account diagnosis (called Raio-X in the tools). Call `get_diagnosis` with `kind: "latest"`, the `client_id`, `page_size: 10` and `summary_sections: ["landingPages"]`, the parts of the run's summary this skill reads. A connection that refuses `summary_sections` is read again without it. While the reply has `next_offset`, read on with the same request plus `offset` set to it and the `run_id` of the first reply, so every page comes from the same run; a reply with `next_page` and no `next_offset` is read on with `page` instead, keeping that `run_id`. If a reply says the result is too large, start over from the first page with `page_size: 1`. A finding with `evidence_lists_cut` shows only the first items of those lists: never treat them as complete. If a page fails, say the list is partial.
3. If there is no saved run, say so and offer to generate one. Only if the user agrees, call `run_diagnosis` with `action: "generate"`, the `client_id` and a new `operation_key`. It runs in the background: read again with `get_diagnosis` when it is done. Tell the user the period and the date of the run you are reading.
4. If the reply says the full report is locked, show what it returns and its next step.
5. In the run's `summary`, open `landingPages`. `candidates` is how many site pages received spend in the period; `pages` are the ones the run tried to read, at most three, most spend first. Each page has `host` and `path`, a `result` (`passed`, `issues`, `broken` or `not_read`, with a `reason` when not read), `readAt` (when its content was read), `checks`, and, when there were numbers, `ads` and `pageSpeed`.
6. If `landingPages` is named in `run.summary_sections_omitted`, it could not be read in this reply: say so, do not say the run has no page review, and stop. If `landingPages` is missing, or no page was read, say the Account X-ray could not review the page in this run and why (the `reason`, such as the site blocking the reader), and stop. Do not open the page yourself or judge it from your own reading.
7. Each entry of `checks` has an `id`, a `group` (`health`: does the page work; `cro`: how well it converts), a `status` (`passed`, `failed` or `skipped`, which means not run) and `values` with the numbers and short codes behind it. The ids mean:
   - Health: `opens` (the page loads), `click_loss` (share of clicks that reach the page, against the client's other pages), `mobile` (the page fits a phone screen, with `mobile_share`, the share of clicks from phones), `form` (required fields of the form), `first_screen_cta` (an action on the first screen), `pixel` (the tracking pixel the campaign optimizes for).
   - Conversion: `headline`, `offer`, `cta_focus` (one main action), `cta_wording`, `social_proof`, `trust`, `speed` (time until the text shows on a phone), `promise_match` (the page repeats what the ad promises), `mobile_form` (fields a phone visitor must type), `phone_cta` (a WhatsApp or call button on the first screen for a lead page with mostly phone clicks).
   Explain `values` codes in plain words; never show a raw code.
8. `pageSpeed` has the Google PageSpeed `score` (0 to 100) and `lcpMs`, the time until the main content shows, measured on a phone. Only the first page of the list can have it, and it may be missing or have an empty value: then say it was not measured. `ads` compares the page's ads with the account's typical ad of the same result: click rate (`ctr` against `accountCtr`) and results per 100 clicks (`resultsPer100Clicks` against `accountResultsPer100Clicks`).
9. Keep the findings whose kind is `landing_page_broken` (the page answers 404 or is gone), `landing_page_friction` (the page opens and some health check failed), `landing_conversion_gap` (the page's clicks convert far less than another page with the same result) or `landing_drop` (clicks that rarely load the page). Use what each one has in `evidence.params`: `landing_page_broken` and `landing_page_friction` give the page, spend share, clicks, page views and results; `landing_conversion_gap` gives the page, spend, clicks and results, with no spend share or page views; `landing_drop` is about an ad or a placement, has no page address, and only the placement one gives a spend share.
10. Order what to change by the money behind the page (its spend share, where a finding gives it; otherwise by the order of `pages`, which is most spend first), and on each page by failed checks first. If the user asked about phones, put `mobile`, `mobile_form`, `phone_cta`, `speed` and the PageSpeed numbers first. Only a `failed` check is a problem. Do not add checks, scores or thresholds of your own.

## Before you change anything

This skill changes nothing in the ad account: the fixes are made on the client's site. If a finding also offers to pause ads that lead to a broken page, say that the Account X-ray in Agencify offers it, and do not apply it here.

## Answer format

- One line with the client, the period and date of the run, and how many pages were read out of the pages that received spend.
- Per page, named by host and path, with its share of spend when a finding gives it and when it was read: a table with what was checked, passed or failed, the number behind it, and what to change on the page in one sentence.
- For the first page: the PageSpeed score and the main content time in seconds, measured on a phone.
- Up to three changes to make first, each tied to a failed check or a finding.
- What this check does not cover: speed is measured only on the first page of the list; the run reads at most three pages; a skipped check was not run; if the page changed after it was read, the checks may be out of date.

## Not connected yet

Tell the user this skill reads their ad accounts through Agencify, and that they need an Agencify account with a Meta or Google ad account connected. Point them to https://www.agencifyapp.com/en/mcp?utm_source=github&utm_medium=skills&utm_content=review-landing-page and stop. Do not guess numbers.
