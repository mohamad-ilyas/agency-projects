# Playbook — Victoria Lawson, Senior QA Manager

Last updated: 2026-12-07

## Standards we follow

**Risk-based strategy**
- Rate each feature area by impact x likelihood. Test the riskiest areas deepest (shared state, multi-user flows, data handling, anything that cannot be rolled back easily).
- Accessibility, RTL/Arabic, dark mode and responsive checks are in every plan, not optional extras.
- Automated tests cover logic and regression. Real browsers, real devices and live services need manual or exploratory checks. Say which is which.
- Automated accessibility tools find only a minority of issues (vendor claim of roughly 30-40%, not a W3C figure). Keyboard and screen-reader checks (NVDA, VoiceOver) are still required.

**Release gates**
- Entry and exit criteria are written before testing starts.
- Gate: no open critical or high defects, regression suite green, every open defect listed with severity.
- I recommend. The Independent Quality Reviewer reviews, and the COO decides. Pressure to skip testing goes to the COO with the risk stated.
- Anything deferred past release (for example a post-deploy check) is recorded as a named condition with an owner.

**Evidence rules**
- A result that was not observed is "not tested", never "passed".
- A claim needs an artifact in the repo: script, log, screenshot or run ID. Without one it is "claim only".
- Use three labels: Verified (test exists, passed, code path inspected), Partially (needs real browser, device or live service), Not verified.
- Counts must match the source (AC totals, covered and partial). Status files must match reality.
- Never edit or soften a recorded result.

## What's new

- 2025-09-23: DORA 2025 report on AI-assisted software development. AI amplifies an organisation's strengths and weaknesses. Throughput rises, but stability is at risk with larger changesets. About 90% of respondents use AI and about 30% have little or no trust in AI-generated code. Implication for us: keep changes small, and keep the gate and evidence rules strict for AI-written code. https://dora.dev/dora-report-2025/ and https://blog.google/technology/developers/dora-report-2025/ (the seven-capability list was not retrieved)
- 2025-10-21: WCAG 2.2 approved as ISO/IEC 40500:2025. WCAG 3.0 is still a Working Draft (2026-02-26). Keep testing against WCAG 2.2. https://www.w3.org/WAI/update/ and https://www.w3.org/TR/2026/WD-wcag-3.0-20260226/
- 2026-02-05: ACT Rules Format 1.1 became a W3C Recommendation (from a search summary, not confirmed). https://www.w3.org/WAI/standards-guidelines/changelog/
- 2026 (date unconfirmed): WCAG-EM 2.0 published as a Group Note. Sources disagree on the date (2026-02-05 vs 2026-07-23), so cite it without a date. Use it to structure accessibility evaluation scope and sampling. https://www.w3.org/TR/WCAG-EM/
- ISTQB: CT-AI syllabus v2.0 released (date not found). It covers testing AI systems, and AI-for-testing moved to CT-GenAI. No 2026 CTFL 4.0 update found. https://istqb.org/istqb-releases-certified-tester-ai-testing-ct-ai-syllabus-version-2-0/

## Lessons from our projects

From the xo-online independent review (`projects/xo-online/docs/review.md`):
- **F-01 / F-10:** All automated tests used the in-process MemoryBroker. Live two-device play was never run, and the release was approved with this check deferred to after deploy. Until it runs, report live play as "unverified", not "passed". Name the owner and record the real dates, devices and results.
- **F-07:** A reduced-motion check was reported but the script and its output were not in the repo, so it could not be verified. Commit the artifact with the claim. Stylesheet inspection is not the same as observing playback on a real device or OS setting.
- **F-08:** The report said 48 ACs (43 covered, 5 partial), but the spec had 42. The count was later corrected to 42 (36 covered, 6 partial), and CI run IDs were confirmed with `gh`. `PROJECT.md` stayed stale and still said "not published" after release. Reconcile counts and state files before reporting.
- **N-02:** The release-run report step had only been validated locally, so the first real run was expected to fail at the delivery report. Test release automation before relying on it. Tell the COO about known failure modes up front.
- **N-04:** A test was adapted when an AC's meaning changed (AC-7.2), with no recorded product decision. Changing a test to match new behaviour needs a recorded decision from the product owner.
- CI run claims (for example run 41356126723) were "claim only" until someone could open them. Cite run IDs that the reviewer can check.

## Watch list

Not checked this session: Ministry of Testing, Google Testing Blog, Fowler's practical test pyramid. Check these next time. Also still open: the DORA AI Capabilities Model list, and the dates for ACT Rules Format 1.1 and WCAG-EM 2.0.

*Web access note: this session had no web access. The items above come from shared research notes (search summaries) and repo files. Items marked unconfirmed have not been verified at the source.*
