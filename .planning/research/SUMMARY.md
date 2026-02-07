# Project Research Summary

**Project:** Substack Pull
**Domain:** Authenticated content archiving CLI tool
**Researched:** 2026-02-06
**Confidence:** HIGH

## Executive Summary

Substack Pull is a CLI tool for downloading and archiving Substack articles into Obsidian vaults. Research across multiple existing tools (sbstck-dl, Substack2Markdown, subsidian) and the broader web scraping ecosystem reveals a well-established pattern: **pipeline architecture with session-cookie authentication, incremental state management, and multi-stage content transformation** (HTML → Markdown → Obsidian format).

The recommended approach is **TypeScript + Node.js 20** with a minimal dependency stack: Commander (CLI), Cheerio (HTML parsing), Turndown (Markdown conversion), and conf (state management). This balances developer experience, ecosystem maturity, and maintainability. The critical architectural decision is **storing raw HTML separately from processed Markdown** to enable re-processing when conversion bugs are fixed or Obsidian compatibility requirements change.

Key risks include **cookie expiration without detection** (causes silent data loss), **image URL replacement failures** (breaks offline reading), and **Obsidian incompatibility** (breaks graph view and metadata queries). All are mitigated through validation checkpoints, comprehensive image reference handling, and testing in actual Obsidian vaults.

## Key Findings

### Recommended Stack

TypeScript + Node.js 20 with ESM-first architecture provides the optimal balance for this CLI tool. Node.js 20 includes native fetch API (no HTTP client dependency) and stable ESM support. TypeScript 5.7+ adds type safety and modern build tooling support.

**Core technologies:**
- **Node.js 20 LTS + TypeScript 5.7+**: Runtime and language — excellent ecosystem for CLI tools, native fetch, type safety
- **Commander.js 12.x**: CLI framework — lightweight, 238M weekly downloads, simple declarative API
- **Cheerio 1.x**: HTML parsing — 10-20x faster than jsdom, perfect for static HTML (no JS execution needed)
- **Turndown 7.x + GFM plugin**: HTML→Markdown — industry standard, customizable for Obsidian compatibility
- **conf 13.x**: State management — atomic writes, encryption for session cookies, OS-standard config locations
- **tsup 8.x**: Build tool — zero-config bundler on esbuild, 10-100x faster than tsc
- **Vitest 4.x**: Testing — native ESM, 10-20x faster than Jest, out-of-box TypeScript support

**Why not Go or Python?** Go's single-binary distribution is attractive but TypeScript offers better ecosystem support for HTML/Markdown manipulation and easier future maintenance. Python has mature scraping libraries but Node.js provides better cross-platform CLI tooling and faster I/O performance.

**Total production dependencies:** 5 libraries (minimal surface area)

### Expected Features

Research reveals a clear division between table stakes (expected by all users) and differentiators (what sets this tool apart).

**Must have (table stakes):**
- Session cookie authentication — only way to access paid content; all existing tools use this
- Markdown output with frontmatter — standard format for archival and Obsidian integration
- Bulk download with pagination — users subscribe to prolific authors, need all posts
- Incremental/resume capability — track downloaded posts, skip existing, detect new
- Image downloading with local references — essential for offline reading; Substack CDN images can disappear
- Multi-author support — users subscribe to multiple Substacks, need separate folders
- Date filtering — common use case for catching up or specific time ranges
- Error handling with retry — network issues and rate limits happen; continue on single-post failures

**Should have (competitive differentiators):**
- **Obsidian-specific formatting** — wikilinks `[[Note]]`, rich YAML frontmatter for Dataview queries, graph-compatible structure
- **Rich metadata preservation** — author, date, tags, sections, engagement metrics (not just title)
- **Smart rate limiting** — exponential backoff, respect Retry-After headers, avoid detection
- **Change detection** — detect updated posts, re-download if author edits
- **Verbose logging and dry-run mode** — debugging and confidence building

**Defer (v2+):**
- Video/audio extraction — high complexity, active pain point but not MVP-critical
- Comment archiving — interesting but not core archival concern
- File attachments — edge case but valuable when needed
- HTML browsing interface — CLI-first philosophy; Obsidian handles reading

