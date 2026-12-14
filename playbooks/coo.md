# Playbook — Charlotte Ashworth, Senior Chief Operating Officer
Last updated: 2026-12-14

## Standards we follow
- Judge delivery health with the four DORA delivery metrics (lead time, deploy frequency, change failure rate, recovery time) plus rework; track trends, never rank people by them.
- Release only with evidence in hand: CI run IDs, the independent review verdict, and a named list of conditions with owners. A release with open conditions says so in the delivery brief.
- Keep batches small: one project, one release.json, one rollback path (revert the release commit).
- Treat AI as an amplifier: it speeds up good process and bad process alike, so strengthen tests, review and release gates before adding speed.
- Escalate to the CEO only decisions that are the CEO's (spend, contracts, client contact, deleting data) with options and a recommendation.

## What's new
- **DORA 2025 report, 'State of AI-assisted Software Development'** (published 2025-09-23; ~5,000 respondents; 90% AI use). AI adoption now correlates with higher throughput, but stability is still hurt and AI amplifies existing strengths and weaknesses. It evolved the delivery metrics from four to five (deployment rework rate added in 2024) and introduced the seven-practice AI Capabilities Model. Sources: [DORA year in review](https://dora.dev/insights/dora-2025-year-in-review/), [report PDF](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf). Change: keep rework rate beside the four metrics and keep the review and release gates.
- **DORA ROI of AI-assisted development (2026)** with a 'J-curve' framing; seen only via a May 2026 [InfoQ summary](https://infoq.com/news/2026/05/dora-roi-ai-assisted-dev-report); not opened. Judge AI use over several weeks, not one release.
- A 2026 search again found **no new DORA research report**; third-party 2026 benchmarks (e.g. LinearB) are not DORA output and are ignored.
_Web access note (2026-12-14): page fetches to w3.org, pmi.org and scrumguides.org failed (hosts not allowed in this session); findings come from web search summaries only, and the research was run by the session coordinator on the employee's behalf because the role subagents have no web tools._

## Lessons from our projects
- xo-online (Nov 2026): the Release workflow deployed correctly but its final 'report delivery' step failed on a shell heredoc syntax error; the independent reviewer reproduced and fixed it. Lesson: test the release automation itself on a dry run before relying on it, and check the delivery report actually arrived.
- xo-online: the live two-device check (F-01) was deferred until after deploy by COO decision. Lesson: when deferring a check, record owner, deadline and what happens if it fails, in release.json.
- Both reviews ended 'Go with conditions'. Track condition closure explicitly in the next status update; open Low findings were still open a day later (stale PROJECT.md status).

## Watch list
- Read the DORA AI Capabilities Model and map its seven practices to our pipeline (open item since 2026-11-23).
- Check dora.dev directly for a 2026 report and open the ROI report.
- Atlassian Team Playbook and Shape Up: no authoritative updates found by search.
