# Architecture Patterns for Substack Article Pulling Tools

**Domain:** Substack content scraping/archiving CLI tools
**Researched:** 2026-02-06
**Confidence:** MEDIUM-HIGH

## Executive Summary

Substack article pulling tools follow a consistent pipeline architecture: authenticate → discover → fetch → transform → persist. Analysis of production tools (sbstck-dl, Substack2Markdown, substack-downloader) reveals a common pattern of modular components with clear separation of concerns. The architecture must handle authentication state, rate limiting, incremental updates, HTML-to-Markdown conversion, and local file organization.

## Recommended Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         CLI Layer                           │
│  (Command parsing, config loading, user interaction)        │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Orchestrator/Controller                   │
│  (Coordinates workflow, manages error recovery)              │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│ Auth Module  │   │ API Client   │   │ State Store  │
│              │   │              │   │              │
│ - Cookie mgmt│   │ - Rate limit │   │ - Track sync │
│ - Session    │   │ - Retry      │   │ - Dedup      │
│   validation │   │ - Error hdl  │   │ - History    │
└──────────────┘   └──────────────┘   └──────────────┘
                            │
                            ▼
                    ┌──────────────┐
                    │  Discovery   │
                    │              │
                    │ - List posts │
                    │ - Filter new │
                    │ - Paginate   │
                    └──────────────┘
                            │
                            ▼
                    ┌──────────────┐
                    │   Fetcher    │
                    │              │
                    │ - Get HTML   │
                    │ - Download   │
                    │   images     │
                    └──────────────┘
                            │
                            ▼
                    ┌──────────────┐
                    │  Transformer │
                    │              │
                    │ - HTML→MD    │
                    │ - Image URLs │
                    │ - Frontmatter│
                    └──────────────┘
                            │
                            ▼
                    ┌──────────────┐
                    │   Persister  │
                    │              │
                    │ - File write │
                    │ - Dir struct │
                    │ - Metadata   │
                    └──────────────┘
```

## Component Boundaries

### 1. CLI Layer
**Responsibility:** User interface, command parsing, configuration loading
**Inputs:** Command-line arguments, config files
**Outputs:** Commands to orchestrator
**Communicates with:** Orchestrator, Config Store

**Implementation notes:**
- Use established CLI framework (Cobra for Go, Click/Typer for Python, Commander for Node.js)
- Support both interactive and non-interactive modes (cron-friendly)
- Provide clear progress indicators (progress bars, status messages)
- Exit codes: 0 = success, 1 = user error, 2 = system error

**Example commands:**
- `substack-pull sync` - Pull new articles
- `substack-pull list` - Show configured publications
- `substack-pull init` - Setup wizard
- `substack-pull status` - Show sync state

### 2. Orchestrator/Controller
**Responsibility:** Workflow coordination, error recovery, logging
**Inputs:** High-level commands
**Outputs:** Coordinated execution across modules
**Communicates with:** All components

**Implementation notes:**
- Implements the main sync workflow
- Handles graceful shutdown (respect SIGTERM for cron jobs)
- Aggregates errors and decides on retry vs abort
- Maintains transaction-like semantics (partial success handling)

**Key workflows:**
```
SYNC WORKFLOW:
1. Validate authentication
2. For each configured publication:
   a. Discover posts (with pagination)
   b. Filter against state store (skip already-pulled)
   c. Fetch HTML content
   d. Download images
   e. Transform to Markdown
   f. Persist to disk
   g. Update state store
3. Report summary (X new, Y failed, Z skipped)

ERROR RECOVERY:
- Post fetch failure: Log, continue to next post
- Image download failure: Continue with broken image link
- State store corruption: Warn, rebuild from filesystem
- Auth failure: Abort immediately
```

### 3. Authentication Module
**Responsibility:** Manage Substack session authentication
**Inputs:** Cookie value or credentials
**Outputs:** Authenticated session for API client
**Communicates with:** API Client, Config Store

**Implementation notes:**
- Substack uses cookie-based auth with `connect.sid` session cookie
- Cookie obtained via browser DevTools (user copies from logged-in session)
- No official OAuth flow available
- Session validation: Make test API call to `/api/v1/profile`
- Store encrypted cookie in config (keyring/OS credential store preferred)

**Auth flow:**
```
1. User provides connect.sid cookie
2. Module validates by fetching /api/v1/profile
3. If valid: Store cookie, proceed
4. If invalid: Error with instructions to get new cookie
5. On subsequent runs: Revalidate before sync
6. If expired: Notify user, abort
```

**Security considerations:**
- Never log cookie values
- File-based storage: chmod 600 on config file
- Consider OS keyring (macOS Keychain, Windows Credential Manager, Linux Secret Service)

### 4. API Client
**Responsibility:** HTTP communication with Substack's internal API
**Inputs:** API requests with auth headers
**Outputs:** JSON responses, HTML content
**Communicates with:** Auth Module, Rate Limiter

**Implementation notes:**
- Substack has unofficial/undocumented API endpoints (reverse-engineered)
- Key endpoints:
  - `GET /api/v1/profile` - User profile validation
  - `GET /api/v1/archive?sort=new&search=&offset=X&limit=Y` - List posts (paginated)
  - `GET /p/{slug}` - Individual post HTML
  - `GET /api/v1/posts/{post_id}` - Post metadata (JSON)
- Rate limiting: Conservative approach (1 request/second recommended)
- Retry strategy: Exponential backoff with jitter
- Timeout: 30s for API calls, 60s for large HTML pages

**Rate limiting pattern:**
```
Token bucket algorithm:
- Refill rate: 1 token/second
- Burst capacity: 5 tokens
- Wait if bucket empty