**Anti-features (explicitly avoid):**
- Built-in reading interface — maintenance burden; Obsidian is better
- Custom markdown flavor — breaks compatibility with standard tools
- Automatic posting back to Substack — out of scope
- Social features — not archival concern
- GUI/web interface — complexity explosion

### Architecture Approach

All successful Substack tools follow a **pipeline architecture**: authenticate → discover → fetch → transform → persist. Components have clear separation of concerns with well-defined interfaces.

**Major components:**
1. **Authentication Module** — manages session cookies, validates auth before sync, detects expiration
2. **API Client** — HTTP wrapper with rate limiting (1 req/sec), exponential backoff, retry logic
3. **State Store** — SQLite database tracking downloaded posts, last sync times, enabling idempotent operations
4. **Discovery Module** — lists posts via pagination, filters against state store to find new content
5. **Content Fetcher** — downloads HTML and images (5 concurrent max), stores raw HTML before processing
6. **Transformer** — converts HTML→Markdown, rewrites image URLs, generates Obsidian frontmatter
7. **Persister** — writes files to vault with proper organization, atomic operations, updates state after success
8. **Orchestrator** — coordinates workflow, handles errors gracefully (continue on non-critical failures)

**Key architectural patterns:**
- **Two-stage pipeline** — download raw HTML first, process separately (enables re-processing when bugs fixed)
- **Repository pattern** — abstract state storage behind interface (testable, swappable)
- **Idempotent operations** — safe to run multiple times, check state before fetching, atomic file writes
- **Graceful degradation** — continue on image failures, log warnings, abort only on critical errors (auth)
- **Rate limiting with exponential backoff** — start conservative (1 req/sec), back off on 429, respect Retry-After

**Build order:** Foundation (config, state, CLI) → API Layer (auth, HTTP client) → Pipeline (discovery, fetch, transform, persist) → Orchestration (tie everything together) → Polish (image dedup, advanced features)

### Critical Pitfalls

Analysis of existing projects reveals predictable failure patterns. Top 5 pitfalls that cause rewrites or silent data loss:

1. **Cookie expiration without detection** — tool continues running but downloads truncated free-only content; Substack returns HTTP 200 for paywalled content even without auth, just truncates. **Prevention:** Validate auth before each sync, check for "Read more" text and paywall indicators, warn after cookie age threshold (90 days).

2. **Image URL replacement failures** — images download locally but Markdown still references CDN URLs; worse, responsive images in `srcset` attributes remain unprocessed. Substack CDN URLs contain commas in parameters which break naive parsing. **Prevention:** Handle all reference types (`<img src>`, `srcset`, `<source>`, `<a>` wrappers), use URL-aware parser for srcset, test offline (disconnect network, verify images load).

3. **Storing only processed data (no raw HTML)** — when HTML→Markdown conversion has bugs, can't re-process without re-downloading (triggers rate limits, requires fresh cookies). **Prevention:** Two-stage pipeline — save raw HTML to separate directory, process separately, never modify raw files.

4. **No rate limiting / exponential backoff** — rapid requests trigger 429 errors or silent throttling; retry storms make it worse. **Prevention:** Token bucket rate limiter (1 req/sec conservative), exponential backoff on 429/503 (2s, 4s, 8s, cap at 60s), respect Retry-After header, add jitter to avoid thundering herd.

