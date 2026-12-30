<div align="center">

![Riv0Labs Banner](assets/banner.png)

[![GitHub](https://img.shields.io/badge/GitHub-kmm405sa--cyber-181717?style=for-the-badge&logo=github)](https://github.com/kmm405sa-cyber)
[![Location](https://img.shields.io/badge/Saudi_Arabia-006C35?style=for-the-badge)](#)
[![Discord](https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/zqTrphJHTT)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)](https://github.com/kmm405sa-cyber/Riv0Labs-Unique-Tools)

> *Open-source developer building reliable tools that solve real-world problems. Driven by simplicity, security, and long-term impact. Free software for everyone.*

</div>

---

## Featured Collection

### [`Riv0Labs-Unique-Tools`](https://github.com/kmm405sa-cyber/Riv0Labs-Unique-Tools)
A suite of **10 original, zero-dependency CLI utilities** across Python, Go, Node.js, C#/.NET, and PowerShell — complete with unit/self-test suites, live terminal demo screenshots, CI automation, and step-by-step tutorials in **[English](https://github.com/kmm405sa-cyber/Riv0Labs-Unique-Tools/blob/main/TUTORIAL.md)** and **[العربية](https://github.com/kmm405sa-cyber/Riv0Labs-Unique-Tools/blob/main/TUTORIAL.ar.md)**.

---

## Open-Source CLI Toolbox

### Security, Hygiene & Integrity
| Tool | Stack | Purpose |
|---|---|---|
| [`sqlguard`](https://github.com/kmm405sa-cyber/sqlguard) | Python | Offline SQL migration danger linter (`DROP`, `TRUNCATE`, `DELETE`/`UPDATE` without `WHERE`, `NOT NULL` without `DEFAULT`) |
| [`bomdoctor`](https://github.com/kmm405sa-cyber/bomdoctor) | C# / .NET | Detects UTF-8/16/32 BOMs, mixed line endings, zero-width & Trojan Source bidi Unicode characters |
| [`hostsguard`](https://github.com/kmm405sa-cyber/hostsguard) | PowerShell | Read-only OS hosts-file auditor (duplicates, invalid IPs, non-loopback local redirects) |
| [`hashcheck`](https://github.com/kmm405sa-cyber/hashcheck) | C# / .NET | Generates and verifies SHA-256 / SHA-512 checksum manifests |
| [`sslpeek`](https://github.com/kmm405sa-cyber/Riv0Labs-Unique-Tools/tree/main/sslpeek) | PowerShell | TLS certificate expiry, issuer & SAN checker for HTTPS hosts and local `.pem`/`.crt` files |

### Git, CI & Code Quality
| Tool | Stack | Purpose |
|---|---|---|
| [`commitrisk`](https://github.com/kmm405sa-cyber/commitrisk) | Python | Deterministic git diff blast-radius & release-risk estimator (0–100 score) |
| [`commit-digest`](https://github.com/kmm405sa-cyber/commit-digest) | Python | Turns git commit history into a clean changelog or standup digest |
| [`flakegrep`](https://github.com/kmm405sa-cyber/flakegrep) | Go | Cross-language flaky-test anti-pattern detector (`sleep`, wall clock, unseeded rand, hardcoded ports) |
| [`readmecheck`](https://github.com/kmm405sa-cyber/readmecheck) | Python | Checks broken Markdown links, missing core files, and redacted secrets |
| [`envmatrix`](https://github.com/kmm405sa-cyber/envmatrix) | Node.js | Cross-references env vars used in code vs declared in `.env.example` |
| [`envlint`](https://github.com/kmm405sa-cyber/envlint) | Go | Lints `.env` files, catches redacted secrets, and detects drift vs `.env.example` |

### Ops, Logs, Network & Config Diagnostics
| Tool | Stack | Purpose |
|---|---|---|
| [`logburst`](https://github.com/kmm405sa-cyber/logburst) | Go | Offline log timestamp silent-gap & per-minute error-burst anomaly finder |
| [`cronexplain`](https://github.com/kmm405sa-cyber/cronexplain) | C# / .NET | Offline 5-field cron validator, explainer & multi-job calendar collision detector |
| [`httpcheck`](https://github.com/kmm405sa-cyber/httpcheck) | Node.js | Lightweight HTTP/HTTPS health checker (status, latency, body match, JSON) |
| [`portwait`](https://github.com/kmm405sa-cyber/portwait) | Go | Waits cleanly until a TCP `host:port` is ready |
| [`portpilot`](https://github.com/kmm405sa-cyber/portpilot) | Python | Cross-platform tool to find and terminate the process bound to a port |
| [`pathdoctor`](https://github.com/kmm405sa-cyber/pathdoctor) | PowerShell | Detects duplicate, missing, and shadowed `PATH` entries |
| [`jsonkeydiff`](https://github.com/kmm405sa-cyber/jsonkeydiff) | Node.js | Validates JSON configs, diffs nested keys, and formats consistently |

### Files, Assets & Productivity
| Tool | Stack | Purpose |
|---|---|---|
| [`svgdiet`](https://github.com/kmm405sa-cyber/svgdiet) | Node.js | Safe SVG bloat auditor & Inkscape/Sodipodi metadata stripper (dry-run by default) |
| [`disktrim`](https://github.com/kmm405sa-cyber/disktrim) | PowerShell | Dry-run-first cleaner for heavy dev artifact folders (`node_modules`, `__pycache__`, `dist`, `build`) |
| [`filetidy`](https://github.com/kmm405sa-cyber/filetidy) | Python | Safely organizes folders by file type with dry-run and undo support |
| [`snippetbox`](https://github.com/kmm405sa-cyber/snippetbox) | Python | Store, tag, filter, render (`{{var}}`), and export reusable code snippets locally |
| [`quickstash`](https://github.com/kmm405sa-cyber/quickstash) | Python | Stash, tag, search, pop, and export dev notes, commands, and URLs locally |

---

## Core Engineering Principles

- **Zero External Dependencies** — Every utility runs directly on standard runtimes (`Python`, `Go`, `Node.js`, `.NET`, `PowerShell`) with no bloated dependency trees.
- **Safe by Default** — Dry-run defaults, read-only diagnostics, and explicit write flags before modifying files.
- **CI-Ready Output** — Deterministic exit codes and `--json` support across the toolbox for effortless automation.

---

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)

**[Join Discord](https://discord.gg/zqTrphJHTT) · [Explore Riv0Labs-Unique-Tools](https://github.com/kmm405sa-cyber/Riv0Labs-Unique-Tools)**

</div>
