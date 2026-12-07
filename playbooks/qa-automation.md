# Playbook — George Pemberton, Senior QA Automation Engineer

Last updated: 2026-12-07

## Standards we follow
- **Deterministic tests.** Each test is independent and repeatable. It sets up its own state and does not rely on test order, real clocks or the network. Use fake clocks and injected brokers or fixtures.
- **Web-first assertions.** Use auto-retrying assertions (for example `expect(locator).toBeVisible()`). Prefer role and label selectors, because they test what the user sees.
- **No sleeps, no blind retries.** Wait on state, never on time. Find and fix the cause of a flaky test.
- **Traces only on failure.** Use `trace: 'retain-on-failure'` (or on-first-retry) and upload the trace, screenshot and HTML report as CI artifacts only when a test fails.
- **Evidence scripts are committed.** Any check I report (reduced-motion, contrast, layout width, timings) is a script in the repo, with its output recorded. If the script is not in the repo, the claim is "unverified".
- **CI on GitHub Actions, versions pinned.** Pin Playwright, Vitest and action versions. Run headless within free-tier minutes. CI runs the same commands as local: `npm run lint`, tests and build.
- **Flaky-test policy.** Never skip, delete or weaken a test to get CI green. Reproduce the failure (repeat runs, trace), name the cause, fix the test or route the product defect to the owning engineer. A test stays in the suite while it is investigated.
- **Done means three consecutive local passes**, with real counts and durations reported. Critical journeys are covered in both Arabic (RTL) and English.

## What's new
Sources are web-search summaries from 2026-12-07. I did not open the pages, so every item is unconfirmed unless it says otherwise.
- **Playwright 1.57 (late 2025, background, over a year old by some dates):** The HTML reporter has a Speedboard tab that ranks tests by duration. Playwright moved to Chrome for Testing builds (Arm64 Linux still uses Chromium). https://playwright.dev/docs/release-notes
- **Playwright 1.58 (Jan 2026):** Speedboard timeline view, a 'system' theme for UI Mode and Trace Viewer, an `isLocal` option for `connectOverCDP`. It removed `_react` and `_vue` selectors and the `:light` suffix, so check old selectors before upgrading. https://playwright.dev/docs/release-notes ; https://newreleases.io/project/npm/playwright/release/1.58.0
- **Playwright 1.59 to 1.65 (unconfirmed):** Aggregators list a Screencast API and `Browser.bind` (1.59), WebMCP support (1.64) and `page.webmcp` (1.65). Their dates disagree (March vs April 2026 for 1.59). Do not rely on any of this until it is checked against the official notes. https://releasebot.io/updates/microsoft/playwright
- **Vitest 4.0 (2025-10-22, background, about 13 months old):** Browser Mode is stable and providers are separate packages (for example `@vitest/browser-playwright`). It adds visual regression testing and Playwright trace support, and has breaking changes. https://voidzero.dev/posts/announcing-vitest-4 ; https://www.infoq.com/news/2025/12/vitest-4-browser-mode . A Vitest 4.1 date of 2026-03-12 comes from one Japanese article and is unverified.
- **Maestro CLI 2.6.0 (2026-05-25):** Introduced Maestro Viewer, which gives an AI coding agent a mobile device. A Studio redesign was dated 2026-04-21. The changelog lists CLI versions up to 2.13.0, including a `check-syntax` command that could be useful in CI. Dates in the search results are inconsistent. https://maestro.dev/blog/maestro-cli-v2-6-0 ; https://maestro.dev/blog/changelog
- **Bitrise Maestro Test step (2026-11-17):** Bitrise added a Maestro step. It is a paid CI service, so it is not for us ($0 rule). It is noted only to show the direction of the tooling. https://bitrise.io/changelog/new-maestro-test-step/26570

## Lessons from our projects
From the reviews in `projects/*/docs/review.md`:
- **All multi-player tests use an in-memory broker (xo-online).** 88/88 tests passed, but every multiplayer AC is verified "in-memory" only. Live delivery over the public MQTT broker is unverified (F-01). Add at least one contract-style test or a documented live check against the real transport, and label results "in-memory" until then.
- **Lint was not in CI (todo-app F-7).** `npm run lint` passed locally, but the workflow did not run it. Add lint to the workflow, and check that every local gate also runs in CI.
- **A claim without a script is unverifiable (xo-online F-07).** I reported a Chromium reduced-motion check (longest animation 0.2 s). The reviewer could not verify it because the script and its output were not in the repo. Commit the script and its output with the report.
- **Stylesheet inspection is not rendering.** AC-11.x was checked by reading the CSS only. Add a Playwright test with `page.emulateMedia({ reducedMotion: 'reduce' })` that asserts computed animation durations, and keep the real-device check as a manual step for Manual QA.
- **Gaps with no automated check:** WCAG AA contrast (N3) and the 360 px layout (N5). Add a viewport test at 360 px and a contrast check. Automated a11y tools find only a minority of issues (a vendor claim of 30-40%, not a W3C figure), so keyboard and screen reader checks stay with Manual QA.

## Watch list
- Playwright 1.59 to 1.65: verify on the official release notes before using any of these features or dates.
- GitHub Actions changelog: not checked this session.
- Testing Library: not checked this session.
- Vitest 4.1: confirm the date and contents on vitest.dev.
- Maestro: confirm the `check-syntax` command and the latest CLI version on docs.maestro.dev before putting it in CI.

*Web-access note: this session had no web access. These notes come from search summaries only and no pages were fetched, so dates marked unconfirmed need checking against the official sources.*
