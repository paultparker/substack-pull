# Requirements: Substack Pull

**Defined:** 2026-02-06
**Core Value:** Reliably pull full article content from paid Substack subscriptions into a local, searchable Obsidian vault.

## v1 Requirements

### Authentication

- [ ] **AUTH-01**: User can provide Substack session cookie (`connect.sid` or `substack.sid`) for paid content access
- [ ] **AUTH-02**: Tool validates session cookie before syncing and warns if expired or invalid

### Content Sync

- [ ] **SYNC-01**: User can download all posts from a single Substack author's archive
- [ ] **SYNC-02**: Tool paginates through archive to fetch complete post list
- [ ] **SYNC-03**: Tool tracks downloaded articles and only fetches new posts on re-run
- [ ] **SYNC-04**: Tool rate-limits requests (1 req/sec) with exponential backoff on errors

### Output

- [ ] **OUT-01**: Articles are saved as Markdown files with YAML frontmatter (title, author, date, URL, tags)
- [ ] **OUT-02**: Markdown uses Obsidian wikilink format for internal references

### CLI

- [ ] **CLI-01**: User can run `substack-pull sync` to pull new articles
- [ ] **CLI-02**: Tool runs once and exits with proper exit codes (cron-friendly)
- [ ] **CLI-03**: User can run `substack-pull sync --dry-run` to preview without downloading

## v2 Requirements

### Media

- **IMG-01**: Tool downloads images locally and rewrites URLs to relative paths
- **IMG-02**: Tool handles all image reference types (src, srcset, source)

### Multi-Author

- **MULTI-01**: User can configure multiple Substack authors to pull from
- **MULTI-02**: Articles are organized by author in separate folders

### Advanced

- **ADV-01**: Tool stores raw HTML separately for re-processing
- **ADV-02**: Session cookie is stored encrypted (not plaintext)
- **ADV-03**: User can filter by date range (--after, --before)
- **ADV-04**: Tool detects updated posts and re-downloads

## Out of Scope

| Feature | Reason |
|---------|--------|
| Web UI or desktop app | CLI-only tool, Obsidian handles reading |
| Podcast/audio content | Text articles only for v1+ |
| Comment threads | Not core archival concern |
| Syncing deletions | Local copies persist if source removed |
| Real-time notifications | Pull-based, not push |
| Video/audio extraction | High complexity, defer indefinitely |
| Built-in reading interface | Obsidian is the reader |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| AUTH-01 | — | Pending |
| AUTH-02 | — | Pending |
| SYNC-01 | — | Pending |
| SYNC-02 | — | Pending |
| SYNC-03 | — | Pending |
| SYNC-04 | — | Pending |
| OUT-01 | — | Pending |
| OUT-02 | — | Pending |
| CLI-01 | — | Pending |
| CLI-02 | — | Pending |
| CLI-03 | — | Pending |

**Coverage:**
- v1 requirements: 11 total
- Mapped to phases: 0
- Unmapped: 11

---
*Requirements defined: 2026-02-06*
*Last updated: 2026-02-06 after initial definition*
