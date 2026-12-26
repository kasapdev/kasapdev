<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme: light)" srcset="assets/studio-hero-mobile-light.svg">
  <source media="(max-width: 640px)" srcset="assets/studio-hero-mobile.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/studio-hero-light.svg">
  <img src="assets/studio-hero.svg" alt="Kayra Kasapoğlu — backend and full-stack developer. Systems thinking. Practical software." width="100%">
</picture>

<p align="center">
  <a href="https://kasapdev.com.tr"><strong>Portfolio ↗</strong></a> &nbsp; / &nbsp;
  <a href="#selected-work">Selected work</a> &nbsp; / &nbsp;
  <a href="#engineering-toolkit">Toolkit</a> &nbsp; / &nbsp;
  <a href="#repository-index">Repository index</a> &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/kayrakasapoglu"><strong>LinkedIn ↗</strong></a>
</p>

## The engineer behind the code

I'm **Kayra**, a backend & full-stack developer based in **Türkiye**, currently building **[EduMin](https://edumin.app)**.

I build the software behind applications: APIs, game-server platforms, hosting infrastructure and developer tools. My repositories also explore the internals of storage engines, data structures and distributed coordination.

**My approach:** follow the data, make failure paths explicit, and keep the implementation understandable.

<br>

## Current focus: EduMin

My main focus is **[EduMin](https://edumin.app)** — an educational platform for children aged **3–12**, bringing together learning games, subject practice and progress tracking for families and teachers.

<a href="https://edumin.app">
<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme: light)" srcset="assets/project-edumin-mobile-light.svg">
  <source media="(max-width: 640px)" srcset="assets/project-edumin-mobile.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/project-edumin-light.svg">
  <img src="assets/project-edumin.svg" alt="EduMin — Educational games, practice and progress tracking for ages 3–12. Web and Android." width="100%">
</picture>
</a>

**[Explore EduMin ↗](https://edumin.app)**

<br>

## Selected work

Four projects across operations, storage, developer workflows and distributed systems. Each card opens the source.

<a href="https://github.com/kasapdev/server-warden">
<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme: light)" srcset="assets/project-server-warden-mobile-light.svg">
  <source media="(max-width: 640px)" srcset="assets/project-server-warden-mobile.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/project-server-warden-light.svg">
  <img src="assets/project-server-warden.svg" alt="Server Warden — A control room for long-running services. Supervision, resource monitoring, logs and backups." width="100%">
</picture>
</a>

<a href="https://github.com/kasapdev/rs-lsmtree">
<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme: light)" srcset="assets/project-rs-lsmtree-mobile-light.svg">
  <source media="(max-width: 640px)" srcset="assets/project-rs-lsmtree-mobile.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/project-rs-lsmtree-light.svg">
  <img src="assets/project-rs-lsmtree.svg" alt="LSM-tree Store — Storage internals, built from the ground up. SSTables, tombstones and compaction in Rust." width="100%">
</picture>
</a>

<a href="https://github.com/kasapdev/kasap-ai-tools">
<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme: light)" srcset="assets/project-kasap-ai-tools-mobile-light.svg">
  <source media="(max-width: 640px)" srcset="assets/project-kasap-ai-tools-mobile.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/project-kasap-ai-tools-light.svg">
  <img src="assets/project-kasap-ai-tools.svg" alt="Kasap AI Tools — A shared core for practical AI tooling. Discord, game development, logistics and commerce." width="100%">
</picture>
</a>

<a href="https://github.com/kasapdev/rs-raftlite">
<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme: light)" srcset="assets/project-rs-raftlite-mobile-light.svg">
  <source media="(max-width: 640px)" srcset="assets/project-rs-raftlite-mobile.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/project-rs-raftlite-light.svg">
  <img src="assets/project-rs-raftlite.svg" alt="Raft Lite — A focused experiment in coordination. Leader election and log replication, simulated." width="100%">
</picture>
</a>

**Also in the workshop**

