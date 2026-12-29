# Blak Marigold Pro Plugins

**C++ / JUCE Windows VST3 plug-ins with signed installers, automated tests, and a shared auto-updater — built end-to-end by Michael (Mike) Smith.**

This public repository is a recruiter-facing showcase of shipped Blak Marigold Pro audio tools. It documents product features, architecture, testing, packaging, and distribution. **Plug-in source code is private** and available to hiring teams on request.

| Product | Version | Format | Install |
| --- | --- | --- | --- |
| [Pro EQ](#blak-marigold-pro-eq) | 0.17.0 | Windows x64 VST3 | `winget install BlakMarigoldStudio.BlakMarigoldProEQ` |
| [Pro Comp](#blak-marigold-pro-comp) | 0.2.7 | Windows x64 VST3 | `winget install BlakMarigoldStudio.BlakMarigoldProComp` |
| [Pro G Stage](#blak-marigold-pro-g-stage) | 0.2.1 | Windows x64 VST3 | `winget install BlakMarigoldStudio.BlakMarigoldProGStage` |

Built and tested in Studio One. Publisher: **Blak Marigold Pro LLC**. Studio site: [blakmarigold.com](https://www.blakmarigold.com).

> **Source availability.** DSP, UI, installer, and updater source live in private repositories. This repo holds documentation and screenshots only — no proprietary source, secrets, or binaries.

---

## Blak Marigold Pro EQ

Precision equalizer for tracking and mixing — color-coded bands, live spectrum analysis, vocal Scan, optional Silk, and a 64-region external sidechain ducker.

<p align="center">
  <img src="docs/images/pro-eq/pro-eq-main.png" alt="Blak Marigold Pro EQ editor with analyzer, gold response curve, and colored band controls" width="860">
</p>

**Version 0.17.0** · Windows VST3 64-bit · [Store page](https://www.blakmarigold.com/store/p/blak-marigold-pro-eq)

### Key features

- Five flexible center bands (bell / low shelf / high shelf) plus dedicated Low Cut and High Cut (6–48 dB/oct slopes)
- Post-EQ analyzer: FFT curve, 1/3 and 1/12 octave, waterfall, and scope, with peak hold and freeze
- Red harshness listening guide on sustained upper-mid / treble resonances (visual guide, not auto-EQ)
- Vocal **Scan**: learns ~6 seconds of singing and proposes a conservative cleanup curve (always includes a gentle low cut); undoable
- Temporary band Solo for auditioning a frequency area before cutting
- Optional high-band **Silk** (4× oversampled) and optional **64-region** external sidechain spectral ducker
- 19 factory EQ presets (vocals, drums, instruments, effects, mix bus)
- Reported processing latency: **12 samples** (0.25 ms at 48 kHz)
- Signal order: input trim / Mono → static EQ → Silk → spectral ducker → output trim

<p align="center">
  <img src="docs/images/pro-eq/pro-eq-analyzer-zoom.png" alt="Close-up of the Pro EQ analyzer with gold response curve, live spectrum, and harshness highlights" width="720">
  &nbsp;
  <img src="docs/images/pro-eq/pro-eq-harshness.png" alt="Pro EQ waterfall analyzer with red harshness highlights" width="720">
</p>

<p align="center">
  <img src="docs/images/pro-eq/pro-eq-presets.png" alt="Pro EQ presets menu" width="560">
  &nbsp;
  <img src="docs/images/pro-eq/pro-eq-sidechain.png" alt="Pro EQ sidechain spectral ducker UI" width="560">
</p>

### Install

```powershell
winget install BlakMarigoldStudio.BlakMarigoldProEQ
```

Or download the signed installer:

- Release: [`ProEQ-Setup-0.17.0-Windows-x64.exe`](https://github.com/iamMichaelSmith/blakmarigold-updates/releases/download/pro-eq-0.17.0/ProEQ-Setup-0.17.0-Windows-x64.exe)
- Store / product page: https://www.blakmarigold.com/store/p/blak-marigold-pro-eq

Close your DAW before installing. Default per-user VST3 destination: `%LOCALAPPDATA%\Programs\Common\VST3`. Then rescan VST3 in the host and look for **Blak Marigold Pro EQ**.

---

## Blak Marigold Pro Comp

Precision opto / tube-style compressor for vocals, bass, and buses — with a Classic mode for punchier leveling, mechanical faceplate UI, and parallel mix.

<p align="center">
  <img src="docs/images/pro-comp/pro-comp-main.png" alt="Blak Marigold Pro Comp faceplate" width="720">
</p>

**Version 0.2.7** · Windows VST3 64-bit · [Store page](https://www.blakmarigold.com/store/p/blak-marigold-pro-comp)

### Key features

- Default optical-style gain reduction with soft knee and variable Attack / Release
- **Classic** mode: fixed program-dependent timing (Attack / Release knobs ghosted)
- Optional **Tube** stage (asymmetric soft saturation with level compensation and 2× oversampling)
- Ratio bank: 4:1 / 8:1 / 12:1 / 20:1
- Parallel **Mix**, make-up gain, Mono fold-down, optional external sidechain detector
- Factory presets for vocals, instruments, buses, and Classic starting points
- Hardware-styled UI: phenolic knobs, gold bat toggles, parchment GR meter

<p align="center">
  <img src="docs/images/pro-comp/pro-comp-default.png" alt="Pro Comp default optical mode" width="480">
  &nbsp;
  <img src="docs/images/pro-comp/pro-comp-classic.png" alt="Pro Comp Classic mode" width="480">
</p>

### Install

```powershell
winget install BlakMarigoldStudio.BlakMarigoldProComp
```

Or download the signed installer:

- Release: [`ProComp-Setup-0.2.7-Windows-x64.exe`](https://github.com/iamMichaelSmith/blakmarigold-updates/releases/download/pro-comp-0.2.7/ProComp-Setup-0.2.7-Windows-x64.exe)
- Store / product page: https://www.blakmarigold.com/store/p/blak-marigold-pro-comp

---

## Blak Marigold Pro G Stage

Gain staging and gentle vocal balancing — calibrated VU, Auto listening trim, bounded phrase Balance, and a protected digital ceiling.

<p align="center">
  <img src="docs/images/pro-g-stage/pro-g-stage-main.png" alt="Blak Marigold Pro G Stage faceplate" width="720">
</p>

**Version 0.2.1** · Windows VST3 64-bit · [Store page](https://www.blakmarigold.com/store/p/blak-marigold-pro-g-stage)

### Key features

- Clean Input trim (−24 to +24 dB) with smoothed automation (no zipper noise)
- Target modes: −18 / −12 / −6 / 0 (VU calibration and peak-guard behavior change with the target)
- **AUTO**: listens for 6.0 seconds of gated active audio, then suggests an Input trim (Apply / Cancel / Reset)
- Optional **Balance**: upward phrase lift capped at +4.5 dB, with activity gate and peak headroom guard
- VU (300 ms ballistics), pre/post peak meters, CLIP latch, ACTIVE lamp
- Zero additional processing latency from Balance / Auto listening

### Install

```powershell
winget install BlakMarigoldStudio.BlakMarigoldProGStage
```

Or download the signed installer:

- Release: [`ProGStage-Setup-0.2.1-Windows-x64.exe`](https://github.com/iamMichaelSmith/blakmarigold-updates/releases/download/pro-g-stage-0.2.1/ProGStage-Setup-0.2.1-Windows-x64.exe)
- Store / product page: https://www.blakmarigold.com/store/p/blak-marigold-pro-g-stage

---

## Engineering

### Tech stack

| Layer | Choice |
| --- | --- |
| Language | C++20 |
| Framework | JUCE 8 (FetchContent; tag `8.0.17-security` on current builds) |
| Plugin format | VST3, Windows x64 only |
| Build | CMake 3.22+, Visual Studio 2022 |
| Installers | Inno Setup 6, Authenticode-signed as **Blak Marigold Pro LLC** (Azure Artifact Signing) |
| Packaging scripts | PowerShell (`package-installer.ps1`, product-specific packagers, `sign-release.ps1`) |
| Update feed | Public GitHub Pages manifest + GitHub Releases ([blakmarigold-updates](https://github.com/iamMichaelSmith/blakmarigold-updates)) |
| Distribution | Product store pages + Windows Package Manager (`winget`) package IDs under `BlakMarigoldStudio.*` |

### Architecture

```mermaid
flowchart TB
  subgraph Host["DAW host (e.g. Studio One)"]
    VST3["VST3 wrapper / buses"]
  end

  subgraph Plugin["Blak Marigold Pro plug-in"]
    Params["Parameters (APVTS IDs, ranges, automation)"]
    UI["Editor UI\nfaceplate, meters, menus"]
    DSP["DSP chain\n(product-specific)"]
    Params <--> UI
    Params --> DSP
    VST3 --> DSP
    DSP --> VST3
    UI -. state / meters .-> DSP
  end

  subgraph Ship["Release pipeline"]
    CMake["CMake Release build + ctest"]
    Sign["sign-release.ps1\nAzure Artifact Signing"]
    Inno["Inno Setup installer"]
    Rel["blakmarigold-updates\nGitHub Release + updates.json"]
    CMake --> Sign --> Inno --> Rel
  end

  subgraph Update["Auto-update"]
    Manifest["GitHub Pages\nupdates.json"]
    Updater["Blak Marigold Updater\n(Win32, SHA-256 + Authenticode)"]
    Rel --> Manifest
    UI -->|"Update all Blak Marigold plugins"| Updater
    Manifest --> Updater
    Updater -->|"silent install when DAW closed"| Inno
  end
```

**Pro EQ DSP path (verified):** input trim / Mono → static EQ → 4×-oversampled Silk → 64-region external spectral ducker → output trim.

**Pro Comp DSP path (verified):** input → detector (main or external sidechain) → optical / Classic gain reduction → optional Tube → make-up → Mix → output.

**Pro G Stage DSP path (verified):** pre-trim metering → Input trim → optional Balance (bounded upward lift) → post metering; Auto analysis runs from a gated pre-trim tap without adding latency.

### Testing approach and counts

Automated coverage is built into CMake/`ctest` (plus PowerShell installer/updater checks). Verified from the private product trees:

| Area | What is covered | Verified sources |
| --- | --- | --- |
| Pro EQ (private `Blak-Marigold-Pro-EQ` `main`) | DSP / trim, channel strip, FrEQ→Pro EQ upgrades & presets, rack, analyzer/scanner helpers, updater core; installer + updater PowerShell tests | **15** files under `tests/` + **2** installer test scripts |
| Pro Comp (branch `cursor/blak-marigold-pro-comp-814d` on the Pro EQ repo) | DSP ratios/GR/mix/bypass/mono/tube/sidechain, behavior lock, presets, editor hit-testing, robustness, update flows, screenshots | **8** `ProComp*` test sources (product tree also retains the EQ suites; **20** files under `tests/` on that branch) |
| Pro G Stage (private `Blak-Marigold-Pro-G-Stage`) | DSP, behavior lock, presets, robustness, editor snapshot, update / unified-updater / UI tests, updater pin, installer asset guard | **10** files under `tests/` |

Examples of what the suites lock down (from product docs):

- Preset application stays on the EQ/comp parameter grid and does not mutate unrelated controls
- Vocal Scan repeatability across sample rates with synthetic vocals
- Parameter ID / range / default **behavior locks** so UI-only passes cannot silently break automation
- Update UI hit-testing and unified updater launch / fallback / signature checks

Hosts are validated in **Studio One** on Windows x64.

### Build, CI, installer pipeline

There is no public GitHub Actions workflow in the private product repos reviewed for this showcase. The shipping path is a scripted Windows release pipeline:

1. **Configure & build** with CMake + VS 2022 (`Release`, product VST3 target)
2. **Run** `ctest` for the product’s suites (and portable DSP-only configures where `BM_BUILD_VST3=OFF`)
3. **Sign** staged binaries with `sign-release.ps1` via Azure Artifact Signing
4. **Package** an Inno Setup installer (`package-installer.ps1` / `package-procomp-installer.ps1` / G Stage packager)
5. **Publish** the signed installer to a [blakmarigold-updates](https://github.com/iamMichaelSmith/blakmarigold-updates) GitHub Release tagged `<product>-<version>`, then update `updates.json` (also served on GitHub Pages)
6. **Winget**: package identifiers submitted to [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs) as `BlakMarigoldStudio.BlakMarigoldProEQ` / `ProComp` / `ProGStage`

### Update system

Plug-ins read a shared public manifest:

https://iammichaelsmith.github.io/blakmarigold-updates/updates.json

Each product entry carries version, installer URL, SHA-256, notes, store page, and installer identity. The shared **Blak Marigold Updater** (plain Win32; WinHTTP + BCrypt + WinVerifyTrust; no JUCE) can update every installed Blak Marigold plug-in in one pass: download → verify hash and Authenticode signer (`Blak Marigold Pro LLC`) → wait until the DAW is closed → silent install → one summary. In-plugin **Update all Blak Marigold plugins** launches it.

---

## What I built / learned

As an Automation Specialist & Developer building these products end-to-end, this work demonstrates:

- **Real-time C++ audio engineering** — low-latency VST3 processors, parameter smoothing, oversampling, metering ballistics, and host-safe bypass
- **JUCE productization** — editors, APVTS automation contracts, presets, and Windows packaging
- **Signal-analysis UX** — Scan / Auto listening pipelines that keep analysis off the audio thread while feeding trustworthy, undoable suggestions
- **Release automation** — signed Inno installers, SHA-256 + Authenticode-verified updates, a shared updater, and winget manifests
- **Test discipline** — DSP suites, behavior locks, UI hit tests, and installer/updater scripts that protect automation IDs and shipping paths
- **Cross-product architecture** — one brand family (Pro EQ, Pro Comp, Pro G Stage) sharing update infrastructure while keeping separate VST3 identities

---

## Source code & hiring review

Plugin source repositories are **private**. Hiring managers and technical interviewers can request a guided walkthrough or temporary read access.

Public artifacts:

- This showcase (docs + screenshots)
- [blakmarigold-updates](https://github.com/iamMichaelSmith/blakmarigold-updates) — update manifest and signed installer releases
- Winget package submissions under `BlakMarigoldStudio.*` in [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs)

---

## Contact

- Website: [https://www.blakmarigold.com](https://www.blakmarigold.com)
- Email: [contact@blakmarigold.com](mailto:contact@blakmarigold.com)
- Plugins overview: [https://www.blakmarigold.com/plugins](https://www.blakmarigold.com/plugins)

---

## License

See [LICENSE](LICENSE). Documentation text is CC BY 4.0. Screenshots and images are all rights reserved. Plug-in software is proprietary and is not licensed by this repository.
