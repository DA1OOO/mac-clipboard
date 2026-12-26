# Mac Clipboard

<p align="center"><a href="README.md">English</a> · <strong>简体中文</strong></p>

<p align="center">
  <img src="Resources/AppIcon.png" alt="MacClipboard 应用图标" width="180">
</p>

一个轻量、私密、在本机运行的 macOS 菜单栏剪贴板历史工具。

它会记录你复制过的纯文本和图片，方便你通过菜单栏或全局快捷键快速搜索并再次复制。当前版本没有账号、云同步、遥测或网络请求。

<p align="center">
  <img src="image.png" alt="MacClipboard 剪贴板历史界面" width="560">
</p>

## 功能

- 自动记录纯文本和 PNG/TIFF 图片，例如截图或从浏览器复制的图片。每条文本最多保留前 100,000 个字符，图片按 PNG 大小计算，超过 20 MB 时跳过。
- 点击菜单栏剪贴板图标或使用全局快捷键打开历史，默认快捷键为 `⌘⇧V`。
- 支持在设置中录制自定义全局快捷键，修改后立即生效。
- 打开面板时不会抢走原应用的输入焦点。点击搜索框即可筛选条目，用上下方向键切换选中项并展开预览。点击条目即可复制。
- 用左右方向键切换历史记录和收藏夹标签页。右键点击条目可收藏或取消收藏。
- 图片条目显示缩略图，选中时展开大图预览；再次复制会还原为剪贴板图片。
- 按回车复制选中项并尝试粘贴到打开面板前的应用。也可用设置中指定的修饰键配合 `1` 到 `9` 和 `0`，直接粘贴前十项中的某一项。
- 自动去重；重复内容（文本按内容、图片按数据指纹）会移动到列表顶部。
- 支持单条删除、全部清空和暂停监听。
- 历史上限可设置为 25、50、100、200 或 500 条。
- 仅在本机保存历史：文本存于 JSON 文件，图片以 PNG 文件保存在同目录的 `images/` 子目录。

当前版本暂不记录文件、富文本或 HTML。

## 系统要求

- macOS 13 或更高版本
- Apple Command Line Tools
- Swift 6

使用脚本构建不需要安装完整 Xcode。

## 快速开始

在仓库根目录运行以下命令，从源码启动应用。

```bash
./Scripts/run.sh
```

启动后应用只出现在菜单栏，不会显示 Dock 图标。复制一段文本，再点击菜单栏图标或按默认快捷键 `⌘⇧V` 查看历史。

## 构建本地应用

```bash
./Scripts/build-app.sh
open dist/MacClipboard.app
```

构建产物位于以下路径。日常使用时，建议先将应用复制到 `/Applications` 或 `~/Applications`，再从固定位置启动并授权。

```text
dist/MacClipboard.app
```

脚本执行 Swift Release 构建，组装标准 macOS app bundle，并使用 ad-hoc 签名供本机运行。`dist/` 和 `.build/` 已被 Git 忽略，不会提交到仓库。

如果 macOS 首次打开时阻止应用，可在“系统设置 → 隐私与安全性”中确认打开。

“回车后自动粘贴”需要 macOS 辅助功能权限。首次使用时系统会提示授权；不授权时回车仍会把内容复制到剪贴板，只是不自动填入原应用。

构建脚本使用临时签名（ad hoc）。如果重新构建后可执行文件发生变化，旧的辅助功能授权可能失效。请在最终构建和安装后，前往“系统设置 → 隐私与安全性 → 辅助功能”，删除旧条目并重新添加实际运行的应用。直接运行构建产物时，请选择 `dist/MacClipboard.app`。使用稳定的开发者签名通常可以避免反复授权。

## 使用方法

1. 启动 MacClipboard。
2. 在任意应用中复制文本或图片，然后把光标放到要粘贴的位置。
3. 按全局快捷键（默认 `⌘⇧V`）或点击菜单栏剪贴板图标。
4. 如需筛选，点击搜索框并输入关键词。
5. 用上下方向键选择条目，按回车复制并尝试粘贴到原应用。点击条目只会复制，按 `Esc` 可关闭面板。

面板设置中可以查看或请求辅助功能权限、录制新的全局快捷键、恢复默认快捷键、调整历史数量、暂停监听或清空全部历史。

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

## 本地数据与隐私

历史文件位于：

```text
~/Library/Application Support/MacClipboard/history.json
```

收藏夹单独保存在同一目录的 `favorites.json`，清空普通历史不会删除收藏内容。图片以 PNG 文件保存在同目录的 `images/` 子目录，删除条目或超出历史上限时自动清理未引用的文件。

监听开启时，MacClipboard 会读取复制的文本和图片，并在可用时记录前台应用的名称和标识符。复制密码、令牌等敏感内容前，可在设置中暂停监听。恢复监听时会立即读取当前剪贴板，**请先复制一段无敏感信息的文本**。你也可以随时清空历史。

MacClipboard 当前不会连接网络或上传数据。删除本地历史文件不会影响系统剪贴板。

自动粘贴需要辅助功能权限。MacClipboard 会记住打开面板前的应用，等该应用回到前台后发送一次 `⌘V`。它不会通过辅助功能接口读取或记录输入框正文。

## 项目结构

```text
Resources/                      应用配置和图标
Scripts/                        运行、自检和构建脚本
Sources/MacClipboardCore/       纯 Swift 核心规则
Sources/MacClipboard/           macOS 应用、服务和界面
Sources/MacClipboardSelfTests/  核心自检入口
Package.swift                   SwiftPM 配置
```

## 已知限制

- 支持纯文本和 PNG/TIFF 图片；不支持文件、富文本或 HTML。
- 如果原应用未能及时回到前台，或当前焦点不接受粘贴，自动粘贴可能失败。内容仍会保留在剪贴板中。
- 重新登录后不会自动启动，需要手动打开应用。
- 本地历史当前为明文 JSON 和 PNG 图片文件，请勿把历史数据提交或分享。
