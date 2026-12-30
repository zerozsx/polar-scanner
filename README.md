# PolarScanner

**FiveM Cheat Scanner & Windows PC Checker for Server Staff**

> The file is gone. The trace is not.

[Website](https://polarscanner.com) · [Example Report (Demo)](https://polarscanner.com/scanner/example-scan) · [Pricing](https://polarscanner.com/pricing) · [FAQ](https://polarscanner.com/faq) · [Discord](https://discord.gg/G2rCPBmxFu)

---

## Overview

**PolarScanner** is a driverless, one-shot Windows 10/11 (64-bit) forensic PC checker built for FiveM roleplay servers, competitive leagues, and moderation teams.

Instead of installing a persistent kernel driver or background service, PolarScanner runs on demand using a single-use 8-digit PIN issued by authorized staff and uploads an encrypted forensic report directly to the requesting team's private dashboard.

## How It Works

1. **Generate a single-use PIN:** A moderator creates an 8-digit PIN (valid for 15 minutes) and direct launch link from the PolarScanner dashboard.
2. **Player runs the client:** The player downloads the one-shot Windows executable from [polarscanner.com/download](https://polarscanner.com/download), accepts the terms, and enters the PIN.
3. **Forensic scan & auto-exit:** PolarScanner inspects process memory, execution history, and system artifacts, uploads the encrypted report, and exits automatically.
4. **Review the verdict:** Staff receive instant Discord or web/mobile push alerts and review detections, warnings, flagged executables, and linked accounts in the dashboard.

## Key Capabilities

- **Deleted File & Execution Forensics:** Correlates Windows USN Journal, Prefetch, SRUM, BAM/DAM, Amcache, and PcaSvc traces to surface recently executed or deleted binaries.
- **Memory & Module Inspection:** Checks running FiveM processes, loaded modules, suspicious overlays, and injected code.
- **Custom Detections:** Supports custom YARA rules, custom string signatures, and custom JavaScript detection scripts (with shared team rules on Enterprise).
- **Privacy Controls:** Built-in Privacy Mode redacts sensitive hostnames and user paths during staff review or screen sharing.
- **No Persistent Footprint:** User-mode only — no installer, no kernel driver, and no background service left behind.

## Supported Platforms

- **Game:** FiveM (GTA V)
- **Operating System:** 64-bit Windows 10 and Windows 11

## Plans

| Plan | Price | Highlights |
| --- | --- | --- |
| **Personal** | $14.99 / month | 1 seat, unlimited scans, custom YARA/strings/JS scripts, Tool Designer, AI scan summary & push alerts |
| **Enterprise** | $39.99 / month | 5 seats included (expandable up to 20), shared team rules, Enterprise API token & PIN generation |

See full details at [polarscanner.com/pricing](https://polarscanner.com/pricing).

## Privacy & Data Handling

PolarScanner only collects process metadata, execution history, USB logs, and cheat signature matches when a player explicitly accepts the terms and runs a scan with a valid PIN. Personal documents, photos, and saved passwords are never collected.

- [Privacy Policy](https://polarscanner.com/privacy-policy)
- [Data Handling](https://polarscanner.com/data-handling)
- [Terms of Service](https://polarscanner.com/terms)
- [Refund Policy](https://polarscanner.com/refund)
- [LLM Documentation Index (llms.txt)](https://polarscanner.com/llms.txt)

## Contact & Community

- **Support & Community:** [Discord](https://discord.gg/G2rCPBmxFu)
- **Email:** hello@polarscanner.com
- **YouTube:** [@scannerpolar](https://www.youtube.com/@scannerpolar)
- **TikTok:** [@polarscanner](https://www.tiktok.com/@polarscanner)

---

*Not affiliated with or endorsed by Cfx.re or Rockstar Games.*
