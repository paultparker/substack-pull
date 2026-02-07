# Project Research Summary

**Project:** Substack Pull
**Domain:** Authenticated content archiving tool (CLI)
**Researched:** 2026-02-06
**Confidence:** HIGH

## Executive Summary

Substack article pulling is a well-established domain with clear architectural patterns (fetch → transform → persist pipeline) and well-documented pitfalls (cookie expiration, image URL handling, rate limiting). The recommended approach is TypeScript + Node.js 20 with a modular pipeline architecture, focusing on Obsidian-specific features as a market differentiator. Generic archiving tools exist (sbstck-dl, Substack2Markdown), but no tool combines rich metadata + Obsidian-native features + robust incremental sync.

The critical risk is treating Substack as a static content source. It's an authenticated API with paywalled content, anti-scraping protections, and dynamic CDN URLs. Projects that fail do so by: (1) not detecting cookie expiration (silent data loss), (2) incomplete image URL replacement (offline reading fails), or (3) skipping raw HTML storage (requiring re-downloads to fix bugs). Success requires validating authentication continuously, storing raw data before processing, and testing with real Obsidian vaults.

Build order follows dependency graph: foundation (config, state, CLI) → API layer (auth, HTTP client) → pipeline (fetch, transform, persist) → Obsidian integration (wikilinks, frontmatter). Key differentiator is Phase 4+ Obsidian features; table stakes (auth, incremental sync, images) must be bulletproof in Phase 1-3.

## Key Findings

### Recommended Stack

**TypeScript + Node.js 20** wins on developer experience, ecosystem maturity, and CLI distribution over Go (steeper learning curve) or Python (slower startup). Node.js 20's built-in fetch API eliminates HTTP client dependencies. Total production dependencies: 5 libraries (Commander, Cheerio, Turndown, turndown-plugin-gfm, conf).

**Core technologies:**
- **Node.js 20 LTS + TypeScript 5.7+**: Runtime with native fetch, type-safe development
- **Commander.js 12.x**: CLI framework (238M weekly downloads, lightweight)
- **Cheerio 1.x**: HTML parsing (10-20x faster than jsdom, no JS execution needed)
- **Turndown 7.x + GFM plugin**: HTML → Markdown (industry standard, customizable for Obsidian)
- **conf 13.x**: CLI state management (atomic writes, encryption, JSON schema validation)
- **tsup 8.x + Vitest 4.x**: Modern build/test tooling (fast, zero-config)

**Why this stack:** ESM-first, minimal dependencies, excellent TypeScript support, proven libraries for HTML/Markdown manipulation. Node.js performance sufficient for I/O-bound task (fetch + file writes are bottleneck, not JS execution).

### Expected Features

**Must have (table stakes):**
- Session cookie authentication (only way to access paid content)
- Markdown output (standard format, readable, tool-agnostic)
- Bulk download with pagination (users subscribe to prolific authors)
- Incremental/resume capability (track downloaded posts, skip existing)
- Image downloading (offline reading, images can disappear from CDN)
- Basic date filtering (--after/--before flags)
- Multi-author support (separate folders per author)
- Error handling with retry (network issues, rate limits)

**Should have (competitive differentiators):**
- Obsidian-specific formatting (wikilinks for graph view)
- Rich YAML frontmatter (metadata for Dataview queries)
- Wikilink conversion for cross-references (enables graph view)
- Verbose logging (debugging user issues)
- Change detection (detect updated posts, re-download if changed)

**Defer (v2+):**
- Video/audio extraction (high complexity, active pain point but niche)
- Comments archiving (interesting but not core)
- HTML browsing interface (CLI-first philosophy)
- Built-in search (Obsidian does this better)
- Real-time sync/notifications (manual/cron sufficient)

**Anti-features (explicitly avoid):**
- Built-in reading interface (maintenance burden, Obsidian is better)
- Custom markdown flavor (breaks compatibility)
- Automatic posting back to Substack (out of scope)
- Social features (not archival concern)
- GUI/web interface (complexity explosion)

### Architecture Approach

**Pipeline pattern**: Authenticate → discover → fetch → transform → persist. Each component has single responsibility with clear boundaries. State management via SQLite or JSON tracks synced articles for idempotent operations. Rate limiting (1 req/sec) and exponential backoff are non-negotiable from day one.

**Major components:**
1. **CLI Layer** (Commander) — Command parsing, config loading, user interaction
2. **Orchestrator** — Workflow coordination, error recovery, progress reporting
3. **Auth Module** — Cookie management, session validation, encrypted storage
4. **API Client** — HTTP with rate limiting, retry logic, exponential backoff
5. **State Store** (conf or SQLite) — Track synced posts, enable incremental downloads
6. **Discovery** — List posts with pagination, filter against state
7. **Fetcher** — Download HTML + images (concurrent with limit)
8. **Transformer** (Turndown) — HTML → Markdown, frontmatter, image URL rewriting
9. **Persister** — Write files with atomic operations, directory structure