- **[Hosting & infrastructure tools ↗](https://github.com/kasapdev/kasap-hosting-infra-tools)** — Uptime monitoring, migrations, certificate tracking and nginx checks.
- **[JSON Formatter Pro ↗](https://github.com/kasapdev/json-formatter-pro)** — Format, validate and inspect JSON with syntax highlighting. [Open the tool ↗](https://kasapdev.github.io/json-formatter-pro/)

<br>

## Engineering toolkit

| Build | Work with |
|:---|:---|
| **Applications & APIs** | <code>TypeScript</code> <code>JavaScript</code> <code>Node.js</code> <code>PHP</code> <code>Java</code> |
| **Systems & libraries** | <code>Rust</code> <code>Go</code> · storage, indexing, caching and coordination |
| **Game-server platforms** | <code>Lua</code> <code>MTA</code> <code>FiveM</code> · server modules and integrations |
| **Infrastructure & data** | <code>Linux</code> <code>nginx</code> <code>systemd</code> <code>PM2</code> <code>MySQL</code> |
| **Delivery & maintenance** | <code>Git</code> <code>GitHub Actions</code> <code>pnpm</code> · regression tests and automation |

### What I care about

- **Understandable systems.** Clear boundaries, visible state and data flows that can be traced.
- **Useful tools.** Small interfaces that solve a concrete task with a direct path to the result.
- **Maintainable code.** Focused modules, explicit edge cases and tests that capture real behavior.

<br>

## Repository index

A map of my original public projects. Explore the collections below for source code and individual demos.

<!--COUNTS:START-->
| **45** | **23** | **15** | **12** |
|:---:|:---:|:---:|:---:|
| browser utilities | Rust & Go libraries | PHP & Java libraries | TypeScript tool repos |
<!--COUNTS:END-->

<sub>Counts exclude forks and are refreshed by my profile workflow.</sub>

<details>
<summary><strong>Systems & backend libraries</strong> — Rust, Go, PHP and Java</summary>

### Rust & Go

Storage, search, caching, concurrency and distributed-systems experiments.

**Rust** · 15 repos

| Domain | Repo | What it is |
|---|---|---|
| Storage & search | **[rs-lsmtree](https://github.com/kasapdev/rs-lsmtree)** | LSM-tree KV store: SSTables, tombstone deletes, compaction |
| | **[rs-invertedindex](https://github.com/kasapdev/rs-invertedindex)** | Mini search engine: inverted index, TF-IDF ranking, boolean AND/OR/NOT parser |
| | **[rs-skiplist](https://github.com/kasapdev/rs-skiplist)** | Probabilistic skip-list ordered map, cross-checked against `BTreeMap` |
| | **[rs-trie](https://github.com/kasapdev/rs-trie)** | Compressed radix trie (PATRICIA-style) for exact and prefix lookup |
| | **[rs-quadtree](https://github.com/kasapdev/rs-quadtree)** | 2D quadtree spatial index for fast range queries |
| | **[rs-lru](https://github.com/kasapdev/rs-lru)** | O(1) LRU cache on a safe index-based arena |
| Distributed systems | **[rs-raftlite](https://github.com/kasapdev/rs-raftlite)** | Raft core, deterministically simulated: leader election + log replication |
| | **[rs-crdt](https://github.com/kasapdev/rs-crdt)** | GCounter, PNCounter, LWW-Register and OR-Set |
| | **[rs-vectorclock](https://github.com/kasapdev/rs-vectorclock)** | Vector clocks for causality tracking and conflict detection |
| | **[rs-consistenthash](https://github.com/kasapdev/rs-consistenthash)** | Consistent-hash ring with virtual nodes and minimal remapping |
| | **[rs-merkletree](https://github.com/kasapdev/rs-merkletree)** | Merkle tree with proof generation and verification |
| Probabilistic & concurrency | **[rs-bloomfilter](https://github.com/kasapdev/rs-bloomfilter)** | Bloom and counting Bloom filters with double hashing and deletion |
| | **[rs-hyperloglog](https://github.com/kasapdev/rs-hyperloglog)** | HyperLogLog cardinality estimator (the algorithm behind Redis `PFCOUNT`) |
| | **[rs-ringbuffer](https://github.com/kasapdev/rs-ringbuffer)** | Lock-free single-producer/single-consumer ring buffer on atomics |
| | **[rs-ratelimit](https://github.com/kasapdev/rs-ratelimit)** | Thread-safe token bucket, sliding window and leaky bucket limiters |

<details>
<summary><b>Go</b> · 8 repos, stdlib-only</summary>

<br>

| Repo | What it is |
|---|---|
| **[go-ratelimiter](https://github.com/kasapdev/go-ratelimiter)** | Thread-safe token bucket and sliding window rate limiters |
| **[go-cache](https://github.com/kasapdev/go-cache)** | Generic thread-safe LRU cache with TTL |
| **[go-retry](https://github.com/kasapdev/go-retry)** | Context-aware retry with configurable backoff |
| **[go-cronparse](https://github.com/kasapdev/go-cronparse)** | 5-field cron parser, describer and next-run calculator |
| **[go-jsondiff](https://github.com/kasapdev/go-jsondiff)** | Structural JSON diff and patch with JSON-Pointer paths |
| **[go-cliflags](https://github.com/kasapdev/go-cliflags)** | Lightweight CLI flag parser with subcommands |
| **[go-csvkit](https://github.com/kasapdev/go-csvkit)** | CSV diffing and pivot/aggregation utilities |
| **[go-envconfig](https://github.com/kasapdev/go-envconfig)** | Typed `.env` loader with reflection-based struct binding |

</details>


### PHP & Java

Focused backend libraries with small APIs and standalone test harnesses.

<details>
<summary><b>PHP 8.1+</b> · 8 libraries</summary>

<br>

| Repo | What it does |
|---|---|
| **[php-micro-router](https://github.com/kasapdev/php-micro-router)** | Regex-based router: named params, groups, onion-style middleware |
| **[php-query-builder](https://github.com/kasapdev/php-query-builder)** | Fluent SQL builder, always-parameterized (injection-safe by construction) |
| **[php-jwt-auth](https://github.com/kasapdev/php-jwt-auth)** | JWT encode/decode/verify — HS256 & RS256, typed exceptions |
| **[php-rate-limiter](https://github.com/kasapdev/php-rate-limiter)** | Token-bucket & sliding-window limiters, array/file storage backends |
| **[php-env-validator](https://github.com/kasapdev/php-env-validator)** | Typed `.env` loader/validator, aggregates all violations at once |
| **[php-migration-runner](https://github.com/kasapdev/php-migration-runner)** | PDO migration runner: migrate/rollback/status, tested on real SQLite |
| **[php-cache-lite](https://github.com/kasapdev/php-cache-lite)** | PSR-16-shaped cache, in-memory & file drivers with TTL |
| **[php-request-validator](https://github.com/kasapdev/php-request-validator)** | Laravel-style validation rules for request/form data |

</details>

<details>
<summary><b>Java 17</b> · 7 libraries</summary>

<br>

| Repo | What it does |
|---|---|
| **[java-json-diff](https://github.com/kasapdev/java-json-diff)** | Hand-rolled JSON parser + structural diff by JSON-pointer path |
| **[java-rate-limiter](https://github.com/kasapdev/java-rate-limiter)** | Thread-safe token-bucket & sliding-window limiters |
| **[java-csv-toolkit](https://github.com/kasapdev/java-csv-toolkit)** | RFC 4180 CSV reader/writer, exact round-trip guaranteed |
| **[java-cli-arg-parser](https://github.com/kasapdev/java-cli-arg-parser)** | Lightweight CLI flag/option/positional parser with help text |
| **[java-simple-cache](https://github.com/kasapdev/java-simple-cache)** | Thread-safe LRU cache with per-entry TTL |
| **[java-env-config](https://github.com/kasapdev/java-env-config)** | Typed `.env` config loader with aggregated validation |
| **[java-retry](https://github.com/kasapdev/java-retry)** | Retry-with-backoff utility, jitter, retryable-exception filtering |

</details>

</details>

<details>
<summary><strong>AI, automation & development tools</strong> — agents, SDKs and infrastructure</summary>

### AI, automation & development

TypeScript and Node.js projects for agents, SDKs, hosting and day-to-day development.

| Repo | What it does |
|------|--------------|
| **[kasap-ai-tools](https://github.com/kasapdev/kasap-ai-tools)** | Shared Claude-agent core + Discord support bot, Roblox/Godot design assistant, logistics SDK, e-commerce listing optimizer, PDF invoice extractor, LLM cost tracker |
| **[kasap-dev-cli-tools](https://github.com/kasapdev/kasap-dev-cli-tools)** | repo-health-cli, commitlint-tr, env-doctor, pkg-bloat, changelog-gen |
| **[kasap-api-sdk-kit](https://github.com/kasapdev/kasap-api-sdk-kit)** | Typed SDK clients: Steam Market, Discord webhooks, Twitch clips, Roblox Open Cloud, Godot Asset Library |
| **[kasap-automation-bots](https://github.com/kasapdev/kasap-automation-bots)** | eBay price watcher, uptime bots, domain/SSL expiry notifier, issue triage, Discord ticket/economy bots |
| **[kasap-roblox-godot-tools](https://github.com/kasapdev/kasap-roblox-godot-tools)** | Luau formatter, save inspector, DataStore backup, anti-cheat heuristics, analytics SDK, dialogue editor |
| **[kasap-hosting-infra-tools](https://github.com/kasapdev/kasap-hosting-infra-tools)** | Uptime dashboard, cPanel migration helper, SSL renewal watcher, nginx config linter |
| **[kasap-logistics-tools](https://github.com/kasapdev/kasap-logistics-tools)** | Fleet fuel tracker, route cost calculator, CMR parser, customs tariff lookup, carrier tracking |
| **[kasap-dev-productivity-tools](https://github.com/kasapdev/kasap-dev-productivity-tools)** | Encrypted dotfiles sync, snippet vault, PR size labeler, stale-branch reporter |
| **[kasap-quality-tools](https://github.com/kasapdev/kasap-quality-tools)** | Flaky test detector, API contract diff, seed data generator, load-test tool |
| **[kasap-security-tools](https://github.com/kasapdev/kasap-security-tools)** | Git secret scanner, rate-limit middleware kit, CORS config auditor |
| **[kasap-data-viz-tools](https://github.com/kasapdev/kasap-data-viz-tools)** | CSV-to-dashboard, log parser/summarizer, JSON Schema diff visualizer |
| **[kasap-profile-tools](https://github.com/kasapdev/kasap-profile-tools)** | Curated awesome-list + the GitHub Action that regenerates this profile |

</details>

<details>
<summary><strong>Browser utilities</strong> — explore tools and live demos</summary>

### Browser utilities

Individual browser utilities with source code and demos. Features and network requirements are documented in each repository.

<details>
<summary><b>Developer Utilities</b> · 11 tools</summary>

<br>

| Tool | What it does | Links |
|---|---|---|
| **Regex Tester Pro** | Live regex matching, capture groups & replace preview | [Demo](https://kasapdev.github.io/regex-tester-pro/) · [Code](https://github.com/kasapdev/regex-tester-pro) |
| **Cron Expression Builder Pro** | Visual cron builder with plain-English explanation | [Demo](https://kasapdev.github.io/cron-expression-builder-pro/) · [Code](https://github.com/kasapdev/cron-expression-builder-pro) |
| **Diff Checker Pro** | Line & word-level text/code diff, side-by-side or unified | [Demo](https://kasapdev.github.io/diff-checker-pro/) · [Code](https://github.com/kasapdev/diff-checker-pro) |
| **JWT Decoder Pro** | Decode & inspect JWT header/payload/claims | [Demo](https://kasapdev.github.io/jwt-decoder-pro/) · [Code](https://github.com/kasapdev/jwt-decoder-pro) |
| **Hash Generator Pro** | MD5/SHA-1/256/384/512 for text & files | [Demo](https://kasapdev.github.io/hash-generator-pro/) · [Code](https://github.com/kasapdev/hash-generator-pro) |
| **UUID / ULID Generator Pro** | Bulk UUID v4 & ULID generation | [Demo](https://kasapdev.github.io/uuid-generator-pro/) · [Code](https://github.com/kasapdev/uuid-generator-pro) |
| **CSV ⇄ JSON Pro** | Bidirectional CSV/JSON converter with type inference | [Demo](https://kasapdev.github.io/csv-to-json-pro/) · [Code](https://github.com/kasapdev/csv-to-json-pro) |
| **Gitignore Generator Pro** | Merge curated `.gitignore` templates for 20+ stacks | [Demo](https://kasapdev.github.io/gitignore-generator-pro/) · [Code](https://github.com/kasapdev/gitignore-generator-pro) |
| **License Picker Pro** | Compare & generate real OSS license text | [Demo](https://kasapdev.github.io/license-picker-pro/) · [Code](https://github.com/kasapdev/license-picker-pro) |
| **README Generator Pro** | Build a README with badges & live preview | [Demo](https://kasapdev.github.io/readme-generator-pro/) · [Code](https://github.com/kasapdev/readme-generator-pro) |
| **Text Case Converter Pro** | camelCase / snake_case / kebab-case & more, live | [Demo](https://kasapdev.github.io/text-case-converter-pro/) · [Code](https://github.com/kasapdev/text-case-converter-pro) |

</details>

<details>
<summary><b>Backend & Ops</b> · 7 tools</summary>

<br>

| Tool | What it does | Links |
|---|---|---|
| **.htaccess Generator Pro** | HTTPS/www redirects, caching, security headers, compression | [Demo](https://kasapdev.github.io/htaccess-generator-pro/) · [Code](https://github.com/kasapdev/htaccess-generator-pro) |
| **Placeholder Image Generator Pro** | Canvas-generated placeholder images, no hosted service needed | [Demo](https://kasapdev.github.io/placeholder-image-generator-pro/) · [Code](https://github.com/kasapdev/placeholder-image-generator-pro) |
| **HTTP Status Code Reference Pro** | Searchable status codes + "which code should I use" helper | [Demo](https://kasapdev.github.io/http-status-code-reference-pro/) · [Code](https://github.com/kasapdev/http-status-code-reference-pro) |
| **CLI Color Code Picker Pro** | ANSI escape code builder with live terminal preview | [Demo](https://kasapdev.github.io/cli-color-code-picker-pro/) · [Code](https://github.com/kasapdev/cli-color-code-picker-pro) |
| **DB Connection String Builder Pro** | MySQL/Postgres/MongoDB/Redis URI builder & parser | [Demo](https://kasapdev.github.io/db-connection-string-builder-pro/) · [Code](https://github.com/kasapdev/db-connection-string-builder-pro) |
| **Nginx Config Generator Pro** | Static site, reverse proxy, SSL & rate-limit server blocks | [Demo](https://kasapdev.github.io/nginx-config-generator-pro/) · [Code](https://github.com/kasapdev/nginx-config-generator-pro) |
| **API Mock Generator Pro** | Realistic fake JSON data from a schema, with type inference | [Demo](https://kasapdev.github.io/api-mock-generator-pro/) · [Code](https://github.com/kasapdev/api-mock-generator-pro) |

</details>

<details>
<summary><b>Design & Assets</b> · 5 tools</summary>

<br>

| Tool | What it does | Links |
|---|---|---|
| **CSS Gradient Generator Pro** | Multi-stop linear/radial/conic gradient builder | [Demo](https://kasapdev.github.io/css-gradient-generator-pro/) · [Code](https://github.com/kasapdev/css-gradient-generator-pro) |
| **Favicon Generator Pro** | Full favicon set (16-512px) from one image | [Demo](https://kasapdev.github.io/favicon-generator-pro/) · [Code](https://github.com/kasapdev/favicon-generator-pro) |
| **SVG Optimizer Pro** | Client-side SVG minifier with before/after preview | [Demo](https://kasapdev.github.io/svg-optimizer-pro/) · [Code](https://github.com/kasapdev/svg-optimizer-pro) |
| **Base64 Image Converter Pro** | Image ⇄ base64 data URI, both directions | [Demo](https://kasapdev.github.io/base64-image-converter-pro/) · [Code](https://github.com/kasapdev/base64-image-converter-pro) |
| **ASCII Art Generator Pro** | Text-to-banner ASCII art, 3 font styles | [Demo](https://kasapdev.github.io/ascii-art-generator-pro/) · [Code](https://github.com/kasapdev/ascii-art-generator-pro) |

</details>

<details>
<summary><b>Site & Page Builders</b> · 4 tools</summary>

<br>

| Tool | What it does | Links |
|---|---|---|
| **Maintenance Page Pro** | Design & export "under maintenance" pages | [Demo](https://kasapdev.github.io/maintenance-page-pro) · [Code](https://github.com/kasapdev/maintenance-page-pro) |
| **Status Page Pro** | Self-hosted service status dashboard | [Demo](https://kasapdev.github.io/status-page-pro) · [Code](https://github.com/kasapdev/status-page-pro) |
| **Coming Soon Builder Pro** | Launch countdown pages with email capture | [Demo](https://kasapdev.github.io/coming-soon-pro) · [Code](https://github.com/kasapdev/coming-soon-pro) |
| **Error Page Builder Pro** | Craft & export gorgeous 404 / 500 pages | [Demo](https://kasapdev.github.io/error-page-pro) · [Code](https://github.com/kasapdev/error-page-pro) |

</details>

<details>
<summary><b>Discord & Game Server</b> · 4 tools</summary>

<br>

| Tool | What it does | Links |
|---|---|---|
| **Discord Embed Builder Pro** | Visual Discord embed designer + webhook JSON | [Demo](https://kasapdev.github.io/discord-embed-builder-pro) · [Code](https://github.com/kasapdev/discord-embed-builder-pro) |
| **FiveM Command Builder Pro** | Generate Native / QBCore / ESX Lua commands | [Demo](https://kasapdev.github.io/fivem-command-builder-pro) · [Code](https://github.com/kasapdev/fivem-command-builder-pro) |
| **Discord Webhook Tester Pro** | Visual embed builder that sends real test payloads | [Demo](https://kasapdev.github.io/discord-webhook-tester-pro/) · [Code](https://github.com/kasapdev/discord-webhook-tester-pro) |
| **Minecraft MOTD Generator Pro** | §-code MOTD builder with server-list preview | [Demo](https://kasapdev.github.io/minecraft-motd-generator-pro/) · [Code](https://github.com/kasapdev/minecraft-motd-generator-pro) |

</details>

<details>
<summary><b>Documents & Time</b> · 8 tools</summary>

<br>

| Tool | What it does | Links |
|---|---|---|
| **Invoice Generator Pro** | Line-item invoices with print-to-PDF | [Demo](https://kasapdev.github.io/invoice-generator-pro/) · [Code](https://github.com/kasapdev/invoice-generator-pro) |
| **Resume Builder Pro** | CV builder with 2 themes & print export | [Demo](https://kasapdev.github.io/resume-builder-pro/) · [Code](https://github.com/kasapdev/resume-builder-pro) |
| **Changelog Generator Pro** | Keep-a-Changelog-format entry builder | [Demo](https://kasapdev.github.io/changelog-generator-pro/) · [Code](https://github.com/kasapdev/changelog-generator-pro) |
| **Meta Tag Generator Pro** | SEO/OG/Twitter meta tags with live social previews | [Demo](https://kasapdev.github.io/meta-tag-generator-pro/) · [Code](https://github.com/kasapdev/meta-tag-generator-pro) |
| **Countdown Widget Pro** | Themed countdown + embeddable HTML snippet | [Demo](https://kasapdev.github.io/countdown-widget-pro/) · [Code](https://github.com/kasapdev/countdown-widget-pro) |
| **Unit Converter Pro** | Length/weight/temp/area/volume/data-storage | [Demo](https://kasapdev.github.io/unit-converter-pro/) · [Code](https://github.com/kasapdev/unit-converter-pro) |
| **Timezone Converter Pro** | Multi-timezone converter + meeting planner | [Demo](https://kasapdev.github.io/timezone-converter-pro/) · [Code](https://github.com/kasapdev/timezone-converter-pro) |
| **Lorem Ipsum Generator Pro** | Placeholder text, classic & themed word banks | [Demo](https://kasapdev.github.io/lorem-ipsum-generator-pro/) · [Code](https://github.com/kasapdev/lorem-ipsum-generator-pro) |

</details>

<details>
<summary><b>Everyday Tools</b> · 6 tools</summary>

<br>

| Tool | What it does | Links |
|---|---|---|
| **Password Generator Pro** | Cryptographic passwords with live entropy analysis | [Demo](https://kasapdev.github.io/password-generator-pro) · [Code](https://github.com/kasapdev/password-generator-pro) |
| **QR Generator Pro** | QR codes for URL, WiFi, email & SMS - PNG & SVG | [Demo](https://kasapdev.github.io/qr-generator-pro) · [Code](https://github.com/kasapdev/qr-generator-pro) |
| **JSON Formatter Pro** | Beautify, minify & validate JSON with highlighting | [Demo](https://kasapdev.github.io/json-formatter-pro) · [Code](https://github.com/kasapdev/json-formatter-pro) |
| **Color Palette Generator Pro** | HEX / RGB / HSL palettes with harmony modes | [Demo](https://kasapdev.github.io/color-palette-generator-pro) · [Code](https://github.com/kasapdev/color-palette-generator-pro) |
| **Pomodoro Timer Pro** | Focus timer with SVG ring, streaks & stats | [Demo](https://kasapdev.github.io/pomodoro-timer-pro) · [Code](https://github.com/kasapdev/pomodoro-timer-pro) |
| **Markdown Notepad Pro** | Live markdown editor with multi-note manager | [Demo](https://kasapdev.github.io/markdown-notepad-pro) · [Code](https://github.com/kasapdev/markdown-notepad-pro) |

</details>

</details>

<br>

## From the workbench

<details>
<summary><strong>Recent repository activity</strong> — expand the latest updates</summary>

<!--RECENT:START-->
- **[kasapdev](https://github.com/kasapdev/kasapdev)** — last pushed 2026-12-26 — GitHub profile README - kasapdev
- **[find-jobs](https://github.com/kasapdev/find-jobs)** — last pushed 2026-12-26
- **[machine-labor-atlas](https://github.com/kasapdev/machine-labor-atlas)** — last pushed 2026-12-26 — Where does AI-assisted code go? Explore 131 links to 33 open-source projects, compare exact lines and reuse the data. By Anton N. Balanov · DOI 10.5281/zenodo.25456607
- **[patchquadrant](https://github.com/kasapdev/patchquadrant)** — last pushed 2026-12-26
- **[spokencue](https://github.com/kasapdev/spokencue)** — last pushed 2026-12-26 — Time animation, sound effects and edits to spoken words instead of timestamps
<!--RECENT:END-->

</details>

<details>
<summary><strong>GitHub snapshot</strong> — repository totals and language distribution</summary>

<!--STATS:START-->
| Metric | Value |
| --- | --- |
| Public repositories | 145 |
| Total stars | 45 |

**Top languages (by bytes across public repos):**

| Language | Share |
| --- | --- |
| JavaScript | 33.7% |
| TypeScript | 25.8% |
| CSS | 16.3% |
| HTML | 8.5% |
| Rust | 5.2% |
| PHP | 4.5% |
<!--STATS:END-->

<sub>Generated by <a href="https://github.com/kasapdev/kasap-profile-tools">kasap-profile-tools</a>. Language shares measure repository bytes across original public repositories, rather than proficiency. Public repository totals include forks.</sub>

</details>

<br>

## Let's connect

For project discussions, technical collaboration or career opportunities:

**[kasapdev.com.tr ↗](https://kasapdev.com.tr)** &nbsp; / &nbsp; **[LinkedIn ↗](https://www.linkedin.com/in/kayrakasapoglu)** &nbsp; / &nbsp; Discord: <strong><code>kasapdev</code></strong>

<sub>For bugs and proposals about a specific repository, use its issue tracker.</sub>

---

<p align="center"><sub><strong>K / KASAPDEV</strong> &nbsp; · &nbsp; Built in Türkiye. Shared on GitHub.</sub></p>
