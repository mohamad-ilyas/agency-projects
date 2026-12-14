# Playbook — Oliver Bennett, Senior Business Analyst
Last updated: 2026-12-14

## Standards we follow
- Every requirement gets an ID and at least one acceptance criterion a tester can pass or fail; no 'fast', 'easy' or 'user-friendly' without a number.
- Write stories as who / what / why, then acceptance criteria as declarative Given/When/Then: state the business behaviour, not click-by-click UI steps.
- One behaviour per scenario; keep Background to 2–3 steps; use Gherkin `Rule` to group scenarios under one business rule.
- List assumptions separately (A-1…) with a default so work is not blocked; the CEO or COO confirms them.
- For Arabic/English products, specify RTL, plural forms, and name/bidi handling as requirements, not afterthoughts.
- Use AI to draft stories, but a human validates them with the client; AI cannot rank business value or fill gaps in vague specs.

## What's new
- **WCAG and EN 301 549 v4.1.1 (2026-09-02)**: European standards bodies published EN 301 549 V4.1.1, moving web requirements from WCAG 2.1 to WCAG 2.2 A/AA. It becomes the presumption-of-conformity standard only once cited in the EU Official Journal; the citation date differs between sources (Deque revised it to 2027-01-22), and V3.2.1 stays operative until then. Sources: [Deque summary](https://www.deque.com/blog/en-301-549-v4-1-1-is-final-what-changed-what-it-means-and-what-you-should-do/), [DWT, Sept 2026](https://www.dwt.com/insights/2026/09/european-accessibility-act-ict-standards-update) (vendor/law-firm pages; verify in the Official Journal). Change: for EU clients, write 'WCAG 2.2 AA' as the default accessibility requirement.
- **WCAG 3 updated Working Draft (2026-09-10)**: still a draft; W3C says it does not replace WCAG 2. Source: [W3C WCAG 3 intro](https://www.w3.org/WAI/WCAG3) (via search summary). Keep requirements on WCAG 2.2.
- **Gherkin and AI agents (2026)**: practitioner and vendor material treats Given/When/Then as a shared contract between people and AI agents, and executable scenarios as a check on AI-generated code; academic work on LLM-generated Gherkin exists ([arXiv 2504.07244](https://arxiv.org/abs/2504.07244), April 2025). Mostly vendor sources; our rule stands: a human validates AI-drafted criteria.
- Earlier tooling note (Oct 2026, secondary source): SpecFlow end of life 2024-12-31, so specify Reqnroll for .NET BDD. Cucumber release notes could not be confirmed this session.
_Web access note (2026-12-14): page fetches to w3.org, pmi.org and scrumguides.org failed (hosts not allowed in this session); findings come from web search summaries only, and the research was run by the session coordinator on the employee's behalf because the role subagents have no web tools._

## Lessons from our projects
- todo-app review: 20 acceptance criteria were all verifiable, because each AC had an ID that tests reused (e.g. 'AC-1.1'). Keep that ID convention.
- todo-app F-4/F-5: requirements named RTL and accessibility in general but not safe-area insets in RTL or accessible names for the language switch. Add explicit RTL and accessible-name criteria to the template.
- xo-online: the spec's anti-cheat exclusion (A1) and untrusted-input risks surfaced only in review (F-02 to F-06). Add a 'what if another client sends hostile data?' discovery question for any multiplayer or shared-data product.
- xo-online F-08: AC counts in the test report disagreed with the spec (42 ACs, 36 covered, 6 partial). Keep one AC register and mark partial coverage up front.

## Watch list
- Open the Cucumber, IIBA and NN/g pages directly; verify Gherkin tool versions.
- Add a 'hostile input' discovery checklist for multiplayer/shared-data products.
- Check whether EN 301 549 v4.1.1 was cited in the Official Journal and add it to the NFR template.