**Critical patterns:**
- Two-stage pipeline: Download raw HTML first, process separately (enables re-processing)
- Idempotent operations: Safe to re-run without duplicates
- Graceful degradation: Continue on image failures, abort on auth failures
- Repository pattern: Abstract state storage for testability

### Critical Pitfalls

1. **Cookie expiration without detection** — Substack returns HTTP 200 for paywalled content without auth but truncates it. No clear "auth failed" signal. Silent data loss. PREVENTION: Validate auth before each session, detect "Read more" text in responses, store cookie creation timestamp.

2. **Image URL replacement failure** — Download images but leave CDN URLs in Markdown. Must handle `<img src>`, `srcset`, `<source>`, `<a>` tags. Substack CDN URLs have commas in parameters which break naive `srcset` parsing. PREVENTION: Handle all image reference types, use URL-aware parser, integration test with network disconnected.

3. **Storing only processed data (no raw HTML)** — Convert HTML → Markdown immediately, discard HTML. When conversion has bugs (and it always does initially), must re-download entire archive. PREVENTION: Two-stage pipeline, store raw HTML in separate directory before processing.

4. **No rate limiting / exponential backoff** — Hammer API with rapid requests, get 429 errors or IP ban. PREVENTION: Token bucket rate limiter (1 req/sec), exponential backoff on 429/503 with jitter, respect Retry-After header.

5. **Obsidian incompatible Markdown** — Test with generic preview tools, not Obsidian. Wikilinks break, tags not recognized, frontmatter shows as text. PREVENTION: Test in real Obsidian vault, use `[[wikilink]]` syntax for images and cross-references, YAML frontmatter format.

## Implications for Roadmap

Based on research, suggested phase structure follows dependency graph with critical pitfalls as phase gates.

### Phase 1: Foundation & Authentication
**Rationale:** Can't access content without auth; state management enables incremental downloads
**Delivers:** Config management, state store (conf), CLI skeleton (Commander), cookie authentication
**Addresses:** Cookie auth (table stakes), multi-author config (table stakes)
**Avoids:** Pitfall #1 (cookie expiration detection), Pitfall #3 (build state store before fetching)
**Research needed:** SKIP (well-documented patterns)

### Phase 2: Content Discovery & Fetching
**Rationale:** Need to list/filter posts before downloading; raw HTML storage critical for re-processing
**Delivers:** API client with rate limiting, discovery (pagination), fetcher (HTML download), raw HTML storage
**Addresses:** Bulk download (table stakes), incremental sync (table stakes)
**Avoids:** Pitfall #3 (raw HTML storage), Pitfall #4 (rate limiting from day one)
**Research needed:** SKIP (existing tools demonstrate patterns)

### Phase 3: Image Handling
**Rationale:** Offline reading requires local images; most complex part of transformation pipeline
**Delivers:** Concurrent image downloads, deduplication, local path management
**Addresses:** Image downloading (table stakes)
**Avoids:** Pitfall #2 (must handle srcset/source/a tags, CDN URL parsing)
**Research needed:** YES — Substack CDN URL structure, srcset parsing edge cases
**Note:** Critical phase gate — must pass offline test (disconnect network, verify images load)

### Phase 4: Markdown Conversion
**Rationale:** Core value delivery; Obsidian compatibility is key differentiator
**Delivers:** HTML → Markdown (Turndown), YAML frontmatter, image URL rewriting
**Addresses:** Markdown output (table stakes), basic frontmatter (table stakes)
**Avoids:** Pitfall #5 (Obsidian incompatibility), Pitfall #7 (HTML edge cases)
**Research needed:** SKIP for conversion (Turndown well-documented), YES for Obsidian-specific frontmatter schema
**Note:** Must test in real Obsidian vault, not generic Markdown viewer

### Phase 5: File Persistence
**Rationale:** Final stage of pipeline; filesystem organization affects user experience
**Delivers:** Atomic file writes, directory structure, slug generation, state updates
**Addresses:** Multi-author support (separate folders)
**Avoids:** Pitfall #6 (cross-platform filename safety)
**Research needed:** SKIP (standard filesystem patterns)

### Phase 6: Obsidian Integration (Differentiator)
**Rationale:** Post-MVP enhancement; key competitive advantage
**Delivers:** Wikilink conversion, rich YAML frontmatter, cross-reference preservation
**Addresses:** Obsidian formatting (differentiator), rich frontmatter (differentiator), wikilinks (differentiator)
**Avoids:** Generic output that doesn't leverage Obsidian features
**Research needed:** YES — Obsidian graph view requirements, Dataview plugin schema

### Phase 7: Polish & Reliability
**Rationale:** Production readiness; user experience enhancements
**Delivers:** Progress indicators, verbose logging, dry-run mode, error recovery
**Addresses:** Error handling (table stakes), change detection (competitive)
**Avoids:** Pitfall #11 (no progress indication), Pitfall #14 (poor error messages)
**Research needed:** SKIP (standard CLI patterns)

### Phase Ordering Rationale

