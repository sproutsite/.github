# Sproutsite

[![sproutsite on npm](https://img.shields.io/npm/v/sproutsite?label=sproutsite&logo=npm&color=0875C9)](https://www.npmjs.com/package/sproutsite)
[![create-sproutsite on npm](https://img.shields.io/npm/v/create-sproutsite?label=create-sproutsite&logo=npm&color=0875C9)](https://www.npmjs.com/package/create-sproutsite)
[![License](https://img.shields.io/github/license/sproutsite/sproutsite?label=license&color=0875C9)](https://github.com/sproutsite/sproutsite/blob/main/LICENSE)
[![Website](https://img.shields.io/badge/website-sproutsite.dev-0875C9)](https://sproutsite.dev/)
[![Documentation](https://img.shields.io/badge/docs-sproutsite.dev-0875C9)](https://sproutsite.dev/documentation/)

**The Agent-first Static CMS**

Build and maintain static websites with coding agents such as Codex and Claude Code.

Sproutsite is an open-source static CMS powered by Astro, TypeScript, and Markdown. Your content, page structure, and design live as files in a Git repository; your coding agent edits them, and Astro builds a static website. Sproutsite contains no AI of its own.

*Plant an idea. Grow your website.*

[Website](https://sproutsite.dev/) · [Features](https://sproutsite.dev/features/) · [Documentation](https://sproutsite.dev/documentation/) · [Showcase](https://sproutsite.dev/showcase/)

## Why Sproutsite?

- **Made for coding agents** — Every website includes agent rules and a page-editing skill. The read-only MCP server gives agents the current documentation and component examples.
- **Checks before publishing** — The build stops on broken links, missing fields, and weak color contrast, and names the file and field.
- **Content in files** — Pages are folders with Markdown and MDX files. Git records every change.
- **A finished design** — Cards, columns, tables, tabs, forms, and more, adaptable through colors, fonts, and your own theme.
- **Ready for search engines** — Sitemap, canonical URLs, structured data, sharing previews, and RSS come from your page metadata.
- **No CMS server** — Static output for any web host, with English and German, site search without a search server, and analytics only after consent.

[See all features](https://sproutsite.dev/features/)

## Get started

Create your first Sproutsite website:

```bash
npm create sproutsite@latest my-website
cd my-website
npm run dev
```

Then follow the [documentation](https://sproutsite.dev/documentation/) and [connect your coding agent](https://sproutsite.dev/documentation/getting-started/your-website/coding-agents/).

## Projects

| Repository | Description |
|---|---|
| [sproutsite](https://github.com/sproutsite/sproutsite) | The static CMS: content model, components, default theme, and build checks |
| [create-sproutsite](https://github.com/sproutsite/create-sproutsite) | Create Sproutsite: sets up a new website with `npm create sproutsite@latest` |
| [sproutsite-mcp](https://github.com/sproutsite/sproutsite-mcp) | Read-only MCP server that gives coding agents the Sproutsite documentation and component examples |
| [sproutsite-api](https://github.com/sproutsite/sproutsite-api) | PHP form backend for sproutsite.dev: contact email over SMTP and test endpoints for the Forms Showcase |
| [demos](https://github.com/sproutsite/demos) | Theme demos: one website built with the Default, Minimal and Immersive themes, live at [demo-default](https://demo-default.sproutsite.dev/), [demo-minimal](https://demo-minimal.sproutsite.dev/) and [demo-immersive](https://demo-immersive.sproutsite.dev/) |

## Contributing

Feedback, bug reports, and pull requests are welcome.

- [Contributing guide](https://sproutsite.dev/documentation/getting-started/contributing/)
- [Ask a question](https://github.com/sproutsite/sproutsite/discussions/categories/q-a) or [suggest an idea](https://github.com/sproutsite/sproutsite/discussions/categories/ideas)
- [Report a bug](https://github.com/sproutsite/sproutsite/issues/new/choose)

**License:** [Apache License 2.0](https://github.com/sproutsite/sproutsite/blob/main/LICENSE)
