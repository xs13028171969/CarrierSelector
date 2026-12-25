[English](README.md) | [Русский](README.ru.md) | 简体中文

# CarrierSelector 7.1.1

[![CarrierSelector Avalonia CI](https://github.com/carrierselector/CarrierSelector/actions/workflows/avalonia-ci.yml/badge.svg)](https://github.com/carrierselector/CarrierSelector/actions/workflows/avalonia-ci.yml)

跨平台桌面端工具，用于通过 USB 安装、更新和恢复**苹果官方签名的 iPhone 运营商配置文件（Carrier Bundle）**——**无需越狱**，且**不会修改**苹果原始签名文件。

基于 **Avalonia UI / .NET 10** 与经过验证的 Python 核心引擎构建，支持 **iOS 18.0 及以上**系统，兼容实体 SIM 卡和 eSIM，支持按单张卡独立选择运营商配置。

- [发布页与下载（Releases）](https://github.com/carrierselector/CarrierSelector/releases)
- [英文更新日志（v7.1.1）](release-notes/v7.1.1.en.md)
- [CI 构建流程](.github/workflows/avalonia-ci.yml)

> **实验性软件提示：** 更改运营商配置可能影响蜂窝数据、语音通话、短信、USSD、VoLTE、VoWiFi 及 5G 表现。具体功能可用性取决于运营商套餐、iPhone 机型和 iOS 版本。所有设备操作均需明确确认，风险自负。

## 下载包（7.1.1）

| 平台 / 安装包 | 文件名 | 大小（字节） | SHA-256 |
| --- | --- | ---: | --- |
| macOS Apple Silicon (DMG) | `CarrierSelector-7.1.1-macOS-Apple-Silicon.dmg` | `82315169` | `e39421fb258382ba4a106eb3a07d09b930a523377474c01da8399c0fdf7b2c6e` |
| macOS Intel (DMG) | `CarrierSelector-7.1.1-macOS-Intel.dmg` | `88619428` | `da16456d32dd9aa20d0e05277e522949e47d4ecf28608c6c136148435173f20c` |
| Windows x64 (ZIP) | `CarrierSelector-7.1.1-Windows-x64.zip` | `109341716` | `c0d478293a605559860367c0dd2ac514d1e4bfdd55f00787fd9996286df5fc94` |
| Windows ARM64 (ZIP) | `CarrierSelector-7.1.1-Windows-arm64.zip` | `105208379` | `b160fee9d8907be08c7aeab4d422588a802102367cb4c59ed0014a2834800a8f` |
| Linux x64 (ZIP) | `CarrierSelector-7.1.1-Linux-x64.zip` | `132365235` | `6dce545a5c97e22083742ddeeace6a3d683f335bbc6ed4665bebec161555ecfc` |
| Linux ARM64 (ZIP) | `CarrierSelector-7.1.1-Linux-arm64.zip` | `112415052` | `21e8747063bf2d3c89e94cf77573f794106519882577451183b87bb71615a7c6` |
| 完整源码包 | `CarrierSelector-7.1.1-source.zip` | 见 `SHA256SUMS.txt` | 见 `SHA256SUMS.txt` / GitHub Release 说明 |
| 校验文件 | `SHA256SUMS.txt` | — | 使用 SHA-256 校验下载的安装包 |

运行前请校验文件哈希：

```bash
# macOS
shasum -a 256 -c SHA256SUMS.txt

# Linux
sha256sum -c SHA256SUMS.txt

# Windows (PowerShell)
Get-FileHash .\CarrierSelector-7.1.1-Windows-x64.zip -Algorithm SHA256
```

## 主要特性与默认安全机制

### 相对 `v7.0.1` 的主要变化

- **统一 Avalonia UI（.NET 10）并覆盖 6 个目标平台：** 在 macOS Apple Silicon、macOS Intel、Windows x64 和 Linux x64 基础上，新增原生 **Windows ARM64** 和 **Linux ARM64** 构建，并提供确定性的 `source.zip`。
- **双语界面（`en` 与 `ru`）：** 内置 760 条配对本地化词条与一致的占位符校验，支持自动检测系统语言、手动持久切换（顶部状态栏 `EN` / `RU`、`--lang <en|ru|auto>` 或环境变量 `CARRIERSELECTOR_LANG`），且实时切换语言不会重置当前标签页、已选 SIM 卡、方案选择或日志滚动位置。
- **中性英文配置目录：** 区域化运营商推荐与 APN/MMS 指南仅保留在俄语界面（`ru`）；英文界面（`en`）仅展示中性的技术元数据（配置名、版本、主板/机型/iOS 兼容性、缓存/来源标记），并隐藏区域化 APN/MMS 页面。
- **支持苹果 OTA ZIP（`carrier_cdn/ota.py`）：** 除 IPSW 固件包外，支持通过 HTTPS Range 按需下载提取 OTA 压缩包，并按机型、硬件主板与 iOS 构建号缓存已验证的配置包。
- **更清晰的重启后进度与严格版本匹配（`wait_for_plan` / `execute_plan`）：**
  - 将原先静默的 240 秒轮询替换为 90 秒定期进度汇报（剩余时间、各 SIM 实际观测到的配置、预期目标）。
  - 默认启用严格精确版本匹配（`exact=True`），避免同一运营商的其他已有版本被误判为目标版本。
  - 若超时后 iPhone 返回不同配置，会明确给出回滚/拒绝诊断，并将该次尝试保持标记为 `pending`。
- **Windows AMDS 辅助工具：** 启动时以只读方式探测 `Apple Mobile Device Service`，并提供可选对话框以下载官方苹果安装程序或指定本地 `.exe`/`.msi`，校验苹果签名，无需安装完整版 iTunes。不会自动触发 UAC 弹窗、下载或模态框。
- **配置库与日志可用性改进：** 对齐筛选按钮（宽屏 4x1、窄屏 2x2）、下载配置后无需重读设备即可刷新目录、清晰标明 iOS/构建号/主板来源、改进日志自动跟随与 JSONL 保存日志本地化（`translate_log_json`）、按请求去重警告、以本地时间显示重试时间戳，并移除旧控制台引用。
- **跨平台数据目录：** 在 macOS、Windows 和 Linux 上统一 `CarrierSelector` 目录，修复路径含空格时无法打开缓存和日志文件夹的问题。
- **Windows ARM64 打包修复：** 移除 Windows ARM64 Python 运行时中误包含的 x64 版 `vcruntime140_1.dll`。

### 默认安全保护（强制生效）

- **专家模式（`expert_mode`）默认关闭**，无论是全新配置还是从损坏的 `gui-settings.json` 恢复均默认关闭。手动启用后才会显示带明确警告的更多内置及缓存变体。
- **标准模式与专家模式均强制执行以下核心保护：**
  - 对下载和缓存的配置包执行苹果 P-384 数字签名校验。
  - 执行机型、硬件主板与 iOS 构建号兼容性检查。
  - 每次写入前验证缓存完整性与设备身份。
  - 支持直接更新绑定（`Update bindings…`）而无需预先存在 `baseline`，并提供 `baseline`/`RESET` 保护、标准回滚、跨进程 `device.lock` 及未解决尝试（`RETRY`）拦截。
  - 每次写入操作都必须通过显式确认对话框，且 `autopair=False` 禁止自动配对设备。

完整变更记录见 [release-notes/v7.1.1.en.md](release-notes/v7.1.1.en.md)。

## 首次启动与已知说明

- **macOS（12.0+）：** DMG 内的 `.app` 为临时签名（ad-hoc signed），不含 Developer ID 签名或苹果公证。首次打开可能需要右键点击 → **打开**，或在 **系统设置 → 隐私与安全性 → 仍要打开** 中放行。请勿全局关闭 Gatekeeper 或 SIP。Intel 版本仅在 Apple Silicon 的 Rosetta 2 下完成验证，未在原生 Intel 硬件上测试。
- **Windows（x64 / ARM64）：** 安装包不含 Authenticode 签名。请保持 `engine/` 目录与 `CarrierSelector.Avalonia.exe` 在同一目录下。通过 USB 访问 iPhone 需要 **Apple Mobile Device Service**（来自 Apple Devices、iTunes 或应用内置的可选 AMDS 辅助工具）。
- **Linux（x64 / ARM64）：** 需要 X11 或 Wayland、ICU（`libicu`）、`fontconfig` 及图形库；USB 访问 iPhone 需要 `usbmuxd` 和 `libusb`。请保持 `engine/` 目录与 `CarrierSelector.Avalonia` 在同一目录下。
- **真机验证：** 自动化 CI 不连接实体 iPhone，实际安装、`RESET` 与回滚操作需用户在真机上手动确认。

### 用户数据与共享核心状态目录

| 操作系统 | 应用数据（设置、缓存、日志） | 核心设备状态（`bindings`、`baselines`、`recovery`、`device.lock`） |
| --- | --- | --- |
| macOS | `~/Library/Application Support/CarrierSelector/` | `~/Library/Application Support/CarrierSelector/` |
| Linux | `$XDG_DATA_HOME/CarrierSelector/`（默认 `~/.local/share/CarrierSelector/`） | `$XDG_STATE_HOME/CarrierSelector/`（默认 `~/.local/state/CarrierSelector/`） |
| Windows | `%LOCALAPPDATA%\CarrierSelector\` | `%LOCALAPPDATA%\CarrierSelector\` |

请勿同时使用两个 CarrierSelector 界面对同一台 iPhone 并发执行真机写入。

## 仓库目录结构

- `ui/CarrierSelector.Avalonia/` — C# / .NET 10 / Avalonia 12.2.1 桌面端界面（支持 `osx-arm64`、`osx-x64`、`linux-x64`、`linux-arm64`、`win-x64`、`win-arm64`）。
- `engine/bridge/` — JSON stdio 适配层（`adapter.py`）、本地化引擎（`i18n.py`）与运行时俄语推荐数据（`ru_recommendations.py`）。
- `engine/locales/{en,ru}.json` — C# 与 Python 共用的界面和适配层词典。
- `engine/core/` — 冻结版 CarrierSelector 核心引擎（`CarrierSelector-7.1.1-SHA256.txt`、`CarrierSelector-7.1.1-PROVENANCE.json`，共 397 项已校验输入）。
- `engine/requirements-avalonia-*.lock` — 6 个目标平台的固定版本 Python wheel 依赖清单。
- `scripts/` — 构建、运行时准备、声明生成、确定性归档与本地 VM CI 脚本（`build-app.sh`、`build-app.py`、`make-source-archive.py`、`run-vm-ci.sh`）。
- `tests/` — 适配器、本地化矩阵、桥接层与重启/降级回归测试。
- `release-notes/` — 双语发布说明（[v7.1.1.en.md](release-notes/v7.1.1.en.md)、[v7.1.1.md](release-notes/v7.1.1.md)）。
- `docs/` — 许可文本、[THIRD_PARTY_NOTICES.md](docs/THIRD_PARTY_NOTICES.md)、[LZFSE-WIN-ARM64.md](docs/LZFSE-WIN-ARM64.md) 以及各平台用户说明 `docs/user/README-*.txt`。
- `.github/workflows/avalonia-ci.yml` — 跨平台 GitHub Actions CI 构建矩阵。

## 构建与测试

### 打包构建

```bash
scripts/build-app.sh osx-arm64   # macOS Apple Silicon DMG
scripts/build-app.sh osx-x64     # macOS Intel DMG
scripts/build-app.sh linux-x64   # Linux x64 ZIP
scripts/build-app.sh linux-arm64 # Linux ARM64 ZIP
scripts/build-app.sh win-x64     # Windows x64 ZIP
scripts/build-app.sh win-arm64   # Windows ARM64 ZIP
```

使用 .NET 10 SDK 仅构建桌面端界面：

```bash
dotnet build ui/CarrierSelector.Avalonia/CarrierSelector.Avalonia.csproj -c Release -nologo
```

### 本地运行检查

```bash
# 校验冻结核心完整性与来源（397 项输入）
python3 engine/core/.github/scripts/verify_tree.py

# 核心测试发现检查
(cd engine/core && python3 -m tools.check_test_discovery tests)

# 校验词典结构、占位符一致性与英文纯净度
python3 -c 'import sys; sys.path.insert(0, "engine/bridge"); import i18n; errs = i18n.validate_locales(); assert errs == [], errs; print("locales OK")'

# 桥接 / 适配器 / 本地化 / 重启回归测试
python3 -m unittest \
  tests/test_adapter.py \
  tests/test_log_i18n_matrix.py \
  tests/test_reboot_and_downgrade_regressions.py \
  tests/test_v56_with_ru_data.py -q
```

无真机虚拟环境自测：

```bash
./CarrierSelector.Avalonia --self-test --lang en
./CarrierSelector.Avalonia --self-test --lang ru
./CarrierSelector.Avalonia --self-test --test-scenario ota22h352 --lang en
```

自动化 CI 通过 [.github/workflows/avalonia-ci.yml](.github/workflows/avalonia-ci.yml) 在 `ubuntu-22.04`、`macos-15` 和 `windows-2022` 上基于 Python 3.13/3.14 与 .NET 10 运行。本地 VM CI 脚本见 [scripts/run-vm-ci.sh](scripts/run-vm-ci.sh)。

## 开源协议与第三方声明

- 核心项目协议：[engine/core/ORIGINAL-LICENSE](engine/core/ORIGINAL-LICENSE)（MIT License）
- 第三方声明：[docs/THIRD_PARTY_NOTICES.md](docs/THIRD_PARTY_NOTICES.md) 与 [engine/core/ORIGINAL-THIRD_PARTY_NOTICES.md](engine/core/ORIGINAL-THIRD_PARTY_NOTICES.md)
- Windows ARM64 `lzfse` 构建说明：[docs/LZFSE-WIN-ARM64.md](docs/LZFSE-WIN-ARM64.md)
- 随附的 Python 依赖包含 GPL-3.0-or-later 与 LGPL-3.0-or-later 组件；完整对应源码、依赖锁定文件与许可文本均随 `CarrierSelector-7.1.1-source.zip` 一并发布。
