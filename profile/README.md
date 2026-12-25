<p align="center">
  <img src="https://raw.githubusercontent.com/ring3labs/.github/main/profile/ring3labs-banner.png" alt="Ring3Labs — User-Mode Systems & Open Source Developer Tooling" width="100%" />
</p>

<p align="center">
  <a href="https://ring3labs.dev"><img src="https://img.shields.io/badge/web-ring3labs.dev-fafafa?style=flat-square&labelColor=111115" alt="ring3labs.dev" /></a>
  <a href="mailto:ops@ring3labs.dev"><img src="https://img.shields.io/badge/contact-ops%40ring3labs.dev-a1a1aa?style=flat-square&labelColor=111115" alt="ops@ring3labs.dev" /></a>
  <img src="https://img.shields.io/badge/license-MIT-10b981?style=flat-square&labelColor=111115" alt="MIT Open Source" />
</p>

### What We Build

**Ring3Labs** builds fast, zero-bloat native utilities and developer tools in user-mode (`Ring 3`).  
We focus on software that launches in milliseconds, runs cleanly on modest hardware, and ships as compact standalone binaries — without 200 MB Electron runtimes, background telemetry, or installer sprawl.

---

### Projects

| Project | Description | Stack | Status |
| :--- | :--- | :--- | :--- |
| **[ProcRay](https://github.com/ring3labs/procray)** | Zero-bloat Windows process, hardware (CPU °C hybrid / GPU / SSD / HDD / Net), file-lock & TCP/UDP port X-ray. Single ~1 MB native binary with dynamic GDI tray icons, frameless Dark/Light UI, 11 customizable widgets, localized SHA-256 auto-updater, CLI, and built-in MCP server. | C++20 · Win32 · WebView2 | `v1.5` |

---

### Engineering Principles

* **Single Native Binaries** — Static CRT, zero external DLLs, instant cold start even on low-spec laptops.
* **No Telemetry, No Bloat** — Pure documented OS APIs, transparent MIT-licensed source code.
* **Human + AI Native** — Every diagnostic tool works cleanly for humans (GUI/CLI) and coding agents (`--mcp`).

---

<p align="center">
  <sub>Questions, partnerships, or security reports: <a href="mailto:ops@ring3labs.dev">ops@ring3labs.dev</a> · <a href="https://ring3labs.dev">ring3labs.dev</a></sub>
</p>
