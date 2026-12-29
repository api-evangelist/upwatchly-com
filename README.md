# Upwatchly

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Upwatchly provides uptime monitoring and incident management for websites, APIs, and servers. Their platform offers real‑time checks, status pages, alerting via email, Telegram, Slack, and Discord, and supports features like browser‑based monitoring, SSL certificate checks, DNS lookups, and maintenance windows. Users can create monitors for website uptime, keyword changes, API endpoints, and more, with free and paid plans. The service also includes an MCP server for AI integrations and a public REST API for programmatic access.

**Areas:** Company · Monitoring · Uptime · API · Incident Management

## Upwatchly on APIs.io

Everything profiled for Upwatchly is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/upwatchly-com/](https://apis.io/providers/upwatchly-com/)** — or go straight to one of the APIs or properties below.

### APIs (16)

- [Upwatchly Alert recipients API](https://apis.io/apis/upwatchly-com/upwatchly-com-alert-recipients-api/) — Choose who gets alerts by email or Telegram. You can use a recipient’s ID to add them to several resources.
- [Upwatchly Browser checks API](https://apis.io/apis/upwatchly-com/upwatchly-com-browser-checks-api/) — Build and troubleshoot Playwright scenarios.
- [Upwatchly Bulk actions API](https://apis.io/apis/upwatchly-com/upwatchly-com-bulk-actions-api/) — Group up to 100 items of one type in a single request. Domain checks have a lower limit. Your key must allow both the bulk action and the action on each…
- [Upwatchly Domains API](https://apis.io/apis/upwatchly-com/upwatchly-com-domains-api/) — Track when TLS certificates and domain registrations expire. You can monitor either one or both.
- [Upwatchly Incidents API](https://apis.io/apis/upwatchly-com/upwatchly-com-incidents-api/) — Investigate failures and leave notes for your team. To share updates with visitors, use **Public incidents**.
- [Upwatchly Maintenance windows API](https://apis.io/apis/upwatchly-com/upwatchly-com-maintenance-windows-api/) — Let your team know which resources are under maintenance and for how long. If the change will appear on a status page, you need `pages.publish`.
- [Upwatchly Monitors API](https://apis.io/apis/upwatchly-com/upwatchly-com-monitors-api/) — Check a website or service from one or more regions. Use the check history to investigate failures and the metrics to track performance over time.
- [Upwatchly Operations API](https://apis.io/apis/upwatchly-com/upwatchly-com-operations-api/) — When a request returns `202`, send a GET request to the URL in the `Location` header to check its progress.
- [Upwatchly Page components API](https://apis.io/apis/upwatchly-com/upwatchly-com-page-components-api/) — Each component shows the status of one monitor, server or healthcheck. Use the page’s `ETag` for edits. Changes to a published page also need `pages.publish`.
- [Upwatchly Public incidents API](https://apis.io/apis/upwatchly-com/upwatchly-com-public-incidents-api/) — Post updates on a published public or password-protected page. Each post needs the page’s current `ETag`.
- [Upwatchly Servers API](https://apis.io/apis/upwatchly-com/upwatchly-com-servers-api/) — See when your servers last checked in and how much CPU, memory and disk space they use.
- [Upwatchly Status pages API](https://apis.io/apis/upwatchly-com/upwatchly-com-status-pages-api/) — Start with a draft and publish it when it’s ready. Changes to a published page need `pages.publish`.
- [Upwatchly Webhook events API](https://apis.io/apis/upwatchly-com/upwatchly-com-webhook-events-api/) — A webhook is an address of yours that Upwatchly calls with a `POST` and a JSON body when something happens. Create one in the app or with `POST…
- [Upwatchly Webhooks API](https://apis.io/apis/upwatchly-com/upwatchly-com-webhooks-api/) — Have Upwatchly call your own address about incidents and maintenance, and see what was sent. What arrives there is described in **Webhook events**.
- [Upwatchly Workspace API](https://apis.io/apis/upwatchly-com/upwatchly-com-workspace-api/) — Start here to check your access, find a resource by name or see how many resources are down.
- [Upwatchly Health Checks API](https://apis.io/apis/upwatchly-com/upwatchly-com-health-checks-api/) — Have a scheduled job send a ping each time it runs. Upwatchly compares those pings with the schedule you set.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Upwatchly Com Webhooks](https://apis.io/asyncapis/upwatchly-com/upwatchly-com-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Upwatchly Agentic Access](https://apis.io/agentic-access/upwatchly-com/upwatchly-com-agentic-access/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Upwatchly Com Context](https://apis.io/jsonld/upwatchly-com/upwatchly-com-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Upwatchly API Rules](https://apis.io/rules/upwatchly-com/upwatchly-com-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Upwatchly Authentication](https://apis.io/security/upwatchly-com/upwatchly-com-authentication/)
- [Upwatchly Domain Security](https://apis.io/security/upwatchly-com/upwatchly-com-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Upwatchly Plans Pricing](https://apis.io/plans/upwatchly-com/upwatchly-com-plans-pricing/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://upwatchly.com/)
- [Documentation](https://public-api.upwatchly.com/v1/openapi.json)
- [Pricing](https://upwatchly.com/pricing/)
- [Changelog](https://upwatchly.com/changelog/)
- [Blog](https://upwatchly.com/blog/)
- [Terms of service](https://upwatchly.com/terms/)
- [Privacy policy](https://upwatchly.com/privacy/)
- [GitHub](https://github.com/upWatchly)
- [Status](https://upwatchly.com/status/)

## API Evangelist rating

**Kin Score 56.0** — strong · rubric 0.30.0 · scored 2026-12-29

| Facet | Score |
|---|---|
| Discoverability | 83.9 |
| Contract quality | 56.8 |
| Contract governance | 79.1 |
| Operational transparency | 40.5 |
| Developer ergonomics | 42.1 |
| Access clarity | 48.5 |

**Agent readiness 55.7** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | verified |
| Error Semantics | derived (partial credit) |
| OpenAPI Examples | partial |
| Rate Limit Signal | verified |
| Event Surface Described | verified |
| Agent Skills | unknown |
| Well Known Catalog | yes |
| Consent Identity | signal |
| Agent Card | — |
| Dry Run Mode | yes |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | yes |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 18.6** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/upwatchly-com/](https://apis.io/providers/upwatchly-com/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Upwatchly: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/upwatchly-com/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