- **Foundation first** (Phase 1): Can't fetch without auth; state store enables idempotent operations
- **Separate fetch from transform** (Phases 2-4): Pitfall #3 prevention, enables re-processing
- **Images before Markdown** (Phase 3 → 4): Transformer needs local image paths to rewrite URLs
- **Obsidian integration post-MVP** (Phase 6): Table stakes must work first; differentiator adds value
- **Polish last** (Phase 7): Progress bars nice but not blocking

**Critical path:** Phase 1 → 2 → 3 → 4 → 5 (MVP)
**Post-MVP value:** Phase 6 (Obsidian features) → Phase 7 (polish)

### Research Flags

**Needs deeper research during phase planning:**
- **Phase 3 (Image Handling):** Substack CDN URL structure, srcset with commas in parameters, responsive image handling
- **Phase 4 (Markdown Conversion):** Obsidian frontmatter schema for Dataview compatibility
- **Phase 6 (Obsidian Integration):** Graph view requirements, wikilink resolution algorithm, cross-reference detection

**Standard patterns (skip research-phase):**
- **Phase 1:** Config management, state stores, CLI frameworks (well-documented)
- **Phase 2:** HTTP clients, rate limiting, pagination (established patterns)
- **Phase 5:** Filesystem operations, slugification (standard practices)
- **Phase 7:** Progress indicators, logging (CLI best practices)

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Verified with existing projects, Context7 package ecosystem |
| Features | HIGH | Multiple reference implementations converge on same features |
| Architecture | HIGH | Analyzed 4+ production tools, clear patterns emerge |
| Pitfalls | HIGH | Documented failures in existing tools (sbstck-dl issues, community discussions) |

**Overall confidence: HIGH**

Research based on:
- 4+ existing Substack scrapers analyzed (sbstck-dl, Substack2Markdown, subsidian, substack-downloader)
- Official Substack + Obsidian documentation
- Unofficial Substack API reverse-engineering guides
- 2026 web scraping best practices
- npm ecosystem verification (package download stats, maintenance status)

### Gaps to Address

**During Phase 3 planning:**
- Exact Substack CDN URL structure (parameters, format variations)
- How srcset handles URLs with commas in query parameters
- Image format/quality variations served by CDN

**During Phase 4 planning:**
- Obsidian Dataview plugin expected frontmatter schema
- Tag format compatibility between Substack sections and Obsidian tags
- Date format expectations for Obsidian queries

**During Phase 6 planning:**
- Wikilink resolution for articles with duplicate titles
- Cross-reference detection algorithm for Substack internal links
- Graph view optimal folder structure

**Validation during implementation:**
- Actual Substack API endpoint stability (reverse-engineered, may change)
- Cookie lifetime (documented as ~3 months, need to verify)
- Rate limit thresholds (conservative 1 req/sec should be safe, but undocumented)

**Not critical for MVP, defer:**
- Video/audio extraction (high complexity, niche use case)
- Comment archiving (unofficial API, unclear value vs effort)
- Multi-publication batching (nice optimization, not essential)

## Sources

### Primary (HIGH confidence)
- [sbstck-dl GitHub](https://github.com/alexferrari88/sbstck-dl) — Production Go implementation, issue tracker shows real pitfalls
- [Substack2Markdown GitHub](https://github.com/timf34/Substack2Markdown) — Python implementation with HTML interface
- [subsidian GitHub](https://github.com/ddanielgal/subsidian) — Obsidian-specific tool (proves differentiation opportunity)
- [Substack unofficial API guide](https://iam.slys.dev/p/no-official-api-no-problem-how-i) — Reverse-engineered endpoints
- [Obsidian Flavored Markdown](https://help.obsidian.md/obsidian-flavored-markdown) — Official Obsidian docs
- [Turndown GitHub](https://github.com/mixmark-io/turndown) — HTML→Markdown library documentation
- [Commander.js docs](https://www.npmjs.com/package/commander) — CLI framework (238M weekly downloads)
- [conf npm package](https://www.npmjs.com/package/conf) — State management for CLIs
- [Rate limiting best practices 2026](https://substack.thewebscraping.club/p/rate-limit-scraping-exponential-backoff)
- [AWS backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)

### Secondary (MEDIUM confidence)
- [FreshRSS paywall detection](https://github.com/FreshRSS/FreshRSS/discussions/6667) — Community discussion on auth validation
- [Substack CDN URL structure](https://github.com/omnivore-app/omnivore/issues/4562) — GitHub issue documenting URL format
- [Web scraping infrastructure 2026](https://blog.apify.com/web-scraping-infrastructure/) — General patterns
- [Incremental scraping guide](https://stabler.tech/blog/how-to-perform-incremental-web-scraping) — State management patterns
- [Obsidian compatibility forum](https://forum.obsidian.md/t/universally-compatible-markdown-files/20015) — Markdown portability

### Tertiary (LOW confidence, needs validation)
- Substack cookie lifetime estimates (3 months from community, not official)
- Rate limit thresholds (inferred from existing tools, not documented by Substack)
- Image deduplication strategies (inferred from CDN structure, needs testing)

---
*Research completed: 2026-02-06*
*Ready for roadmap: yes*
