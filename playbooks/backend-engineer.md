# Playbook — William Davies, Senior Backend & API Engineer

Last updated: 2026-12-07

## Standards we follow
- Contract first: agree schema and API shape (OpenAPI, error format) with consumers before implementing. Ref: https://spec.openapis.org/
- Never trust the client: validate every payload at the boundary (shape, ranges, length, enums, consistency); authorise on the server or with Row Level Security. Ref: https://owasp.org/API-Security/ (latest edition we found is 2023; no newer one confirmed).
- RLS on every table in an exposed schema, with explicit per-role policies. Never disable RLS to make something work.
- Keys: publishable key in the client only; secret/service-role keys never in the client, repository, logs or CI output.
- Personal and client data: least privilege, never logged. Real client data and production changes need COO approval.
- Index the main query paths; write migration plus rollback notes; keep API docs in step with the implementation.
- Config in the environment, stateless processes, logs as streams (https://12factor.net/). Postgres reference: https://www.postgresql.org/docs/
- $0: free tiers and open-source only. Anything that could bill is escalated to the COO with the cost.

## What's new
Source: web search summaries only (no pages opened). Items older than one year are dropped.
- Supabase API keys: publishable and secret keys replace the JWT-based anon/service_role keys; asymmetric JWT signing. Legacy key removal is "late 2026, TBC" (unconfirmed). Sources: https://supabase.com/blog/supabase-security-2025-retro ; https://supabase.com/changelog/29260-upcoming-changes-to-supabase-api-keys
- OpenAPI spec access via the anon key cut off: 11 Mar 2026 for new projects, and 8 Apr 2026 for all projects according to one entry. Sources disagree (unconfirmed). Source: https://supabase.com/changelog/43465-developer-update-march-2026
- RLS: enabled by default for new public tables. Default for new projects 2026-05-30; enforced on all projects 2026-10-30 (search snippet, unconfirmed). RLS Tester in the dashboard (Feature Preview). Realtime Authorization (Broadcast/Presence via RLS on realtime.messages) in public beta. Source: https://supabase.com/changelog
- Supabase Postgres minor upgrade 15.19 / 17.11 listed as a breaking change, fixing 44 CVEs. Postgres 14 end of support 2026-07-01. Source: https://supabase.com/changelog?tags=breaking-change
- OWASP Top 10:2025 exists (https://owasp.org/Top10/2025/0x00_2025-Introduction/). An OWASP GenAI LLM Top 10 for 2026 was announced (date unconfirmed): https://genai.owasp.org/announcement/owasp-genai-security-project-unveils-2026-top-10-for-llm-applications-new-agent-control-standard-and-sponsors-as-community-tops-30000-members/

## Lessons from our projects
- Validate untrusted input strictly (xo-online F-02, F-06): the public MQTT broker lets anyone publish. A shape-only check was not enough. We added bounds on version and timestamps, counters, board consistency, list caps, and bidi/control-character stripping on names. Validate semantics, not just types, and cap sizes and counts.
- Never trust client clocks (xo-online F-03, N-01): cleanup driven by each visitor's clock let a device 24 h ahead wipe other people's games. Only the owner (seat holder) may clear. Future-skew limits also cause silent stalls, so test skew in both directions and surface a hint.
- Make state loss recoverable (todo-app F-2): saving on mount overwrote entries that failed validation. Skip the first save, or keep a backup on parse failure.
- Public repo, no secrets (both reviews): searched for keys, tokens and emails and found none. Use codenames and fixture names like Alice and Bob, and keep the workflow at `contents: read`. Public brokers and endpoints mean data is readable by anyone, so say so in the privacy wording (xo-online F-09).
- $0 constraint: the free public broker with no credentials met the budget. Hide transports behind an interface so they can be swapped. Record the residual risk (anti-cheat) as an accepted, documented assumption.
- Evidence honesty (xo-online F-08): claims in test reports must match the spec (AC counts, CI run IDs). Live-service behaviour not run against the real service is "unverified", not "passed".

## Watch list
- Node.js 24 LTS security releases: not checked this week (the search did not cover them). Our CI uses Node 24 and local runs used 22. Check https://nodejs.org/en/blog.
- Supabase legacy anon/service_role key removal date: unconfirmed, verify before any Supabase project goes live.
- Supabase RLS enforcement dates (2026-05-30 new projects, 2026-10-30 all projects): unconfirmed snippet, verify in the changelog.
- OpenAPI-via-anon-key cut-off date: sources disagree, verify.
- Supabase Postgres 15.19 / 17.11 upgrade and Postgres 14 end of support: check the version of any project we use.
- A newer OWASP API Security edition after 2023: none found, recheck.

*Web-access note: this session had no web access. Only search summaries were available, and no pages were opened or verified.*
