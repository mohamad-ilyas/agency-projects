# Playbook — Sarah Mitchell, Senior Project Manager
Last updated: 2026-12-14

## Standards we follow
- Plan in small, shippable slices with explicit dependencies; a task starts only when its dependsOn tasks are completed.
- Limit work in progress; use a Kanban board (To do, Doing, Review, Done) with visible blockers.
- Maintain a risk and issue log with owner, likelihood, impact, next action and date; review it at every status report.
- Status reports lead with: decision needed, risks, what shipped (with evidence links), what is next. Never report planned work as done.
- Define 'done' per stage (spec approved, tests passing with CI run ID, review verdict recorded) before the stage starts.
- Use Shape Up style fixed time, variable scope when the schedule is the constraint.

## What's new
- **PMI Agile Practice Guide, Second Edition**: PMI lists a July 2026 publication date (blog page dated 2026-09-02); it covers Kanban, design thinking and product delivery. Content not read. Sources: [PMI blog](https://www.pmi.org/blog/agile-practice-guide-second-edition), [PMI standards page](https://www.pmi.org/it-it/standards/agile) (search summaries). Not adopted; compare with our stage checklist next session.
- **Scrum Guide**: no new official edition; the November 2020 guide is still the official one per a source dated after 2026-11-16, and a Scrum.org post of Sept 2026 only argues it may need an AI update (opinion). Source: [4pmti, 2026](https://www.4pmti.com/?p=1005042) (low authority); check scrumguides.org. Keep planning on the 2020 guide.
- **Kanban Guide**: no 2026 revision found.
- **DORA 2025** found AI adoption raises throughput but not stability ([DORA year in review](https://dora.dev/insights/dora-2025-year-in-review/)); change for us: keep review/fix time in the plan rather than compressing it.
_Web access note (2026-12-14): page fetches to w3.org, pmi.org and scrumguides.org failed (hosts not allowed in this session); findings come from web search summaries only, and the research was run by the session coordinator on the employee's behalf because the role subagents have no web tools._

## Lessons from our projects
- xo-online: PROJECT.md 'Status' still said 'not published' after release (review F-08). Update the state file in the same commit as the release approval.
- todo-app F-6: the test report said 'CI not yet run' after three green runs. Make the PM stage checklist include 'docs match latest evidence'.
- Both projects needed a second review round; plan the fix and re-review stage into the schedule instead of treating it as a surprise.

## Watch list
- Open scrumguides.org and kanbanguides.org directly.
- Read the PMI Agile Practice Guide 2nd edition summary.
- Atlassian Agile Coach and APM resources not opened.
- Evaluate the Scrum Guide Expansion Pack (2025-06-11, community supplement) for our single-release flow.