Retry logic:
- 429 (rate limit): Parse Retry-After header, wait, retry
- 5xx (server error): Exponential backoff (1s, 2s, 4s, 8s, abort)
- Connection errors: 3 retries with backoff
- 401/403 (auth): No retry, abort immediately
```

**Libraries:**
- Go: `golang.org/x/time/rate`, `github.com/hashicorp/go-retryablehttp`
- Python: `ratelimit`, `tenacity`, `httpx` (async support)
- Node.js: `bottleneck`, `axios-retry`

### 5. State Store
**Responsibility:** Track what has been synced, prevent duplicates
**Inputs:** Post IDs, sync timestamps
**Outputs:** Already-synced post list
**Communicates with:** Orchestrator, Persister

**Implementation notes:**
- Purpose: Idempotent sync (running twice doesn't duplicate)
- Storage: SQLite database (simple, embedded, transactional)
- Location: `{vault}/.substack-pull/state.db` or `~/.config/substack-pull/state.db`

**Schema:**
```sql
CREATE TABLE publications (
    id INTEGER PRIMARY KEY,
    subdomain TEXT UNIQUE NOT NULL,
    name TEXT,
    last_sync_at TIMESTAMP
);

CREATE TABLE posts (
    id INTEGER PRIMARY KEY,
    publication_id INTEGER REFERENCES publications(id),
    post_id TEXT NOT NULL, -- Substack's post ID
    slug TEXT NOT NULL,
    title TEXT,
    published_at TIMESTAMP,
    synced_at TIMESTAMP,
    file_path TEXT, -- Relative path in vault
    UNIQUE(publication_id, post_id)
);

CREATE TABLE images (
    id INTEGER PRIMARY KEY,
    post_id INTEGER REFERENCES posts(id),
    url TEXT NOT NULL,
    local_path TEXT,
    downloaded_at TIMESTAMP
);
```

**Operations:**
- `GetUnsyncedPosts(publication, since)` - Find posts not in database
- `MarkSynced(post_id, file_path)` - Record successful sync
- `RebuildFromFilesystem()` - Recovery if database corrupted
- `GetSyncStatus()` - Summary for status command

**Alternative (simpler):**
- JSON file with post IDs: `{publication: [post_id1, post_id2, ...]}`
- Trade-off: Simpler but less queryable, no transaction safety

### 6. Discovery Module
**Responsibility:** List available posts from publications
**Inputs:** Publication subdomain, filters
**Outputs:** List of post metadata
**Communicates with:** API Client, State Store

**Implementation notes:**
- Substack archive endpoint supports pagination
- Default pagination: 12 posts per page
- Need to paginate through all pages for complete list
- Filter logic: Compare against state store to find new posts

**Discovery algorithm:**
```
1. Fetch page 0 (offset=0, limit=12)
2. Parse post IDs and metadata
3. Check state store for each post
4. If post exists and unchanged: Skip
5. If post new or updated: Add to fetch queue
6. If page has more results: Increment offset, goto 1
7. Return fetch queue
```

**Optimization:**
- Stop pagination early if configured (e.g., "only check last 50 posts")
- Support date filtering (only sync posts after date X)
- Incremental mode: Stop when encountering already-synced post (assumes chronological)

### 7. Content Fetcher
**Responsibility:** Download HTML content and embedded images
**Inputs:** Post URLs, image URLs
**Outputs:** Raw HTML, image files
**Communicates with:** API Client, Filesystem

**Implementation notes:**
- Post HTML: Fetch from `/p/{slug}` endpoint
- Extract article content from HTML (usually in `<article>` or `.post-content`)
- Image discovery: Parse `<img>` tags from HTML
- Image download: Parallel downloads with concurrency limit (5 concurrent max)

**Image handling:**
```
For each <img src="URL">:
1. Download image to temp location
2. Compute content hash (SHA256) for deduplication
3. Determine final path: {vault}/.images/{publication}/{hash}{ext}
4. Move from temp to final location
5. Record URL → local_path mapping
6. Pass to transformer for link rewriting
```

**Error handling:**
- Image 404: Log warning, keep original URL in markdown
- Image timeout: Retry once, then keep original URL
- Disk full: Abort sync with clear error

### 8. Transformer Module
**Responsibility:** Convert HTML to Obsidian-compatible Markdown
**Inputs:** HTML content, image URL mappings, post metadata
**Outputs:** Markdown with frontmatter
**Communicates with:** Persister

**Implementation notes:**
- HTML-to-Markdown library selection (in priority order):
  1. **Go:** `github.com/JohannesKaufmann/html-to-markdown` (active, configurable)
  2. **Python:** `markdownify` or `html2text` (mature, widely used)
  3. **Node.js:** `turndown` (popular) or `@kreuzberg/html-to-markdown-node` (high-performance Rust binding)

**Transformation pipeline:**
```
1. Extract metadata (title, author, date, URL)
2. Clean HTML (remove Substack chrome, ads, footers)
3. Convert HTML → Markdown
4. Rewrite image URLs:
   - External URL: https://substackcdn.com/image/xyz.jpg
   - Local path: .images/{publication}/abc123.jpg (relative to vault root)
