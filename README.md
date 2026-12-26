# samtools-support

Official support tracker, troubleshooting guide, and changelog for **Samtools** — unofficial workflow utilities for DaVinci Resolve by [Sam Fischer](samfischercolor.com)

> **Note:** This repository is for bug reports, troubleshooting, and release notes only. Source code and downloads are not hosted here.

## Supported Tools (v1.0)

- **DCTL Relay**
- **Magic Mask - Track Both Ways**
- **Attach Mattes to Nodes**
- **Mask Mode**
- **Mask Mode Config**

## How to Get Help

- **Bug reports & technical issues:** [Open a Bug Report](https://github.com/samtfischer/samtools-support/issues/new?template=bug_report.yml)
- **Billing, downloads, refunds, or private studio inquiries:** Email [support@samfischercolor.com](mailto:support@samfischercolor.com)

## Step 1: Export a Diagnostic Bundle (Before Filing a Bug)

To avoid back-and-forth, please attach a diagnostic zip to every bug report:

- **For DaVinci Resolve scripts (`Magic Mask`, `Attach Mattes`, `Mask Mode`):**
  In DaVinci Resolve, go to **Workspace → Scripts → Utility → samtools - Export Diagnostics**.
- **For DCTL Relay:**
  Open **DCTL Relay** and select **Export Diagnostics…** from the app menu.

Both options create a `samtools-diagnostics-YYYYMMDD-HHMMSS.zip` file on your Desktop.

**Privacy:** The diagnostic bundle includes only your OS version, DaVinci Resolve version/edition, tool version, macOS permission status, and recent tool logs. Local usernames are automatically scrubbed to `~`, and **no project names, timeline names, clip paths, or client media** are collected.

## Quick Checks (Fixes Most Issues)

1. **DaVinci Resolve Studio required:** External Python scripting requires **DaVinci Resolve Studio** (the free version restricts external script APIs).
2. **Enable external scripting:** In DaVinci Resolve, go to **Preferences → System → General → External scripting using** and set it to **Local**, then restart Resolve.
3. **macOS Accessibility permissions:** Tools that automate Resolve UI actions (`Magic Mask - Track Both Ways`, `Mask Mode`) require macOS Accessibility permission. Open **System Settings → Privacy & Security → Accessibility** and ensure DaVinci Resolve (and any prompted Samtools helper) is enabled. After updating a tool, toggle the permission off and back on if macOS stops honoring it.
4. **Back up before running automation:** Always duplicate your timeline or back up your project before running batch automation scripts on client work.

## Support Policy

- **Async support only:** Issues and emails are reviewed asynchronously
- **Compatibility:** Check your product's `INSTALL.md` for tested macOS and DaVinci Resolve versions.
- **Disclaimer:** samtools is an independent, unofficial suite of tools and is not affiliated with or endorsed by Blackmagic Design.
