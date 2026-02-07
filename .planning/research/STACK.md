# Technology Stack

**Project:** Substack Pull
**Researched:** 2026-02-06
**Overall Confidence:** HIGH

## Executive Summary

Based on analysis of existing Substack scrapers and the 2026 TypeScript/Node.js ecosystem, the recommended stack is **TypeScript + Node.js** with modern ESM-first tooling. This choice balances developer experience, ecosystem maturity, and maintainability over alternatives like Go or Python.

**Key decision:** Build from scratch rather than forking existing projects. The existing projects (sbstck-dl in Go, various Python scrapers) use different architectural approaches and would require substantial refactoring to meet requirements for Obsidian-specific formatting, incremental state management, and multi-author support.

## Recommended Stack

### Core Runtime & Language

| Technology | Version | Purpose | Confidence |
|------------|---------|---------|------------|
| **Node.js** | 20.x LTS | Runtime environment | HIGH |
| **TypeScript** | 5.7+ | Type-safe development | HIGH |

**Rationale:**
- Node.js 20.x is the current LTS with native ESM support and built-in fetch API (no additional HTTP client needed)
- TypeScript 5.5+ includes `--isolatedDeclarations` for faster type generation
- Ecosystem strength: Mature libraries for HTTP, HTML parsing, and CLI frameworks
- Developer familiarity: Most accessible for future maintenance

**Why not Go?** While sbstck-dl demonstrates Go works well for this use case (fast, single binary), TypeScript offers better ecosystem support for HTML/Markdown manipulation and easier iteration during development.

**Why not Python?** Most existing Substack scrapers are Python, but Node.js provides better cross-platform CLI tooling, faster performance for I/O-heavy tasks, and stronger TypeScript integration for type safety.

### CLI Framework

| Technology | Version | Purpose | Confidence |
|------------|---------|---------|------------|
| **Commander.js** | 12.x | Command-line interface | HIGH |

**Rationale:**
- Lightweight (238M weekly downloads, industry standard)
- Simple declarative API for defining commands, options, and flags
- Excellent TypeScript support with `@types/commander`
- No over-engineering: Perfect fit for a focused CLI tool (not a complex plugin system)