5. Add frontmatter
6. Return complete markdown document
```

**Frontmatter format (Obsidian-compatible YAML):**
```yaml
---
title: "Article Title Here"
author: "Author Name"
source: "Publication Name"
published: 2026-02-06
url: https://publication.substack.com/p/article-slug
tags:
  - substack
  - publication-name
synced: 2026-02-06T10:30:00Z
---
```

**Markdown cleanup:**
- Preserve code blocks with language hints
- Maintain heading hierarchy
- Keep link text and URLs
- Handle nested lists correctly
- Strip tracking parameters from links
- Normalize whitespace (no trailing spaces, single blank line between sections)

**Edge cases:**
- Embedded tweets: Convert to blockquote with link
- Substack embeds (videos, audio): Convert to link with description
- Footnotes: Preserve with Markdown footnote syntax
- Math equations: Preserve LaTeX if present

### 9. Persister Module
**Responsibility:** Write markdown files to disk with proper organization
**Inputs:** Markdown content, metadata
**Outputs:** Files in vault
**Communicates with:** Filesystem, State Store

**Implementation notes:**
- File organization pattern:
  ```
  {vault}/
    Substack/
      {publication-name}/
        article-slug-here.md
        another-article.md
      .images/
        {publication-name}/
          abc123.jpg
          def456.png
    .substack-pull/
      state.db
      config.yaml
  ```

**Alternative organization (by date):**
```
{vault}/
  Substack/
    {publication-name}/
      2026/
        2026-02-06-article-slug.md
        2026-02-05-another.md
```

**File write protocol:**
1. Check if file already exists
2. If exists and unchanged: Skip
3. If exists and changed:
   - Option A: Overwrite (simple)
   - Option B: Create timestamped backup (safer)
   - Option C: Use git if vault is a repo (ideal)
4. Write to temp file first
5. Atomic rename to final location
6. Set appropriate permissions (644)
7. Update state store

**Filename generation:**
- Base: URL slug (e.g., "how-to-build-saas")
- Sanitize: Remove special chars, limit length
- Collision handling: Append `-2`, `-3`, etc.
- Max length: 100 characters (filesystem limits)

**Idempotency guarantee:**
- Same post synced twice → same file content
- Use content hash to detect changes
- Only update state store after successful write

### 10. Configuration Management
**Responsibility:** Load and validate user settings
**Inputs:** Config files, environment variables
**Outputs:** Validated configuration object
**Communicates with:** All components

**Configuration structure:**
```yaml
# ~/.config/substack-pull/config.yaml
vault_path: /Users/user/Documents/Obsidian/MainVault
output_directory: Substack  # Relative to vault_path

publications:
  - subdomain: astralcodexten
    name: Astral Codex Ten
    enabled: true
  - subdomain: stratechery
    name: Stratechery
    enabled: true

auth:
  cookie_encrypted: <encrypted-connect.sid>

sync:
  incremental: true  # Stop when hitting already-synced post
  max_posts_per_run: 100
  image_download: true
  rate_limit_rps: 1.0  # Requests per second

output:
  format: markdown
  frontmatter: true
  image_links: relative  # relative or absolute
  filename_pattern: "{slug}"  # or "{date}-{slug}"
