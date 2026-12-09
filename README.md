<div align="center">

<img src="assets/app-icon.png" alt="Haunt" width="96" />

# Haunt

**A home for your remote sessions.**

面向 Apple Silicon 的原生 macOS 多主机 SSH 终端客户端<br/>
内嵌 `libghostty` Metal 终端 · 全局下拉终端 · 凭据库 · 双栏 SFTP · 端口转发 · 加密备份

[![Latest Release](https://img.shields.io/github/v/release/chasonyu/haunt-releases?style=flat-square&label=Latest&color=0ea5e9)](https://github.com/chasonyu/haunt-releases/releases/latest)
![Platform](https://img.shields.io/badge/macOS-15%2B%20%28Apple%20Silicon%29-1f2937?style=flat-square&logo=apple&logoColor=white)
![Stack](https://img.shields.io/badge/Built%20with-Swift%206%20%C2%B7%20libghostty%20%C2%B7%20libssh2-4f46e5?style=flat-square)
![Updates](https://img.shields.io/badge/Updates-Sparkle%202%20%28Ed25519%29-10b981?style=flat-square)

[核心特性](#核心特性) · [界面预览](#界面预览) · [系统要求](#系统要求) · [下载与安装](#下载与安装) · [应用内更新与安全](#应用内更新与安全) · [常见问题](#常见问题)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hosts-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/hosts-light.png" />
    <img src="assets/hosts-dark.png" alt="Haunt 主机与分组工作区" width="100%" />
  </picture>
</p>

## 简介

Haunt 是一款基于 **Swift 6、SwiftUI / AppKit、内嵌 `libghostty` 与非阻塞 `libssh2`** 构建的原生 macOS 终端与 SSH 客户端。不依赖 Electron 或 WebView，专注于低闲置资源占用、休眠/切网后的可靠重连，以及干净可控的远程会话体验。

> [!NOTE]
> 本仓库（`chasonyu/haunt-releases`）为 Haunt 的公开分发仓库，仅用于发布签名 DMG 安装包、`SHA256SUMS` 校验清单、Ed25519 签名的 `appcast.xml` 与版本发布说明，不包含应用源码。

---

## 核心特性

| 模块 | 核心能力 | 亮点 |
| --- | --- | --- |
| **终端引擎** | 远程 SSH 标签页 + 本地终端标签页 | 内嵌 `libghostty` Metal GPU 渲染，支持 Ghostty 主题/透明度/毛玻璃配置与终端内实时搜索 |
| **全局下拉终端** | Guake 风格无边框悬浮面板 | 自定义全局快捷键（默认 `⌘P`）、独立多标签本地 Shell、多屏/刘海/自动隐藏菜单栏适配、开机自启直呼 |
| **韧性 SSH 传输** | 非阻塞事件驱动 `libssh2` + OpenSSL 3 | 休眠/唤醒/切网后自动关闭输入闸门并复位终端模式干净重连；独立主机指纹钉扎 |
| **主机与凭据库** | 主机、分组、收藏、批量多选与搜索直连 | 可复用身份（密码/密钥）、应用内生成或导入 ED25519 / ECDSA / RSA 私钥，敏感凭据存于 macOS Keychain |
| **高级 SSH** | 跳板机串联与 SSH Agent 转发 | 支持按主机隔离的 SSH Agent 转发（仅暴露该主机授权密钥），内置脱敏连接诊断导出 |
| **双栏 SFTP** | 本地 ↔ 远程、远程 ↔ 远程文件管理 | 有界内存流式传输、原子替换写入、取消传输自动清理残留 |
| **端口转发** | Local / Remote / SOCKS5 动态转发 | 统一规则卡片管理、一键启停与连接状态监控 |
| **备份与原生体验** | 口令加密备份与选择性恢复 | 中英双语界面、深色/浅色/跟随系统外观、可选开机登录项、支持自定义快捷键 |

- **原生轻量与 Ghostty 渲染一致**：主窗口终端与全局下拉终端均由 `libghostty` Metal 驱动，原生兼容 Ghostty 配色、字体、透明背景与毛玻璃配置，无 WebView 内存膨胀。
- **随时呼出的全局下拉终端**：在任意工作区按下全局快捷键（默认 `⌘P`）即可从屏幕顶部唤出，支持独立配置列宽、高度比例、外观与焦点离开自动隐藏；开启“开机自启”后即使尚未点击主窗口也可直接呼出。
- **为真实网络波动设计的重连机制**：休眠、切 Wi-Fi 或网络闪断时，主动锁住输入防止误敲命令，重连后自动复位远程终端模式（如鼠标上报、括号粘贴、备用屏状态），避免终端花屏错乱。
- **凭据安全与最小暴露**：密码、私钥与口令统一托管在 macOS Keychain；Agent 转发通过独立 `haunt-agent-helper` 按主机最小权限隔离，不把本机全部 SSH 密钥暴露给远端。
- **一键加密迁移**：支持使用自定义口令将主机、分组、身份、密钥和端口转发规则导出为加密备份，换机或重装时可按需选择性恢复。

---

## 界面预览

### 内嵌 Ghostty 终端与实时搜索

支持多标签远程 SSH 与本地会话、Metal 加速渲染，以及带匹配计数和大小写切换的终端内防抖搜索。

<p align="center">
  <img src="assets/terminal.png" alt="Haunt 内嵌 libghostty 终端与实时搜索" width="100%" />
</p>

### 全局下拉终端（Guake 模式）

随时呼出、离开焦点自动隐藏的悬浮终端面板，支持独立多标签本地 Shell，自动适配多显示器、刘海屏和自动隐藏菜单栏。

<p align="center">
  <img src="assets/dropdown.png" alt="Haunt 全局下拉终端" width="90%" />
</p>

### 凭据库与端口转发

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/keychain.png" alt="Haunt 凭据库" width="100%" /><br/>
      <sub><b>凭据库</b>：统一管理可复用身份与 ED25519 / ECDSA / RSA 密钥</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/forwarding.png" alt="Haunt 端口转发" width="100%" /><br/>
      <sub><b>端口转发</b>：可视化管理 Local / Remote / SOCKS5 动态转发</sub>
    </td>
  </tr>
</table>

<details>
<summary>展开查看深色 / 浅色双外观对比</summary>
<br/>
<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/hosts-dark.png" alt="Haunt 深色外观" width="100%" /><br/>
      <sub>深色外观</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/hosts-light.png" alt="Haunt 浅色外观" width="100%" /><br/>
      <sub>浅色外观</sub>
    </td>
  </tr>
</table>
</details>

---

## 系统要求

- **芯片架构**：Apple Silicon（`arm64`），不支持 Intel Mac。
- **操作系统**：推荐 **macOS 15 或更新版本**（应用声明最低目标为 macOS 14.0，但部分内嵌原生静态依赖当前以 macOS 15.0 基线编译，macOS 14 尚未完成全量实测）。

---

## 下载与安装

1. 前往 [Releases 最新版本](https://github.com/chasonyu/haunt-releases/releases/latest) 下载对应版本的 `Haunt-<版本>-arm64.dmg`（以及可选的 `SHA256SUMS`）。
2. 如需核验文件完整性，在下载目录执行：

   ```sh
   shasum -a 256 -c SHA256SUMS
   ```

   > 校验和用于验证文件传输完整性，不代表 Apple 公证或发布者身份认证。

3. 打开 DMG，将 `Haunt.app` 拖入 **应用程序（`/Applications`）** 完成安装。
   - 覆盖升级旧版前，建议先结束活动会话、SFTP 传输和端口转发并正常退出 Haunt。

> [!IMPORTANT]
> **首次启动 Gatekeeper 提示说明**
>
> 当前免费发布包使用**固定自签证书**签名，未经 Apple Developer ID 签名或公证，首次打开时 macOS 可能会拦截启动。
> 请先确认安装包下载自本仓库且通过 `SHA256SUMS` 校验，再前往 **「系统设置 → 隐私与安全性」** 点击 **「仍要打开」** 即可。**无需**全局关闭系统 Gatekeeper。

---

## 应用内更新与安全

- **手动触发，节奏可控**：在菜单栏 **「Haunt → 检查更新…」** 或 **「设置 → 关于」** 中手动触发检查、下载、签名校验、安装与重启，无需登录 GitHub 或跳转网页。默认不会在后台静默下载或强制重启；退出安装前如存在活动终端、SFTP 传输或端口转发会先弹窗确认。
- **固定代码签名证书**：发布包使用固定自签 RSA 证书与 Hardened Runtime 签名，版本升级后可保持稳定的应用身份，避免每次更新重新触发 Keychain 凭据授权或丢失开机登录项状态。
- **Sparkle 2 Ed25519 双重验签**：应用内更新器（Sparkle 2.9.6）在安装前会对 [`appcast.xml`](https://github.com/chasonyu/haunt-releases/releases/latest/download/appcast.xml) 及安装包执行 Ed25519 签名校验（独立于 Apple 公证，无需用户手动配置公钥）。

> [!TIP]
> **旧版本升级注意**：`v0.3.6` 起更换了 Sparkle 更新签名密钥。
> - **`v0.3.5` 及更早版本**：需手动下载一次 `v0.3.6`（或更新版本）DMG 替换安装。
> - **`v0.3.6` 及之后版本**：可直接在应用内完成后续版本的一键检查、验签与更新。

---

## 常见问题

<details>
<summary>首次打开提示“无法验证开发者”或被 macOS 阻止怎么办？</summary>

Haunt 为免费分发的个人项目，目前使用固定自签证书而非付费 Apple Developer ID 公证。请核对安装包来自 `chasonyu/haunt-releases` 并通过 `shasum -a 256 -c SHA256SUMS` 校验后，在 **「系统设置 → 隐私与安全性」** 底部点击 **「仍要打开」** 放行本次安装，无需关闭全局 Gatekeeper。

</details>

<details>
<summary>为什么 v0.3.5 及更早版本在应用内检查更新无法直接升级到 v0.3.6？</summary>

从 `v0.3.6` 开始，发布流水线迁移并启用了新的 Sparkle Ed25519 更新签名密钥，旧版本内置的是历史公钥，因此无法直接验签新版安装包。只需从 [Releases](https://github.com/chasonyu/haunt-releases/releases/latest) 手动下载并替换安装一次 `v0.3.6+`，之后即可恢复应用内自动验签升级；由于代码签名证书保持不变，替换安装不会影响已有的 Keychain 凭据授权和配置数据。

</details>

<details>
<summary>为什么应用保留了 disable-library-validation 权限？是否安全？</summary>

在未使用 Apple Developer ID 签名的前提下，为了使开启 Hardened Runtime 的主程序能加载随应用捆绑的 `Sparkle.framework`，Haunt 仅对自身进程放宽动态库验证（`com.apple.security.cs.disable-library-validation`）。Hardened Runtime 本身保持启用，且不会修改任何系统级 Gatekeeper 或 SIP 设置。

</details>

<details>
<summary>使用平铺窗口管理器（如 yabai 开启 mouse_follows_focus）时，下拉终端位置异常？</summary>

全局下拉终端默认在鼠标指针所在显示器呼出。若系统同时启用了自动移动鼠标焦点的窗口管理器（如 `yabai` 的 `mouse_follows_focus`），窗口切换时指针可能被瞬间挪到另一块屏幕，导致下拉面板跟随新指针屏幕。可按需关闭 `mouse_follows_focus` 或对 Haunt 面板添加管理排除规则。

</details>

<details>
<summary>为什么 Release 页面底部的 Source code 压缩包里没有应用源码？</summary>

GitHub 会为每个 Release Tag 自动打包仓库当前分支的文件作为 `Source code (zip/tar.gz)`。由于本仓库仅承载发布文档与安装包元数据，该压缩包内只有 README 与预览图；安装请下载同版本的 `Haunt-<版本>-arm64.dmg`。

</details>

---

## 致谢与开源许可

Haunt 基于以下优秀开源组件构建（每个版本的 DMG 内均附完整第三方许可文本与 SPDX SBOM 清单）：

| 组件 | 版本 | 开源许可 |
| --- | --- | --- |
| [Ghostty (`libghostty`)](https://ghostty.org/) | `1.3.0` | Mozilla Public License 2.0 |
| [libssh2](https://libssh2.org/) | `1.11.1`（含安全补丁集） | Revised BSD License |
| [OpenSSL](https://www.openssl.org/) | `3.5.7` | Apache License 2.0 |
| [Sparkle](https://sparkle-project.org/) | `2.9.6` | Sparkle License (BSD-style) |