**Alternatives considered:**
- **oclif**: Too heavy for this use case (9.3M downloads vs Commander's 238M). Designed for complex CLIs with plugin architectures (Heroku CLI, GitHub CLI). Overkill for a single-purpose scraper.
- **yargs**: Similar complexity to Commander but slightly more verbose API (138M downloads). Commander's simpler model fits better.
- **Stricli**: Interesting TypeScript-first approach but too new (Bloomberg's recent release), smaller community.

**Sources:** [Commander vs oclif vs yargs comparison](https://npm-compare.com/commander,oclif,vorpal,yargs), [Building CLI apps with TypeScript in 2026](https://hackers.pub/@hongminhee/2026/typescript-cli-2026)

### HTTP Client

| Technology | Version | Purpose | Confidence |
|------------|---------|---------|------------|
| **Native fetch** | Built-in (Node 20+) | HTTP requests to Substack API | HIGH |

**Rationale:**
- Node.js 18+ includes native `fetch()` API, eliminating dependency on axios/got
- Works identically in browser and Node, standard Web API
- Cookie handling via `Headers` API for Substack session authentication
- Simpler than axios for this use case (no need for interceptors or advanced features)

**Cookie authentication approach:**
```typescript
const headers = new Headers({
  'Cookie': `connect.sid=${sessionCookie}`,
  'User-Agent': 'Mozilla/5.0...'
});
const response = await fetch(url, { headers });
```

**Alternatives considered:**
- **axios** (210M downloads): Overkill for simple GET requests. Native fetch is sufficient.
- **got** (12.5M downloads): Advanced features (HTTP/2, retries) not needed for Substack's API.

**Sources:** [Axios vs fetch comparison](https://blog.logrocket.com/axios-vs-fetch-2025/), [No official API? How I reverse-engineered Substack API](https://iam.slys.dev/p/no-official-api-no-problem-how-i)

### HTML Parsing

| Technology | Version | Purpose | Confidence |
|------------|---------|---------|------------|
| **Cheerio** | 1.x | Parse HTML from Substack articles | HIGH |

**Rationale:**
- Lightweight, fast HTML parser with jQuery-like API
- Perfect for static HTML parsing (Substack articles are server-rendered)
- 10-20x faster than jsdom for parsing tasks
- No JavaScript execution needed (articles are static HTML)
- Excellent for extracting article content, metadata, and image URLs

**Why not jsdom?** jsdom emulates a full browser environment and executes JavaScript, which is unnecessary for Substack's server-rendered HTML. It's 30-50% slower than Cheerio and adds significant overhead.

**Sources:** [jsdom vs Cheerio comparison](https://www.zenrows.com/blog/jsdom-vs-cheerio), [Cheerio official documentation](https://cheerio.js.org/)

### HTML to Markdown Conversion

| Technology | Version | Purpose | Confidence |
|------------|---------|---------|------------|
| **Turndown** | 7.x | Convert Substack HTML to Markdown | HIGH |
| **turndown-plugin-gfm** | 1.x | GitHub Flavored Markdown support | HIGH |

**Rationale:**
- Industry standard for HTML → Markdown in JavaScript (most mature library)
- Customizable rules for handling Substack-specific HTML structures
- Built-in support for escaping Markdown special characters
- GFM plugin adds tables, strikethrough, task lists (common in Substack posts)
- Works seamlessly with Cheerio (both use DOM-like APIs)

**Configuration for Obsidian compatibility:**
```typescript
const turndownService = new TurndownService({
  headingStyle: 'atx',        // # headings (Obsidian standard)
  codeBlockStyle: 'fenced',   // ``` code blocks
  bulletListMarker: '-',      // Obsidian default
  emDelimiter: '_',           // _italic_
  strongDelimiter: '**',      // **bold**
  hr: '---'                   // Horizontal rule
});
```

**Alternatives considered:**
- **node-html-markdown**: Less mature, smaller community
- **html-to-markdown** (Go): Would require Go for just this piece
- **markdownify** (Python): Would require Python for just this piece

**Sources:** [Turndown GitHub repository](https://github.com/mixmark-io/turndown), [How to convert HTML to Markdown with JavaScript](https://attacomsian.com/blog/convert-html-to-markdown)

### Image Downloading

| Technology | Version | Purpose | Confidence |
|------------|---------|---------|------------|
| **Native fs/promises** | Built-in | Download images to local filesystem | HIGH |
| **Native fetch** | Built-in | Fetch image data | HIGH |

**Rationale:**
- No external library needed — Node.js built-ins handle this perfectly
- Simpler than image-downloader npm package (which is just a wrapper)
- Direct control over file paths and organization

**Implementation approach:**
```typescript
import { writeFile, mkdir } from 'fs/promises';

async function downloadImage(url: string, localPath: string) {
  const response = await fetch(url);
  const buffer = await response.arrayBuffer();
  await mkdir(dirname(localPath), { recursive: true });
  await writeFile(localPath, Buffer.from(buffer));
}
```

**Why not image-downloader?** Last updated 4 years ago, adds unnecessary abstraction over built-in APIs.

**Sources:** [How to download images with Node.js](https://scrapingant.com/blog/download-image-javascript), [Saving image from URL using Node.js](https://dev.to/masbagal/saving-image-from-url-using-node-js-5an6)

### State Management & Configuration

| Technology | Version | Purpose | Confidence |
|------------|---------|---------|------------|
| **conf** | 13.x | Persist downloaded article state | HIGH |

**Rationale:**
- Purpose-built for CLI configuration and state storage
- Atomic writes prevent corruption if process crashes
- JSON schema validation for config structure
- Encrypts sensitive data (session cookies)
- Stores in standard OS locations (~/.config on macOS)
- Simple API: `config.set('lastPullDate', date)`, `config.get('authors')`

**Data to persist:**
- Session cookies (encrypted)
- List of already-downloaded article IDs
- Last pull timestamp per author
- Obsidian vault path
- Author configurations

**Alternative considered:**
- **configstore**: Deprecated in favor of conf
- **Custom JSON files**: conf handles all edge cases (atomic writes, encryption, schema validation)

**Sources:** [conf npm package](https://www.npmjs.com/package/conf), [Store state on filesystem in Node.js CLIs with Conf](https://egghead.io/lessons/javascript-store-state-on-filesystem-in-node-js-clis-with-conf)

### Scheduling (Optional)

| Technology | Version | Purpose | Confidence |
|------------|---------|---------|------------|
| **macOS cron** | Built-in | Schedule periodic pulls | MEDIUM |

**Rationale:**
- Use system cron instead of Node.js scheduler libraries (node-cron, node-schedule)
- CLI designed to run once and exit (cron-friendly)
- No daemon process needed (simpler, more reliable)
- Standard crontab entry: `0 */6 * * * /usr/local/bin/substack-pull sync`

**Why not node-cron/node-schedule?** These run inside Node.js, requiring a long-running process. Better to keep CLI stateless and let cron handle scheduling.

**Note:** User can choose to run manually on-demand or set up cron — tool supports both.

**Sources:** [Comparing the best Node.js schedulers](https://blog.logrocket.com/comparing-best-node-js-schedulers/), [node-cron vs cron comparison](https://npm-compare.com/cron,node-cron,node-schedule)

## Build & Development Tools

### Package Manager

| Technology | Version | Purpose | Confidence |
|------------|---------|---------|------------|
| **npm** | 10.x | Package management | HIGH |

**Rationale:**
- Built-in with Node.js, no additional installation
- Industry standard, universally compatible
- Simple for single-developer project (no workspace features needed)

**Alternatives considered:**
- **pnpm**: Overkill for non-monorepo
- **yarn**: No significant benefit over npm for this use case
- **bun**: Still maturing, better to use Node.js LTS for stability

### Build Tool

| Technology | Version | Purpose | Confidence |
|------------|---------|---------|------------|
| **tsup** | 8.x | Bundle TypeScript for distribution | HIGH |

**Rationale:**
- Zero-config bundler built on esbuild (10-100x faster than tsc)
- Generates both ESM and CJS builds with `--format esm,cjs`
- Automatic .d.ts generation with `--dts` flag
- Perfect for CLI tools (bundles dependencies into single executable)
- One command: `tsup src/index.ts --format esm --dts`

**Why not tsc alone?** tsc doesn't bundle (each file outputs separately), requiring users to install all dependencies. tsup creates self-contained CLI.

**Sources:** [Using tsup to bundle your TypeScript package](https://blog.logrocket.com/tsup/), [tsup vs tsc comparison](https://blog.atomrc.dev/p/typescript-library-compilation-2023/)

### Testing Framework

| Technology | Version | Purpose | Confidence |
|------------|---------|---------|------------|
| **Vitest** | 4.x | Unit testing | HIGH |

**Rationale:**
- 10-20x faster than Jest in watch mode
- Native ESM support (no complex config needed)
- Out-of-the-box TypeScript support
- Compatible with Jest API (easy migration if needed)
- Actively maintained with recent v4.0 release (late 2025)

**Why not Jest?** Jest requires complex configuration for ESM and TypeScript (ts-jest, Babel), significantly slower, and overkill for CLI tool testing.

**Sources:** [Vitest vs Jest 30: Why 2026 is the year of browser-native testing](https://dev.to/dataformathub/vitest-vs-jest-30-why-2026-is-the-year-of-browser-native-testing-2fgb), [Choosing a TypeScript testing framework (2026)](https://dev.to/agent-tools-dev/choosing-a-typescript-testing-framework-jest-vs-vitest-vs-playwright-vs-cypress-2026-7j9)

### Linting & Formatting

| Technology | Version | Purpose | Confidence |
|------------|---------|---------|------------|
| **ESLint** | 9.x | Code linting | HIGH |
| **Prettier** | 3.x | Code formatting | HIGH |
| **@typescript-eslint** | 8.x | TypeScript-specific rules | HIGH |

**Rationale:**
- Industry standards for TypeScript projects
- ESLint catches bugs, Prettier ensures consistent style
- Well-integrated with VS Code

## Module System & Package Configuration

### Module Format

**Use ESM (ECMAScript Modules), not CommonJS**

**package.json configuration:**
```json
{
  "type": "module",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    }
  },
  "bin": {
    "substack-pull": "./dist/cli.js"
  },
  "engines": {
    "node": ">=20.0.0"
  }
}
```

**Rationale:**
- ESM is the future of JavaScript/TypeScript
- Node.js 20+ has stable ESM support
- Simpler than dual ESM/CJS publishing for a CLI tool
- TypeScript 5.7+ with `--isolatedDeclarations` works best with ESM

**Sources:** [Supporting CommonJS and ESM with TypeScript](https://evertpot.com/universal-commonjs-esm-typescript-packages/), [TypeScript in 2025 with ESM and CJS is still a mess](https://lirantal.com/blog/typescript-in-2025-with-esm-and-cjs-npm-publishing)

## Obsidian-Specific Considerations

### Markdown Frontmatter Format

Use YAML frontmatter at the top of each article file:

```markdown
---
title: "Article Title from Substack"
author: "Nate Jones"
published: "2026-02-01"
source_url: "https://natejones.substack.com/p/article-slug"
pulled_at: "2026-02-06T10:30:00Z"
tags:
  - substack
  - ai
  - nate-jones
---

# Article Title

Article content here...
```

**Rationale:**
- Obsidian's Properties view uses YAML frontmatter
- Enables Dataview queries: `LIST FROM #nate-jones WHERE published > date(2026-01-01)`
- Frontmatter must be first in file (no blank lines above)
- Use hyphens for lists, proper YAML escaping for values with colons/quotes

**Sources:** [Properties - Obsidian Help](https://help.obsidian.md/Editing+and+formatting/Properties), [How to use YAML frontmatter in Obsidian](https://www.wundertech.net/yaml-front-matter-in-obsidian/)

### File Organization

Recommended vault structure:
```
/Users/paul/ObsidianVault/
  Substack/
    Nate Jones/
      .images/
        article-slug/
          image1.jpg
          image2.png
      2026-02-01-article-title.md
      2026-01-28-previous-article.md
    [Future Author]/
      .images/
      articles.md
```

**Markdown image references:**
```markdown
![[.images/article-slug/image1.jpg]]
```

**Rationale:**
- Relative paths keep vault portable
- `.images` folder groups assets with articles
- Date prefix enables chronological sorting
- Obsidian's `[[wikilink]]` syntax for images

## Installation & Distribution

### Development Setup

```bash
# Clone repo
git clone [repo-url]
cd substack-pull

# Install dependencies
npm install

# Build
npm run build

# Link for local testing
npm link
```

### Global Installation (End User)

```bash
# Install globally from npm
npm install -g substack-pull

# Or install from local build
npm install -g .

# Run CLI
substack-pull --help
```

### Binary Executable Script

The `dist/cli.js` needs shebang for Unix systems:

```typescript
#!/usr/bin/env node
import { program } from 'commander';
// ... CLI code
```

**package.json bin field:**
```json
{
  "bin": {
    "substack-pull": "./dist/cli.js"
  }
}
```

npm automatically makes this executable on installation.

**Sources:** [Writing a command-line executable with TypeScript](https://www.tsmean.com/articles/how-to-write-a-typescript-library/global-installation/), [How to use package.json bin to create a CLI](https://sergiodxa.com/tutorials/use-package-json-bin-to-create-a-cli)

## Anti-Patterns to Avoid

### 1. Don't Use Request Library

The `request` npm package is deprecated. Use native `fetch()` instead.

### 2. Don't Mix Module Systems

Stick with ESM (`import/export`). Avoid mixing `require()` and `import` statements.

### 3. Don't Use Puppeteer/Playwright

Substack's articles are server-rendered HTML. No need for headless browser automation — Cheerio is sufficient and 100x faster.

### 4. Don't Store Passwords

Use session cookies (`connect.sid`) from authenticated browser session. Never ask users for Substack passwords.

### 5. Don't Hammer Substack's API

Implement rate limiting (e.g., 1 request/second) to respect servers:
```typescript
async function delay(ms: number) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

// Between requests
await delay(1000);
```

## Dependencies Summary

### Production Dependencies

```json
{
  "commander": "^12.1.0",
  "cheerio": "^1.0.0",
  "turndown": "^7.2.0",
  "turndown-plugin-gfm": "^1.0.7",
  "conf": "^13.0.1"
}
```

### Development Dependencies

```json
{
  "typescript": "^5.7.2",
  "tsup": "^8.3.5",
  "vitest": "^4.1.0",
  "eslint": "^9.17.0",
  "@typescript-eslint/eslint-plugin": "^8.19.1",
  "@typescript-eslint/parser": "^8.19.1",
  "prettier": "^3.4.2",
  "@types/node": "^20.17.10",
  "@types/turndown": "^5.0.5"
}
```

**Total production dependencies:** 5 (minimal surface area)
**Total dev dependencies:** 8 (standard TypeScript toolchain)

## Build Scripts (package.json)

```json
{
  "scripts": {
    "build": "tsup src/index.ts src/cli.ts --format esm --dts",
    "dev": "tsup src/index.ts src/cli.ts --format esm --watch",
    "test": "vitest",
    "test:watch": "vitest --watch",
    "lint": "eslint src/**/*.ts",
    "format": "prettier --write src/**/*.ts",
    "type-check": "tsc --noEmit",
    "prepublishOnly": "npm run build && npm run test && npm run lint"
  }
}
```

## Alternative Stack Considered

### Python + Click + BeautifulSoup

**Strengths:**
- Most existing Substack scrapers use Python
- Mature ecosystem (BeautifulSoup, markdownify)
- Excellent for data processing

**Why not chosen:**
- Node.js has better cross-platform CLI distribution
- TypeScript provides better type safety than Python's typing system
- Slower startup time for CLI tools
- Would need virtual environment management (complexity)

**Confidence:** MEDIUM (Python would work fine, just not optimal for CLI distribution)

### Go + Cobra + Goquery

**Strengths:**
- sbstck-dl proves this works well
- Single binary distribution (no Node.js dependency)
- Excellent performance
- Great CLI frameworks (Cobra)

**Why not chosen:**
- Smaller ecosystem for HTML/Markdown manipulation
- Steeper learning curve for future maintenance
- Overkill performance for I/O-bound task
- TypeScript ecosystem more familiar for web-adjacent tasks

**Confidence:** HIGH (Go would work but adds unnecessary complexity)

## Risk Assessment

| Risk | Likelihood | Mitigation |
|------|------------|------------|
| Substack changes API | Medium | APIs are undocumented but stable. Monitor for breaking changes. Version lock initially. |
| Cookie expiration | Medium | Store cookies in conf with encryption. Provide easy re-authentication flow. |
| Rate limiting | Low | Implement delays between requests. Respect robots.txt. |
| HTML structure changes | Low | Use semantic selectors, not brittle class names. Test with multiple posts. |
| Image download failures | Medium | Retry logic with exponential backoff. Log failures for manual review. |

## Migration Path from Existing Projects

**If you wanted to fork sbstck-dl (Go):**
- Would need to rewrite HTML-to-Markdown conversion for Obsidian compatibility
- Would need to add state management for incremental downloads
- Would need to restructure for multi-author support
- **Recommendation:** Not worth it. Better to build clean TypeScript implementation with existing tools.

**If you wanted to fork substack_api (Python):**
- Good starting point for API wrapper
- Would need to add CLI layer, image downloading, Markdown conversion, state management
- **Recommendation:** Not worth it. Library is focused on API wrapper, not full article downloading.

**Verdict:** Build from scratch with proven libraries. Cleaner than adapting existing projects to different requirements.

## Summary: Why This Stack

1. **TypeScript + Node.js:** Modern, type-safe, excellent ecosystem for CLIs
2. **Commander.js:** Industry standard CLI framework, lightweight and simple
3. **Native fetch:** No external HTTP dependency needed (Node 20+)
4. **Cheerio + Turndown:** Proven, fast HTML → Markdown conversion
5. **conf:** Purpose-built CLI state management
6. **tsup + Vitest:** Modern build and test tooling (fast, zero-config)
7. **ESM-first:** Future-proof module system

This stack prioritizes **developer experience, maintainability, and ecosystem maturity** over raw performance. For an I/O-bound CLI tool pulling articles occasionally, Node.js performance is more than sufficient (fetch + file writes are the bottleneck, not JavaScript execution).

## Next Steps for Implementation

1. Initialize TypeScript project with recommended package.json
2. Set up tsup build and Vitest testing
3. Implement Substack API client (fetch + cookie authentication)
4. Build HTML → Markdown pipeline (Cheerio + Turndown)
5. Add image downloader with local path references
6. Implement state management (conf) for incremental pulls
7. Create CLI interface (Commander.js)
8. Test with Nate Jones's Substack
9. Add support for multiple authors
10. Publish to npm for global installation

## Sources

- [No official API? How I reverse-engineered Substack API](https://iam.slys.dev/p/no-official-api-no-problem-how-i)
- [substack_api GitHub repository](https://github.com/NHagar/substack_api)
- [sbstck-dl GitHub repository](https://github.com/alexferrari88/sbstck-dl)
- [Commander.js vs oclif vs yargs comparison](https://npm-compare.com/commander,oclif,vorpal,yargs)
- [Axios vs fetch comparison 2025](https://blog.logrocket.com/axios-vs-fetch-2025/)
- [jsdom vs Cheerio comparison](https://www.zenrows.com/blog/jsdom-vs-cheerio)
- [Turndown HTML to Markdown converter](https://github.com/mixmark-io/turndown)
- [conf npm package documentation](https://www.npmjs.com/package/conf)
- [Vitest vs Jest 30 comparison](https://dev.to/dataformathub/vitest-vs-jest-30-why-2026-is-the-year-of-browser-native-testing-2fgb)
- [Using tsup to bundle TypeScript packages](https://blog.logrocket.com/tsup/)
- [Supporting CommonJS and ESM with TypeScript](https://evertpot.com/universal-commonjs-esm-typescript-packages/)
- [Obsidian Properties documentation](https://help.obsidian.md/Editing+and+formatting/Properties)
- [How to use package.json bin to create a CLI](https://sergiodxa.com/tutorials/use-package-json-bin-to-create-a-cli)