```

**Configuration sources (in priority order):**
1. Command-line flags (highest priority)
2. Environment variables (e.g., `SUBSTACK_PULL_VAULT_PATH`)
3. Config file (`~/.config/substack-pull/config.yaml`)
4. Defaults (lowest priority)

**Validation:**
- Vault path exists and is writable
- At least one publication configured
- Cookie is set and non-empty
- Rate limit is positive number

## Data Flow

### Primary Sync Flow

```
USER COMMAND
    │
    ▼
[CLI Parser] ─────────> [Config Loader]
    │                         │
    │                         ▼
    │                   [Config Object]
    │                         │
    ▼                         │
[Orchestrator] <──────────────┘
    │
    │ 1. Validate auth
    ├──> [Auth Module] ──> [API Client] ──> Substack API
    │                                             │
    │ 2. Discover posts                           │
    ├──> [Discovery] ──> [API Client] ────────────┘
    │         │                 │
    │         │                 ▼
    │         │           [Post List JSON]
    │         │                 │
    │         └────> [State Store] ──> Filter new posts
    │                      │
    │ 3. For each new post │
    ├──> [Fetcher] <───────┘
    │         │
    │         ├──> Fetch HTML ──> [API Client] ──> Substack
    │         │         │
    │         │         ▼
    │         │    [Raw HTML]
    │         │         │
    │         └──> Download images ──> [Filesystem]
    │                   │
    │                   ▼
    │              [Image Files]
    │                   │
    │ 4. Transform      │
    ├──> [Transformer] <┘
    │         │
    │         ├──> HTML→Markdown
    │         ├──> Rewrite image URLs
    │         └──> Add frontmatter
    │                   │
    │                   ▼
    │            [Markdown Document]
    │                   │
    │ 5. Persist        │
    ├──> [Persister] <──┘
    │         │
    │         ├──> Write file ──> [Filesystem]
    │         └──> Update state ──> [State Store]
    │
    ▼
[Summary Report] ──> STDOUT
```

### State Transitions

```
Post States:
┌─────────────┐
│  UNKNOWN    │  (Not in state store)
└─────────────┘
       │
       │ Discovered
       ▼
┌─────────────┐
│  PENDING    │  (Queued for fetch)
└─────────────┘
       │
       │ Fetched
       ▼
┌─────────────┐
│ TRANSFORMING│  (HTML→MD conversion)
└─────────────┘
       │
       │ Persisted
       ▼
┌─────────────┐
│   SYNCED    │  (In state store + on disk)
└─────────────┘
       │
       │ Post updated on Substack
       ▼
┌─────────────┐
│   STALE     │  (Needs re-sync)
└─────────────┘

Error States:
┌─────────────┐
│ FETCH_FAILED│  (HTTP error, retry later)
└─────────────┘
┌─────────────┐
│ PARSE_FAILED│  (Malformed HTML, skip)
└─────────────┘
┌─────────────┐
│ WRITE_FAILED│  (Disk error, abort)
└─────────────┘
```

## Architecture Patterns to Follow

### Pattern 1: Pipeline Architecture
**What:** Process data through sequential stages (fetch → transform → persist)
**When:** Clear data transformations with distinct responsibilities
**Why:** Enables testability, allows stage replacement, clear error boundaries

**Example (pseudo-code):**
```go
type Pipeline struct {
    stages []Stage
}

type Stage interface {
    Process(input any) (output any, err error)
}

// Usage
pipeline := NewPipeline(
    FetchStage{client: apiClient},
    TransformStage{converter: htmlToMD},
    PersistStage{writer: fileWriter},
)

for _, post := range posts {
    if err := pipeline.Run(post); err != nil {
        log.Error("Pipeline failed for %s: %v", post.ID, err)
    }
}
```

### Pattern 2: Repository Pattern for State
**What:** Abstract persistence layer behind interface
**When:** Need to swap storage backends (SQLite → Postgres, JSON file)
**Why:** Testability (mock state store), flexibility (change backends later)

**Example:**
```go
type StateRepository interface {
    GetSyncedPosts(publicationID string) ([]string, error)
    MarkSynced(post Post) error
    GetSyncStatus() (SyncStatus, error)
}

// Implementation 1: SQLite
type SQLiteState struct { db *sql.DB }

// Implementation 2: JSON file
type JSONFileState struct { path string }

// Test mock
type MockState struct { posts map[string]bool }
```

### Pattern 3: Retry with Exponential Backoff
**What:** Retry failed operations with increasing delays
**When:** Transient failures (network, rate limits, server errors)
**Why:** Resilience to temporary issues without overwhelming the server

**Example:**
```python
from tenacity import retry, wait_exponential, stop_after_attempt

@retry(
    wait=wait_exponential(multiplier=1, min=1, max=60),
    stop=stop_after_attempt(5)
)
def fetch_post(url):
    response = requests.get(url, timeout=30)
    response.raise_for_status()
    return response.text
