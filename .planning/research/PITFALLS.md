# Domain Pitfalls: Substack Article Pulling

**Domain:** CLI tool for authenticated Substack article downloading
**Researched:** 2026-02-06
**Overall Confidence:** HIGH (based on existing project analysis and 2026 web scraping practices)

## Executive Summary

Substack scraping projects share a predictable failure pattern: they work initially on free content with simple HTML structures, then break on paywalled content, rate limiting, image handling, and Markdown conversion edge cases. The critical mistake is treating Substack as a static content source rather than a dynamic, authenticated API with anti-scraping protections.

**Most Common Rewrite Trigger:** Authentication token expiration without detection, causing silent failures where the tool appears to work but downloads incomplete (free-only) content.

---

## Critical Pitfalls

Mistakes that cause rewrites, silent data loss, or major architectural changes.

### Pitfall 1: Cookie Authentication Without Expiration Detection

**What goes wrong:** The tool uses `connect.sid` or `substack.sid` cookies for authentication but doesn't detect when they expire. The tool continues running, successfully downloading free content, but silently fails to access paywalled sections. Users don't realize they're getting incomplete data until much later.

**Why it happens:**
- Substack returns HTTP 200 for paywalled content even without authentication (it just truncates the content)
- No clear "authentication failed" signal
- Developers test with fresh cookies and don't experience expiration

**Consequences:**
- Silent data loss (incomplete article downloads)
- User trust erosion ("I thought I had the full article")
- Difficult to debug ("it worked yesterday")
- Need to re-download entire archive when discovered

**Prevention:**
```bash
# Check for paywall indicators in responses
# Look for: "Read more" text, paywall-title div class, truncated content
# Validate authentication before each session
# Store cookie creation timestamp and warn after N days
```

**Detection warning signs:**
- Downloads complete but articles are shorter than expected
- Presence of "Read more" links in Markdown output
- Users reporting "missing content" after initial success
- No error messages but incomplete data

**Phase impact:** Phase 1 (Authentication) MUST include expiration detection and validation, not just cookie extraction.

