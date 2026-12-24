<div align="center">

<img src="assets/icon.png" width="104" alt="VibePulse icon" />

# VibePulse

**A local performance dashboard for Windows.**
Pick a project folder, run static code rules, add a Lighthouse lab measurement when build output is available, and export a clear PDF or Markdown report.

[![Latest release](https://img.shields.io/github/v/release/berkecanx67-cpu/vibepulse-releases?label=version&color=7c6cff)](https://github.com/berkecanx67-cpu/vibepulse-releases/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-56e0c4)](#system-requirements)
[![Website](https://img.shields.io/badge/web-aivibepulse.online-ff8fc7)](https://aivibepulse.online)

[Download](#download) · [Features](#highlights) · [Pricing](#pricing) · [FAQ](#frequently-asked-questions) · [Contact](#support-and-contact)

</div>

---

## What is VibePulse?

VibePulse is a desktop performance tool for Windows 10 and Windows 11. It analyzes project folders on your computer with static code rules and, when serveable build output and an installed Chrome, Edge, or Brave browser are available, adds a real Lighthouse lab measurement. It turns the results into actionable findings, trend comparisons, and exportable reports.

- **Local-first:** Your project files, source code, and report content stay on your computer.
- **Honest measurement:** If measurement is not possible, VibePulse does not invent a score; findings are based on static analysis only and the report says so.
- **Turkish & English:** The interface, error messages, notifications, and reports follow your selected language.

## Download

Get the latest version from the **[Releases](https://github.com/berkecanx67-cpu/vibepulse-releases/releases/latest)** page.

| File | Description |
| --- | --- |
| `VibePulse-Setup-<version>.exe` | Recommended installer. Creates Start menu and desktop shortcuts. |
| `VibePulse-Portable-<version>.exe` | Portable version that does not require installation. |
| `VibePulse-Setup-<version>.exe.blockmap` | Differential update data for automatic updates. |
| `latest.yml` | Release metadata used by the app's auto-update check. |
| `SHA256SUMS.txt` | SHA-256 checksums for the release files. |

> [!NOTE]
> These builds are **unsigned**. Windows SmartScreen may show an “Unknown publisher” warning on first launch; choose “More info” → “Run anyway” to continue. You can verify file integrity with `SHA256SUMS.txt`.

### Installation notes

1. Run the Setup file; installation completes per-user without requiring administrator rights.
2. On first launch, the “What's new” window appears once; close it with **Get started**.
3. Start with a trial scan or activate your `VP-XXXX-XXXX-XXXX-XXXX` license key from the **Subscription** screen.
4. You can check for updates from Settings → **Legal & About**.

## Highlights

- **15 static code rules:** Dependencies, assets, render-blocking resources, images, fonts, DOM size, CSS/JS weight, and more — works without a build or browser.
- **Local Lighthouse lab measurement:** Build output is served temporarily on 127.0.0.1 and your installed Chrome, Edge, or Brave runs headlessly.
- **Actionable findings:** Each finding points to the relevant file or package, with severity, an explanation, and a suggested next step.
- **Reports stay yours:** Scan history, trend charts, and regression alerts; **PDF** and **Markdown** exports are saved directly to your reports folder.
- **Dashboard:** Saved projects, scan count, latest lab scores, and recent reports in one place.
- **Accessibility:** Keyboard navigation (`Ctrl+K`, `Ctrl+,`, `Ctrl+1…5`), focus management, `Esc` to close dialogs, and high-contrast support.
- **Security:** In production, CSP, denied session permissions, origin-checked IPC, ASAR integrity validation, and Electron fuses are enabled.
- **Automatic updates:** The app checks the GitHub Releases channel, downloads updates, and installs them with “Restart and install”.

## Pricing

Both plans include the same analysis engine. There is **one free trial scan per device**.

| Plan | Monthly | Yearly | Scans per month | Devices |
| --- | ---: | ---: | ---: | ---: |
| **Plus** | $15 USD | $150 USD | 20 | 2 |
| **Pro** | $30 USD | $300 USD | 500 | 3 |

- Payments are processed securely by **Paddle** (merchant of record); VibePulse never sees or stores your card details.
- Prices are in US dollars. Taxes and any currency conversion are shown on the Paddle checkout page.
- Subscriptions renew automatically until cancelled. See the [Refund Policy](https://aivibepulse.online/refund) for cancellation and refund terms.
- Current plans and comparison: **[aivibepulse.online/pricing](https://aivibepulse.online/pricing)**

## System requirements

- Windows 10 or Windows 11 (x64)
- An installed **Chrome, Edge, or Brave** browser for Lighthouse lab measurement (not required for static analysis)
- An internet connection for license activation, subscription verification, and purchasing

## Frequently asked questions

<details>
<summary><strong>Where is the VibePulse source code?</strong></summary>
<p>This repository hosts published releases and download files only. The source code is maintained separately and is private.</p>
</details>

<details>
<summary><strong>Why is the score sometimes empty?</strong></summary>
<p>Lighthouse lab measurement requires serveable build output and an installed Chromium-based browser. Without them, VibePulse does not invent a score; it shows only static findings and states why measurement was skipped.</p>
</details>

<details>
<summary><strong>Are my project files uploaded?</strong></summary>
<p>No. Scanning runs entirely on your computer; your source code and report content are not sent to the license server or any other server. Only limited data is sent to the license server for license, device, trial, and quota verification.</p>
</details>

<details>
<summary><strong>How does the trial scan work?</strong></summary>
<p>You can run one free scan per device. The trial allowance is recorded on the license server and bound to your device, so resetting app data or reinstalling does not renew it.</p>
</details>

<details>
<summary><strong>How do I cancel my subscription?</strong></summary>
<p>Use the link in your Paddle receipt email, the Paddle customer portal, or email <a href="mailto:Berkecanx67@gmail.com">Berkecanx67@gmail.com</a>. Cancellation stops future renewal charges; access continues until the end of the current paid period.</p>
</details>

<details>
<summary><strong>How are automatic updates verified?</strong></summary>
<p>Update metadata and integrity verification use the SHA-512 digest in <code>latest.yml</code>. Because these builds are unsigned, the publisher signature is not verified.</p>
</details>

## Legal and privacy

VibePulse is an independent desktop tool and is not the official product of any third-party service.

- [Terms of Service](https://aivibepulse.online/terms)
- [Privacy Policy](https://aivibepulse.online/privacy)
- [Refund Policy](https://aivibepulse.online/refund)
- [Website](https://aivibepulse.online)

## Support and contact

- Website: **[aivibepulse.online](https://aivibepulse.online)**
- Email: **[Berkecanx67@gmail.com](mailto:Berkecanx67@gmail.com)**
- Release notes: **[Releases](https://github.com/berkecanx67-cpu/vibepulse-releases/releases)**
- License and invoice questions: use the support link in your Paddle receipt or the email above.

When reporting a bug, please include your VibePulse version, Windows version, and the error message to help us resolve it faster.

<div align="center">

**vibePulse** · Antalya, Türkiye

</div>