```

### Pattern 4: Idempotent Operations
**What:** Running the operation multiple times produces the same result
**When:** Cron jobs, unreliable networks, recovery scenarios
**Why:** Safe to retry, can recover from partial failures

**Implementation strategies:**
- Content-based: Hash file content, only write if changed
- State-based: Check state store before fetching
- Atomic operations: Write to temp file, atomic rename
- Transaction boundaries: All-or-nothing for related operations

**Example:**
```python
def sync_post_idempotent(post_id):
    # Check state first
    if state_store.is_synced(post_id):
        return "already_synced"

    # Fetch content
    content = fetch_post(post_id)

    # Transform
    markdown = transform_to_markdown(content)

    # Atomic write
    temp_file = write_to_temp(markdown)
    final_path = get_final_path(post_id)
    os.rename(temp_file, final_path)  # Atomic on POSIX

    # Update state last (after success)
    state_store.mark_synced(post_id, final_path)

    return "synced"
```

### Pattern 5: Graceful Degradation
**What:** Continue operation even if non-critical components fail
**When:** Image downloads, metadata enrichment, optional features
**Why:** Partial success better than total failure

**Example:**
```go
func syncPost(post Post) error {
    // Critical: Must succeed or abort
    html, err := fetcher.GetHTML(post.URL)
    if err != nil {
        return fmt.Errorf("fetch failed: %w", err)
    }

    // Non-critical: Best effort
    images := []Image{}
    for _, imgURL := range extractImages(html) {
        img, err := fetcher.DownloadImage(imgURL)
        if err != nil {
            log.Warn("Image download failed: %v", err)
            continue  // Keep going
        }
        images = append(images, img)
    }

    // Critical: Must succeed
    markdown := transformer.Convert(html, images)
    if err := persister.Write(markdown); err != nil {
        return fmt.Errorf("write failed: %w", err)
    }

    return nil
}
```

### Pattern 6: Configuration Injection
**What:** Pass configuration as dependencies, not globals
**When:** Building testable, reusable components
**Why:** Testability, flexibility, explicit dependencies

**Example:**
```typescript
// Bad: Global config
const API_KEY = process.env.SUBSTACK_COOKIE;

function fetchPost(url: string) {
    return axios.get(url, { headers: { Cookie: API_KEY }});
}

// Good: Injected config
interface APIClientConfig {
    cookie: string;
    rateLimit: number;
}

class APIClient {
    constructor(private config: APIClientConfig) {}

    async fetchPost(url: string) {
        await this.rateLimiter.acquire();
        return axios.get(url, {
            headers: { Cookie: this.config.cookie }
        });
    }
}
```

## Anti-Patterns to Avoid

### Anti-Pattern 1: Monolithic Sync Function
**What:** Single 1000-line function that does everything
**Why bad:** Untestable, hard to debug, can't reuse components, tight coupling
**Instead:** Break into focused functions/classes per responsibility

**Example of problem:**
```python
def sync_substack():  # 1000 lines
    # Parse args
    # Load config
    # Authenticate
    # List posts
    # For each post:
    #   Fetch HTML
    #   Download images
    #   Convert to markdown
    #   Write file
    # Update state
    # ... everything in one function
```

**Better:**
```python
def main():
    config = load_config()
    api_client = APIClient(config.cookie)
    state = StateStore(config.db_path)
    orchestrator = SyncOrchestrator(api_client, state)
    orchestrator.sync_all(config.publications)
```

### Anti-Pattern 2: Ignoring Rate Limits
**What:** Hammering API with requests as fast as possible
**Why bad:** IP ban, account suspension, 429 errors, poor citizenship
**Instead:** Implement token bucket rate limiter (1 req/sec conservative)

**Example of problem:**
```python
for post in posts:
    fetch(post.url)  # 100 requests in 1 second
```

**Better:**
```python
rate_limiter = RateLimiter(requests_per_second=1)

for post in posts:
    rate_limiter.acquire()  # Blocks if too fast
    fetch(post.url)
```

### Anti-Pattern 3: Storing Passwords in Config
**What:** Putting credentials in plaintext YAML/JSON files
**Why bad:** Security risk, accidental commits, poor security posture
**Instead:** Use OS credential store (Keychain, Credential Manager) or prompt for cookie

**Example of problem:**
```yaml
# config.yaml
auth:
  email: user@example.com
  password: MyPassword123  # DON'T DO THIS
  cookie: connect.sid=abc123  # Also bad if plaintext
```

**Better:**
```python
import keyring

# Store
keyring.set_password("substack-pull", "cookie", cookie_value)

