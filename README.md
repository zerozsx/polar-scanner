<p align="center">
  <img src="assets/banner.png" alt="PolarScanner — FiveM PC Checker & Screenshare Scanner" width="100%" />
</p>

<h1 align="center">PolarScanner</h1>

<p align="center">
  <strong>Driverless Windows 10/11 PC Checker &amp; Screenshare Scanner for FiveM Server Staff</strong>
</p>

<p align="center">
  <a href="https://polarscanner.com"><img src="https://img.shields.io/badge/Website-polarscanner.com-7dd3fc?style=flat-square&logo=googlechrome&logoColor=081016" alt="Website" /></a>
  <a href="https://polarscanner.com/scanner/example-scan"><img src="https://img.shields.io/badge/Demo-Example%20Report-1f2937?style=flat-square" alt="Example Report" /></a>
  <a href="https://polarscanner.com/pricing"><img src="https://img.shields.io/badge/Plans-Pricing-1f2937?style=flat-square" alt="Pricing" /></a>
  <a href="https://discord.gg/G2rCPBmxFu"><img src="https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord" /></a>
</p>

---

## Overview

**PolarScanner** is a one-shot, user-mode Windows forensic scanner built for FiveM roleplay servers, competitive leagues, and moderation teams.

Moderators generate a single-use 8-digit PIN in their dashboard, the player runs the portable Windows client without installing any kernel driver or background service, and the encrypted forensic report is delivered directly to the requesting team's private dashboard.

## Dashboard & Report Preview

<p align="center">
  <img src="assets/report-preview.jpg" alt="PolarScanner Forensic Report Dashboard" width="100%" />
</p>

> Try the live interactive demo without an account at [polarscanner.com/scanner/example-scan](https://polarscanner.com/scanner/example-scan).

## How It Works

1. **Generate a PIN:** Staff create a single-use 8-digit PIN (valid for 15 minutes) from the PolarScanner dashboard.
2. **Run the client:** The player downloads the portable Windows executable from [polarscanner.com/download](https://polarscanner.com/download), accepts the terms, and enters the PIN.
3. **Inspect & upload:** PolarScanner analyzes process memory, execution history, and system artifacts, uploads the encrypted report, and exits automatically.
4. **Review results:** Staff receive instant Discord or web/mobile push notifications and review detections, warnings, flagged executables, and linked accounts.

## Key Capabilities

- **Execution & Deleted File Forensics:** Correlates Windows USN Journal, Prefetch, SRUM, BAM/DAM, Amcache, and PcaSvc records to surface recently executed or deleted binaries.
- **Process & Memory Analysis:** Inspects active FiveM processes, loaded modules, suspicious overlays, and injected code.
- **Custom Detection Engine:** Supports custom YARA rules, custom string signatures, and custom JavaScript detection scripts (with shared team rules on Enterprise).
- **Privacy Mode:** Redacts sensitive hostnames and local user paths during staff review or screen sharing.
- **Zero Persistent Footprint:** Portable native Windows client — no installer, no kernel driver, and no background service.

## Supported Platforms

- **Game:** FiveM (GTA V)
- **OS:** 64-bit Windows 10 & Windows 11

## Plans

| Plan | Price | Included |
| --- | --- | --- |
| **Personal** | $14.99 / month | 1 seat, unlimited scans, custom YARA/strings/JS scripts, Tool Designer, AI scan summary & push alerts |
| **Enterprise** | $39.99 / month | 5 seats included (expandable up to 20), shared team rules, Enterprise API token & PIN generation |

Full plan details: [polarscanner.com/pricing](https://polarscanner.com/pricing)

## Privacy & Policies

PolarScanner collects process metadata, execution history, USB logs, and cheat signature matches only when a player explicitly accepts the terms and runs a scan with a valid PIN. Personal documents, photos, and saved passwords are never collected.

- [Data Handling](https://polarscanner.com/data-handling)
- [Privacy Policy](https://polarscanner.com/privacy-policy)
- [Terms of Service](https://polarscanner.com/terms)
- [FAQ](https://polarscanner.com/faq)
