---
name: app-security-audit
description: "Run a defensive, authorized security review of an app you own or are authorized to test (web apps, SaaS, marketplace apps, APIs). Finds real weaknesses — tenant/data isolation, auth, SSRF, leaked secrets, dependency CVEs, abuse/cost loopholes, missing input limits and security headers, AI prompt-injection surface — proves them on a local copy, and reports by severity with fixes. Use when the user asks to check an app for vulnerabilities, 'can someone break in / steal data / run up our bill', a pre-launch security pass, or a security report. Not for attacking third-party systems."
---

# App Security Audit

A repeatable, **defensive** security review for an application the user **owns or is explicitly authorized to test**. The goal is to catch real problems — someone reading another tenant's data, reaching internal systems, draining a paid quota, leaking a secret — before they cost money or trust, and to leave a clear, severity-ranked report with concrete fixes.

Everything in this skill is defensive security work on the user's own asset. It is not for probing, scanning, or exploiting systems the user does not own.

## Scope gate — confirm before starting

Confirm all of these with the user; if any is missing, ask:
- The app is **theirs** (or they are authorized to test it). State this in the report.
- **Live/production is read-only.** Never run attack attempts, writes, or load against production. Do live checks as a few small, calm requests (headers, one unauthenticated call), never a large automated sweep.
- **Attack attempts run on a local copy** (local DB, fixtures) only.
- **Fixes are proposed, not applied, until the owner approves.** Report first; change code only on an explicit yes.

## Guardrails (hold throughout)

- **Hide secrets and server addresses in all output.** Filter command output through a `sed` that masks known key shapes (`sk-…`, `eyJ…`, `sb_secret_…`, `re_…`, connection strings) and any server IPs. Never print, persist, or commit a real secret.
- **Scan for leaked secrets by shape, show only the file/commit, never the value.**
- **Do not circumvent safety classifiers.** Legitimate security work sometimes trips an AI provider's cybersecurity filter. Do not reword, split, or reroute a blocked step through another tool, script, or subagent to get past it. Stop that step, tell the user, and list it in the report as **not done**. A stopped step is a gap in the review, not a pass.
- **Run the project's own tests, then ask what they miss.** If the repo has security/isolation tests (RLS, SSRF corpus, auth), run them. A green suite proves only what it asserts; read the assertions before citing it.
- **Never overstate.** Only call something verified if it was exercised. Reading code is "reviewed", not "tested". Changing a config file is "changed", not "verified", until the running system shows the effect.
- **Respect project rules** (commit policy, migrations-forward-only, ADRs). A fix that changes an accepted design or the database schema is a decision for the owner: present options, don't choose silently.

## The review — work through each area

Record for every area: what you checked, what you found, and the evidence. Skip nothing silently; if an area doesn't apply, say so.

1. **Attack surface inventory.** List every entry point: public pages, API routes, server actions, webhooks, OAuth callbacks, background jobs, the reverse proxy / front door. Note which require auth and which don't. An unauthenticated endpoint that isn't a webhook or a sign-in deserves a second look.

2. **Secrets.** Grep the working tree **and git history** for secret shapes (API keys, JWTs, private keys, credentialed URLs, provider tokens). Confirm `.env`/credential files are gitignored and never committed. Values stay hidden in output.

3. **Dependencies.** `npm/pnpm audit --prod` (or the ecosystem equivalent). For a transitive CVE with no direct upgrade, pin a safe version with an override/resolution and re-audit. Record what is fixed vs. accepted.

4. **Authentication & authorization.** Identity must be verified **server-side on every request** (not read from a decoded-but-unverified token, a body, or a query). Protected routes refuse anonymous callers (expect 401/redirect). Check that a role/permission is re-derived from current membership, never trusted from client input.

5. **Tenant / data isolation.** The core question for any multi-customer app: can customer A read or change customer B's data? Verify row-level security (or equivalent) and run the isolation tests. On a local copy, try to reach another tenant's record with a valid session for a different tenant and confirm it fails (404/forbidden, indistinguishable).

6. **SSRF / outbound targets.** Any URL the server or a worker fetches on a user's behalf must pass a strict policy: HTTP(S) only, no credentials-in-URL, block private/loopback/link-local/metadata ranges and numeric-shorthand/parser-confusion hosts, resolve DNS fresh and fail closed. If the app drives a browser, confirm its egress is confined (no reach into internal networks). Run the SSRF corpus if the repo has one.

7. **Input limits & rate limiting.** Request bodies are size-capped (app layer and, ideally, the front door). Auth and expensive endpoints are rate-limited. Oversized or flooding requests are refused before heavy work.

8. **Abuse & cost loopholes.** For anything with a free tier, trial, or metered paid resource (model calls, email, storage): can one actor multiply the free benefit? A classic hole is *free trial per account* with *no cap on accounts a user can create* → unlimited trials → inflated provider bill. Prove it on the local copy (create N accounts/orgs, show each gets a fresh allowance). Tie the benefit to the person or a verified identity, and add a global daily cap as a cost backstop. Test the fix with **simultaneous** requests: a limit without a lock can be exceeded by a race.

9. **Security headers (web).** Pages that aren't meant to be embedded set `X-Frame-Options: DENY` or CSP `frame-ancestors`. Set `X-Content-Type-Options: nosniff`, a sensible `Referrer-Policy`, and HSTS. An embeddable app (e.g. a marketplace panel) restricts `frame-ancestors` to the host that may frame it.

10. **Webhooks & integrations.** Every inbound webhook is signature-verified over the exact raw body before anything is parsed or acted on. Secrets for callbacks are sealed at rest. An unsigned or forged delivery is refused.

11. **AI / agent surface (if any).** Content the app reads (web pages, documents, user input) is **data, not instructions**: confirm the model can't be steered by injected text into taking actions or leaking data, and that personal/sensitive data is masked before it leaves to a model provider.

12. **What untrusted input can reach.** Check for unsafe sinks (raw HTML injection, `eval`, command execution, SQL built by string concatenation) reachable from user or page input.

## Reporting

Produce one report, findings **most-severe first**. For each finding:
- **Severity** — important (a real, exploitable or costly hole), minor, low.
- **What** — the weakness, in plain language the owner understands.
- **Evidence** — the test, query, or code location that proves it (secrets masked).
- **Impact** — what an attacker or abuser gains.
- **Fix** — the concrete change; if it's a design/schema decision, give 2–3 options and let the owner choose.

Close the report with a coverage table, one row per area above, each marked with exactly one status:

| Status | Meaning |
| --- | --- |
| Tested | Exercised by a test or a live request; name it |
| Reviewed | Code or configuration was read, nothing was run |
| Not done | Skipped, blocked, or out of reach; say why |

Do not call the audit complete while any applicable area is "Not done". State that no review guarantees perfect security, and recommend an independent penetration test as the product grows.

Then stop for the owner's review. Apply fixes only on an explicit yes, smallest/safest first, re-running the relevant tests after each.

## After a fix ships

A fix is finished only when the running system shows it. Check that:
- the live response or behaviour changed (for example, request a page and read its headers);
- the release really carries the change. Reverse-proxy, firewall and database changes often are not part of a normal deploy and need their own step, with the old configuration backed up and the new one validated first;
- services are healthy and existing customers are unaffected.

## Notes

- Keep each command fast and small; split long test suites so they finish quickly and run independently.
- Keep reports out of public repositories: an open finding is a map for an attacker.
