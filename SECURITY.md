# Security Policy

## Reporting a vulnerability

**Do not open a public issue for a security problem.** In this repository a
public issue is also an incident on the status page.

Email **<hello@pacestreak.com>** with the details. Include what you found, the
steps to reproduce it, and what an attacker could do with it. If you have a
proof of concept, attach it.

You will get an acknowledgement within **72 hours** and a substantive reply once
the issue has been assessed. PaceStreak is a small project: there is no bug
bounty, and no formal SLA beyond that acknowledgement. What you will get is a
straight answer about whether it is a real issue and when it will be fixed.

Please give a reasonable window to fix before disclosing publicly. If a fix is
taking too long, say so: an agreed date is better than a surprise.

This file is kept per-repository, alongside the organisation-wide copy in
[PaceStreak/.github](https://github.com/PaceStreak/.github/blob/main/SECURITY.md),
so the policy travels with the code if this repository is forked or mirrored.

## Scope

| In scope | Out of scope |
| --- | --- |
| `status.pacestreak.com` and this repository's configuration (`.upptimerc.yml`) | Upptime itself, upstream: report to [upptime/upptime](https://github.com/upptime/upptime) |
| Anything that would let someone open, close or forge an incident, or change what the page reports | Third-party services (GitHub, Cloudflare, Zoho): report to them |
| Every other PaceStreak host and repository, as listed in the [organisation policy](https://github.com/PaceStreak/.github/blob/main/SECURITY.md) | Findings from automated scanners with no demonstrated impact; denial of service |

## What is already known

These are deliberate, not findings:

- **Everything here is public on purpose:** the monitored URLs, every
  response time and the full uptime history (`history/`, `api/`,
  `graphs/`). All of it is observable from outside anyway, and a status page
  that hides its history is not worth reading.
- **The site is served from GitHub Pages, DNS-only** (grey cloud), so it can
  fail independently of Cloudflare, which is the point of a status page.
- **The monitored endpoints are unauthenticated by design.** `/health`,
  `/health/ready` and `/health/worker` on the API answer a verdict only, never
  data about any user; the staging Worker's `/health` is public too.
- **Notification credentials are repository secrets**, never in the config,
  and only the names on the `secrets:` allowlist in `.upptimerc.yml` reach the
  workflows.
- **`GITHUB_TOKEN` writes history to this repository.** The organisation's
  workflow permission is read and write for that reason; it can never write
  under `.github/workflows/`.