5. **Obsidian incompatible Markdown** — output looks fine in GitHub preview but breaks in Obsidian (tags not recognized, links don't work, frontmatter shows as text). **Prevention:** Test in actual Obsidian vault (not generic Markdown viewer), use YAML frontmatter format, wikilinks for internal references `[[note]]`, image references with Obsidian syntax `![[images/file.jpg]]`.

**Phase mapping:** Pitfall #1 must be addressed in Phase 1 (Authentication), #3 in Phase 2 (Fetching), #4 in Phase 2 (Fetching), #2 in Phase 3 (Images), #5 in Phase 4 (Markdown).

## Implications for Roadmap

Research strongly suggests a **5-phase approach** that respects dependencies, mitigates critical pitfalls, and delivers incrementally testable functionality.

### Phase 1: Foundation & Authentication
**Rationale:** Can't access paywalled content without authentication; must be rock-solid before building anything else. Cookie expiration detection prevents silent data loss (Pitfall #1).

**Delivers:**
- Session cookie extraction and storage (encrypted via conf)
- Authentication validation with known paywalled article
- Cookie expiration warning (after 90 days)
- Config management (YAML with validation)
- CLI scaffolding (Commander setup, basic commands)

**Addresses:**
- Table stakes: Session cookie auth
- Critical pitfall: Cookie expiration without detection

**Research needs:** Standard patterns, skip phase-specific research

### Phase 2: Content Discovery & State Management
**Rationale:** Must know what to download and what's already synced before fetching. State management enables idempotent operations (safe to re-run). Rate limiting prevents bans.

**Delivers:**
- API client with rate limiting (1 req/sec) and exponential backoff
- Post listing via archive endpoint (with pagination)
- State store (SQLite or conf) tracking downloaded posts
- Incremental sync (skip already-downloaded)
- Error handling framework (continue on failures, log details)

**Addresses:**
- Table stakes: Bulk download, incremental/resume capability
- Architecture: State Store, API Client, Discovery Module
- Critical pitfall: No rate limiting (Pitfall #4)

**Research needs:** Standard patterns, skip phase-specific research

### Phase 3: Content Fetching & Raw Storage
**Rationale:** Fetch HTML and images but DON'T process yet. Storing raw HTML enables re-processing when bugs are fixed (Pitfall #3). Two-stage pipeline is non-negotiable.

**Delivers:**
- HTML download for individual posts
- Raw HTML storage (separate from processed)
- Image discovery (parse all img, srcset, source tags)
- Image downloading (5 concurrent, with deduplication by content hash)
- Retry logic with exponential backoff

**Addresses:**
- Table stakes: Image downloading
- Architecture: Content Fetcher (two-stage pipeline)
- Critical pitfall: Storing only processed data (Pitfall #3)

**Research needs:** Standard patterns, skip phase-specific research

### Phase 4: Markdown Transformation & Obsidian Compatibility
**Rationale:** Convert HTML to Obsidian-compatible Markdown. Most complex phase due to edge cases and Obsidian-specific requirements (Pitfall #5). Must test in real Obsidian vault.

**Delivers:**
- HTML→Markdown conversion (Turndown with custom rules)
- Image URL rewriting (all reference types: src, srcset, source, wrappers)
- YAML frontmatter generation (title, author, date, url, tags, source)
- Obsidian wikilink format for internal references
- Handle edge cases (nested formatting, blockquotes, tables, embeds)

**Addresses:**
- Table stakes: Markdown output with frontmatter
- Architecture: Transformer Module
- Critical pitfall: Image URL replacement (Pitfall #2), Obsidian incompatibility (Pitfall #5)

**Research needs:** **NEEDS PHASE-SPECIFIC RESEARCH** — Obsidian frontmatter format evolves, wikilink rules have edge cases, image reference handling is complex (srcset with commas in CDN URLs)

### Phase 5: Multi-Author Support & Orchestration
**Rationale:** Tie everything together into working end-to-end sync. Add multi-author support (stated requirement). Polish user experience.

**Delivers:**
- Multi-author configuration (separate folders per author)
- Full sync orchestration (coordinate all modules)
- Progress indicators and status reporting
- Dry-run mode (preview without downloading)
- Verbose logging (for troubleshooting)
- Date filtering (--after, --before flags)

**Addresses:**
- Table stakes: Multi-author support, date filtering, error handling
- Architecture: Orchestrator Component
- Differentiators: Verbose logging, dry-run mode

**Research needs:** Standard patterns, skip phase-specific research

### Phase Ordering Rationale

- **Phase 1 first:** Authentication is prerequisite for all paywalled content access
- **Phase 2 before 3:** Must know what to fetch before fetching; state prevents re-downloads
- **Phase 3 before 4:** Raw HTML must be stored before processing; enables re-processing
- **Phase 4 standalone:** Complex transformation logic isolated from fetching; easiest to iterate on
- **Phase 5 last:** Orchestration requires all components working; multi-author adds minimal complexity

**Dependency chain:** Auth → (Discovery + State) → Fetch → Transform → Orchestrate

**Pitfall mitigation by phase:**
- Phase 1 addresses cookie expiration (Pitfall #1)
- Phase 2 addresses rate limiting (Pitfall #4)
- Phase 3 addresses raw storage (Pitfall #3)
- Phase 4 addresses image URLs (Pitfall #2) and Obsidian compatibility (Pitfall #5)

### Research Flags

**Phases needing deeper research during planning:**
- **Phase 4 (Markdown Transformation):** Complex domain with many edge cases; Obsidian format specifics evolve; image URL parsing has CDN-specific quirks (commas in srcset). Recommend `/gsd:research-phase` when starting Phase 4 planning.

**Phases with standard patterns (skip research):**
- **Phase 1:** Session cookie auth is well-documented; conf library handles storage
- **Phase 2:** API pagination, state management, rate limiting are standard web scraping patterns
- **Phase 3:** HTTP fetching and image downloading are standard patterns
- **Phase 5:** Orchestration is glue code; multi-author support is config management

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | **HIGH** | Multiple existing implementations converge on similar choices; TypeScript/Node.js ecosystem well-documented |
| Features | **HIGH** | Clear table stakes from multiple reference implementations; Obsidian-specific differentiators validated via official docs |
| Architecture | **HIGH** | Pipeline pattern confirmed across all analyzed projects; component boundaries proven in production |
| Pitfalls | **HIGH** | Failures documented in GitHub issues, release notes, and forum discussions; prevention strategies validated |

**Overall confidence: HIGH**

Research based on multiple production implementations (sbstck-dl, Substack2Markdown, subsidian), reverse-engineered API documentation, official Obsidian docs, and 2026 web scraping best practices. Stack choices verified via Context7 current ecosystem analysis.

### Gaps to Address

Areas where research was inconclusive or needs validation during implementation:

- **Substack API stability:** Unofficial/undocumented endpoints may change without warning. **Mitigation:** Version lock initially, monitor community for breaking changes, design API client for easy endpoint updates.

- **Obsidian frontmatter evolution:** Properties format changed in recent Obsidian versions. **Mitigation:** Test with latest Obsidian (1.7.x as of 2026), consult official docs during Phase 4, design frontmatter generation to be configurable.

- **Image CDN URL parsing edge cases:** Substack CDN URLs have complex parameters with commas in query strings. **Mitigation:** Build comprehensive test suite during Phase 4, handle all observed URL patterns, graceful fallback to original URL on parse failure.

- **Large archive performance (1000+ articles):** Initial sync could take hours. **Mitigation:** Load test with 500-1000 articles before considering MVP complete, add batching if needed (sync 50 posts, commit state, repeat).

- **Cross-platform filesystem compatibility:** Windows has different path limits and invalid characters than macOS/Linux. **Mitigation:** Test on Windows during Phase 5, use cross-platform path libraries, validate filename sanitization.

## Sources

### Primary (HIGH confidence)
- **STACK.md** — analyzed existing tools (sbstck-dl, Substack2Markdown), ecosystem comparison via npm-compare, official library docs
- **FEATURES.md** — comparative analysis of 4 production tools, official Substack/Obsidian documentation, community discussions
- **ARCHITECTURE.md** — codebase analysis of sbstck-dl, Substack2Markdown, substack-downloader; reverse-engineered API docs
- **PITFALLS.md** — GitHub issues, release notes, forum discussions documenting actual failures

### Secondary (MEDIUM confidence)
- [Substack API reverse engineering](https://iam.slys.dev/p/no-official-api-no-problem-how-i) — unofficial API endpoints
- [Rate limiting best practices 2026](https://substack.thewebscraping.club/p/rate-limit-scraping-exponential-backoff) — exponential backoff strategies
- [Web scraping infrastructure 2026](https://blog.apify.com/web-scraping-infrastructure/) — raw data storage rationale
- [Obsidian Flavored Markdown](https://help.obsidian.md/obsidian-flavored-markdown) — official Obsidian documentation
- [Turndown GitHub](https://github.com/mixmark-io/turndown) — HTML→Markdown library documentation
- [Commander.js](https://www.npmjs.com/package/commander) — CLI framework (238M weekly downloads)
- [conf npm package](https://www.npmjs.com/package/conf) — State management for CLIs
- [AWS backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) — resilient retry strategies

### Tertiary (LOW confidence, needs validation)
- Substack cookie lifetime estimates (3 months from community, not official)
- Rate limit thresholds (inferred from existing tools at 1 req/sec, not documented by Substack)
- Image deduplication strategies (inferred from CDN structure, needs testing)

---
*Research completed: 2026-02-06*
*Ready for roadmap: YES*
