<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="Riv0Labs — Verification, Systems, and Open Source" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://github.com/kmm405sa-cyber/ctxproof/releases/tag/v2.3.1"><img src="https://img.shields.io/badge/release-ctxproof%20v2.3.1-10B981?style=flat-square&amp;labelColor=0F1419&amp;logo=github&amp;logoColor=white" alt="ctxproof v2.3.1" /></a>
  <a href="#open-source-contributions"><img src="https://img.shields.io/badge/upstream%20PRs-6%20open-F59E0B?style=flat-square&amp;labelColor=0F1419" alt="6 Open Upstream PRs" /></a>
  <a href="#core-standalone-utilities"><img src="https://img.shields.io/badge/CLI%20utilities-24%20zero--dep-2DD4BF?style=flat-square&amp;labelColor=0F1419" alt="24 Zero-Dependency CLI Utilities" /></a>
  <a href="https://github.com/kmm405sa-cyber?tab=repositories"><img src="https://img.shields.io/badge/repositories-34%20public-FB7185?style=flat-square&amp;labelColor=0F1419" alt="34 Public Repositories" /></a>
  <a href="https://github.com/kmm405sa-cyber/Riv0Labs-Unique-Tools"><img src="https://img.shields.io/badge/license-MIT-34D399?style=flat-square&amp;labelColor=0F1419" alt="MIT License" /></a>
</p>

<p align="center">
  <a href="#featured-releases">Featured Releases</a> &nbsp;·&nbsp;
  <a href="#open-source-contributions">Upstream PRs</a> &nbsp;·&nbsp;
  <a href="#focus-matrix">Focus Matrix</a> &nbsp;·&nbsp;
  <a href="#core-standalone-utilities">CLI Utilities (24)</a> &nbsp;·&nbsp;
  <a href="#engineering-standards">Standards</a>
</p>

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/overview-light.svg" />
    <img src="assets/overview-dark.svg" alt="Riv0Labs Verification Metrics, Upstream Contributions, and CLI Runtime Distribution" width="100%" />
  </picture>
</p>

---

## Featured Releases

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/kmm405sa-cyber/ctxproof"><code>ctxproof</code> v2.3.1</a> &nbsp;·&nbsp; Flagship Verification Layer</h3>
      <p><strong>Offline, deterministic verification layer for code changes and task contracts.</strong></p>
      <ul>
        <li><strong>29 deterministic rules across 9 categories</strong> covering secrets, AST security, docs drift, context rot (<code>ROT001</code>–<code>ROT004</code>), hygiene, tests, and supply chain (<code>DEP002</code>).</li>
        <li><strong>Symbol maps, exact-byte &amp; BPE token optimization &amp; parsers</strong>: <code>ctxproof map</code>, budget packing (<code>ctxproof context</code>) with UTF-8 byte metrics + optional <code>ctxproof[tokens]</code> (<code>tiktoken</code>), instruction audits (<code>INS001</code>–<code>INS006</code>), Python AST, 16-language lexers, and optional Tree-sitter CST (<code>ctxproof[parsers]</code>).</li>
        <li><strong>Independent OSS benchmarks (<code>5</code> external repos, <code>4</code> languages)</strong>: <code>96.64%</code> mean byte reduction &amp; <code>95.98%</code> exact <code>o200k_base</code> reduction across <code>click</code>, <code>requests</code>, <code>chi</code>, <code>ky</code>, and <code>ripgrep</code>.</li>
        <li><strong>15 verifiable claim kinds + offline NL claim verification</strong>, JUnit/TAP/<code>pytest</code> collectors, dry-run docs repair, diff-scoped formatting, and passive Claude Code <code>Stop</code> hooks.</li>
        <li><strong>Trusted external <code>--policy</code></strong> gates, bounded <strong>14-tool MCP server</strong>, standalone binaries, and optional <strong>Ed25519 signing</strong> (<code>ctxproof[signing]</code>).</li>
        <li><strong>Zero mandatory runtime dependencies</strong> · <code>pip install ctxproof</code> · 560 tests · <a href="https://pypi.org/project/ctxproof/">PyPI</a> · <a href="https://github.com/kmm405sa-cyber/ctxproof/releases/tag/v2.3.1">GitHub Release v2.3.1</a>.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/kmm405sa-cyber/Riv0Labs-Unique-Tools"><code>Riv0Labs-Unique-Tools</code></a> &nbsp;·&nbsp; Developer CLI Suite</h3>
      <p><strong>Curated collection of 10 original zero-dependency utilities across five runtimes.</strong></p>
      <ul>
        <li>Covers encoding/Trojan Source auditing, cron collision checks, certificate inspection, log bursts, and SQL migration safety.</li>
        <li>Backed by automated test suites, deterministic exit codes, <code>--json</code> output, and live demo captures.</li>
        <li>Available standalone per tool or together with bilingual step-by-step guides in <a href="https://github.com/kmm405sa-cyber/Riv0Labs-Unique-Tools/blob/main/TUTORIAL.md">English</a> and <a href="https://github.com/kmm405sa-cyber/Riv0Labs-Unique-Tools/blob/main/TUTORIAL.ar.md">العربية</a>.</li>
      </ul>
    </td>
  </tr>
