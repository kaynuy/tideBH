# T0: Worker To Pages, Served Files Into Public

Task of [`ROADMAP.md`](../../ROADMAP.md). Opened 2026-12-13, during the move of the KAYNUY repos to the
`kaynuy` GitHub org, at Rodrigo's request: make tideBH follow the same standard as the other apps.

## Why

tideBH ran as a Cloudflare Worker with static assets (`wrangler.jsonc`, assets directory `.`), built from
GitHub by Workers Builds. The assets directory was the repo root, so every file in the repo was served: on
2026-12-13 `https://tidebh.kaynuy.com/README.md`, `/wrangler.jsonc`, `/.gitignore` and
`/zDONTdeploy/_specs.txt` all returned the file (200). The other four apps (rokouts, digins, digouts,
nossaterra) are Pages projects that serve only `public/`.

## What Changed In The Repo

| Item | Before | After |
| --- | --- | --- |
| Served files | Repo root | `public/`: `index.html`, `favicon/`, `images/`, `js/`, `splashscreens/` (moved with `git mv`) |
| Config | `wrangler.jsonc` (Worker `tidebh`, assets `.`, `nodejs_compat`) | `wrangler.toml`: `name = "tidebh"`, `pages_build_output_dir = "./public"`, same compatibility date |
| GitHub link in the page | `github.com/xrodz/tidebh` | `github.com/kaynuy/tideBH` |
| README | Logo at `/favicon/...`, settings file named loosely | Paths under `public/` |
| Live Preview | Served the repo root | `.vscode/settings.json` (ignored by git) sets `"livePreview.serverRoot": "/public"` |

Every page link uses relative paths (`favicon/...`, `js/...`), so the move needed no edit inside the page.
The link check found 36 local links, none broken. Under `wrangler pages dev`, the repo files
(`README.md`, `wrangler.toml`, `zDONTdeploy/`) fall back to the home page, so they are no longer served.

## Cloudflare Steps

| # | Who | Step |
| --- | --- | --- |
| 1 | Rodrigo | Repo transferred to `kaynuy/tideBH`; Worker builds disconnected (2026-12-13) |
| 2 | Rodrigo | Commit and push this change |
| 3 | Rodrigo | Create the Pages project `tidebh` from `kaynuy/tideBH`, branch `main`, build settings blank (the output folder comes from `wrangler.toml`) |
| 4 | Claude | Check `tidebh.pages.dev`: page, scripts, icons, repo files not served |
| 5 | Rodrigo | Move the custom domain: remove `tidebh.kaynuy.com` from the Worker (Settings, Domains & Routes), add it to the Pages project (Custom domains) |
| 6 | Claude | Check `tidebh.kaynuy.com` live |
| 7 | Rodrigo | Delete the `tidebh` Worker once the Pages site is proven |
