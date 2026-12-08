# E2B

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

E2B (e2b-dev) provides secure, isolated cloud sandboxes for AI agents and AI-generated code, built on a forked Firecracker microVM runtime. The platform ships a REST Sandbox API, JavaScript and Python SDKs, a Code Interpreter SDK, a Desktop Sandbox for computer-use agents, persistent volumes, a custom template build system, and an e2b CLI. The Apache-2.0 licensed core repos — E2B, infra, firecracker, code-interpreter, and desktop — also support self-hosted deployments on AWS, GCP, Azure, or bare Linux. E2B is LLM-agnostic and used by labs and enterprises building code interpreters, deep-research agents, data analysis features, reinforcement-learning environments, and computer-use agents.

**Areas:** Artificial Intelligence · Agents · Code Execution · Code Interpreter · Sandbox · Firecracker · MicroVM · Computer Use · Desktop Sandbox · Templates · MCP · Open Source

## E2B on APIs.io

Everything profiled for E2B is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/e2b-dev/](https://apis.io/providers/e2b-dev/)** — or go straight to one of the APIs or properties below.

### APIs (14)

- [E2B Code Interpreter SDK](https://apis.io/apis/e2b-dev/e2b-code-interpreter-api/) — Higher-level SDK on top of the Sandbox API that exposes a Jupyter-style code interpreter for LLM-driven Python and JavaScript execution. Returns structured…
- [E2B Desktop Sandbox SDK](https://apis.io/apis/e2b-dev/e2b-desktop-api/) — Sandbox flavor that boots a Linux desktop environment with a noVNC stream and exposes mouse, keyboard, screenshot, and window-management primitives. Built…
- [E2B Events API](https://apis.io/apis/e2b-dev/e2b-dev-events-api/) — The events API from E2B — 2 operation(s) for events.
- [E2B Sandboxes API](https://apis.io/apis/e2b-dev/e2b-dev-sandboxes-api/) — The sandboxes API from E2B — 13 operation(s) for sandboxes.
- [E2B Tags API](https://apis.io/apis/e2b-dev/e2b-dev-tags-api/) — The tags API from E2B — 2 operation(s) for tags.
- [E2B Templates API](https://apis.io/apis/e2b-dev/e2b-dev-templates-api/) — The templates API from E2B — 11 operation(s) for templates.
- [E2B Volumes API](https://apis.io/apis/e2b-dev/e2b-dev-volumes-api/) — The volumes API from E2B — 5 operation(s) for volumes.
- [E2B Webhooks API](https://apis.io/apis/e2b-dev/e2b-dev-webhooks-api/) — The webhooks API from E2B — 2 operation(s) for webhooks.
- [E2B Sandbox Events And Webhooks API](https://apis.io/apis/e2b-dev/e2b-dev-e2b-sandbox-events-and-webhooks-api-api/) — The E2B Sandbox Events And Webhooks API API from E2B — 0 operation(s) for e2b sandbox events and webhooks api.
- [E2B Envd API](https://apis.io/apis/e2b-dev/e2b-dev-envd-api/) — The Envd API from E2B — 3 operation(s) for envd.
- [E2B Filesystem API](https://apis.io/apis/e2b-dev/e2b-dev-filesystem-api/) — The Filesystem API from E2B — 10 operation(s) for filesystem.
- [E2B Process API](https://apis.io/apis/e2b-dev/e2b-dev-process-api/) — The Process API from E2B — 8 operation(s) for process.
- [E2B Secrets API](https://apis.io/apis/e2b-dev/e2b-dev-secrets-api/) — The Secrets API from E2B — 2 operation(s) for secrets.
- [E2B Teams API](https://apis.io/apis/e2b-dev/e2b-dev-teams-api/) — The Teams API from E2B — 2 operation(s) for teams.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [E2B Dev Webhooks](https://apis.io/asyncapis/e2b-dev/e2b-dev-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [E2B Agentic Access](https://apis.io/agentic-access/e2b-dev/e2b-dev-agentic-access/)

#### JSON Schema (2)

The data models the API reads and writes.

- [E2B Sandbox](https://apis.io/schemas/e2b-dev/e2b-sandbox/)
- [E2B Sandbox Template](https://apis.io/schemas/e2b-dev/e2b-template/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [E2B Dev Context](https://apis.io/jsonld/e2b-dev/e2b-dev-context/)

#### Examples (2)

Example requests and responses.

- [E2B Create Sandbox Example](https://apis.io/examples/e2b-dev/e2b-create-sandbox-example/)
- [E2B List Templates Example](https://apis.io/examples/e2b-dev/e2b-list-templates-example/)

#### Collections (27)

Postman and Open Collection request collections.

- [E2B API](https://apis.io/collections/e2b-dev/open-e2b-api/)
- [E2B access-tokens API](https://apis.io/collections/e2b-dev/open-e2b-dev-access-tokens-api/)
- [E2B access-tokens admin API](https://apis.io/collections/e2b-dev/open-e2b-dev-admin-api/)
- [E2B access-tokens api-keys API](https://apis.io/collections/e2b-dev/open-e2b-dev-api-keys-api/)
- [E2B access-tokens auth API](https://apis.io/collections/e2b-dev/open-e2b-dev-auth-api/)
- [E2B access-tokens events API](https://apis.io/collections/e2b-dev/open-e2b-dev-events-api/)
- [E2B access-tokens Health API](https://apis.io/collections/e2b-dev/open-e2b-dev-health-api/)
- [E2B access-tokens sandboxes API](https://apis.io/collections/e2b-dev/open-e2b-dev-sandboxes-api/)
- [E2B access-tokens snapshots API](https://apis.io/collections/e2b-dev/open-e2b-dev-snapshots-api/)
- [E2B access-tokens tags API](https://apis.io/collections/e2b-dev/open-e2b-dev-tags-api/)
- [E2B access-tokens templates API](https://apis.io/collections/e2b-dev/open-e2b-dev-templates-api/)
- [E2B access-tokens volumes API](https://apis.io/collections/e2b-dev/open-e2b-dev-volumes-api/)
- [E2B access-tokens webhooks API](https://apis.io/collections/e2b-dev/open-e2b-dev-webhooks-api/)
- [E2B Sandbox Events and Webhooks API](https://apis.io/collections/e2b-dev/open-e2b-events/)
- [E2B API](https://apis.io/collections/e2b-dev/open-e2b-volumes/)
- [E2B access-tokens API](https://apis.io/collections/e2b-dev/postman-e2b-dev-access-tokens-api/)
- [E2B access-tokens admin API](https://apis.io/collections/e2b-dev/postman-e2b-dev-admin-api/)
- [E2B access-tokens api-keys API](https://apis.io/collections/e2b-dev/postman-e2b-dev-api-keys-api/)
- [E2B access-tokens auth API](https://apis.io/collections/e2b-dev/postman-e2b-dev-auth-api/)
- [E2B access-tokens events API](https://apis.io/collections/e2b-dev/postman-e2b-dev-events-api/)
- [E2B access-tokens Health API](https://apis.io/collections/e2b-dev/postman-e2b-dev-health-api/)
- [E2B access-tokens sandboxes API](https://apis.io/collections/e2b-dev/postman-e2b-dev-sandboxes-api/)
- [E2B access-tokens snapshots API](https://apis.io/collections/e2b-dev/postman-e2b-dev-snapshots-api/)
- [E2B access-tokens tags API](https://apis.io/collections/e2b-dev/postman-e2b-dev-tags-api/)
- [E2B access-tokens templates API](https://apis.io/collections/e2b-dev/postman-e2b-dev-templates-api/)
- …and 2 more published on APIs.io

#### Overlays (11)

OpenAPI overlays, including conversational phrasing for each operation.

- [E2B Envd Api Phrasing Overlay](https://apis.io/overlays/e2b-dev/e2b-dev-envd-api-phrasing-overlay/)
- [E2B Events Api Phrasing Overlay](https://apis.io/overlays/e2b-dev/e2b-dev-events-api-phrasing-overlay/)
- [E2B Filesystem Api Phrasing Overlay](https://apis.io/overlays/e2b-dev/e2b-dev-filesystem-api-phrasing-overlay/)
- [E2B Process Api Phrasing Overlay](https://apis.io/overlays/e2b-dev/e2b-dev-process-api-phrasing-overlay/)
- [E2B Sandboxes Api Phrasing Overlay](https://apis.io/overlays/e2b-dev/e2b-dev-sandboxes-api-phrasing-overlay/)
- [E2B Secrets Api Phrasing Overlay](https://apis.io/overlays/e2b-dev/e2b-dev-secrets-api-phrasing-overlay/)
- [E2B Tags Api Phrasing Overlay](https://apis.io/overlays/e2b-dev/e2b-dev-tags-api-phrasing-overlay/)
- [E2B Teams Api Phrasing Overlay](https://apis.io/overlays/e2b-dev/e2b-dev-teams-api-phrasing-overlay/)
- [E2B Templates Api Phrasing Overlay](https://apis.io/overlays/e2b-dev/e2b-dev-templates-api-phrasing-overlay/)
- [E2B Volumes Api Phrasing Overlay](https://apis.io/overlays/e2b-dev/e2b-dev-volumes-api-phrasing-overlay/)
- [E2B Webhooks Api Phrasing Overlay](https://apis.io/overlays/e2b-dev/e2b-dev-webhooks-api-phrasing-overlay/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [E2B — jsonschema rules](https://apis.io/rules/e2b-dev/e2b-dev-jsonschema-spectral-rules/)
- [E2B API Rules](https://apis.io/rules/e2b-dev/e2b-dev-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [E2B Authentication](https://apis.io/security/e2b-dev/e2b-dev-authentication/)
- [E2B Domain Security](https://apis.io/security/e2b-dev/e2b-dev-domain-security/)
- [E2B Trust Center](https://apis.io/security/e2b-dev/e2b-dev-trust-center/)
- [E2B Vulnerability Disclosure](https://apis.io/security/e2b-dev/e2b-dev-vulnerability-disclosure/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [E2B Plans Pricing](https://apis.io/plans/e2b-dev/e2b-dev-plans-pricing/)
- [E2B Price Estimates](https://apis.io/plans/e2b-dev/e2b-dev-price-estimates/)

#### Rate limits (1)

Published request limits.

- [E2B Rate Limits](https://apis.io/rate-limits/e2b-dev/e2b-dev-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [E2B Finops](https://apis.io/finops/e2b-dev/e2b-dev-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.e2b.dev/)
- [Documentation](https://e2b.dev/docs)
- [Getting started](https://e2b.dev/docs/quickstart)
- [API reference](https://e2b.dev/docs/sdk-reference)
- [Pricing](https://e2b.dev/pricing)
- [Sign up](https://console.e2b.dev/sign-up?signup_source=nav)
- [Support](https://e2b.dev/contact)
- [Changelog](https://e2b.dev/changelog)
- [Blog](https://e2b.dev/resources)
- [Security](https://e2b.dev/security)
- [Compliance](https://e2b.dev/security)
- [Trust centre](https://e2b.dev/security)
- [Terms of service](https://e2b.dev/terms)
- [Privacy policy](https://e2b.dev/privacy)
- [GitHub](https://github.com/e2b-dev)
- [Status](https://status.e2b.dev/)

## API Evangelist rating

**Kin Score 69.8** — exemplar · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 64.3 |
| Contract quality | 79.1 |
| Contract governance | 9.8 |
| Operational transparency | 35.7 |
| Developer ergonomics | 82.1 |
| Access clarity | 91.5 |

**Agent readiness 39.1** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | verified |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 32.7** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/e2b-dev/](https://apis.io/providers/e2b-dev/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for E2B: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/e2b-dev/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
