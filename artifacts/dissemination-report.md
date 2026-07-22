# Phase 7+8 — Dissemination & Core Distribution Report

**Date:** 2026-07-22
**Project:** The Two-Level Lie (v2.0)

---

## Phase 7 — Dissemination

### SEO Audit

| Check | Result |
|:------|:------:|
| `robots.txt` | HTTP 200 |
| `sitemap.xml` | HTTP 200 |
| `llms.txt` | HTTP 200 |
| Meta tags (`citation_*`, `og:*`, Schema.org `ScholarlyArticle`) | **0 hits** — known limitation, papers served via `api-router` Worker, not a dedicated papers-server Worker (see prior INFO-UNIVERSE audit finding) |

### Internet Archive

- Submission: `https://web.archive.org/save/https://papers.qnfo.org/papers/the-two-level-lie/`
- First attempt: HTTP 520 (transient)
- Retry: **HTTP 302** — snapshot created successfully

### Buffer Social Media

Buffer API required live schema discovery (skill's hardcoded channel IDs and `createDraft`/`bufferapp.com` endpoint were stale — corrected via GraphQL introspection this session):

- Correct endpoint: `https://api.buffer.com/graphql`
- Correct mutation: `createPost(input: { channelId, text, assets, mode, schedulingType })`
- Correct enums: `mode: addToQueue`, `schedulingType: automatic`
- Correct channel IDs (discovered via `account { organizations { id } }` → `channels(input: { organizationId })`):
  - Bluesky: `6a01d129090476fb9909d885`
  - LinkedIn: `6a170337c687a22dd430685f`
  - Twitter/X: `685cd2c2acfb098c697a8786`

| Channel | Result |
|:--------|:-------|
| Bluesky | ✅ **POSTED** — `PostActionSuccess`, post id `6a605ef0cdc1cdd7f761ef17` |
| Twitter/X | ❌ **BLOCKED** — `LimitReachedError`: "Scheduled posts limit reached. You have 10 scheduled posts out of 10 allowed." (account-level queue limit, not fixable by this agent) |
| LinkedIn | ❌ **BLOCKED** — same `LimitReachedError`, 10/10 scheduled posts |

**Disclosed limitation:** Twitter/X and LinkedIn queues are full at the account level (10/10 scheduled posts each). This is a genuine Buffer plan/queue constraint, not a phantom claim or execution failure. The user should clear stale scheduled posts on those two channels or upgrade the Buffer plan to allow additional posts.

---

## Phase 8 — Core Distribution Stack

| Layer | Status | Evidence |
|:------|:------:|:---------|
| **GitHub** | ✅ | Repo public, tags `v0.1-phase0` → `v2.0` (6 tags), Releases created for `v1.0` and `v2.0` |
| **Zenodo** | ✅ | Concept DOI `10.5281/zenodo.21481053`; versions v1.0 (`21481054`) and v2.0 (`21484345`), both resolve HTTP 302 |
| **R2** | ✅ | `qnfo-releases/releases/2026/07/the-two-level-lie/` — paper.md, paper.pdf, .zenodo_versions.json, all artifacts synced (current v2.0) |
| **D1/KG** | ✅ | `living-paper.papers` row confirmed (slug=`the-two-level-lie`, status=published, version=2.0); KG Paper node `paper-the-two-level-lie` + `BUILDS_ON` edge to `paper-paper-the-qubit-delusion` inserted and independently re-verified |

### GitHub Releases Created

- `https://github.com/QNFO/the-two-level-lie/releases/tag/v1.0`
- `https://github.com/QNFO/the-two-level-lie/releases/tag/v2.0`

### Knowledge Graph

```
Node: paper-the-two-level-lie (Paper)
  properties: slug, doi, concept_doi, authors, status, version, series,
              pages_url, github_url, r2_path, distribution_status
Edge: paper-the-two-level-lie --BUILDS_ON--> paper-paper-the-qubit-delusion
```

Both independently re-verified via direct SQL `SELECT` (not trusted from insert response alone), per Anti-Phantom Gate.

---

## Verification Commands Used

```bash
curl -sI https://papers.qnfo.org/robots.txt
curl -sI https://papers.qnfo.org/sitemap.xml
curl -sI https://papers.qnfo.org/llms.txt
curl -s https://web.archive.org/save/https://papers.qnfo.org/papers/the-two-level-lie/
gh release list --repo QNFO/the-two-level-lie
query_graph SELECT id, label, name FROM nodes WHERE id='paper-the-two-level-lie'
query_graph SELECT * FROM edges WHERE source_id='paper-the-two-level-lie'
```

---

## Outstanding / Non-Blocking

- SEO meta tags absent (known api-router limitation — would require dedicated papers-server Worker deployment; out of scope for this session per Production Immutability Gate without explicit authorization)
- Twitter/X and LinkedIn Buffer posts blocked by account-level queue limits (user action required)
