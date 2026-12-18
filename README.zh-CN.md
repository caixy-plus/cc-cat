<div align="center">

<img src="Sources/AppCat/Resources/Assets.xcassets/AppIcon.appiconset/AppIcon.png" width="110" alt="AppCat" />

<h1>AppCat</h1>

<p><strong>轻量、原生、无常驻后台的 macOS 应用卸载工具</strong></p>

<p>基于多信号归因精准识别应用残留并分级呈现，支持移入废纸篓或安全恢复区、合并单次管理员授权，且全程无任何后台守护进程。</p>

<p>
  <a href="https://github.com/caixy-plus/cc-cat/releases/latest"><img src="https://img.shields.io/github/v/release/caixy-plus/cc-cat?style=flat-square&label=Release&color=blue" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Platform-macOS_14%2B-555555?style=flat-square" alt="macOS 14+" />
  <img src="https://img.shields.io/badge/Stack-Swift_%2B_SwiftUI-F05138?style=flat-square" alt="Swift + SwiftUI" />
  <img src="https://img.shields.io/badge/Architecture-Zero_Daemon-7c3aed?style=flat-square" alt="Zero Daemon" />
</p>

<p>
  <a href="README.md">English</a> ·
  <strong>简体中文</strong>
</p>

<p>
  <a href="#核心亮点">核心亮点</a> ·
  <a href="#下载与安装">下载与安装</a> ·
  <a href="#快速上手">快速上手</a> ·
  <a href="#安全与隐私">安全与隐私</a> ·
  <a href="#开发者参考">开发者参考</a>
</p>

</div>

---

## 核心亮点

- **多信号关联归因** — 综合 Bundle ID、应用名称、可执行文件名、配置文件内容与安装收据进行交叉匹配，准确锁定关联残留。
- **三级置信度分组** — 将候选项划分为「**确定相关 / 高度相关 / 可能相关**」，默认不勾选低置信度项目，避免误删其他软件数据。
- **安全可恢复删除机制** — 普通用户文件直接移入废纸篓；系统级文件移入 `/Users/Shared/AppCat Recovery`，并保留完整的卸载历史与恢复路径。
- **合并单次管理员授权** — 卸载前自动退出目标应用并卸载其用户级启动项，将系统级清理合并为一次管理员授权。
- **孤立残留扫描器** — 通过 `OrphanScanner` 发现已被拖入废纸篓但仍滞留系统的配置、缓存与支持文件。
- **严格无常驻后台** — 原生 Swift + SwiftUI 实现，退出即释放资源，不安装任何常驻后台守护进程。

---

## 下载与安装

预编译 macOS 安装镜像发布在 [GitHub Releases](https://github.com/caixy-plus/cc-cat/releases)：

| 平台 | 安装包格式 | 下载入口 |
| :--- | :--- | :--- |
| **macOS 14+**（Sonoma 及以上） | `.dmg`（`AppCat-v0.1.3.dmg`） | [Latest Release](https://github.com/caixy-plus/cc-cat/releases/latest) |

---

## 快速上手

### 从源码编译（`macOS 14+`、`XcodeGen`、`Xcode`）

```bash
# 1. 克隆仓库
git clone https://github.com/caixy-plus/cc-cat.git
cd cc-cat

# 2. 生成工程并编译 Debug 版本
xcodegen generate
xcodebuild -project AppCat.xcodeproj -scheme AppCat -configuration Debug build

# 或使用仓库脚本构建 Release 与 DMG
./scripts/build-release.sh
./scripts/create-dmg.sh 0.1.3
```

---

## 安全与隐私

- **尊重 macOS 沙盒隐私保护** — 核心引擎不会盲目递归枚举受保护的沙盒容器，而是依据 Bundle ID 精确定位，并以带超时的 Spotlight 查询补全。
- **完全磁盘访问权限提示** — 若系统因隐私保护拒绝删除特定目录，可在「**系统设置 → 隐私与安全性 → 完全磁盘访问权限**」中为 AppCat 授权。
- **卸载记录与恢复追踪** — 所有删除动作均持久化到卸载历史中，便于随时核查或从废纸篓 / `/Users/Shared/AppCat Recovery` 找回。

---

## 开发者参考

<details>
<summary><b>目录结构</b></summary>

```text
cc-cat/
├── project.yml                      # XcodeGen 配置（macOS 14.0, Hardened Runtime）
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
<summary><b>运行单元测试</b></summary>

```bash
xcodegen generate
xcodebuild -project AppCat.xcodeproj -scheme AppCat -destination 'platform=macOS' test
```

</details>

---

## 社区反馈

- 问题反馈与功能建议：[GitHub Issues](https://github.com/caixy-plus/cc-cat/issues) · [Releases](https://github.com/caixy-plus/cc-cat/releases)
- 欢迎通过 Issue 和 Pull Request 参与贡献；提交前请确认 `AppCatTests` 全部通过。
