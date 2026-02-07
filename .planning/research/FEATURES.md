# Feature Landscape: Substack Article Pulling/Archiving Tools

**Domain:** CLI tools for Substack content archiving and local storage
**Researched:** 2026-02-06
**Confidence:** HIGH (based on multiple existing tools and official documentation)

## Executive Summary

Substack archiving tools exist in a well-defined ecosystem with clear table stakes (session cookie auth, markdown output, incremental downloads) and emerging differentiators (Obsidian-specific features, rich metadata, media handling). The space has matured from basic scrapers to sophisticated archival systems with resume capabilities, filtering, and multiple output formats.

**Critical insight:** Users don't just want content dumps—they want structured, searchable archives that integrate with their workflows (especially Obsidian). Tools that treat content as disposable fail; tools that preserve metadata, relationships, and media succeed.

---

## Table Stakes Features

Features users expect. Missing any of these = product feels incomplete or broken.

| Feature | Why Expected | Complexity | Implementation Notes |
|---------|--------------|------------|---------------------|
| **Session cookie authentication** | Only way to access paid content; all existing tools use this | Low | Accept `substack.sid` or `connect.sid` cookie values; cookie lasts 3 months |
| **Markdown output** | Standard format for archival, readable, tool-agnostic | Low | Convert HTML to clean markdown; preserve formatting |
| **Bulk download** | Users subscribe to prolific authors; need all posts | Medium | Iterate through archive pages; handle pagination |
| **Incremental/resume capability** | Downloads get interrupted; users add new posts over time | Medium | Track downloaded posts (by slug/ID); skip existing; detect new |
| **Image downloading** | Essential for offline reading; Substack images can disappear | Medium | Download images locally; update markdown refs; handle CDN URLs |
| **Basic filtering by date** | Users want recent posts or specific time ranges | Low | `--after` and `--before` flags with YYYY-MM-DD format |
| **Handle paywalled content** | Primary use case is accessing paid subscriptions | Low | Use session cookie; gracefully handle auth failures |
| **Multi-author support** | Users subscribe to multiple Substacks | Medium | Separate folders per author; config for multiple sources |
| **Error handling/retry** | Network issues, rate limits, API changes happen | Medium | Retry with backoff; continue on single post failure; log errors |

