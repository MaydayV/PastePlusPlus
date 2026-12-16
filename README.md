<div align="center">
  <h1>Paste++ 已更名并迁移至 <a href="https://github.com/MaydayV/KeyLeap">KeyLeap</a></h1>
  <p>
    <strong>Paste++ has been renamed and moved to a new standalone repository: <a href="https://github.com/MaydayV/KeyLeap">MaydayV/KeyLeap</a></strong>
  </p>
  <p>
    <a href="#简体中文">简体中文</a> | <a href="#english">English</a>
  </p>
  <p>
    <a href="https://github.com/MaydayV/KeyLeap"><img src="https://img.shields.io/badge/New%20Repo-MaydayV%2FKeyLeap-007AFF?style=for-the-badge&logo=github" alt="New Repository KeyLeap" /></a>
    <a href="https://github.com/MaydayV/KeyLeap/releases/latest"><img src="https://img.shields.io/badge/Download-KeyLeap%20Latest-111827?style=for-the-badge&logo=apple" alt="Download KeyLeap" /></a>
  </p>
</div>

---

## 简体中文

### 项目迁移说明

**Paste++** 已正式升级并更名为全新独立项目 **[KeyLeap](https://github.com/MaydayV/KeyLeap)**（全新品牌、Apple 原生 3D 键帽图标、全新 Bundle ID `com.maydayv.keyleap`、边缘贴片 8-bit 像素待办岛、原生液态玻璃界面与全套持续更新功能）。

- **新仓库地址**：https://github.com/MaydayV/KeyLeap
- **最新版本下载**：https://github.com/MaydayV/KeyLeap/releases/latest
- 本仓库已停止维护并清空历史源码，仅保留最后一个历史发行版（`v1.5.1`）供归档查看。后续所有功能迭代、问题修复与自动更新均在新仓库 **[MaydayV/KeyLeap](https://github.com/MaydayV/KeyLeap)** 进行。

---

### 如何干净完整卸载 Paste++（macOS）

在安装 **[KeyLeap](https://github.com/MaydayV/KeyLeap/releases/latest)** 前，如需将本机旧版 **Paste++** 彻底清理干净（包含程序本体、本地数据库、缓存、偏好设置、钥匙串密钥与系统隐私权限记录），请在 macOS **终端（Terminal）** 中执行以下命令。

> [!NOTE]
> 以下一键命令**不会**删除你保存在 `~/Movies/Paste++` 中的录屏文件，也**不会**影响新安装的 `KeyLeap` 数据。

#### 方式一：一键完整卸载（推荐）

复制整段粘贴到终端运行即可：

```bash
# 1. 退出正在运行的 Paste++
osascript -e 'tell application id "com.maydayv.pasteplusplus" to quit' 2>/dev/null || true
pkill -f '^/Applications/Paste\+\+\.app/Contents/MacOS/' 2>/dev/null || true

# 2. 删除应用程序本体
rm -rf "/Applications/Paste++.app"

# 3. 清除偏好设置缓存并删除本地数据、缓存与运行状态
defaults delete com.maydayv.pasteplusplus 2>/dev/null || true
rm -rf \
  "$HOME/Library/Application Support/Paste++" \
  "$HOME/Library/Preferences/com.maydayv.pasteplusplus.plist" \
  "$HOME/Library/Caches/com.maydayv.pasteplusplus" \
  "$HOME/Library/HTTPStorages/com.maydayv.pasteplusplus" \
  "$HOME/Library/HTTPStorages/com.maydayv.pasteplusplus.binarycookies" \
  "$HOME/Library/Saved Application State/com.maydayv.pasteplusplus.savedState" \
  "$HOME/Library/WebKit/com.maydayv.pasteplusplus"

# 4. 删除钥匙串中保存的自定义 AI 翻译 API Key（如曾配置）
security delete-generic-password -s "com.maydayv.pasteplusplus" -a "translation.customAPIKey" 2>/dev/null || true

# 5. 重置 macOS 隐私与安全性中的权限记录（辅助功能、屏幕录制、麦克风）
tccutil reset Accessibility com.maydayv.pasteplusplus 2>/dev/null || true
tccutil reset ScreenCapture com.maydayv.pasteplusplus 2>/dev/null || true
tccutil reset Microphone com.maydayv.pasteplusplus 2>/dev/null || true
```

#### 方式二：分步说明与可选清理

| 清理项 | 对应位置 / 命令 | 说明 |
| --- | --- | --- |
| 应用程序 | `/Applications/Paste++.app` | 程序本体 |
| 本地数据库与图片 | `~/Library/Application Support/Paste++` | SQLite 剪贴板历史、图片、缩略图、贴图、二维码与日志 |
| 偏好设置 | `defaults delete com.maydayv.pasteplusplus` + `~/Library/Preferences/com.maydayv.pasteplusplus.plist` | 先刷新 `cfprefsd` 内存缓存再删 plist，防止系统自动回写 |
| 缓存与更新数据 | `~/Library/Caches/com.maydayv.pasteplusplus`、`~/Library/HTTPStorages/com.maydayv.pasteplusplus*` | Sparkle 更新缓存与网络缓存 |
| 钥匙串密钥 | `security delete-generic-password -s "com.maydayv.pasteplusplus" -a "translation.customAPIKey"` | 仅删除 Paste++ 保存的自定义翻译 API Key |
| 系统权限记录 | `tccutil reset Accessibility/ScreenCapture/Microphone com.maydayv.pasteplusplus` | 清理「系统设置 › 隐私与安全性」中的残留授权条目 |

- **可选：删除默认录屏输出目录**（仅在确认不需要保留旧录屏视频时执行）：
  ```bash
  rm -rf "$HOME/Movies/Paste++"
  ```
- **可选：检查开机自启动项**：删除 `/Applications/Paste++.app` 后 macOS 通常会自动移除登录项；如仍在列表中，可前往 **系统设置 → 通用 → 登录项与扩展** 手动移除。

完成后，即可前往 **[KeyLeap Releases](https://github.com/MaydayV/KeyLeap/releases/latest)** 下载并安装新版 **KeyLeap**。

---

## English

### Repository Moved

**Paste++** has evolved into a standalone native macOS productivity suite under a new name and repository: **[KeyLeap](https://github.com/MaydayV/KeyLeap)** (`com.maydayv.keyleap`).

- **New Repository**: https://github.com/MaydayV/KeyLeap
- **Download Latest KeyLeap**: https://github.com/MaydayV/KeyLeap/releases/latest
- This repository is no longer maintained. Source history has been cleared, and only the final historical release (`v1.5.1`) is kept for archival reference.

---

### Clean & Complete Uninstall of Paste++ (macOS)

Before switching to **[KeyLeap](https://github.com/MaydayV/KeyLeap/releases/latest)**, run the following commands in **Terminal** to completely remove **Paste++** (application bundle, local SQLite data, caches, preferences, Keychain entry, and macOS privacy permissions).

> [!NOTE]
> The command block below does **not** delete recordings saved in `~/Movies/Paste++` and does **not** touch `KeyLeap`.

#### One-Step Clean Uninstall (Recommended)

```bash
# 1. Quit Paste++ if running
osascript -e 'tell application id "com.maydayv.pasteplusplus" to quit' 2>/dev/null || true
pkill -f '^/Applications/Paste\+\+\.app/Contents/MacOS/' 2>/dev/null || true

# 2. Remove the application bundle
rm -rf "/Applications/Paste++.app"

# 3. Flush cfprefsd preferences and delete local data, caches & state
defaults delete com.maydayv.pasteplusplus 2>/dev/null || true
rm -rf \
  "$HOME/Library/Application Support/Paste++" \
  "$HOME/Library/Preferences/com.maydayv.pasteplusplus.plist" \
  "$HOME/Library/Caches/com.maydayv.pasteplusplus" \
  "$HOME/Library/HTTPStorages/com.maydayv.pasteplusplus" \
  "$HOME/Library/HTTPStorages/com.maydayv.pasteplusplus.binarycookies" \
  "$HOME/Library/Saved Application State/com.maydayv.pasteplusplus.savedState" \
  "$HOME/Library/WebKit/com.maydayv.pasteplusplus"

# 4. Remove saved custom AI translation API key from macOS Keychain (if any)
security delete-generic-password -s "com.maydayv.pasteplusplus" -a "translation.customAPIKey" 2>/dev/null || true

# 5. Reset macOS TCC privacy permissions (Accessibility, Screen Recording, Microphone)
tccutil reset Accessibility com.maydayv.pasteplusplus 2>/dev/null || true
tccutil reset ScreenCapture com.maydayv.pasteplusplus 2>/dev/null || true
tccutil reset Microphone com.maydayv.pasteplusplus 2>/dev/null || true
```

#### Optional Cleanup

- **Remove saved screen recordings** (only if you do not want to keep them):
  ```bash
  rm -rf "$HOME/Movies/Paste++"
  ```
- **Verify Login Items**: macOS typically clears Launch at Login once `/Applications/Paste++.app` is removed; if an entry remains, remove it in **System Settings → General → Login Items & Extensions**.

Then install the latest Universal build from **[KeyLeap Releases](https://github.com/MaydayV/KeyLeap/releases/latest)**.
