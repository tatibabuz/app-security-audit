# app-security-audit

A skill for [Claude Code](https://claude.com/claude-code) that runs a defensive security review of an app **you own or are authorized to test**, and reports what it found, most severe first.

It covers 12 areas: attack surface, leaked secrets, dependencies, authentication and authorization, tenant isolation, SSRF, input and rate limits, abuse and cost loopholes, security headers, webhooks, AI prompt injection, and unsafe sinks.

## How it works

- Attack attempts run only on a local copy. Production is read-only.
- Secrets are masked in all output.
- Every area is reported as **Tested**, **Reviewed** or **Not done**, so a gap is never presented as a pass.
- Nothing is fixed until you approve it.

## Install

```sh
git clone https://github.com/tatibabuz/app-security-audit ~/.claude/skills/app-security-audit
```

Then ask Claude Code: *"Check this app for security problems."*

## Limits

This is a structured review, not a penetration test, and it does not guarantee that an app is secure. Have an independent tester check anything that matters. Do not use it on systems you are not authorized to test.

## License

[MIT](LICENSE)
