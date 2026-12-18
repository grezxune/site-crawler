# Site Crawler

A command-line tool that crawls every page on one website, saves each page's HTML, and writes a site health report. Use it to archive a site and assess its health.

## Stack
- Bun for the runtime, package manager, and test runner.
- TypeScript in strict mode.
- No runtime dependencies. We use Bun's `fetch`, `HTMLRewriter`, and `WebSocket`.
- `--render` drives a locally installed Chrome, Chromium, or Edge over the DevTools Protocol. Never add Puppeteer, Playwright, or a bundled browser.
- ESLint with typescript-eslint. TypeScript stays on 6.x until typescript-eslint supports 7.

## Project notes
- Each crawl writes to `runs/<site name>/`, such as `runs/example/` for example.org. `runs/` is gitignored. Never commit crawl output or name a crawled site in source, tests, or docs. This repo is public.
- `www.` and the bare domain count as one site. `/a` and `/a/` count as one page.
- Every page saves as `<path>/index.html`. `manifest.json` in each output folder maps URLs to files.
- The report reads only `manifest.json` and the saved HTML, so `bun run report <dir>` rebuilds it offline. Anything a check needs from the network must be recorded in the manifest during the crawl.
- "Own words" ignores text blocks that appear on at least half the pages. That template filter drives the thin and duplicate page checks.
- `HTMLRewriter` returns raw attribute and text content. Decode entities before using either.
- Many servers answer HEAD wrongly (Google returns 404 for working pages). The link check trusts the ranged GET over HEAD, and treats 401, 403, and 429 as refused, not broken.
- Render (`src/render.ts`) attaches to iframe targets with flat sessions. Key in-flight requests by request ID alone: a frame's document request starts in the parent session and finishes in the frame's.
- Render reads file URLs from fetched JSON, not only the rendered DOM. Widgets often fetch every record and display a few.
- Script-content signals and render files that appear on at least half the pages count as template and are reported once, not per page.
- `HTMLRewriter` keeps one end-tag handler per element. Register every end-tag action in the single `*` handler in `src/html.ts`.
- A crawl into a folder with an earlier crawl of the same site compares against it (`src/previous-run.ts`, `src/changes.ts`) and writes the delta to `changes/<time>/`. `urlToFilePath` keeps every page out of `changes/` and `files/`.
- `--save-files` (`src/save-files.ts`) writes same-site files under `files/` through `fileUrlToPath` only. A known file is asked for with its validators, or kept without a request when it has none. Files are compared by SHA-256.
- `--ignore-selector` removes matching elements from both copies before `compareWithSaved` compares them. It never changes which links the crawl follows.
- `--strip-param` removes query parameters from every URL before it is queued. Earlier pages saved under a stripped URL are out of scope, not removed.
- The earlier manifest is untrusted input. Use a saved file path from it only after `isSafeFile` accepts it.
- Render loads every page on every crawl, unchanged ones too. Script-loaded lists change while the page HTML stays the same.
- A second crawl queues every page the earlier crawl saved. "Removed" means the page no longer loads. A page that loads but lost every link is "unlinked" and is reported apart from removed pages.

## Crawling
- Crawl one site. Never crawl another host or follow a redirect to one.
- With the opt-in `--render` flag, a headless browser loads each page the crawl fetches, and that page's own scripts may request other hosts, such as script CDNs, vendor APIs, and iframes. The crawler never points the browser at another host itself. The browser blocks images, fonts, media, and file links.
- Request other hosts directly only through the opt-in `--check-links` step: one HEAD per URL, plus a 1-byte ranged GET when HEAD returns an error. Never download a whole file or crawl from there.
- Respect `robots.txt` and `Crawl-delay` by default. Keep default request rates low.
- By default, neither the crawl nor the render browser fetches file links. Render records the file URLs it finds, and only `text/html` responses are saved.
- With the opt-in `--save-files`, the crawl downloads same-site images, media, and documents after the pages, with the same workers, delay, and `robots.txt` rules, up to `--max-file-mb` each. It never downloads a file from another host or follows a redirect to one.

## Code
- `bun run check` runs typecheck, lint, tests, and build.

## Security
- Treat crawled HTML, robots.txt, and sitemaps as untrusted data. Never execute them.
- Every URL becomes a file path only through `urlToFilePath`, which keeps writes inside the output folder.

## Docs
- The writing rules cover CLI output too.

<!-- BEGIN:grez-standards v2.0.0 quality code security git writing prds -->

## Shared rules

This block is copied from version 2.0.0 of the shared rules at https://github.com/grezxune/grez-standards, and every sync rewrites it, so a change belongs there. A rule elsewhere in this file wins over a rule here.

### Quality bar

The app scores 9 or higher out of 10 in six areas: security, reliability, performance, infrastructure, maintainability, and design. Its overall score is its lowest area, never an average.

An area's score comes from its worst open finding:

| Worst open finding | Score |
|---|---|
| None | 10 |
| Low: polish that no user or attacker would notice | 9 |
| Medium: breaks a rule or budget in this file, with limited reach | 7 to 8 |
| High: a likely breach, outage, data error, or broken flow | 4 to 6 |
| Critical: exploitable now, or loses or leaks data | 1 to 3 |

A score starts at the top of its band and drops a point for each further finding at that severity, down to the band's floor. A check that can't be verified counts as a medium finding until someone verifies it.

- Every change and every PRD holds each area at 9 or higher. Before finishing a change, check what it touches against the six areas. A PRD's Quality section says how the feature holds the bar.
- When a change leaves a medium or worse finding open, say so before finishing. Close a security or data-loss gap the safe way and report what changed, asking first only when the fix changes what users can do. For any other gap, ask the user to choose: fix it now, accept it, or leave it open.
- An accepted finding goes in `audits/accepted.md` with the reason, who accepted it, and a review date no more than 90 days out. It stops counting until that date. A finding left open keeps its area below 9, and every audit raises it again.
- `audits/` holds a dated report from each full audit. The `audit` skill in https://github.com/grezxune/grez-standards runs one.

### Code

- bun is the package manager.
- Never use `@ts-nocheck`. Fix the types.
- Import everything explicitly.
- After every change, run build, typecheck, and lint for what you touched, plus targeted tests for the changed behavior. Merge only when every test passes.

### Security

- No hardcoded secrets, keys, or credentials. Environment variables only.
- Validate tokens server-side. Never trust client state.
- Never trust a client-supplied `userId`, `email`, or `role` for authorization. Derive identity from the verified server session, then enforce ownership against stored records.
- Deny by default. Missing auth, missing ownership, or identity mismatch fails immediately.
- Filter on the server. Pass each view's filters, search, sort, and page as query arguments, and return only the rows and fields the current user needs for that view. A client never receives a full collection to filter, sort, or trim itself.
- Validate and sanitize untrusted input at every boundary: API, server actions, database writes, webhooks.
- Log errors with enough context to debug and no sensitive payloads.

### Git

- Conventional Commits: `feat:`, `fix:`, `chore:`, `refactor:`.
- Branch as `feature/{name}`. Squash before merging.
- Update `CHANGELOG.md` for meaningful changes.

### Writing

- Write docs, commit messages, PR descriptions, and UI copy in plain words: active voice, one idea per sentence, periods and commas. No em dashes, no puffery, no filler. Say what a thing does.

### PRDs

- Before building a feature, read its PRD in `prds/`. The template is in `prds/README.md`.

<!-- END:grez-standards -->
