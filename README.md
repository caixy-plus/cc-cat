<div align="center">

<img src="Sources/AppCat/Resources/Assets.xcassets/AppIcon.appiconset/AppIcon.png" width="110" alt="AppCat" />

<h1>AppCat</h1>

<p><strong>Lightweight, Native, Zero-Daemon macOS App Uninstaller</strong></p>

<p>Discover related app leftovers via multi-signal attribution, group candidates by confidence tier, move files safely to Trash or recovery, and keep zero background processes running.</p>

<p>
  <a href="https://github.com/caixy-plus/cc-cat/releases/latest"><img src="https://img.shields.io/github/v/release/caixy-plus/cc-cat?style=flat-square&label=Release&color=blue" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Platform-macOS_14%2B-555555?style=flat-square" alt="macOS 14+" />
  <img src="https://img.shields.io/badge/Stack-Swift_%2B_SwiftUI-F05138?style=flat-square" alt="Swift + SwiftUI" />
  <img src="https://img.shields.io/badge/Architecture-Zero_Daemon-7c3aed?style=flat-square" alt="Zero Daemon" />
</p>

<p>
  <a href="README.zh-CN.md">简体中文</a> ·
  <strong>English</strong>
</p>

<p>
  <a href="#highlights">Highlights</a> ·
  <a href="#download--install">Download</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#safety--privacy">Safety &amp; Privacy</a> ·
  <a href="#for-developers">For Developers</a>
</p>

</div>

---

## Highlights

- **Multi-Signal Residue Attribution** — Matches leftovers across Bundle IDs, app names, executable names, `.plist` contents, and installer pkg receipts for accurate discovery.
- **Three-Tier Confidence Grouping** — Separates candidates into **Confirmed / High / Possible** groups and keeps low-confidence items unchecked by default to protect unrelated data.
- **Safe, Reversible Deletion** — Sends user-level files to the macOS Trash and relocates privileged system files into `/Users/Shared/AppCat Recovery` with full uninstall history records.
- **Single-Prompt Admin Elevation** — Quits running target apps, unloads user-level LaunchAgents beforehand, and batches privileged file actions into a single macOS administrator prompt.
- **Orphan Leftover Scanner** — Detects residual containers, preferences, and support artifacts left behind by previously deleted apps.
- **Strictly Zero Background Daemon** — Built natively in Swift + SwiftUI with zero launch agents, zero resident helpers, and zero idle overhead when closed.

---

## Download & Install

Prebuilt macOS disk images are published on [GitHub Releases](https://github.com/caixy-plus/cc-cat/releases):

| Platform | Package | Download |
| :--- | :--- | :--- |
| **macOS 14+** (Sonoma or later) | `.dmg` (`AppCat-v0.1.3.dmg`) | [Latest Release](https://github.com/caixy-plus/cc-cat/releases/latest) |

---

## Quick Start

### Build from Source (`macOS 14+`, `XcodeGen`, `Xcode`)

```bash
# 1. Clone the repository
git clone https://github.com/caixy-plus/cc-cat.git
cd cc-cat

# 2. Generate Xcode project and build Debug
xcodegen generate
xcodebuild -project AppCat.xcodeproj -scheme AppCat -configuration Debug build

# Or build Release app & DMG via repository scripts
./scripts/build-release.sh
./scripts/create-dmg.sh 0.1.3
```

---

## Safety & Privacy

- **Privacy-Safe Sandbox Resolution** — Other apps' sandbox containers are protected by macOS privacy controls. AppCat never recursively crawls protected directories; instead it resolves exact Bundle ID paths and supplements results with timeout-bounded Spotlight queries.
- **Full Disk Access Prompting** — If macOS blocks deletion of a protected item, grant **Full Disk Access** in **System Settings → Privacy & Security → Full Disk Access**.
- **Recoverable by Design** — Trashed user items remain restorable from Finder Trash, and privileged deletions are archived under `/Users/Shared/AppCat Recovery` alongside `HistoryStore` records.

---

## For Developers

<details>
<summary><b>Project Structure</b></summary>

```text
cc-cat/
├── project.yml                      # XcodeGen manifest (macOS 14.0, Hardened Runtime)
├── Sources/AppCat/
│   ├── App/                         # AppCatApp, AppState
│   ├── Models/                      # InstalledApplication, ResidueCandidate, UninstallRecord
│   ├── Services/                    # ApplicationDiscovery, ResidueScanner, ResidueMatcher,
│   │                                # OrphanScanner, UninstallExecutor, AdministratorExecutor, HistoryStore
│   ├── Views/                       # ContentView, ApplicationDetailView, OrphanScanView, HistoryView
│   └── Resources/                   # AppIcon.svg, Assets.xcassets, Info.plist
├── Tests/AppCatTests/               # CoreIntegrationTests, OrphanScannerTests, ResidueMatcherTests
└── scripts/                         # build-release.sh, create-dmg.sh
```

</details>

<details>
<summary><b>Running Unit Tests</b></summary>

```bash
xcodegen generate
xcodebuild -project AppCat.xcodeproj -scheme AppCat -destination 'platform=macOS' test
```

</details>

---

## Community

- Feedback, bug reports, and ideas: [GitHub Issues](https://github.com/caixy-plus/cc-cat/issues) · [Releases](https://github.com/caixy-plus/cc-cat/releases)
- Pull requests are welcome! Please run `AppCatTests` before submitting.