# Retrieve
cookie = keyring.get_password("substack-pull", "cookie")
```

### Anti-Pattern 4: No Error Recovery
**What:** First error aborts entire sync, no partial progress saved
**Why bad:** Transient errors waste work, can't resume, frustrating UX
**Instead:** Continue on non-critical errors, save progress incrementally

**Example of problem:**
```python
posts = discover_posts()  # 100 posts
for post in posts:
    sync_post(post)  # Error on post 50 → lose all work
```

**Better:**
```python
posts = discover_posts()
results = {"success": 0, "failed": 0, "skipped": 0}

for post in posts:
    try:
        sync_post(post)
        state.mark_synced(post.id)  # Save progress immediately
        results["success"] += 1
    except CriticalError:
        log.error(f"Post {post.id} failed: {e}")
        results["failed"] += 1
        # Continue to next post

print(f"Synced: {results['success']}, Failed: {results['failed']}")
```

### Anti-Pattern 5: Brittle HTML Parsing
**What:** Using regex or string operations to parse HTML
**Why bad:** HTML is complex, edge cases break parsing, maintainability nightmare
**Instead:** Use proper HTML parsing library (BeautifulSoup, goquery, cheerio)

**Example of problem:**
```python
# Don't do this
title = re.search(r'<h1>(.*?)</h1>', html).group(1)
```

**Better:**
```python
from bs4 import BeautifulSoup

soup = BeautifulSoup(html, 'html.parser')
title = soup.find('h1').get_text()
```

### Anti-Pattern 6: Blocking on Image Downloads
**What:** Downloading images sequentially, one at a time
**Why bad:** Slow, wastes time, 100 images = 100× the wait
**Instead:** Concurrent downloads with concurrency limit (e.g., 5 parallel)

**Example of problem:**
```python
for img_url in image_urls:  # 100 images
    download(img_url)  # 1 second each = 100 seconds
```

**Better:**
```python
from concurrent.futures import ThreadPoolExecutor, as_completed

with ThreadPoolExecutor(max_workers=5) as executor:
    futures = [executor.submit(download, url) for url in image_urls]
    for future in as_completed(futures):
        try:
            result = future.result()
        except Exception as e:
            log.warning(f"Image download failed: {e}")
```

### Anti-Pattern 7: No Progress Indicators
**What:** Silent operation with no feedback for long-running syncs
**Why bad:** User doesn't know if it's working or frozen, poor UX
**Instead:** Progress bars, status messages, verbose logging option

**Example of problem:**
```python
sync_all_posts()  # Silent for 5 minutes
```

**Better:**
```python
from tqdm import tqdm

posts = discover_posts()
for post in tqdm(posts, desc="Syncing posts"):
    sync_post(post)
