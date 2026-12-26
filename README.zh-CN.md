<h1 align="center"><img src="Resources/AppIcon.png" width="60" alt="" align="absmiddle"> Mac Clipboard</h1>

<p align="center">
  <strong>从菜单栏找回复制过的文字和图片。</strong><br>
  按 ⌘⇧V 打开历史，按回车粘贴。所有记录只保存在这台 Mac 上。
</p>

<p align="center">
  <img src="docs/assets/macos.svg" alt="macOS 13+" height="24">&nbsp;<img src="docs/assets/swift.svg" alt="Swift 6" height="24">
  <a href="LICENSE"><img src="docs/assets/license.svg" alt="Apache 2.0" height="24"></a>&nbsp;<img src="docs/assets/local-zh-CN.svg" alt="仅存本机" height="24">
</p>

<p align="center"><a href="README.md">English</a> · <strong>简体中文</strong></p>

<p align="center">
  <img src="docs/assets/overview.png" width="100%" alt="按 ⌘C 复制，按 ⌘⇧V 打开剪贴板历史，按回车粘贴选中项。">
</p>

## 快速开始

需要 macOS 13 或更高版本、Apple Command Line Tools 和 Swift 6。使用脚本构建无需安装完整的 Xcode。

在仓库根目录运行以下命令。

```bash
./Scripts/run.sh
```

MacClipboard 启动后只显示在菜单栏，不显示 Dock 图标。

1. 在任意应用中复制文本或图片，然后把光标放到要粘贴的位置。
2. 按全局快捷键（默认 `⌘⇧V`）或点击菜单栏剪贴板图标。
3. 如需查找文字，点击搜索框并输入关键词。
4. 用上下方向键选择条目，按回车复制并尝试粘贴到原应用。点击条目只会复制，按 `Esc` 可关闭面板。

### 自动粘贴

“回车后自动粘贴”需要 macOS 辅助功能权限。首次使用时系统会提示授权；不授权时回车仍会把内容复制到剪贴板，只是不自动填入原应用。

可在面板设置中查看或请求辅助功能权限。

## 功能

- 自动记录纯文本和 PNG/TIFF 图片，例如截图或从浏览器复制的图片。每条文本最多保留前 100,000 个字符，图片按 PNG 大小计算，超过 20 MB 时跳过。
- 图片条目显示缩略图，选中时展开大图预览；再次复制会还原为剪贴板图片。
- 打开面板时，输入焦点仍留在原应用。选中条目后可展开查看更多文字。
- 用左右方向键切换历史记录和收藏夹标签页。右键点击条目可收藏或取消收藏。
- 用设置中指定的修饰键配合 `1` 到 `9` 和 `0`，直接粘贴前十项中的某一项。
- 自动去重；重复内容（文本按内容、图片按数据指纹）会移动到列表顶部。
- 在设置中录制自定义全局快捷键或恢复默认快捷键，修改后立即生效。
- 支持单条删除。可在设置中暂停监听、清空历史，或将历史上限设为 25、50、100、200 或 500 条。
- 仅在本机保存历史：文本存于 JSON 文件，图片以 PNG 文件保存在同目录的 `images/` 子目录。

## 构建本地应用

```bash
./Scripts/build-app.sh
open dist/MacClipboard.app
```

构建产物位于 `dist/MacClipboard.app`。日常使用时，建议先将应用复制到 `/Applications` 或 `~/Applications`，再从固定位置启动并授权。

脚本执行 Swift Release 构建，组装标准 macOS app bundle，并使用 ad-hoc 签名供本机运行。`dist/` 和 `.build/` 已被 Git 忽略，不会提交到仓库。

如果 macOS 首次打开时阻止应用，可在“系统设置 → 隐私与安全性”中确认打开。

