<div align="center">

# Ogun — Public Releases

**Local-first workflow automation studio and governed agent runtime.**

[![Desktop Release](https://img.shields.io/badge/Ogun%20Studio-v0.1.0--alpha.2-1d56a8)](https://github.com/Vernesystems/ogun-releases/releases/tag/v0.1.0-alpha.2)
[![TUI Release](https://img.shields.io/badge/Ogun%20TUI-tui--v0.1.0--alpha.1-106938)](https://github.com/Vernesystems/ogun-releases/releases/tag/tui-v0.1.0-alpha.1)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20x64%20%C2%B7%20Linux%20x64%2Farm64-5a636e)](#download)

[Website](https://ogun-site.vercel.app) · [All Releases](https://github.com/Vernesystems/ogun-releases/releases)

<br />

<table>
  <tr>
    <td width="50%">
      <img alt="Ogun Studio visual workflow builder and execution graph" src="docs/screenshots/workflow.png" />
      <p align="center"><sub><b>Ogun Studio Workflow Canvas</b> — deterministic multi-step pipelines with node-level inspection</sub></p>
    </td>
    <td width="50%">
      <img alt="Ogun Studio governed AI agent runner and tool approval view" src="docs/screenshots/agent.png" />
      <p align="center"><sub><b>Governed Agent Runs</b> — sandboxed execution, connector scopes, and inspectable tool transcripts</sub></p>
    </td>
  </tr>
</table>

</div>

---

This repository hosts public Windows and Linux binaries, signed Tauri updater metadata (`latest.json`), checksums, and release notes for **Ogun Studio**, the headless **Ogun Runtime**, and **Ogun TUI**. The application source is private.

## Download

> **Alpha notice:** Windows binaries are currently unsigned (SmartScreen may prompt on first launch). Signed updater payloads (`*.sig` + `latest.json`) verify in-app updates.

### Ogun Studio & Runtime (`v0.1.0-alpha.2`)

| Component | Platform | File | Size |
| --- | --- | --- | --- |
| **Ogun Studio (Installer)** | Windows x64 | [`ogun-studio-0.1.0-alpha.2-windows-x64-setup.exe`](https://github.com/Vernesystems/ogun-releases/releases/download/v0.1.0-alpha.2/ogun-studio-0.1.0-alpha.2-windows-x64-setup.exe) | 28.66 MB |
| **Ogun Studio (Portable)** | Windows x64 | [`ogun-studio-0.1.0-alpha.2-windows-x64-portable.zip`](https://github.com/Vernesystems/ogun-releases/releases/download/v0.1.0-alpha.2/ogun-studio-0.1.0-alpha.2-windows-x64-portable.zip) | 40.79 MB |
| **Ogun Studio (AppImage)** | Linux x64 | [`ogun-studio-0.1.0-alpha.2-linux-x64.AppImage`](https://github.com/Vernesystems/ogun-releases/releases/download/v0.1.0-alpha.2/ogun-studio-0.1.0-alpha.2-linux-x64.AppImage) | 109.19 MB |
| **Ogun Studio (Debian/Ubuntu)** | Linux x64 | [`ogun-studio-0.1.0-alpha.2-linux-x64.deb`](https://github.com/Vernesystems/ogun-releases/releases/download/v0.1.0-alpha.2/ogun-studio-0.1.0-alpha.2-linux-x64.deb) | 38.77 MB |
| **Ogun Runtime (Headless)** | Windows x64 | [`ogun-runtime-0.1.0-alpha.2-windows-x64.zip`](https://github.com/Vernesystems/ogun-releases/releases/download/v0.1.0-alpha.2/ogun-runtime-0.1.0-alpha.2-windows-x64.zip) | 34.45 MB |
| **Ogun Runtime (Headless)** | Linux x64 | [`ogun-runtime-0.1.0-alpha.2-linux-x64.tar.gz`](https://github.com/Vernesystems/ogun-releases/releases/download/v0.1.0-alpha.2/ogun-runtime-0.1.0-alpha.2-linux-x64.tar.gz) | 42.13 MB |
| **Checksums** | All | [`SHA256SUMS.txt`](https://github.com/Vernesystems/ogun-releases/releases/download/v0.1.0-alpha.2/SHA256SUMS.txt) | — |

### Ogun TUI (`tui-v0.1.0-alpha.1`)

| Platform | File | Size |
| --- | --- | --- |
| Windows x64 | [`ogun-tui_0.1.0-alpha.1_windows-x64.exe`](https://github.com/Vernesystems/ogun-releases/releases/download/tui-v0.1.0-alpha.1/ogun-tui_0.1.0-alpha.1_windows-x64.exe) | 4.21 MB |
| Linux x64 | [`ogun-tui_0.1.0-alpha.1_linux-x64`](https://github.com/Vernesystems/ogun-releases/releases/download/tui-v0.1.0-alpha.1/ogun-tui_0.1.0-alpha.1_linux-x64) | 4.45 MB |
| Linux arm64 | [`ogun-tui_0.1.0-alpha.1_linux-arm64`](https://github.com/Vernesystems/ogun-releases/releases/download/tui-v0.1.0-alpha.1/ogun-tui_0.1.0-alpha.1_linux-arm64) | 4.25 MB |
| Checksums | [`SHA256SUMS.txt`](https://github.com/Vernesystems/ogun-releases/releases/download/tui-v0.1.0-alpha.1/SHA256SUMS.txt) | — |

---

## Verify Downloads

```powershell
# Windows (PowerShell)
Get-FileHash .\ogun-studio-0.1.0-alpha.2-windows-x64-setup.exe -Algorithm SHA256
# Compare with SHA256SUMS.txt from the release
```

```sh
# Linux
sha256sum -c SHA256SUMS.txt --ignore-missing
```

---

Designed and built by [Verne Ltd.](https://vernesystems.com)
