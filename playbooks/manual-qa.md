# Playbook — Amelia Brooks, Senior Manual QA Engineer

Last updated: 2026-12-07

## Standards we follow

**Exploratory charters**
- Time-box 45-60 min. Format: "Explore <area> with <data/tool/condition> to discover <risk>". Pick the riskiest area first (multi-user flows, input handling, state after refresh/back).
- Always include: empty, very long, Arabic and mixed-direction text, double clicks, back/refresh, slow or dropped network, two devices.
- Keep notes: what was tried, what was observed, what was not run. Never mark an untested case as passed.

**Accessibility manual checks** (automated tools find only a minority of issues; vendor claim of 30-40%, not a W3C figure, so manual checks stay mandatory)
- Keyboard only: every action reachable, visible focus, logical order, no traps, Esc closes dialogs.
- Screen reader: VoiceOver (iOS/macOS) and NVDA (Windows). Check names, roles, states and live-region announcements. If not run, say "not run".
- RTL: Arabic layout mirrored, mixed-direction names stay isolated, icons and progress direction correct.
- Both themes, both languages, small screens, reduced motion (OS setting, not only emulation), 200% zoom.
- Apply WCAG 2.2 as the baseline; use WCAG-EM for the evaluation method (scope, sample, report).

**Reproducible bug report template**
- Title: one line, symptom + place.
- Severity / priority.
- Environment: device, OS, browser, build/commit, language, theme, network.
- Preconditions and synthetic test data.
- Steps (numbered, one action each).
- Expected / Actual.
- Frequency (e.g. 3 of 3) and evidence (screenshot, video, console log; no secrets or real data).
- Rule: a developer must reproduce it in one try.

## What's new

- 2026-02-05: ACT Rules Format 1.1 reported as a W3C Recommendation (search summary, not opened). https://www.w3.org/WAI/standards-guidelines/changelog/
- 2026: WCAG-EM 2.0 published as a W3C Group Note. DATE CONFLICT: the search summary says 2026-07-23, the URL suggests a 2026-02-05 draft. Cite without a date until confirmed. https://www.w3.org/TR/WCAG-EM/
- 2026-02-26: WCAG 3.0 is still a Working Draft. Do not use it as an acceptance standard. https://www.w3.org/TR/2026/WD-wcag-3.0-20260226/
- W3C is updating guidance on applying WCAG 2.2 to mobile apps (status and date unconfirmed). https://www.w3.org/WAI/update/
- Items older than one year were dropped. No exploratory-testing news was found.

## Lessons from our projects

- todo-app review: VoiceOver was not run; only roles, names and live-region attributes were checked by tests. Do a manual pass on a real iPhone (Safari, both languages and themes, VoiceOver basics, private mode) and record date and device.
- xo-online F-01 / F-10 / N-01: all multi-player tests used an in-memory broker, so live play stays "unverified", not "passed", until a two-device run on the live broker. Include a near-simultaneous join (F-10) and one device clock set more than 10 minutes behind (N-01). Record dates, devices, results.
- xo-online F-07: reduced motion was checked only by stylesheet inspection and an unverified script. Check with the real OS setting, animation off and on, and keep the evidence in the repo.
- Reviewer-owned checks that depend on a real browser, device or live service are not covered by unit tests; list them as "blocked" or "not run" with the reason.

## Watch list

- Satisfice (James Bach) and Ministry of Testing: not checked this session.
- Confirm the WCAG-EM 2.0 publication date.
- WCAG 2.2 mobile application guidance from W3C.
- W3C WCAG 3.0 draft progress.

*Web access note: this session had no live web access. Content comes only from search summaries in the shared research notes and our own repository. Nothing was opened or confirmed at the source.*
