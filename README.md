# SnapCard

一款轻量级 macOS 桌面悬浮截图卡片工具，支持将截图与文本生成桌面悬浮卡片，并与 Apple 备忘录同步。

> **适用范围说明**：当前打包版本为 **Apple Silicon（M 系列芯片、arm64）、macOS 14.0+ 专用**，暂不支持 Intel 芯片 Mac 或 macOS 14.0 以下系统。

## 系统要求

- **芯片架构**：Apple Silicon（M 系列芯片，arm64）
- **操作系统**：macOS 14.0（Sonoma）或更高版本

## 安装方法

1. 从仓库的 [`dist/SnapCard-1.3.7.dmg`](./dist/SnapCard-1.3.7.dmg)（或 Releases 页面）下载安装包。
2. 双击打开 `SnapCard-1.3.7.dmg`，将 `SnapCard.app` 拖入右侧的 `Applications`（应用程序）文件夹。
3. 首次打开如遇“无法验证开发者”提示，可在「系统设置 -> 隐私与安全性」中点击**仍要打开**，或在终端执行：

```bash
xattr -cr /Applications/SnapCard.app
```

## 权限说明

- **屏幕录制权限**：用于截取屏幕内容生成悬浮卡片。
- **自动化 / Apple 备忘录权限**：用于实现卡片文本与 Apple 备忘录的同步。

## 更新记录

### v1.3.7
- 更名为 **SnapCard**（Bundle ID: `com.snapcard.app`）。
- 启用常规前台应用模式（`LSUIElement = false`），运行时可在 Dock 栏正常显示应用图标与运行状态指示点。
