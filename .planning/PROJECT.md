# Substack Pull

## What This Is

A CLI tool that authenticates with Substack and pulls down articles from paid subscriptions, saving them as Markdown files in an Obsidian vault. Designed to run on-demand or on a schedule (cron), tracking what's already been downloaded so it only grabs new posts. Built for one person (Paul) starting with Nate Jones's AI Substack, with easy support for adding more authors.

## Core Value

Reliably pull full article content (text + images) from paid Substack subscriptions into a local, searchable Obsidian vault.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Authenticate with Substack to access paid subscription content
- [ ] Pull full article text and inline images from a configured Substack
- [ ] Save articles as Obsidian-compatible Markdown with downloaded images
- [ ] Track previously downloaded articles to avoid re-downloading
- [ ] Run as a CLI command for on-demand pulls
- [ ] Support scheduled execution via cron
- [ ] Configure multiple Substack authors to pull from
- [ ] Organize articles by author in the Obsidian vault

### Out of Scope

- Web UI or desktop app — CLI-only tool
- Podcast/audio content from Substack — text articles only
- Comment threads — just the article content
- Syncing deletions — if an article is removed from Substack, the local copy stays
- Real-time notifications — pull-based, not push

## Context

- Substack uses cookie-based authentication for paid content. API access is unofficial.
- Primary Substack: Nate Jones's AI newsletter (paid subscription)
- Target vault location: Paul's existing Obsidian vault (path to be configured)
- Articles will be used for offline reading, full-text search in Obsidian, and as context for AI tools
- Images should be downloaded locally and referenced with relative paths in Markdown

## Constraints

- **Auth**: Must handle Substack's authentication for paid content — likely cookie-based or session token
- **Rate limiting**: Respect Substack's servers — don't hammer with requests
- **Obsidian compatibility**: Markdown must render cleanly in Obsidian (wikilinks, frontmatter, relative image paths)
- **Incremental**: Must track state to only pull new articles on subsequent runs

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Obsidian vault as storage | Fits existing workflow, enables search and AI use cases | — Pending |
| Markdown format | Clean, portable, works with Obsidian and AI tools | — Pending |
| CLI + cron approach | Simple, no daemon needed, flexible scheduling | — Pending |

---
*Last updated: 2026-02-06 after initialization*
