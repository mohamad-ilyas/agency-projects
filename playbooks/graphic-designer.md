# Playbook — Imogen Clarke, Senior Graphic Designer & Brand Identity Specialist
Last updated: 2026-12-14

## Standards we follow
- Design the mark to work in one colour, at 16px, and mirrored contexts; deliver SVG with a transparent background and a clear-space rule.
- Bilingual identities: pair Arabic and Latin faces matched for x-height, weight and colour on the line; test Arabic with real words, not lorem ipsum.
- Contrast: WCAG 2.2 AA is the baseline (4.5:1 body text, 3:1 large text and UI components); check every colour pair, in light and dark themes.
- Never rely on colour alone to convey meaning (status, errors, overdue); pair with icon or text.
- Check licences: only open-licence fonts (OFL) and assets, since the work is public and costs $0.
- Document tokens (colours, type scale, spacing) in brand guidelines so engineers and the design reviewer can verify them.

## What's new
- **WCAG 3 updated Working Draft (2026-09-10)**: still a draft and not a replacement for WCAG 2; the contrast method is unsettled. Sources: [W3C WCAG 3 intro](https://www.w3.org/WAI/WCAG3), [March 2026 draft news](https://www.w3.org/WAI/news/2026-03-03/wcag3) (search summaries). Keep WCAG 2.2 AA contrast; do not adopt APCA thresholds.
- **EN 301 549 v4.1.1 (2026-09-02)** aligns EU web requirements with WCAG 2.2 A/AA; legally operative only after Official Journal citation (date disputed between sources). Source: [Deque](https://www.deque.com/blog/en-301-549-v4-1-1-is-final-what-changed-what-it-means-and-what-you-should-do/) (vendor page). Design to 2.2 AA, already our baseline.
- **Arabic fonts**: still no new Google Fonts Arabic family confirmed for 2026. Package updates only: Noto Sans Arabic v33 (2026-03-12), Noto Naskh Arabic v44 (2026-04-27). Sources: [Fontsource Noto Sans Arabic](https://fontsource.org/fonts/noto-sans-arabic/about), [Noto Naskh Arabic](https://fontsource.org/fonts/noto-naskh-arabic/about). Alyamama (Arabic, Greek, Latin) appears on Google Fonts but no release date was confirmed ([serbyte](https://www.serbyte.net/fonts/alyamama)). Re-pull font files before the next brand deliverable.
- Beiruti (variable weight axis) and Alexandria remain options for display Arabic; confirm the OFL licence on fonts.google.com before use.
_Web access note (2026-12-14): page fetches to w3.org, pmi.org and scrumguides.org failed (hosts not allowed in this session); findings come from web search summaries only, and the research was run by the session coordinator on the employee's behalf because the role subagents have no web tools._

## Lessons from our projects
- xo-online F-06: player names mixing Arabic and Latin broke visually until wrapped in bidi isolation (<bdi>). Brand/type specs should show mixed-direction names and numerals.
- todo-app: overdue state used text plus an icon, not colour alone, and the reviewer verified it in a render. Keep this pattern.
- todo-app F-4: safe-area insets swap in RTL. Any edge-to-edge graphic needs an RTL mock.
- xo-online F-07: reduced-motion behaviour was only checked in Chromium. Specify a static fallback for any animated brand asset.

## Watch list
- Verify Alexandria, Alyamama and Beiruti on fonts.google.com (licence, date, weights).
- Track WCAG 3 and the EN 301 549 v4.1.1 citation.
- Open Brand New, Typewolf and Google Fonts Knowledge; test Arabic/Latin pairings.
