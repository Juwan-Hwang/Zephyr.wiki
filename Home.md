# Zephyr

**一款现代化、轻量级、安全的 Mihomo GUI 客户端**

![主页 - 浅色模式](https://raw.githubusercontent.com/Juwan-Hwang/Zephyr/main/assets/screenshot-home.png)

<details>
<summary>📷 更多截图</summary>

| 设置页面 | 深色模式 |
|:---:|:---:|
| ![设置](https://raw.githubusercontent.com/Juwan-Hwang/Zephyr/main/assets/screenshot-settings.png) | ![深色模式](https://raw.githubusercontent.com/Juwan-Hwang/Zephyr/main/assets/screenshot-dark.png) |

</details>

## 简介

Zephyr 基于 [Tauri v2](https://tauri.app/) 和原生 Web 技术构建，专注于为 [Mihomo](https://github.com/MetaCubeX/mihomo)（Clash Meta）内核提供简洁、高效、安全的代理网络管理体验，同时保持极低的资源占用。

### 核心亮点

- **纯 Rust 后端** — 高性能、内存安全，零 GC 停顿
- **零前端框架** — 纯原生 JavaScript，无 React/Vue 依赖，极致轻量
- **玻璃拟态 UI** — 精致的毛玻璃效果、3D 悬浮交互、iOS 风格控件
- **多层安全纵深** — SSRF 防护、AES-256-GCM 加密存储、供应链安全校验、路径遍历防护
- **全平台支持** — Windows（NSIS + MSI）、macOS（Intel + Apple Silicon 通用二进制）、Linux（DEB + AppImage + RPM）

### 技术栈

| 层级 | 技术 |
|------|------|
| 后端框架 | Tauri v2 + Rust |
| 前端渲染 | 原生 JavaScript + Tailwind CSS v4 |
| 流量图表 | 原生 Canvas 2D（无第三方图表库） |
| 代理内核 | Mihomo (Clash Meta) |
| 加密方案 | AES-256-GCM + PBKDF2-HMAC-SHA256 |

## 快速导航

- [[Features|功能特性]] — 完整功能列表与实现细节
- [[Installation|安装指南]] — 下载与安装
- [[Build-from-Source|从源码构建]] — 开发环境搭建
- [[Configuration|配置说明]] — 设置项详解
- [[Security|安全架构]] — 安全设计与实现
- [[Architecture|系统架构]] — 模块设计与数据流
- [[Contributing|贡献指南]] — 参与开发
- [[FAQ|常见问题]] — 疑难解答