构建脚本使用临时签名（ad hoc）。如果重新构建后可执行文件发生变化，旧的辅助功能授权可能失效。请在最终构建和安装后，前往“系统设置 → 隐私与安全性 → 辅助功能”，删除旧条目并重新添加实际运行的应用。直接运行构建产物时，请选择 `dist/MacClipboard.app`。使用稳定的开发者签名通常可以避免反复授权。

## 本地数据与隐私

历史文件位于：

```text
~/Library/Application Support/MacClipboard/history.json
```

收藏夹单独保存在同一目录的 `favorites.json`，清空普通历史不会删除收藏内容。图片以 PNG 文件保存在同目录的 `images/` 子目录，删除条目或超出历史上限时自动清理未引用的文件。

监听开启时，MacClipboard 会读取复制的文本和图片，并在可用时记录前台应用的名称和标识符。复制密码、令牌等敏感内容前，可在设置中暂停监听。恢复监听时会立即读取当前剪贴板，**请先复制一段无敏感信息的文本**。你也可以随时清空历史。

MacClipboard 没有账号、云同步、遥测或网络请求，也不会上传数据。删除本地历史文件不会影响系统剪贴板。

自动粘贴需要辅助功能权限。MacClipboard 会记住打开面板前的应用，等该应用回到前台后发送一次 `⌘V`。它不会通过辅助功能接口读取或记录输入框正文。

## 已知限制

- 支持纯文本和 PNG/TIFF 图片，关键词搜索只匹配文字。暂不支持文件、富文本或 HTML。
- 如果原应用未能及时回到前台，或当前焦点不接受粘贴，自动粘贴可能失败。内容仍会保留在剪贴板中。
- 重新登录后不会自动启动，需要手动打开应用。
- 本地历史当前为明文 JSON 和 PNG 图片文件，请勿把历史数据提交或分享。

## 架构概览

```text
NSPasteboard
    ↓ 每 0.5 秒检查一次 changeCount
ClipboardStore
    ├── ClipboardHistoryRules → 去重、排序、数量限制
    ├── HistoryPersistence    → 本地 JSON 和 PNG 文件
    └── SwiftUI Views         → 搜索、复制、删除、设置

StatusBarController → NSStatusItem + 打开时不抢焦点的 NSPanel
GlobalHotKey        → 可持久化、运行时重新注册的全局快捷键
PanelCommandRouter  → 面板显示期间处理方向键、回车、Esc 和数字快捷键
FocusedInputPaster  → 回车时等待原应用回到前台并发送一次 ⌘V
```

Swift Package 包含三个 target：

| Target | 职责 |
| --- | --- |
| `MacClipboardCore` | 不依赖 UI 的数据模型和历史规则 |
| `MacClipboard` | SwiftUI/AppKit 菜单栏应用 |
| `MacClipboardSelfTests` | 无需 XCTest 的核心逻辑自检 |

更详细的目录结构、维护约束和验证清单见 [AGENTS.md](AGENTS.md)。

## 项目结构

```text
Resources/                      应用配置和图标
Scripts/                        运行、自检和构建脚本
Sources/MacClipboardCore/       纯 Swift 核心规则
Sources/MacClipboard/           macOS 应用、服务和界面
Sources/MacClipboardSelfTests/  核心自检入口
Package.swift                   SwiftPM 配置
```

## 自检与开发验证

运行核心逻辑自检：

```bash
./Scripts/self-test.sh
```

当前自检覆盖：

- 新内容插入顶部和历史数量限制。
- 重复内容去重并保留稳定 ID。
- 忽略空白剪贴板内容。
- 候选项上下移动、初始选择和边界选择。
- 来源应用信息、旧版历史兼容性、图片指纹与编解码、收藏和取消收藏。

以下命令可检查核心逻辑、构建产物、应用配置、签名和 Git 差异。

```bash
./Scripts/self-test.sh
./Scripts/build-app.sh
plutil -lint Resources/Info.plist
codesign --verify --deep --strict dist/MacClipboard.app
git diff --check
```