**Reference:** All major tools ([sbstck-dl](https://github.com/alexferrari88/sbstck-dl), [Substack2Markdown](https://github.com/timf34/Substack2Markdown), [substack-premium-scraper](https://github.com/yowmamasita/substack-premium-scraper)) include these features.

---

## Differentiators

Features that set products apart. Not expected, but highly valued by specific user segments.

| Feature | Value Proposition | Complexity | Target User | Notes |
|---------|-------------------|------------|-------------|-------|
| **Obsidian-specific formatting** | Converts internal links to wikilinks `[[Note]]`; enables graph view | Medium | Obsidian power users | Key differentiator vs generic tools ([subsidian](https://github.com/ddanielgal/subsidian)) |
| **Rich YAML frontmatter** | Preserves all metadata (author, date, tags, likes, comments count) for queries | Low-Medium | Power users who query with Dataview | Enables sophisticated filtering/organization |
| **File attachment downloads** | Substack posts can include PDFs, docs; preserve these | Medium | Researchers, archivists | Filter by extension; update references |
| **Video/audio extraction** | Many Substacks include podcasts, videos; users want these offline | High | Multimedia content consumers | Active pain point in 2025-2026 ([GitHub issues](https://github.com/yt-dlp/yt-dlp/issues/7936)) |
| **Comment archiving** | Preserve discussion context; some best insights are in comments | Medium | Community-focused users | Via unofficial API endpoints |
| **Smart rate limiting** | Avoid detection/bans while maximizing speed | Low | All users (invisible quality) | Default 2 req/sec; configurable |
| **HTML browsing interface** | Browse downloaded posts without opening files | Low-Medium | Non-technical users | Generates standalone HTML ([Substack2Markdown feature](https://github.com/timf34/Substack2Markdown)) |
| **Multiple output formats** | HTML, Markdown, plain text options | Low | Different workflow needs | HTML preserves exact formatting |
| **Image quality selection** | Balance storage vs quality (high/medium/low) | Low | Storage-conscious users | Substack serves 1456px, 848px, 424px versions |
| **Dry-run mode** | Preview what would be downloaded without downloading | Low | Cautious users, testing | Essential for confidence |
| **Verbose logging** | Detailed progress for troubleshooting | Low | All users when problems occur | Should be flag, not default |
| **Change detection** | Detect updated posts; re-download if changed | Medium | Completionists | Compare post modified dates |
| **Cross-linking preservation** | Maintain references between posts | Medium | Knowledge base builders | Essential for Obsidian graph view |
| **Tag/topic extraction** | Auto-categorize posts by content/Substack tags | Medium-High | Organizers | Use Substack's section/tag metadata |
| **Reading progress tracking** | Mark posts as read; sync across tools | Medium | Heavy readers | Via frontmatter; enables "unread" queries |

**Strategic recommendation:** Focus on Obsidian-specific features + rich metadata. This is an underserved niche with high willingness to pay.

---

## Anti-Features

Features to explicitly NOT build. Common mistakes or attractive nuisances.

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| **Built-in reading interface** | Obsidian/other tools do this better; maintenance burden | Export to user's preferred tool |
| **Web scraping without auth** | Limited to free posts; fragile; misses paid content | Require session cookie; fail clearly |
| **Custom markdown flavor** | Breaks compatibility with standard tools | Use CommonMark or GFM; add via frontmatter |
| **Automatic posting/syncing back to Substack** | Out of scope; users want archive not CMS | One-way pull only |
| **Social features (likes, shares, follows)** | Not an archival concern; Substack does this | Focus on content preservation |
| **Built-in search** | Obsidian/grep/spotlight do this better | Structure for external search tools |
| **GUI/web interface** | Complexity explosion; breaks CLI simplicity | Remain CLI-first; maybe TUI for interactivity |
| **Format conversion to other platforms** | Scope creep; each platform is a project | Export clean markdown; let others convert |
| **Content recommendation/discovery** | Not archival; requires complex ML | Let users organize/discover via Obsidian |
| **Real-time sync/notifications** | Users check Substack; this is for archival | Cron job or manual runs |
| **Email integration** | Substack already sends emails; duplicate work | Focus on post archival |
| **Payment/subscription management** | Substack handles this; out of scope | Assume active subscriptions |

**Philosophy:** This is an archival tool, not a Substack alternative. Stay focused on "pull and preserve" not "replicate and extend."

---

## Feature Dependencies

Understanding what must be built before what:

```
Foundation Layer (build first):
├─ Session cookie authentication
├─ Single post download
│  ├─ HTML to Markdown conversion
│  └─ Basic metadata extraction
└─ Error handling

Core Loop (enables bulk operations):
├─ Archive pagination
├─ Post listing/filtering
└─ Incremental download tracking
   └─ Requires: filesystem state or database

Media Handling (extends core):
├─ Image downloading
│  └─ Requires: markdown link rewriting
├─ File attachment downloads
│  └─ Requires: markdown link rewriting
└─ Video/audio extraction (optional, complex)
   └─ Requires: specialized libraries (yt-dlp)

Obsidian Integration (differentiation):
├─ YAML frontmatter generation
│  └─ Requires: metadata extraction
├─ Wikilink conversion
│  └─ Requires: post ID resolution, cross-reference detection
└─ Graph-compatible structure
   └─ Requires: wikilink conversion, folder organization

Multi-Author Support:
├─ Configuration management
│  └─ Separate folders per author
│  └─ Author metadata in frontmatter
└─ Batch operations across authors
```

**Critical path for MVP:** Foundation Layer → Core Loop → Image downloading → Basic frontmatter

**Defer to post-MVP:** Video/audio, comments, HTML interface, change detection

---

## MVP Recommendation

For a functional MVP targeting Obsidian users, prioritize:

### Must Have (Phase 1)
1. **Session cookie auth** - Can't access paid content without this
2. **Single post download to markdown** - Proves core functionality
3. **Image downloading** - Offline reading requires this
4. **Basic YAML frontmatter** - Title, author, date, URL minimum
5. **Multi-author config** - User has multiple subscriptions (stated requirement)
6. **Incremental downloads** - Don't re-download existing posts (stated requirement)

### Should Have (Phase 2)
7. **Rich YAML frontmatter** - Tags, sections, description, engagement metrics
8. **Wikilink conversion** - Obsidian graph view (key differentiator)
9. **Error handling/retry** - Production reliability
10. **Date filtering** - Common use case for catching up
11. **Verbose logging** - Debugging user issues

### Nice to Have (Phase 3+)
12. **File attachments** - Edge case but valuable when needed
13. **Change detection** - Authors edit posts sometimes
14. **Video/audio extraction** - High complexity, niche need
15. **Comments archiving** - Interesting but not core
16. **HTML browsing interface** - For non-Obsidian preview

### Explicitly Defer
- Built-in search (Obsidian does this)
- Real-time sync (manual/cron is sufficient)
- Social features (out of scope)
- Web interface (CLI-first philosophy)

---

## Pain Points in Existing Tools

Research revealed these common frustrations with current tools:

### Known Issues
1. **Video/audio support lacking** - Active GitHub issues; most tools don't handle embedded media ([yt-dlp issue #7936](https://github.com/yt-dlp/yt-dlp/issues/7936))
2. **Substack export breaks images** - Official export links to CDN; images lost if post deleted ([source](https://www.reallygoodbusinessideas.com/p/substack-backup))
3. **No incremental sync intelligence** - Tools re-download or require manual tracking
4. **Poor metadata preservation** - Most tools lose tags, sections, engagement data
5. **Generic markdown output** - Doesn't leverage Obsidian features (wikilinks, graph)
6. **No multi-author management** - Users manage separate scripts per Substack
7. **Fragile authentication** - Cookie expiry not handled gracefully

### Opportunities
- **Smart change detection** - Most tools don't detect updated posts
- **Obsidian-native features** - Only one tool ([subsidian](https://github.com/ddanielgal/subsidian)) attempts this
- **Rich frontmatter for queries** - Dataview users want this; nobody provides it
- **Graceful degradation** - Handle auth failures, network issues, missing images elegantly

---

## Domain-Specific Considerations

### Substack's Structure
- **Posts** have slugs (URL-safe IDs), publication dates, update dates
- **Sections** organize posts within a publication (like categories)
- **Authors** can have multiple publications; publications can have multiple authors
- **Unofficial API** exists; provides JSON metadata ([reverse-engineered](https://iam.slys.dev/p/no-official-api-no-problem-how-i))
- **Media hosted on CDN** (Substack/Amazon S3); can disappear if post deleted
- **Paywalled content** returns truncated HTML without auth; full content with valid cookie
- **Session cookies** last ~3 months; use `substack.sid` or `connect.sid` ([RSS-Bridge docs](https://rss-bridge.github.io/rss-bridge/Bridge_Specific/Substack.html))

### Obsidian Integration
- **Wikilinks** format: `[[Note Title]]` or `[[Note Title|Display Text]]`
- **YAML frontmatter** should include: `title`, `date`, `author`, `tags`, `url` minimum
- **Dataview plugin** queries on frontmatter fields (very popular)
- **Graph view** requires wikilinks; shows relationships visually
- **Daily notes** - potential integration for "posts from this day"
- **File naming** - avoid special chars; use slugs or sanitized titles
- **Folder structure** - one folder per author is cleanest

### Technical Constraints
- **Rate limiting** - Substack may throttle; default 2 req/sec is safe ([sbstck-dl default](https://github.com/alexferrari88/sbstck-dl))
- **Cookie expiry** - Handle gracefully; prompt for new cookie
- **Markdown conversion** - Use established libraries (Pandoc, Turndown, html2text)
- **Character encoding** - Always UTF-8 ([obsidian-export note](https://github.com/zoni/obsidian-export))
- **Image formats** - Substack serves JPEG, PNG, GIF, sometimes WebP
- **Relative vs absolute paths** - Obsidian supports both; relative is more portable

---

## Feature Complexity Matrix

Guide for roadmap prioritization:

| Feature | Complexity | User Value | Strategic Value | Priority |
|---------|-----------|------------|-----------------|----------|
| Session auth | Low | Critical | None | P0 |
| Markdown conversion | Low | Critical | None | P0 |
| Single post download | Low | Critical | None | P0 |
| Image downloading | Medium | High | Medium | P0 |
| Incremental sync | Medium | High | None | P0 |
| Multi-author config | Medium | High | None | P0 |
| Basic frontmatter | Low | Medium | None | P0 |
| Error handling | Medium | High | None | P1 |
| Rich frontmatter | Low | Medium | High (differentiator) | P1 |
| Wikilink conversion | Medium | Medium | High (differentiator) | P1 |
| Date filtering | Low | Medium | None | P1 |
| Verbose logging | Low | Medium | None | P1 |
| File attachments | Medium | Low | Low | P2 |
| Change detection | Medium | Low | Medium | P2 |
| Image quality options | Low | Low | None | P2 |
| Dry-run mode | Low | Medium | None | P2 |
| Video/audio extraction | High | Medium | Low | P3 |
| Comments archiving | Medium | Low | Low | P3 |
| HTML interface | Medium | Low | None | P3 |

**Key:**
- **P0:** MVP must-have
- **P1:** Post-MVP high value
- **P2:** Nice to have
- **P3:** Future consideration

---

## Competitive Landscape Summary

Based on research of existing tools:

| Tool | Strengths | Weaknesses | Target User |
|------|-----------|------------|-------------|
| [sbstck-dl](https://github.com/alexferrari88/sbstck-dl) | Mature, many formats, good filtering | Generic output; no Obsidian features | General archival |
| [Substack2Markdown](https://github.com/timf34/Substack2Markdown) | HTML interface, premium support | Browser automation (fragile), generic markdown | Non-technical users |
| [subsidian](https://github.com/ddanielgal/subsidian) | Obsidian wikilinks, graph view focus | Limited features beyond linking | Obsidian users |
| [substack-premium-scraper](https://github.com/yowmamasita/substack-premium-scraper) | Handles paid content well | Basic features only | Paid subscribers |

**Market gap:** No tool combines rich metadata + Obsidian-native features + robust incremental sync + media handling. This is the opportunity.

---

## Sources

### Official Documentation
- [Substack official export](https://support.substack.com/hc/en-us/articles/360037466012-How-do-I-export-my-posts)
- [Substack multi-author support](https://support.substack.com/hc/en-us/articles/360039016832-Can-my-Substack-publication-have-multiple-authors-or-contributors)
- [Substack video guide](https://support.substack.com/hc/en-us/articles/21093671091220-Guide-to-video-posts-on-Substack)
- [Obsidian markdown import](https://help.obsidian.md/import/markdown)
- [Obsidian YAML frontmatter](https://help.obsidian.md/Advanced+topics/YAML+front+matter)

### Existing Tools
- [sbstck-dl GitHub](https://github.com/alexferrari88/sbstck-dl)
- [Substack2Markdown GitHub](https://github.com/timf34/Substack2Markdown)
- [subsidian (Obsidian-specific)](https://github.com/ddanielgal/subsidian)
- [substack-premium-scraper](https://github.com/yowmamasita/substack-premium-scraper)
- [substack_api (unofficial)](https://github.com/NHagar/substack_api)

### Community Resources
- [Substack API reverse engineering](https://iam.slys.dev/p/no-official-api-no-problem-how-i)
- [Substack backup guide](https://www.reallygoodbusinessideas.com/p/substack-backup)
- [RSS-Bridge Substack auth](https://rss-bridge.github.io/rss-bridge/Bridge_Specific/Substack.html)
- [Obsidian integration discussion](https://forum.obsidian.md/t/integration-between-obsidian-and-substack/95770)
- [YAML frontmatter best practices](https://notes.nicolevanderhoeven.com/obsidian-playbook/Using+Obsidian/03+Linking+and+organizing/YAML+Frontmatter)

### GitHub Issues & Feature Requests
- [yt-dlp Substack video download](https://github.com/yt-dlp/yt-dlp/issues/7936)
- [Substack download tools topic](https://github.com/topics/substack-download)

---

## Research Confidence

| Area | Confidence | Basis |
|------|-----------|-------|
| Table stakes features | **HIGH** | Multiple existing tools converge on same features |
| Authentication methods | **HIGH** | Documented in multiple sources; verified in tools |
| Substack structure | **HIGH** | Official docs + unofficial API docs + existing implementations |
| Obsidian integration | **HIGH** | Official Obsidian docs + community best practices |
| Media handling | **MEDIUM** | Active development area; practices still emerging |
| Video/audio extraction | **MEDIUM** | Known pain point but complex; limited implementations |
| Market differentiation | **HIGH** | Clear gap between generic tools and Obsidian-native tools |

**Overall confidence: HIGH** - Well-established domain with multiple reference implementations and clear user needs.