```

## Scalability Considerations

### At 10 Posts (Minimal Use)
**Constraints:** None
**Approach:**
- Simple in-memory state (no database needed)
- Sequential processing
- No rate limiting needed
- JSON file for state

### At 100 Posts (Typical Use)
**Constraints:** First sync may take 5-10 minutes
**Approach:**
- SQLite for state management
- Rate limiting at 1 req/sec (avoid 429 errors)
- Concurrent image downloads (5 parallel)
- Progress indicators required
- Incremental sync (state store prevents re-download)

**Estimated performance:**
- 100 posts × 1 second (rate limit) = 100 seconds minimum
- Plus HTML download, conversion, write time
- First sync: ~5 minutes
- Subsequent syncs: <1 minute (only new posts)

### At 1,000 Posts (Power User)
**Constraints:** First sync could take 30-60 minutes
**Approach:**
- Same architecture works
- Pagination becomes important (don't load all posts in memory)
- Consider batching (sync 50 posts, commit state, repeat)
- Streaming processing (don't hold all posts in memory)
- May want background mode (detached from terminal)

**Optimizations:**
- Incremental mode: Stop when hitting synced post (assumes chronological)
- Parallel publication sync (if multiple publications)
- Database indexing (post_id, publication_id)

### At 10,000+ Posts (Archivist)
**Constraints:** Hours-long first sync, multi-GB storage
**Approach:**
- Architecture still holds, but needs optimizations:
  - Distributed rate limiter (if running multiple instances)
  - Database connection pooling
  - Filesystem organization (subdirectories to avoid too many files in one dir)
  - Consider compression for old posts
  - Incremental backup strategy

**Not recommended for this architecture:**
- 100K+ posts: Need distributed system, queues (Celery/RabbitMQ), parallel workers
- Real-time updates: Need webhooks, streaming API (Substack doesn't provide)

## Build Order and Dependencies

### Phase 1: Foundation (No dependencies)
Build these components first as they have no dependencies:

1. **Config Management**
   - Load YAML config
   - Validate structure
   - Test: Various invalid configs

2. **State Store Interface**
   - Define repository interface
   - SQLite implementation
   - Test: CRUD operations

3. **CLI Parser**
   - Command structure
   - Help text
   - Test: Argument parsing

**Exit criteria:** Can load config, store/retrieve state, parse commands

### Phase 2: API Layer (Depends on Phase 1)
Build HTTP communication components:

4. **Auth Module**
   - Cookie storage/retrieval
   - Session validation
   - Test: Mock API validation call

5. **API Client**
   - HTTP client wrapper
   - Rate limiting
   - Retry logic
   - Test: Mock Substack responses

**Exit criteria:** Can authenticate, make rate-limited API calls, handle retries

### Phase 3: Core Pipeline (Depends on Phase 2)
Build the data transformation pipeline:

6. **Discovery Module**
   - Fetch post list with pagination
   - Test: Mock API responses with multiple pages

7. **Content Fetcher**
   - Fetch HTML
   - Extract images
   - Test: Sample HTML documents

8. **Transformer**
   - HTML-to-Markdown conversion
   - Frontmatter generation
   - Image URL rewriting
   - Test: Sample HTML → expected Markdown

9. **Persister**
   - File writing
   - Directory creation
   - Atomic operations
   - Test: Write files, verify content

**Exit criteria:** Can fetch a post, convert to Markdown, write to disk

### Phase 4: Orchestration (Depends on Phase 3)
Tie everything together:

10. **Orchestrator**
    - Main sync workflow
    - Error handling
    - Progress reporting
    - Test: End-to-end with mocks

11. **CLI Commands**
    - Wire orchestrator to CLI
    - Implement all commands (sync, list, status, init)
    - Test: Integration tests

**Exit criteria:** Working CLI that can sync posts end-to-end

### Phase 5: Polish (Optional)
Enhancements and quality of life:

12. **Image Downloads**
    - Concurrent downloading
    - Content hashing for deduplication
    - Test: Download images, verify files

13. **Advanced Features**
    - Interactive setup wizard
    - Dry-run mode
    - Custom frontmatter templates
    - Test: Feature-specific tests

**Exit criteria:** Production-ready tool with all features

### Dependency Graph

```
Phase 1 (Foundation):
    Config ───┐
    State ────┼───> Phase 2
    CLI ──────┘

Phase 2 (API Layer):
    Auth ─────┐
    API ──────┴───> Phase 3

Phase 3 (Pipeline):
    Discovery ┐
    Fetcher ──┼──> Phase 4
    Transform ┤
    Persister ┘

Phase 4 (Orchestration):
    Orchestrator ───> Phase 5
    CLI Commands ────┘

Phase 5 (Polish):
    Images
    Advanced Features
