# Agencify Ads skills

Skills for Google Ads and Meta Ads work that your AI assistant runs on your real accounts: find spend that brought no results, audit an account, check budget pacing, review a landing page. Each skill reads the data through Agencify, shows you what it would change and waits for your yes before changing anything.

[Português](README.pt-BR.md) · [Español](README.es.md)

## What you need

- An Agencify account with a Meta Ads or Google Ads account connected. [Create your account and connect your AI](https://www.agencifyapp.com/en/mcp?utm_source=github&utm_medium=skills&utm_content=readme). You can start on the free trial.
- Claude, Codex or ChatGPT.

The skills are written in English. Your assistant answers in the language you write in.

## Get started

Already connected Agencify to your assistant? You can ask in your own words right away. Installing the skills below adds Agencify's step by step for each job.

### Claude Code

Run these two commands inside Claude Code:

    /plugin marketplace add AgencifyApp/ads-skills
    /plugin install agencify-ads@agencifyapp

The plugin adds the skills and the Agencify connection. Run `/mcp`, choose `agencify` and sign in with your Agencify account.

### Claude (web and desktop)

1. Connect Agencify: in Claude, add a custom connector with the address `https://www.agencifyapp.com/api/mcp` and sign in with your Agencify account.
2. Add a skill: download its folder from `skills/`, compress it as a ZIP and upload it in Customize > Skills > Create skill > Upload a skill. Skills need code execution turned on.

### Codex

Run in your terminal:

    codex plugin marketplace add AgencifyApp/ads-skills
    codex plugin add agencify-ads@agencifyapp

The plugin adds the skills and the Agencify connection. Run `codex mcp login agencify` and sign in with your Agencify account.

### ChatGPT

We checked this path on a Pro account, in ChatGPT on the web, in December 2026. We have not checked the Free and Plus plans or the desktop app yet, and option names may change.

1. Connect Agencify: in Plugins, add a custom MCP server. Give it a name, paste `https://www.agencifyapp.com/api/mcp` as the server URL, choose OAuth and tick the confirmation box. On the Agencify authorization screen, choose the company and the access level.
2. Install the skill you want to use: in the skills tab in Plugins, create it in the editor and paste the text of its `SKILL.md`. There is also an option to upload from your computer, which we have not tested yet.
3. Ask in your own words. ChatGPT follows the installed skill and reads the data through Agencify.

## Skills

12 skills in this version.

| Skill | What it does |
|---|---|
| `audit-google-ads` | Audit a client's Google Ads account from Agencify's Account X-ray and a live check of conversion tracking, grouped by area with the money at stake, then apply the fixes the user picks, one by one, after a preview and a yes. |
| `audit-meta-ads` | Audit a client's Meta Ads account (Facebook and Instagram) from Agencify's Account X-ray and a live check of the pixel and the events each campaign optimizes for, grouped by area with the money at stake, then apply the fixes the user picks, one by one, after a preview and a yes. |
| `check-ad-to-page-match` | Check whether a client's landing pages deliver what their Google Ads and Meta Ads promise, page by page, from what Agencify's Account X-ray read on each page, and, after the user approves, add a new ad version written to match the page. |
| `check-creative-fatigue` | Find the Meta ads of a client that are wearing out, by how much each one got worse against its own best weeks and against the other ads, and, after the user approves, pause the ones that have other active ads to take over. |
| `compare-devices` | Compare a client's cost per result on mobile and desktop in Google Ads and Meta Ads, against the client's own goal, and, when Agencify found a device wasting money on Meta and the user approves, exclude that device. |
| `explain-quality-score` | Explain why a client's Google Ads keywords have a low Quality Score, keyword by keyword, from the three parts Google rates (expected click rate, ad relevance and landing page experience) as read by Agencify's Account X-ray, and, after the user approves, add a new search ad written for those keywords. |
| `find-wasted-spend` | Find ad spend that brought no results in a client's Google Ads and Meta Ads accounts (search terms, keywords, ads) and, after the user approves, add the negative keywords or pause the items. |
| `mine-search-terms` | Find the Google Ads searches that already brought results, plus related ideas, that are worth turning into keywords for a client, and, after the user approves, add them to the ad group. |
| `review-landing-page` | Review the landing pages a client's ads send people to, from the checks Agencify's Account X-ray ran on each page (headline, offer, call to action, proof, trust, form and contact on a phone, speed measured on a phone), and say what to change on the page to convert more. |
| `spot-anomalies` | Check every client's Google Ads and Meta Ads accounts for today's jumps in spend or cost per result, drops in results, and unusual impressions or clicks, as found by Agencify's account watch against each account's own recent days, without changing any campaign. |
| `summarize-the-week` | Summarize last week across every client's Google Ads and Meta Ads accounts, with spend, results and cost against the week before and against each client's own goal, plus the open Account X-ray cards with the most money at stake, and, if the user wants and approves, schedule the report per client. |
| `track-budget-pacing` | Project where a client's Google Ads and Meta Ads spend will close the month at today's pace, compare it with the monthly cap the user gives, work out the daily budget needed to land on it, and, after the user approves, set the new daily budget of each campaign. |

Ask in your own words, for example "Where am I spending without results on the Aurora Store account?". The assistant picks the skill.

## What a skill can change

- A skill shows the list of what it would change, with the before and after, and waits for your yes in the chat.
- It changes only the items you picked. If a step fails, it says which items changed and which did not.
- Every change shows up in the History in Agencify.
- Agencify reads and changes only the ad accounts you connected, with the access you chose when connecting: read only or read and change.

## Privacy and support

- Privacy policy: [agencifyapp.com](https://www.agencifyapp.com/legal-privacy_policy?utm_source=github&utm_medium=skills&utm_content=readme)
- Help with the connection: [How to connect your AI assistant to Agencify](https://www.agencifyapp.com/en/help/articles/agencify-mcp-technical-guide?utm_source=github&utm_medium=skills&utm_content=readme)
- A problem with a skill: [open an issue](https://github.com/AgencifyApp/ads-skills/issues)

## License

MIT. See [LICENSE](LICENSE).
