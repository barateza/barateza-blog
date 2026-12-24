---
title: We ran a notholy-vector audit on Neemias. It found 22 flaws.
excerpt: An authorized white-box audit of Neemias on the notholy-vector model found 22 flaws, from a missing tenant column to sync version handling and onboarding counters. We wrote 28 proof-of-concept tests against the real Worker entrypoint and D1, and all 28 pass.
publishDate: 'Dec 24 2026'
tags:
  - Security
  - Audit
  - Cloudflare
  - AI
seo:
  pageType: article
  title: We ran a notholy-vector audit on Neemias. It found 22 flaws.
  description: "An authorized white-box audit of Neemias found 22 flaws, from a missing tenant column to sync versions. 28 proofs of concept pass against the real Worker."
  image:
    src: '../../assets/images/og/neemias-security-audit.jpg'
    alt: We ran a notholy-vector audit on Neemias. It found 22 flaws.
---

*Authorized white-box audit · December 21, 2026*

*Disclosure: I got credit from NotHoly for sharing this post (#ad). The audit ran through [notholy.com](https://notholy.com) on the **notholy-vector** model. Thanks [@matheuskartel](https://x.com/matheuskartel).*

We ran an authorized white-box security audit of Neemias, a multi-church child check-in and event app built on Cloudflare Workers and React. One session drove the audit on the notholy-vector model. It split the work across four sub-auditors: client/XSS/XLSX/CSP, PII/erasure/CI, tenant isolation/RBAC, and event sourcing/capacity.

No one changed a file. No one ran a migration. No one touched production data.

## The short version

- The audit found 22 flaws across tenant isolation, authorization, sync and event sourcing, privacy, input handling and CI.
- We wrote 28 proof-of-concept tests. All 28 pass against the real Worker entrypoint: router, middleware, handler and D1 with every migration applied. They use real JWTs, cookies and CSRF headers. No mocked middleware.
- No production file changed in either pass.
- We checked the 2026-07-28 security audit too. Ten controls held. Three were partial. One had regressed: error details were no longer sanitized.

## The flaw that mattered most

The docs call Neemias multi-church. The data model did not.

`church_id` was on six tables only: `users`, `church_events`, `notifications`, `church_settings`, `church_config` and `side_effect_outbox`. The tables that hold the sensitive data had no `church_id` column: `students`, `classes`, `nuclei`, `guardians`, `check_ins`, `occurrences`, `consents`, `onboarding_*` and `student_credentials`.

`requireChurchScope()` only checked that the caller had a church. It never filtered a query by church. Role scopes where `all` means "no WHERE clause" did the rest.

At the HTTP boundary, these all worked:

- A `CADASTRO` user from Church A listed Church B's students, with birth dates, phones, addresses and health notes.
- An `ADMIN` from Church A reset a Church B admin's password, then logged in as them.
- A public `GET /events/:id` returned a DRAFT event.
- A parent (`RESPONSAVEL`) read the global events feed and downloaded another family's child photo with a real photo cookie.

## More than tenant leaks

The rest of the report covers bugs that a careful reviewer can spot:

- Onboarding links never checked `is_active` or `use_count < max_uses` on OTP request. The OTP went to any email the caller sent.
- The check-out duplicate check looked for `id = checkInId`. Check-out rows store the checkout event id. Two emergency check-outs took session occupancy from 1 to 0 and bypassed capacity.
- One sync event with `version: 999999` blocked later legitimate versions. The entity could never sync again.
- Sync `RESTORED` set a student's status to `DELETED`.
- Client sync payloads could set `careFlagsConsent*`, `imageConsentId` and `familyMembershipStatus`. A client could forge an LGPD consent trail.
- Every request body went through HTML encoding before Zod parsing. Strings were double-encoded, and a password with `& < > " '` or leading or trailing spaces could not log in.
- Rate limiting used the raw IPv6 address. Six failed logins from six addresses got no 429.

The full report lists the 22 findings with locations and fixes.

## The second pass tried to prove the report wrong

The first turn wrote a report. The second turn tried to break it.

Every backend test had to go through the real Worker entrypoint and assert the attacker's win: status 200 and the victim's data in the body. No service calls, no mocked auth or CSRF, no weakened guards. A test that failed had to be marked `PARTIAL` or `DISPUTED`.

Result: 28 tests, 28 passes. The pass changed one verdict:

- The OTP echo finding became narrower. With `AUTH_MODE=jwt` and `ENVIRONMENT=production`, the response has no `otp` field. Only `AUTH_MODE=dev` returns it.
- Some points stayed static-only: the sync replay-to-projection path, the capacity ceiling bypass, CSV formula injection and some ops config.

The tests ran on real D1 with all migrations applied in about 4.6 seconds. A test with mocked middleware is a hint. A test against the real boundary is evidence.

## What we did not prove

- A passing PoC proves the flaw, not that no other flaw exists. We did not fuzz or probe production.
- Some findings need a deployment condition or a second weakness. The report marks them `CONDITIONAL / DEFENSE-IN-DEPTH`.
- Four sub-auditors ran on one code snapshot. No separate team re-derived the counts.
- This covers the audited snapshot only. Hardening commits landed later and fall outside this check.

## What to take away

1. Make isolation a column, not a helper. A `requireChurchScope()` that only checks membership is not a filter. If the table has no tenant column, middleware cannot save it.
2. Test the real boundary. A proof of concept through the router and D1 becomes a regression test.
3. Ask the audit to disprove itself. The second pass found a claim that only held in dev mode.
4. Treat every write path as input. Sync allow-lists, version numbers, state machines and onboarding counters all take attacker input.
5. Keep the artifacts. The three test files and the per-finding verdict table are a regression suite for the fixes.