```

### Testing Strategy by Phase

**Phase 1-3:** Unit tests with mocks
- Mock API responses
- Mock filesystem
- Test each component in isolation

**Phase 4:** Integration tests
- Test full pipeline with fixtures
- Mock only external API
- Verify end-to-end flow

**Phase 5:** End-to-end tests
- Real filesystem (temp directory)
- Real state database
- Mock only Substack API

## Technology-Specific Recommendations

### Go Implementation
**Strengths:** Performance, single binary distribution, good concurrency primitives
**Architecture fit:** Excellent for CLI tools, strong typing helps with API modeling

**Recommended libraries:**
- CLI: `github.com/spf13/cobra`
- HTTP: `net/http` (stdlib), `github.com/hashicorp/go-retryablehttp`
- Rate limiting: `golang.org/x/time/rate`
- HTML parsing: `github.com/PuerkitoBio/goquery`
- HTML→MD: `github.com/JohannesKaufmann/html-to-markdown`
- Database: `database/sql` + `github.com/mattn/go-sqlite3`
- Config: `github.com/spf13/viper`

**Architecture notes:**
- Use goroutines for concurrent image downloads
- Context for cancellation/timeout
- Struct embedding for dependency injection

### Python Implementation
**Strengths:** Rich ecosystem, rapid development, good for scripting
**Architecture fit:** Great for quick prototypes, excellent HTML/parsing libraries

**Recommended libraries:**
- CLI: `click` or `typer`
- HTTP: `httpx` (async support) or `requests`
- Rate limiting: `ratelimit` or `aiolimiter` (async)
- Retry: `tenacity`
- HTML parsing: `beautifulsoup4` + `lxml`
- HTML→MD: `markdownify` or `html2text`
- Database: `sqlite3` (stdlib) or `sqlalchemy`
- Config: `pyyaml` + `pydantic` (validation)
- Progress: `tqdm`

**Architecture notes:**
- Use `asyncio` for concurrent operations if comfortable
- `dataclasses` for structured data
- Type hints with `mypy` for reliability

### Node.js/TypeScript Implementation
**Strengths:** Good async/await, large ecosystem, familiar to web devs
**Architecture fit:** Good for async I/O heavy operations

**Recommended libraries:**
- CLI: `commander` or `yargs`
- HTTP: `axios` or `node-fetch`
- Rate limiting: `bottleneck`
- Retry: `axios-retry`
- HTML parsing: `cheerio` (jQuery-like)
- HTML→MD: `turndown` or `@kreuzberg/html-to-markdown-node`
- Database: `better-sqlite3` (sync) or `sqlite` (async)
- Config: `cosmiconfig`
- Progress: `cli-progress`

**Architecture notes:**
- Use TypeScript for type safety
- Promise-based architecture throughout
- Consider `zx` for shell-like scripting

## References and Sources

### Existing Projects Analyzed
- [sbstck-dl (Go)](https://github.com/alexferrari88/sbstck-dl) - CLI tool for downloading Substack newsletters
- [Substack2Markdown (Python)](https://github.com/timf34/Substack2Markdown) - Downloads free and premium posts as Markdown
- [substack-downloader (Python)](https://github.com/wayhome/substack-downloader) - Downloads articles and generates PDF ebooks
- [substack-archives-downloader (Python/Selenium)](https://github.com/zxt-tzx/substack-archives-downloader) - Selenium-based scraper with caching

### API Documentation
- [Reverse-engineering Substack API](https://iam.slys.dev/p/no-official-api-no-problem-how-i) - Detailed guide on Substack's internal endpoints
- [Substack API Python package](https://github.com/NHagar/substack_api) - Unofficial wrapper with object-oriented approach
- [Substack Official Developer API](https://support.substack.com/hc/en-us/articles/45099095296916-Substack-Developer-API) - Limited official API (profile search only)

### HTML-to-Markdown Libraries
- [Turndown (JavaScript)](https://github.com/mixmark-io/turndown) - Popular HTML to Markdown converter
- [node-html-markdown](https://www.npmjs.com/package/node-html-markdown) - Fast converter for Node.js/browser
- [@kreuzberg/html-to-markdown (Rust/Node)](https://github.com/kreuzberg-dev/html-to-markdown) - High-performance Rust-powered conversion

### Architecture Patterns
- [Idempotent Cron Jobs](https://www.robustperception.io/idempotent-cron-jobs-are-operable-cron-jobs/) - Best practices for reliable cron jobs
- [Building idempotent cron jobs](https://traveling-coderman.net/code/node-architecture/idempotent-cron-job/) - At-least-once delivery patterns
- [Cron Job Guide 2026](https://uptimerobot.com/knowledge-hub/cron-monitoring/cron-job-guide/) - Comprehensive cron best practices

### Rate Limiting
- [Rate limiting in Go](https://blog.logrocket.com/rate-limiting-go-application/) - Implementation guide
- [Python rate limiting](https://medium.com/neural-engineer/implementing-effective-api-rate-limiting-in-python-6147fdd7d516) - Effective API rate limiting
- [OpenAI rate limits guide](https://cookbook.openai.com/examples/how_to_handle_rate_limits) - Exponential backoff strategies

### State Management and Data Storage
- [sqlite-utils](https://sqlite-utils.datasette.io/en/stable/cli.html) - CLI utility for SQLite manipulation
- [SQLite JSON audit log](https://til.simonwillison.net/sqlite/json-audit-log) - Tracking table history with JSON

### Image Handling
- [imarkdown](https://github.com/Undertone0809/imarkdown) - Markdown image link converter
- [markdown_articles_tool](https://github.com/artiomn/markdown_articles_tool) - Parse markdown, download images, replace URLs

### Obsidian Integration
- [Obsidian Markdown Cheatsheet 2026](https://desktopcommander.app/blog/2026/02/03/obsidian-markdown-cheatsheet-every-syntax-you-actually-need/) - Current syntax guide
- [Obsidian frontmatter guide](https://forum.obsidian.md/t/overview-of-all-frontmatter-fields-used-in-vault/49786) - YAML frontmatter reference

---

**Confidence Assessment:**
- **Component boundaries:** HIGH (confirmed by analyzing multiple projects)
- **Data flow:** HIGH (verified with existing implementations)
- **API endpoints:** MEDIUM (reverse-engineered, unofficial, may change)
- **Library recommendations:** HIGH (current, verified with Context7 where possible)
- **Build order:** HIGH (based on dependency analysis)
- **Scalability estimates:** MEDIUM (extrapolated from typical API rate limits)

**Next Steps:**
This architecture document should inform roadmap phase structure. Recommended build order follows the dependency graph (Foundation → API → Pipeline → Orchestration → Polish).
