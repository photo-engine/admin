# Photo Engine — admin

Admin panel for [Photo Engine](https://github.com/photo-engine): the place where the photographer manages photo series, uploads photos, edits texts and prices and publishes the site.

> **Status:** work in progress. The repository is being set up; the sections below describe the planned design.

## Features (planned for v1)

- **Sign-in** — single owner account.
- **Series** — create and edit series: title, description, cover, photo order (drag and drop), draft / published.
- **Photo upload** — files are sent to the [api](https://github.com/photo-engine/api), which resizes them, converts them to AVIF / WebP and strips private metadata.
- **Texts and prices** — edit every text on the website and the price packages.
- **Translations** — each text, including photo alt texts, is edited per language (English and Ukrainian).
- **Publish** — one button starts a rebuild of the static [website](https://github.com/photo-engine/website).

## Tech stack

| Area | Choice |
|---|---|
| Language | TypeScript |
| UI | React |
| Build tool | Vite (single-page app) |
| API client | Types generated from the api's OpenAPI spec (`openapi-typescript`) |
| Hosting | Cloudflare Workers (static assets) |

The admin only talks to the API; it has no direct access to the database or file storage.

## Getting started

Setup instructions will be added together with the first code.

## Related repositories

- [api](https://github.com/photo-engine/api) — the engine
- [website](https://github.com/photo-engine/website) — public website

## License

[MIT](LICENSE)