**Sources:**
- [Substack API cookie authentication](https://iam.slys.dev/p/no-official-api-no-problem-how-i) - MEDIUM confidence
- [FreshRSS discussion on paywalled content detection](https://github.com/FreshRSS/FreshRSS/discussions/6667) - HIGH confidence

---

### Pitfall 2: Image URL Reference Replacement Failure

**What goes wrong:** Images download successfully to local filesystem, but HTML/Markdown still references Substack's CDN URLs (`substackcdn.com`). When viewed offline or after Substack changes CDN structure, images break. Even worse: image URLs in `srcset` attributes and `<source>` tags remain unprocessed, causing broken responsive images.

**Why it happens:**
- Developers only replace `<img src>` attributes, missing `srcset`, `<source>`, and `<a>` tag image links
- Substack CDN URLs contain commas in parameters (e.g., `w_424,c_limit,f_auto,q_auto:good`) which break naive comma-based `srcset` parsing
- Image download happens in one pass, URL replacement in another, with async timing issues

**Consequences:**
- Offline reading fails (primary use case broken)
- Vault becomes dependent on Substack CDN availability
- Responsive images completely broken (blank spaces in mobile view)
- Need to re-download and re-process entire archive

**Prevention:**
```javascript
// WRONG: Only handling img src
document.querySelectorAll('img').forEach(img => {
  img.src = localPath;
});

// RIGHT: Handle all image references
// - <img src="...">
// - <img srcset="...">
// - <source srcset="...">
// - <a href="..."><img></a> (image links)
// Parse srcset with URL-aware parser (commas in URLs!)
```

**Detection warning signs:**
- Images work initially but break later
- Mobile/responsive images show blank spaces
- Image links still point to substackcdn.com
- srcset attributes unchanged after processing

**Phase impact:** Phase 3 (Image Handling) must handle ALL image reference types before considering complete. Add integration test: disconnect network, verify all images load.

**Sources:**
- [sbstck-dl image URL issues](https://github.com/alexferrari88/sbstck-dl/releases) - HIGH confidence
- [Substack CDN URL structure](https://github.com/omnivore-app/omnivore/issues/4562) - HIGH confidence

---

### Pitfall 3: Storing Only Processed Data (No Raw HTML)

**What goes wrong:** Tool downloads HTML, immediately converts to Markdown, and only stores the Markdown. When HTML-to-Markdown conversion has bugs (and it ALWAYS does initially), or when Obsidian compatibility issues emerge, there's no way to re-process without re-downloading from Substack (re-triggering rate limits, requiring fresh cookies).

**Why it happens:**
- "Disk space is cheap" sounds wasteful
- Developers want clean output directory
- Processing pipeline combines download + convert in single step
- Testing focuses on happy path, not re-processing

**Consequences:**
- Every conversion bug fix requires re-downloading entire archive
- Re-downloading triggers rate limits
- Can't experiment with different Markdown converters
- Can't fix issues for paywalled content without fresh auth
- Lost ability to track what Substack changed over time

**Prevention:**
```bash
# ARCHITECTURE:
# .planning/articles/
#   raw/
#     article-slug.html        # Original HTML, never modified
#     article-slug.meta.json   # Original metadata
#   processed/
#     article-slug.md          # Converted Markdown
#     images/                  # Local images
```

**Detection warning signs:**
- Markdown has formatting issues but can't re-process
- Need to re-download to fix converter bug
- Rate limiting prevents fixing old content
- Lost data when Substack updates article

**Phase impact:** Phase 2 (Content Fetching) must separate download from processing. Two-stage pipeline is non-negotiable.

**Sources:**
- [Web scraping infrastructure lessons (2026)](https://blog.apify.com/web-scraping-infrastructure/) - HIGH confidence
- [Why I rebuilt my scraping infrastructure](https://thescraper.substack.com/p/why-i-rebuilt-my-scraping-infrastructure) - MEDIUM confidence

---

### Pitfall 4: No Rate Limiting / Exponential Backoff

**What goes wrong:** Tool makes rapid sequential requests to Substack (one article per second or faster). Substack's API returns 429 (rate limited) or silently throttles responses. Tool either crashes, retries immediately (making it worse), or doesn't detect the throttling.

**Why it happens:**
- "It's just one user, not a scraper" mentality
- Testing with small archives (5-10 articles) where rate limiting doesn't trigger
- No experience with production scraping anti-patterns
- Retry logic without backoff

**Consequences:**
- IP ban or account flag
- Partial downloads with silent failures
- Cascade failure: retry storms make rate limiting worse
- Substack may tighten rate limits for all users if abuse is detected

**Prevention:**
```javascript
// Implement:
// 1. Base rate limiting (e.g., max 1 request per 2 seconds)
// 2. Exponential backoff on 429/503 (2s, 4s, 8s, 16s, cap at 60s)
// 3. Jitter to avoid thundering herd
// 4. Respect Retry-After header if provided
// 5. Circuit breaker: stop after N consecutive failures

const backoff = Math.min(60, baseDelay * Math.pow(2, attemptNumber)) + jitter();
```

**Detection warning signs:**
- 429 status codes in logs
- Downloads slow to a crawl mid-run
- Intermittent failures that resolve by waiting
- "Connection reset" or timeout errors

**Phase impact:** Phase 2 (Content Fetching) MUST include rate limiting from day one, not added later. Load test with 100+ articles.

**Sources:**
- [Rate limiting with exponential backoff (2026)](https://substack.thewebscraping.club/p/rate-limit-scraping-exponential-backoff) - HIGH confidence
- [OpenAI rate limits guide](https://platform.openai.com/docs/guides/rate-limits) - HIGH confidence (general best practices)
- [AWS backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) - HIGH confidence

---

### Pitfall 5: Obsidian Incompatible Markdown

**What goes wrong:** HTML-to-Markdown conversion produces standard Markdown that looks fine in preview but breaks in Obsidian. Specific issues: wikilinks vs standard links, tag format differences, property frontmatter format, internal link handling for filenames with spaces.

**Why it happens:**
- Testing with generic Markdown preview tools (GitHub, VS Code)
- Not testing in actual Obsidian vault
- "Markdown is portable" assumption
- Using converters optimized for static sites, not Obsidian

**Consequences:**
- Links between articles don't work
- Tags aren't recognized by Obsidian
- Metadata not accessible in Obsidian queries
- Need to manually fix hundreds of files
- Users abandon tool for manual copy-paste

**Prevention:**
```markdown
# OBSIDIAN-SPECIFIC REQUIREMENTS:

# 1. Frontmatter format
---
title: "Article Title"
author: "Author Name"
date: 2026-02-06
tags: [tag1, tag2]
source: https://...
---

# 2. Internal links for cross-references
[[other-article-name]]  # NOT [other article](other-article.md)

# 3. Image references
![[images/article-slug/image.jpg]]  # Obsidian wikilink style

# 4. Filename safety for cross-platform sync
# Avoid: / \ : * ? " < > |
# Windows path length limit: 260 chars
```

**Detection warning signs:**
- Tags don't show in Obsidian tag pane
- Links appear as plain text, not clickable
- Frontmatter shows as text, not properties
- Search doesn't find expected metadata
- Works in preview but not in Obsidian

**Phase impact:** Phase 4 (Markdown Conversion) must test in real Obsidian vault, not generic Markdown viewer. Add integration test: import to Obsidian, verify tags/links work.

**Sources:**
- [Obsidian Flavored Markdown documentation](https://help.obsidian.md/obsidian-flavored-markdown) - HIGH confidence
- [Obsidian Changelog (2026)](https://obsidian.md/changelog/) - HIGH confidence
- [Obsidian compatibility discussion](https://forum.obsidian.md/t/universally-compatible-markdown-files/20015) - MEDIUM confidence

---

## Moderate Pitfalls

Mistakes that cause delays, frustration, or technical debt but are recoverable.

### Pitfall 6: Filename Generation from Article Titles

**What goes wrong:** Article titles become filenames directly: "Why I Love Pizza 🍕!" → `Why I Love Pizza 🍕!.md`. Fails on Windows (invalid chars), hits path length limits, breaks URLs, creates duplicate filenames for similar titles.

**Prevention:**
```javascript
// Slug generation rules:
// 1. Lowercase
// 2. Replace spaces with hyphens
// 3. Remove emojis and special chars: / \ : * ? " < > |
// 4. Limit length (Windows has 260 char path limit)
// 5. Handle collisions (append -2, -3, etc.)
// 6. Store original title in frontmatter

function slugify(title) {
  return title
    .toLowerCase()
    .replace(/[^\w\s-]/g, '') // Remove special chars
    .replace(/\s+/g, '-')      // Spaces to hyphens
    .slice(0, 200)             // Length limit
    .replace(/^-+|-+$/g, '');  // Trim hyphens
}
```

**Detection:** Files fail to create on Windows, duplicate filename errors, broken cross-platform sync.

**Sources:**
- [Cross-platform path safety](https://thelinuxcode.com/create-a-file-path-with-variables-in-python-cross-platform-safe-and-maintainable/) - HIGH confidence
- [Path traversal prevention](https://portswigger.net/web-security/file-path-traversal) - HIGH confidence

---

### Pitfall 7: HTML-to-Markdown Edge Cases

**What goes wrong:** Common HTML structures break conversion: nested formatting (`<strong><em>text</em></strong>` generates too many `*`), blockquotes with complex nesting, tables with merged cells, code blocks with syntax highlighting classes, inline HTML that should stay HTML.

**Prevention:**
```javascript
// Use battle-tested converter with custom rules:
// - Turndown (JavaScript) with Obsidian plugin
// - html2text (Python) with custom handlers
// - Pandoc (if heavier dependency is acceptable)

// Custom rules needed:
// 1. Preserve inline HTML for complex elements
// 2. Flatten unnecessary nesting
// 3. Handle <figure>/<figcaption> (common in Substack)
// 4. Convert <button> subscribe widgets to text/remove
// 5. Handle embedded tweets/videos (keep iframe or convert to link)
```

**Detection:** Random formatting corruption, missing emphasis, broken blockquotes, garbled tables.

**Sources:**
- [Turndown edge cases](https://github.com/mixmark-io/turndown) - HIGH confidence
- [HTML to Markdown edge case support (2026)](https://html-to-markdown.com/edge-cases) - MEDIUM confidence

---

### Pitfall 8: Incremental Download State Management

**What goes wrong:** Tool doesn't properly track what's been downloaded. Either re-downloads everything on each run (slow, triggers rate limits) or misses updates to existing articles. State stored in memory so crashes lose progress.

**Prevention:**
```javascript
// State management requirements:
// 1. Persistent state file (.planning/state.json)
// 2. Track: article URL, last download date, content hash
// 3. Detect updates: compare published_at or content hash
// 4. Resume capability: partial downloads marked in state
// 5. Idempotent: safe to re-run, won't duplicate

// State file structure:
{
  "articles": {
    "article-slug": {
      "url": "https://...",
      "downloadedAt": "2026-02-06T10:00:00Z",
      "contentHash": "sha256:...",
      "lastModified": "2026-02-05T15:30:00Z"
    }
  },
  "lastFullSync": "2026-02-06T10:00:00Z"
}
```

**Detection:** Re-downloading same articles, missing new content, state lost after crash.

**Sources:**
- [Incremental web scraping (2026)](https://stabler.tech/blog/how-to-perform-incremental-web-scraping) - HIGH confidence
- [State of web scraping 2026](https://blog.apify.com/web-scraping-report-2026/) - HIGH confidence

---

### Pitfall 9: Paywalled vs Free Content Detection

**What goes wrong:** Tool can't reliably distinguish between free articles, paywalled articles accessed with auth, and paywalled articles where auth failed. Results in: downloading truncated content without warning, or skipping accessible paywalled content.

**Prevention:**
```javascript
// Detection signals:
// 1. "Read more" text in content
// 2. <div class="paywall-title"> present
// 3. Content length < expected (compare to word count API)
// 4. Specific truncation markers in HTML
// 5. API metadata: `audience: "only_paid"`

// Validation:
// - If article marked as paid in API but content short → AUTH FAILURE
// - If article marked as free but has paywall indicators → SITE CHANGE
// - Log all detection decisions for debugging
```

**Detection:** Unexpectedly short articles, "Read more" in Markdown output, user reports of missing content.

**Sources:**
- [FreshRSS paywall detection discussion](https://github.com/FreshRSS/FreshRSS/discussions/6667) - HIGH confidence
- [Substack paywalled content issues](https://elizlaraki.substack.com/p/substacks-paywall-problem) - MEDIUM confidence

---

### Pitfall 10: Image Download Without Deduplication

**What goes wrong:** Same image used in multiple articles downloads multiple times. Wastes bandwidth, disk space, and violates rate limiting (same image URL hit repeatedly). Worse: different CDN URLs for same image (different sizes/formats) not detected as duplicates.

**Prevention:**
```javascript
// Image deduplication strategy:
// 1. Extract base image ID from CDN URL
//    https://substackcdn.com/.../https://substack-post-media.s3.../<ID>.jpeg
// 2. Store images by ID, not by CDN URL
// 3. Cache downloaded images by content hash
// 4. Multiple articles reference same local image
// 5. Handle CDN transformations (w_1456 vs w_800) → keep highest quality

// Directory structure:
// images/
//   by-id/
//     abc123.jpeg  # Original image by ID
//   by-article/
//     article-slug/ → symlink to ../by-id/abc123.jpeg
```

**Detection:** Images/ directory much larger than expected, same image downloaded multiple times, high bandwidth usage.

**Sources:**
- [Substack CDN URL structure](https://github.com/omnivore-app/omnivore/issues/4562) - HIGH confidence
- [sbstck-dl image handling](https://github.com/alexferrari88/sbstck-dl) - HIGH confidence

---

## Minor Pitfalls

Mistakes that cause annoyance but are easily fixable.

### Pitfall 11: No Progress Indication

**What goes wrong:** CLI runs silently for minutes/hours. Users don't know if it's working or hung. Kill process assuming it's stuck, losing progress.

**Prevention:** Implement progress bars, status messages, ETA, verbose mode for debugging.

**Detection:** User frustration, repeated "is it working?" questions, unnecessary kills.

---

### Pitfall 12: Metadata Loss

**What goes wrong:** Article title, author, publish date, tags extracted from HTML but not stored in Markdown frontmatter. Makes Obsidian queries and organization impossible.

**Prevention:** Extract all metadata from Substack API (richer than HTML), store in YAML frontmatter, include original URL for reference.

**Detection:** Can't filter/search by author or date in Obsidian, missing metadata in graph view.

---

### Pitfall 13: Embedded Content Handling

**What goes wrong:** Substack articles embed tweets, YouTube videos, Spotify podcasts via iframe/script. HTML-to-Markdown strips these completely or leaves broken HTML.

**Prevention:** Detect embeds, convert to Markdown links with preview text: `[Embedded Tweet](https://twitter.com/...)`.

**Detection:** Blank spaces where embeds were, broken HTML in Markdown.

---

### Pitfall 14: Error Messages Without Context

**What goes wrong:** Error: "Failed to download article". User doesn't know which article, why it failed, or what to do.

**Prevention:**
```bash
# GOOD error message:
Error downloading article: "Why I Love Pizza"
  URL: https://example.substack.com/p/why-i-love-pizza
  Status: 429 Too Many Requests
  Action: Waiting 30s before retry (attempt 2/5)
  Suggestion: If this persists, check rate limit settings
```

**Detection:** Issues with vague error reports, can't debug user problems, repeated questions about same error.

---

### Pitfall 15: Testing Only with Small Archives

**What goes wrong:** Tool tested with 5-10 articles, works perfectly. User runs on 500-article archive, hits rate limits, memory issues, filesystem limits, connection timeouts.

**Prevention:** Load test with 100+ articles, simulate rate limiting (local proxy), test connection failures (disconnect mid-run).

**Detection:** "Works on my machine" but fails in production, scaling issues discovered by users.

---

## Phase-Specific Warnings

Mapping pitfalls to roadmap phases for prevention during development.

| Phase | Likely Pitfall | Mitigation | Priority |
|-------|---------------|------------|----------|
| Phase 1: Authentication | #1 Cookie expiration without detection | Implement validation, expiration warning | CRITICAL |
| Phase 2: Content Fetching | #3 No raw HTML storage | Two-stage pipeline: download → process | CRITICAL |
| Phase 2: Content Fetching | #4 No rate limiting | Exponential backoff from day one | CRITICAL |
| Phase 2: Content Fetching | #8 State management | Persistent state file, idempotent operations | HIGH |
| Phase 2: Content Fetching | #9 Paywall detection | Validate auth with known paywalled article | HIGH |
| Phase 3: Image Handling | #2 Image URL replacement | Handle srcset, source, a tags; parse CDN URLs correctly | CRITICAL |
| Phase 3: Image Handling | #10 Image deduplication | Store by content hash or image ID | MEDIUM |
| Phase 4: Markdown Conversion | #5 Obsidian incompatibility | Test in real Obsidian vault | CRITICAL |
| Phase 4: Markdown Conversion | #7 HTML edge cases | Use Turndown with custom rules | HIGH |
| Phase 4: Markdown Conversion | #13 Embedded content | Convert to Markdown links | LOW |
| Phase 5: Filesystem | #6 Filename generation | Slugify with cross-platform safety | HIGH |
| Phase 5: Filesystem | #12 Metadata storage | YAML frontmatter with all API metadata | MEDIUM |
| All Phases | #11 Progress indication | Status messages, progress bars | LOW |
| All Phases | #14 Error messages | Contextual error messages | MEDIUM |
| All Phases | #15 Load testing | Test with 100+ articles | HIGH |

---

## Anti-Patterns from Existing Projects

Documented mistakes from real Substack scraping tools (sbstck-dl, substack-downloader, Substack2Markdown):

### Anti-Pattern 1: Single-Pass Processing

```javascript
// WRONG: Download → convert → write in single function
async function downloadArticle(url) {
  const html = await fetch(url);
  const markdown = convertToMarkdown(html);
  await writeFile('article.md', markdown);
  // Lost raw HTML! Can't re-process if converter has bugs
}

// RIGHT: Separate download from processing
async function downloadArticle(url) {
  const html = await fetch(url);
  await writeFile('raw/article.html', html);
  return html;
}

async function processArticle(articleId) {
  const html = await readFile(`raw/${articleId}.html`);
  const markdown = convertToMarkdown(html);
  await writeFile(`processed/${articleId}.md`, markdown);
}
```

### Anti-Pattern 2: Assuming Authentication Works

```javascript
// WRONG: Cookie provided → assume all paywalled content accessible
const cookie = getCookie();
const response = await fetch(articleUrl, { headers: { Cookie: cookie } });
// Never checks if response is truncated

// RIGHT: Validate authentication with known paywalled article
async function validateAuth(cookie) {
  const testUrl = 'https://known-paywalled-article.com';
  const response = await fetch(testUrl, { headers: { Cookie: cookie } });
  const html = await response.text();

  if (html.includes('Read more') || html.includes('paywall-title')) {
    throw new Error('Authentication invalid: cannot access paywalled content');
  }
}
```

### Anti-Pattern 3: Hardcoded Delays Instead of Smart Rate Limiting

```javascript
// WRONG: Fixed delay between requests
for (const article of articles) {
  await downloadArticle(article);
  await sleep(1000); // Always 1 second, even if rate limited
}

// RIGHT: Exponential backoff on rate limit signals
async function downloadWithBackoff(url, attempt = 0) {
  const response = await fetch(url);

  if (response.status === 429) {
    const delay = Math.min(60000, 1000 * Math.pow(2, attempt)) + jitter();
    console.log(`Rate limited, waiting ${delay}ms...`);
    await sleep(delay);
    return downloadWithBackoff(url, attempt + 1);
  }

  return response;
}
```

---

## Research Confidence Assessment

| Area | Confidence | Reason |
|------|-----------|--------|
| Cookie authentication issues | HIGH | Multiple existing projects document same issues |
| Image URL handling | HIGH | Specific bugs documented in sbstck-dl releases |
| Rate limiting | HIGH | 2026 web scraping best practices well-documented |
| HTML-to-Markdown edge cases | MEDIUM | General web scraping knowledge, Turndown documentation |
| Obsidian compatibility | HIGH | Official Obsidian documentation, 2026 changelog |
| State management | HIGH | 2026 incremental scraping best practices |
| Paywall detection | MEDIUM | Community discussion, no official API documentation |

---

## Validation Recommendations

Before considering each phase complete, validate against these pitfalls:

**Phase 1 (Auth) Checklist:**
- [ ] Cookie expiration detected and warned
- [ ] Auth validated with known paywalled article
- [ ] Clear error message when auth fails
- [ ] Cookie storage secure (not committed to git)

**Phase 2 (Fetching) Checklist:**
- [ ] Raw HTML stored separately from processed Markdown
- [ ] Rate limiting with exponential backoff implemented
- [ ] State file tracks downloads, survives crashes
- [ ] Load tested with 100+ articles
- [ ] Paywalled content detected and validated

**Phase 3 (Images) Checklist:**
- [ ] All image reference types handled (src, srcset, source, a)
- [ ] CDN URLs with commas parsed correctly
- [ ] Local image paths replace all CDN URLs
- [ ] Offline test: disconnect network, verify images load
- [ ] Image deduplication implemented

**Phase 4 (Markdown) Checklist:**
- [ ] Tested in real Obsidian vault (not generic preview)
- [ ] Frontmatter recognized by Obsidian
- [ ] Tags appear in Obsidian tag pane
- [ ] Internal links work between articles
- [ ] HTML edge cases tested (nested formatting, blockquotes, tables)

**Phase 5 (Filesystem) Checklist:**
- [ ] Filenames safe for Windows, macOS, Linux
- [ ] Path length under 260 chars (Windows limit)
- [ ] Collision handling (duplicate slugs)
- [ ] Metadata in frontmatter
- [ ] Cross-platform sync tested (Obsidian iCloud/Dropbox)

---

## Sources and References

### High Confidence Sources
- [Substack API reverse engineering](https://iam.slys.dev/p/no-official-api-no-problem-how-i)
- [sbstck-dl GitHub releases](https://github.com/alexferrari88/sbstck-dl/releases)
- [Rate limiting with exponential backoff (2026)](https://substack.thewebscraping.club/p/rate-limit-scraping-exponential-backoff)
- [OpenAI rate limits guide](https://platform.openai.com/docs/guides/rate-limits)
- [AWS backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Web scraping infrastructure (2026)](https://blog.apify.com/web-scraping-infrastructure/)
- [Incremental web scraping guide](https://stabler.tech/blog/how-to-perform-incremental-web-scraping)
- [State of web scraping 2026](https://blog.apify.com/web-scraping-report-2026/)
- [Obsidian Flavored Markdown](https://help.obsidian.md/obsidian-flavored-markdown)
- [Obsidian Changelog 2026](https://obsidian.md/changelog/)
- [Turndown HTML-to-Markdown converter](https://github.com/mixmark-io/turndown)
- [Path traversal prevention](https://portswigger.net/web-security/file-path-traversal)
- [Cross-platform file paths](https://thelinuxcode.com/create-a-file-path-with-variables-in-python-cross-platform-safe-and-maintainable/)

### Medium Confidence Sources
- [FreshRSS paywalled content discussion](https://github.com/FreshRSS/FreshRSS/discussions/6667)
- [Substack's paywall problem](https://elizlaraki.substack.com/p/substacks-paywall-problem)
- [Omnivore image proxy issue](https://github.com/omnivore-app/omnivore/issues/4562)
- [HTML-to-Markdown edge cases](https://html-to-markdown.com/edge-cases)
- [Obsidian compatibility forum](https://forum.obsidian.md/t/universally-compatible-markdown-files/20015)
- [Web scraping infrastructure lessons](https://thescraper.substack.com/p/why-i-rebuilt-my-scraping-infrastructure)

### Low Confidence Sources (WebSearch only, not verified)
- Substack Data Breach 2026 reports (mentioned but not relevant to technical pitfalls)
- Generic web scraping tutorials (2026 content but not Substack-specific)

---

## Final Notes

**This document is a living artifact.** As development progresses, update with:
- Actual bugs encountered
- Performance issues discovered
- User-reported problems
- Solutions that worked/didn't work

**Not covered in this research (need phase-specific investigation):**
- Specific Substack API endpoint changes (undocumented API may change)
- Performance optimization for very large archives (1000+ articles)
- Handling of Substack-specific features (polls, threads, comments)
- Multi-publication support (multiple Substacks in one vault)

**Most valuable lessons from existing projects:**
1. Store raw data before processing (enables re-processing)
2. Validate authentication continuously (don't assume it works)
3. Test in production environment (Obsidian vault, not generic viewer)
4. Rate limiting is non-negotiable (implement from day one)
5. Image handling is complex (srcset, CDN URLs, deduplication)