</table>

---

## Open-Source Contributions

| Repository | Pull Request | Status | Area | Contribution Summary |
|---|---|---|---|---|
| [`apache/echarts`](https://github.com/apache/echarts) | [`#22155`](https://github.com/apache/echarts/pull/22155) | `Open` | TypeScript / DataViz | Accounts for `moveHandleSize` in `SliderZoomView` layout placeholders and breadth splitting so horizontal and vertical sliders never clip outside container bounds. |
| [`ollama/ollama`](https://github.com/ollama/ollama) | [`#21140`](https://github.com/ollama/ollama/pull/21140) | `Open` | Go / LLM Streaming | Streams `thinking_delta`, `signature_delta`, and `input_json_delta` SSE events in `WebSearchAnthropicWriter.writeStreamContentBlocks` for Anthropic web-search follow-up responses. |
| [`go-chi/chi`](https://github.com/go-chi/chi) | [`#1325`](https://github.com/go-chi/chi/pull/1325) | `Open` | Go / HTTP Middleware | Clarifies `ClientIPFromXFFTrustedProxies` `numTrustedProxies` IP-spoofing vs. proxy-IP pitfalls in godoc and adds regression tests in `middleware/client_ip_test.go`. |
| [`icsharpcode/ILSpy`](https://github.com/icsharpcode/ILSpy) | [`#4493`](https://github.com/icsharpcode/ILSpy/pull/4493) | `Open` | C# / .NET Decompiler | Emits switch-scoped local functions in `StatementBuilder` using `UnionFind`-based placement so decompiled switch blocks recompile cleanly without `CS0103`. |
| [`Tichau/FileConverter`](https://github.com/Tichau/FileConverter) | [`#880`](https://github.com/Tichau/FileConverter/pull/880) | `Open` | C# / WPF Desktop | Adds `Import` and `Export all` preset backup/restore workflows in `SettingsWindow` with XML validation, merge collision renaming, and cancel rollback. |
| [`solongate/agent-security`](https://github.com/solongate/agent-security) | [`#521`](https://github.com/solongate/agent-security/pull/521) | `Open` | Go / TUI &amp; Concurrency | Consolidates duplicate token counters across `live`, `audit`, and `panels` into a shared, race-safe `atomic.Int64` helper (`tui.NextToken()`) with concurrency tests. |

---

## Focus Matrix

| Domain | Stack &amp; Tooling | Key Work |
|---|---|---|
| **Verification &amp; Policy Gates** | Python 3.11+ AST · Tree-sitter opt. · `tiktoken` opt. · Ed25519 | `ctxproof v2.3.1`, `commitrisk`, `sqlguard`, `readmecheck` |
| **Rendering &amp; Streaming Systems** | TypeScript · Go · SSE · HTTP Middleware | `apache/echarts`, `ollama/ollama`, `go-chi/chi`, `agent-security` |
| **Compilers &amp; .NET Tooling** | C# / .NET · IL Lowering · WPF / XAML | `icsharpcode/ILSpy`, `Tichau/FileConverter`, `bomdoctor`, `cronexplain` |
| **Host, TLS &amp; Diagnostics** | Go · PowerShell · Node.js | `sslpeek`, `hostsguard`, `flakegrep`, `logburst`, `hashcheck` |

---

## Core Standalone Utilities

| Tool | Runtime | Domain | Purpose |
|---|---|---|---|
| [`ctxproof`](https://github.com/kmm405sa-cyber/ctxproof) | Python | Verification Gate | `v2.3.1` — 29 diff/rot rules, symbol map, exact-byte &amp; BPE token optimizer, Tree-sitter opt., NL claims, 14-tool MCP &amp; Ed25519 signing. |
| [`bomdoctor`](https://github.com/kmm405sa-cyber/bomdoctor) | C# / .NET | Encoding &amp; Security | Detects UTF BOMs, mixed line endings, zero-width characters, and Trojan Source bidi Unicode controls. |
| [`cronexplain`](https://github.com/kmm405sa-cyber/cronexplain) | C# / .NET | Scheduling | Offline 5-field cron validator, human-readable explainer, and multi-job calendar collision detector. |
| [`hashcheck`](https://github.com/kmm405sa-cyber/hashcheck) | C# / .NET | Integrity | Generates and verifies SHA-256 and SHA-512 checksum manifests. |
| [`sslpeek`](https://github.com/kmm405sa-cyber/sslpeek) | PowerShell | TLS / Security | Inspects certificate expiry, issuer, and SAN entries for HTTPS hosts and local `.pem`/`.crt` files. |
| [`hostsguard`](https://github.com/kmm405sa-cyber/hostsguard) | PowerShell | Windows / Security | Read-only OS hosts-file auditor detecting duplicate entries, invalid IPs, and non-loopback local redirects. |
| [`pathdoctor`](https://github.com/kmm405sa-cyber/pathdoctor) | PowerShell | Windows / Environment | Detects duplicate, missing, and shadowed `PATH` entries. |
| [`sqlguard`](https://github.com/kmm405sa-cyber/sqlguard) | Python | Database Safety | Offline SQL migration safety linter flagging `DROP`, `TRUNCATE`, unguarded `DELETE`/`UPDATE`, and unsafe `NOT NULL` columns. |
| [`commitrisk`](https://github.com/kmm405sa-cyber/commitrisk) | Python | Release / Git | Deterministic git diff blast-radius and release-risk scorer (`0–100`). |
| [`flakegrep`](https://github.com/kmm405sa-cyber/flakegrep) | Go | Test Reliability | Cross-language flaky-test pattern detector (`sleep`, wall-clock usage, unseeded randomness, hardcoded ports). |
| [`logburst`](https://github.com/kmm405sa-cyber/logburst) | Go | Log Diagnostics | Offline log silent-gap and per-minute error-burst anomaly finder. |

<details>
<summary><strong>More Standalone CLI Utilities (13 additional repositories)</strong></summary>

| Tool | Runtime | Purpose |
|---|---|---|
| [`envmatrix`](https://github.com/kmm405sa-cyber/envmatrix) | Node.js | Cross-references environment variables used in code against `.env.example`. |
| [`envlint`](https://github.com/kmm405sa-cyber/envlint) | Go | Lints `.env` files, flags redacted secrets, and detects drift against `.env.example`. |
| [`svgdiet`](https://github.com/kmm405sa-cyber/svgdiet) | Node.js | Safe SVG bloat auditor and Inkscape/Sodipodi metadata stripper (dry-run by default). |
| [`httpcheck`](https://github.com/kmm405sa-cyber/httpcheck) | Node.js | HTTP/HTTPS health checker for status codes, latency, body matches, and JSON output. |
| [`portwait`](https://github.com/kmm405sa-cyber/portwait) | Go | Waits cleanly until a TCP `host:port` endpoint becomes ready. |
| [`portpilot`](https://github.com/kmm405sa-cyber/portpilot) | Python | Cross-platform utility to find and stop the process bound to a port. |
| [`jsonkeydiff`](https://github.com/kmm405sa-cyber/jsonkeydiff) | Node.js | Validates JSON configs, diffs nested keys, and formats consistently. |
| [`disktrim`](https://github.com/kmm405sa-cyber/disktrim) | PowerShell | Dry-run-first cleaner for heavy build and artifact folders (`node_modules`, `__pycache__`, `dist`, `build`). |
| [`filetidy`](https://github.com/kmm405sa-cyber/filetidy) | Python | Organizes directories by file type with dry-run previews and undo support. |
| [`readmecheck`](https://github.com/kmm405sa-cyber/readmecheck) | Python | Audits repositories for broken Markdown links, missing core files, and redacted secrets. |
| [`commit-digest`](https://github.com/kmm405sa-cyber/commit-digest) | Python | Turns git commit history into a structured changelog or standup summary. |
| [`snippetbox`](https://github.com/kmm405sa-cyber/snippetbox) | Python | Stores, tags, filters, renders (`{{var}}`), and exports reusable local code snippets. |
| [`quickstash`](https://github.com/kmm405sa-cyber/quickstash) | Python | Stashes, tags, searches, pops, and exports local notes, commands, and URLs. |

</details>

---

## Engineering Standards

- **Zero-dependency core** — Tools run directly on standard runtimes (`.NET`, `Go`, `Python`, `Node.js`, `PowerShell`) without external dependency trees.
- **Safe by default** — Offline analysis, allowlisted subprocess bounds, and dry-run modes precede any execution or write.
- **Deterministic CLI output** — Predictable exit codes and `--json` schemas across utilities for shell pipelines and CI verification.

---

<p align="center">
  Saudi Arabia &nbsp;·&nbsp;
  <a href="https://discord.gg/zqTrphJHTT">Discord</a> &nbsp;·&nbsp;
  <a href="https://pypi.org/project/ctxproof/">PyPI (<code>ctxproof</code>)</a> &nbsp;·&nbsp;
  <a href="https://github.com/kmm405sa-cyber/ctxproof/releases/tag/v2.3.1">GitHub Release v2.3.1</a> &nbsp;·&nbsp;
  <a href="https://github.com/kmm405sa-cyber/Riv0Labs-Unique-Tools">Flagship Suite</a> &nbsp;·&nbsp;
  <a href="https://github.com/kmm405sa-cyber?tab=repositories">All Repositories (34)</a>
</p>
