<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme: light)" srcset="assets/banner-mobile-light.svg">
  <source media="(max-width: 640px)" srcset="assets/banner-mobile.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img src="assets/banner.svg" alt="Kayra, kasapdev — backend, infrastructure and developer tools" width="100%">
</picture>

<p align="center">
  <a href="#what-i-build">Focus</a> ·
  <a href="#selected-work">Selected work</a> ·
  <a href="#engineering-stack">Stack</a> ·
  <a href="#project-directory">Project directory</a> ·
  <a href="#github-snapshot">Activity</a> ·
  <a href="#contact">Contact</a>
</p>

# Hi, I’m Kayra.

**Backend & full-stack developer based in Türkiye. Founder of [VitrinX](https://vitrinx.net).**

I build APIs, game-server systems and the tools that keep them running. My work spans
**MTA / FiveM platforms, hosting infrastructure, developer utilities and small libraries**
in TypeScript, PHP, Java, Rust and Go.

I like clear boundaries, understandable data flows and software I can inspect and maintain.
The repositories below range from practical applications to focused systems experiments.

**[Portfolio ↗](https://kasapdev.com.tr)** &nbsp; **[LinkedIn ↗](https://www.linkedin.com/in/kayrakasapoglu)** &nbsp; **[Browse repositories ↗](https://github.com/kasapdev?tab=repositories)**

## What I build

| Area | Work I focus on |
|:---|:---|
| **Backend systems** | REST APIs, application architecture, integrations, MySQL and data modeling. |
| **Game-server platforms** | MTA / FiveM modules, event-driven services and server-side tooling. |
| **Infrastructure** | Linux services, process supervision, hosting operations and deployment automation. |
| **Libraries & tools** | Storage and distributed-systems experiments, standalone libraries and browser utilities. |

<!--COUNTS:START-->
| **45** | **23** | **15** | **12** |
|:---:|:---:|:---:|:---:|
| browser utilities | Rust & Go libraries | PHP & Java libraries | TypeScript tool repos |
<!--COUNTS:END-->

<sub>Repository groups count original public repositories, excluding forks. Counts and activity are maintained by my profile workflow.</sub>

## Selected work

<table>
<tr>
<td width="50%" valign="top">
  <h3><a href="https://github.com/kasapdev/server-warden">Server Warden</a></h3>
  <p><strong>Operate long-running services.</strong></p>
  <p>A self-hosted supervisor and dashboard for game servers, bots and workers. Restart policies, resource monitoring, logs and scheduled backups.</p>
  <p><sub>TypeScript · operations</sub></p>
  <p><a href="https://github.com/kasapdev/server-warden">Explore repository ↗</a></p>
</td>
<td width="50%" valign="top">
  <h3><a href="https://github.com/kasapdev/rs-lsmtree">LSM-tree store</a></h3>
  <p><strong>Understand the storage engine.</strong></p>
  <p>A dependency-free Rust key-value store with SSTables, tombstone deletes and compaction. An implementation of the storage concepts I want to understand.</p>
  <p><sub>Rust · storage</sub></p>
  <p><a href="https://github.com/kasapdev/rs-lsmtree">Explore repository ↗</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <h3><a href="https://github.com/kasapdev/kasap-ai-tools">Kasap AI Tools</a></h3>
  <p><strong>Connect AI to practical workflows.</strong></p>
  <p>A shared agent core with Discord support, game-development assistance, logistics tools and e-commerce utilities.</p>
  <p><sub>TypeScript · AI tooling</sub></p>
  <p><a href="https://github.com/kasapdev/kasap-ai-tools">Explore repository ↗</a></p>
</td>
<td width="50%" valign="top">
  <h3><a href="https://github.com/kasapdev/rs-raftlite">Raft Lite</a></h3>
  <p><strong>Explore distributed coordination.</strong></p>
  <p>A scoped, deterministically simulated Raft core focused on leader election and log replication.</p>
  <p><sub>Rust · distributed systems</sub></p>
  <p><a href="https://github.com/kasapdev/rs-raftlite">Explore repository ↗</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <h3><a href="https://github.com/kasapdev/kasap-hosting-infra-tools">Hosting &amp; infrastructure</a></h3>
  <p><strong>Make infrastructure easier to run.</strong></p>
  <p>Uptime monitoring, cPanel migration assistance, certificate renewal tracking and nginx configuration checks.</p>
  <p><sub>TypeScript · infrastructure</sub></p>
  <p><a href="https://github.com/kasapdev/kasap-hosting-infra-tools">Explore repository ↗</a></p>
</td>
<td width="50%" valign="top">
  <h3><a href="https://github.com/kasapdev/json-formatter-pro">JSON Formatter Pro</a></h3>
  <p><strong>Keep everyday tools close.</strong></p>
  <p>Format, validate and inspect JSON in the browser with syntax highlighting. A small utility with a direct, usable interface.</p>
  <p><sub>JavaScript · browser utility</sub></p>
  <p><a href="https://github.com/kasapdev/json-formatter-pro">Explore repository ↗</a> · <a href="https://kasapdev.github.io/json-formatter-pro/">Open tool ↗</a></p>
</td>
</tr>
</table>

## Engineering stack

| Layer | Technologies |
|:---|:---|
| **Application development** | `TypeScript` `JavaScript` `Node.js` `PHP` `Java` |
| **Systems & game servers** | `Rust` `Go` `Lua` `MTA` `FiveM` |
| **Data & operations** | `MySQL` `Linux` `nginx` `systemd` `PM2` |
| **Delivery** | `Git` `GitHub Actions` `pnpm` `Automated tests` |

## Project directory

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

## GitHub snapshot

<sub>Generated from GitHub API data by <a href="https://github.com/kasapdev/kasap-profile-tools">kasap-profile-tools</a>. Language shares describe repository bytes, not a measure of proficiency.</sub>

<!--STATS:START-->
| Metric | Value |
| --- | --- |
| Public repositories | 123 |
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

<details>
<summary><strong>Recently updated public projects</strong></summary>

<!--RECENT:START-->
- **[markdown-notepad-pro](https://github.com/kasapdev/markdown-notepad-pro)** — last pushed 2026-12-25 — Markdown editor with live preview, multi-note management and autosave. Zero dependencies.
- **[discord-embed-builder-pro](https://github.com/kasapdev/discord-embed-builder-pro)** — last pushed 2026-12-25 — Design rich Discord embeds visually with live preview and JSON webhook export. Pure Vanilla JS.
- **[qr-generator-pro](https://github.com/kasapdev/qr-generator-pro)** — last pushed 2026-12-25 — Beautiful QR codes for URLs, WiFi, email, phone and SMS. PNG and SVG export. 100 percent offline Vanilla JS.
- **[password-generator-pro](https://github.com/kasapdev/password-generator-pro)** — last pushed 2026-12-25 — Cryptographically-secure password generator with live strength and entropy analysis. Vanilla JS, no frameworks.
- **[uuid-generator-pro](https://github.com/kasapdev/uuid-generator-pro)** — last pushed 2026-12-25 — Generate UUID v4 and ULID identifiers in bulk, with a real manual RFC4122 fallback and a from-scratch ULID implementation. Vanilla JS, no frameworks.
<!--RECENT:END-->

</details>

## Contact

For project discussions, technical collaboration or career opportunities:

- **Website:** [kasapdev.com.tr](https://kasapdev.com.tr)
- **LinkedIn:** [kayrakasapoglu](https://www.linkedin.com/in/kayrakasapoglu)
- **Discord:** `kasapdev`

<sub>For a repository-specific bug or proposal, use that project’s issue tracker.</sub>

<br>

<img src="assets/footer.svg" alt="Built in Türkiye. Shared on GitHub." width="100%">
