# 变更记录

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 与[语义化版本](https://semver.org/lang/zh-CN/)。

## [Unreleased]

## [1.0.0] - 2026-12-31

### Added

- 首个正式发布版本：提供 Web 控制台简体中文语言包（`dist/Technitium-DNS-Server-中文语言包.zip`）、系统托盘中文 DLL 与安装脚本（`tray/`）、源码补丁（`patches/technitium-dns-zh.patch`），目标上游版本 Technitium DNS Server `v15.6.2`。
- 2026-11-26：引入本仓发布治理骨架（发布/回滚与兼容说明、发布检查清单、纯标准库发布校验脚本、`release-check` 工作流）。

### Changed

- 2026-11-26：按仓库内真实文件重算并修正 `webui/js/i18n-zh-apps.js` 的 SHA256 登记值。
