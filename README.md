<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="Riv0Labs — Systems, Open Source and Developer Tooling" width="100%" />
  </picture>
</p>

<p align="center">
  <strong>Systems &amp; Open-Source Engineer</strong> — TypeScript &amp; Go rendering/streaming systems, .NET IL tooling, WPF desktop workflows, and zero-dependency CLI utilities.
</p>

<p align="center">
  <a href="#open-source-contributions">Open-Source Contributions</a> &nbsp;·&nbsp;
  <a href="#focus-areas">Focus Areas</a> &nbsp;·&nbsp;
  <a href="#flagship-suite">Flagship Suite</a> &nbsp;·&nbsp;
  <a href="#core-standalone-utilities">CLI Utilities (24)</a> &nbsp;·&nbsp;
  <a href="#engineering-standards">Standards</a>
</p>

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/overview-light.svg" />
    <img src="assets/overview-dark.svg" alt="Riv0Labs Engineering Footprint and Runtime Breakdown" width="100%" />
  </picture>
</p>

---

## Open-Source Contributions

| Repository | Pull Request | Status | Area | Summary |
|---|---|---|---|---|
| [`apache/echarts`](https://github.com/apache/echarts) | [`#22155`](https://github.com/apache/echarts/pull/22155) | `Open` | TypeScript / DataViz | Accounts for `moveHandleSize` in `SliderZoomView` layout placeholders and breadth splitting so horizontal and vertical sliders never clip outside container bounds. |
| [`ollama/ollama`](https://github.com/ollama/ollama) | [`#21140`](https://github.com/ollama/ollama/pull/21140) | `Open` | Go / LLM Streaming | Streams `thinking_delta`, `signature_delta`, and `input_json_delta` SSE events in `WebSearchAnthropicWriter.writeStreamContentBlocks` for Anthropic web-search follow-up responses. |
| [`go-chi/chi`](https://github.com/go-chi/chi) | [`#1325`](https://github.com/go-chi/chi/pull/1325) | `Open` | Go / HTTP Middleware | Clarifies `ClientIPFromXFFTrustedProxies` `numTrustedProxies` IP-spoofing vs. proxy-IP pitfalls in godoc and adds regression tests in `middleware/client_ip_test.go`. |
| [`icsharpcode/ILSpy`](https://github.com/icsharpcode/ILSpy) | [`#4493`](https://github.com/icsharpcode/ILSpy/pull/4493) | `Open` | C# / .NET Decompiler | Emits switch-scoped local functions in `StatementBuilder` using `UnionFind`-based placement so decompiled switch blocks recompile cleanly without `CS0103`. |
| [`Tichau/FileConverter`](https://github.com/Tichau/FileConverter) | [`#880`](https://github.com/Tichau/FileConverter/pull/880) | `Open` | C# / WPF Desktop | Adds `Import` and `Export all` preset backup/restore workflows in `SettingsWindow` with XML validation, merge collision renaming, and cancel rollback. |
| [`solongate/agent-security`](https://github.com/solongate/agent-security) | [`#521`](https://github.com/solongate/agent-security/pull/521) | `Open` | Go / TUI &amp; Concurrency | Consolidates duplicate token counters across `live`, `audit`, and `panels` into a shared, race-safe `atomic.Int64` helper (`tui.NextToken()`) with concurrency tests. |

---

## Focus Areas

- **.NET / C# Compilers &amp; Tooling** — IL decompilation, statement lowering, and deterministic encoding, schedule, and integrity analyzers (`ILSpy`, `bomdoctor`, `cronexplain`, `hashcheck`).
- **TypeScript / Go Rendering &amp; Streaming Systems** — Canvas/SVG chart layout geometry, Anthropic SSE streaming pipelines, trusted-proxy IP handling, and race-safe Go TUIs (`echarts`, `ollama`, `chi`, `agent-security`, `flakegrep`, `logburst`).
- **Windows Desktop Utilities** — Native WPF/XAML workflows, settings backup/restore pipelines, shell integration, and OS/TLS inspection (`FileConverter`, `hostsguard`, `sslpeek`, `pathdoctor`).
- **CLI Automation &amp; Security Tooling** — Offline SQL migration safety linters, deterministic release/config auditors, pre-merge verification gates, and cross-platform CLI utilities (`Riv0Labs-Unique-Tools`, `sqlguard`, `commitrisk`, `ctxproof`).

---

## Flagship Suite

### [`Riv0Labs-Unique-Tools`](https://github.com/kmm405sa-cyber/Riv0Labs-Unique-Tools)
Curated suite of **10 original, zero-dependency developer CLI utilities** spanning C# / .NET, Go, Python, Node.js, and PowerShell — backed by automated test suites, GitHub Actions CI, demo screenshots, and step-by-step documentation in [English](https://github.com/kmm405sa-cyber/Riv0Labs-Unique-Tools/blob/main/TUTORIAL.md) and [العربية](https://github.com/kmm405sa-cyber/Riv0Labs-Unique-Tools/blob/main/TUTORIAL.ar.md).

---

## Core Standalone Utilities

| Tool | Runtime | Domain | Purpose |
|---|---|---|---|
| [`bomdoctor`](https://github.com/kmm405sa-cyber/bomdoctor) | C# / .NET | Encoding &amp; Security | Detects UTF BOMs, mixed line endings, zero-width characters, and Trojan Source bidi Unicode controls. |
| [`cronexplain`](https://github.com/kmm405sa-cyber/cronexplain) | C# / .NET | Scheduling | Offline 5-field cron validator, human-readable explainer, and multi-job calendar collision detector. |
| [`hashcheck`](https://github.com/kmm405sa-cyber/hashcheck) | C# / .NET | Integrity | Generates and verifies SHA-256 and SHA-512 checksum manifests. |
| [`sslpeek`](https://github.com/kmm405sa-cyber/sslpeek) | PowerShell | TLS / Security | Inspects certificate expiry, issuer, and SAN entries for HTTPS hosts and local `.pem`/`.crt` files. |
| [`hostsguard`](https://github.com/kmm405sa-cyber/hostsguard) | PowerShell | Windows / Security | Read-only OS hosts-file auditor detecting duplicate entries, invalid IPs, and non-loopback local redirects. |
| [`pathdoctor`](https://github.com/kmm405sa-cyber/pathdoctor) | PowerShell | Windows / Environment | Detects duplicate, missing, and shadowed `PATH` entries. |
| [`sqlguard`](https://github.com/kmm405sa-cyber/sqlguard) | Python | Database Safety | Offline SQL migration safety linter flagging `DROP`, `TRUNCATE`, unguarded `DELETE`/`UPDATE`, and unsafe `NOT NULL` columns. |
| [`commitrisk`](https://github.com/kmm405sa-cyber/commitrisk) | Python | Release / Git | Deterministic git diff blast-radius and release-risk scorer (`0–100`). |
| [`ctxproof`](https://github.com/kmm405sa-cyber/ctxproof) | Python | Change Verification | Offline, context-aware pre-merge gate for secrets, documentation drift, missing tests, hygiene, change risk, and lockfile drift. |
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
- **Safe by default** — Read-only analysis and dry-run modes precede any filesystem modification.
- **Deterministic CLI output** — Predictable exit codes and `--json` output across utilities for shell pipelines and CI checks.

---

<p align="center">
  Saudi Arabia &nbsp;·&nbsp;
  <a href="https://discord.gg/zqTrphJHTT">Discord</a> &nbsp;·&nbsp;
  <a href="https://github.com/kmm405sa-cyber/Riv0Labs-Unique-Tools">Flagship Suite</a> &nbsp;·&nbsp;
  <a href="https://github.com/kmm405sa-cyber?tab=repositories">All Repositories (34)</a>
</p>
