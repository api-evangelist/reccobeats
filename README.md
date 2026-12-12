# ReccoBeats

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

ReccoBeats is a free music recommendation and database API service that provides developers with a RESTful interface to a massive catalog of music tracks, artists, and albums. The platform includes a machine‑learning recommendation engine that can suggest tracks based on seed tracks, artists, or albums, and offers Spotify‑style audio feature extraction such as acousticness, danceability, energy, instrumentalness, liveness, loudness, speechiness, tempo, and valence. Users can query resources using ReccoBeats UUIDs or Spotify IDs, and the API operates without requiring any API key or authentication, making it fully open and free for both personal and commercial use.

**Areas:** Music · Recommendations · Audio Features · Audio Analysis · Music Database · Spotify Alternative

## ReccoBeats on APIs.io

Everything profiled for ReccoBeats is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/reccobeats/](https://apis.io/providers/reccobeats/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [ReccoBeats Album API](https://apis.io/apis/reccobeats/reccobeats-album-api/) — Album metadata and tracklists.
- [ReccoBeats Artist API](https://apis.io/apis/reccobeats/reccobeats-artist-api/) — Artist metadata and discography.
- [ReccoBeats Audio Analysis API](https://apis.io/apis/reccobeats/reccobeats-audio-analysis-api/) — Extract audio features directly from an uploaded audio file.
- [ReccoBeats Audio Features API](https://apis.io/apis/reccobeats/reccobeats-audio-features-api/) — Spotify-style audio features for a catalog track.
- [ReccoBeats Recommendation API](https://apis.io/apis/reccobeats/reccobeats-recommendation-api/) — Track recommendations generated from seeds.
- [ReccoBeats Track API](https://apis.io/apis/reccobeats/reccobeats-track-api/) — Track metadata lookup by ReccoBeats or Spotify ID.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [ReccoBeats Agentic Access](https://apis.io/agentic-access/reccobeats/reccobeats-agentic-access/)

#### JSON Schema (4)

The data models the API reads and writes.

- [Album](https://apis.io/schemas/reccobeats/reccobeats-album/)
- [Artist](https://apis.io/schemas/reccobeats/reccobeats-artist/)
- [AudioFeatures](https://apis.io/schemas/reccobeats/reccobeats-audio-features/)
- [Track](https://apis.io/schemas/reccobeats/reccobeats-track/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Reccobeats Context](https://apis.io/jsonld/reccobeats/reccobeats-context/)

#### Collections (7)

Postman and Open Collection request collections.

- [ReccoBeats API](https://apis.io/collections/reccobeats/open-reccobeats/)
- [ReccoBeats Album API](https://apis.io/collections/reccobeats/open-reccobeats-album-api/)
- [ReccoBeats Album Artist API](https://apis.io/collections/reccobeats/open-reccobeats-artist-api/)
- [ReccoBeats Album Audio Analysis API](https://apis.io/collections/reccobeats/open-reccobeats-audio-analysis-api/)
- [ReccoBeats Album Audio Features API](https://apis.io/collections/reccobeats/open-reccobeats-audio-features-api/)
- [ReccoBeats Album Recommendation API](https://apis.io/collections/reccobeats/open-reccobeats-recommendation-api/)
- [ReccoBeats Album Track API](https://apis.io/collections/reccobeats/open-reccobeats-track-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [ReccoBeats API Rules](https://apis.io/rules/reccobeats/reccobeats-rules/)

#### Security (1)

Authentication, trust centre, and vulnerability disclosure.

- [ReccoBeats Domain Security](https://apis.io/security/reccobeats/reccobeats-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [ReccoBeats Plans Pricing](https://apis.io/plans/reccobeats/reccobeats-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [ReccoBeats Rate Limits](https://apis.io/rate-limits/reccobeats/reccobeats-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [ReccoBeats Finops](https://apis.io/finops/reccobeats/reccobeats-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://reccobeats.com)
- [Documentation](https://reccobeats.com/docs/documentation/introduction)
- [Changelog](https://reccobeats.com/docs/changelog)
- [Blog](https://reccobeats.com/blog/rss.xml)
- [Terms of service](https://reccobeats.com/docs/documentation/terms-of-service)

## API Evangelist rating

**Kin Score 23.6** — emerging · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 50.0 |
| Contract governance | 13.6 |
| Operational transparency | 7.1 |
| Developer ergonomics | 20.2 |
| Access clarity | 4.3 |

**Agent readiness 23.3** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | — |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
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
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 0.0** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/reccobeats/](https://apis.io/providers/reccobeats/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for ReccoBeats: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/reccobeats/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
