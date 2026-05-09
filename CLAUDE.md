# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This is a **Mintlify documentation site** (the Mint Starter Kit). There is no application code — every file is either documentation content (`.mdx`), site configuration (`docs.json`), an OpenAPI spec, or a static asset. Changes are deployed automatically by the Mintlify GitHub app when pushed to the default branch.

## Commands

Requires Node.js 19+ and the Mintlify CLI (`npm i -g mint`). All commands run from the repo root (where `docs.json` lives):

- `mint dev` — local preview at http://localhost:3000 (use `--port 3333` to override)
- `mint broken-links` — validate internal links across all `.mdx` pages
- `mint update` — upgrade the CLI when the local preview drifts from production

If `mint dev` errors strangely, delete `~/.mintlify` and retry. There is no build, lint, or test step — link validation is the closest thing to CI.

## Architecture

### `docs.json` is the source of truth for site structure
Pages on disk are *not* auto-discovered. A `.mdx` file only appears in the site if it is referenced by path (without the `.mdx` extension) inside `docs.json`'s `navigation.tabs[].groups[].pages` arrays. When adding a page, you must:
1. Create the `.mdx` file with frontmatter (`title`, `description`).
2. Add its path to the appropriate group in `docs.json`.

`docs.json` also controls theme colors, logo, favicon, navbar/footer, anchor links, and which contextual AI tools (`chatgpt`, `claude`, `cursor`, etc.) appear in the page menu.

### Content layout
- `index.mdx`, `quickstart.mdx`, `development.mdx` — top-level guide pages
- `essentials/` — pages about authoring docs (markdown, code, images, navigation, settings, snippets)
- `ai-tools/` — pages about Cursor, Claude Code, Windsurf integrations
- `api-reference/` — API documentation tab
- `snippets/` — reusable MDX fragments imported into other pages
- `images/`, `logo/`, `favicon.svg` — static assets referenced by absolute paths (e.g. `/images/foo.png`)

### API reference pattern
`api-reference/openapi.json` is a full OpenAPI 3 spec. Each file in `api-reference/endpoint/` is a thin MDX wrapper whose frontmatter points at one operation, e.g.:

```yaml
---
title: 'Create Plant'
openapi: 'POST /plants'
---
```

Mintlify renders the playground from the spec; the MDX body can add prose around it. To add an endpoint: define it in `openapi.json`, create a wrapper `.mdx` with the matching `openapi:` frontmatter, then list the page in `docs.json`.

### MDX components
Pages freely use Mintlify's built-in components without imports: `<Card>`, `<Columns>`, `<Steps>`/`<Step>`, `<Note>`, `<Info>`, `<Tip>`, `<Warning>`, `<Frame>`, `<AccordionGroup>`/`<Accordion>`, `<CodeGroup>`, etc. Reusable content lives in `snippets/` and is pulled in via MDX import rather than duplicated. See `essentials/reusable-snippets.mdx` and `essentials/markdown.mdx` for the conventions used here.

## Conventions

- Every `.mdx` page begins with frontmatter containing at least `title` and `description`.
- Asset URLs are root-relative (`/images/...`, `/logo/...`), not relative to the page.
- Prefer editing `docs.json` over inventing alternative navigation mechanisms — it is the only one Mintlify reads.
