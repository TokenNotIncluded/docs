# LMM API 文档

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1377222092.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872269635&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

This repository contains the Mintlify documentation site for [LMM API](https://api.lmm.best).

The site is written for end users: how to sign up, create an API key, call the API, connect common clients, and understand model groups, ratios, and billing. Internal engineering and operations notes are kept under `drafts/` and are excluded from the build.

## Local preview

Install the Mintlify CLI and start the local preview:

```bash
npm install -g mint
mint dev
```

The preview runs at `http://localhost:3000`.

## Structure

- `introduction.mdx`, `quickstart.mdx`, `how-it-works.mdx` — getting started.
- `docs/` — user-facing guides (`api-keys`, `api-reference`, `clients`, `models`, `billing`, `account`, `referral`, `faq`, `troubleshooting`) plus `docs/legal/` and the OpenAPI specs.
- `docs/openapi/` — the two OpenAPI contracts registered in `docs.json` for generated API reference pages.
- `docs.json` — branding, colors, OpenAPI sources, navigation, and footer links.
- `drafts/` — internal notes and operations documentation, ignored by Mintlify.
