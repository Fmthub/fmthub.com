# 🖼️ FMThub - 专业级网页工具合集与图片格式转换器

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue.svg)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-14.0-black.svg)](https://nextjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.0-38B2AC.svg)](https://tailwindcss.com/)

[English](./README.md) | [简体中文](./README-ZH.md) | [繁體中文](./README-ZH-HK.md)

**一款专业、隐私优先、高性能的网页工具合集，涵盖图片转换、图片编辑等多种功能，完全在您的浏览器本地运行。**

[在线体验](https://www.fmthub.com)

</div>

## ✨ 核心特性

- **🔒 隐私优先**：所有数据处理均在您的浏览器本地运行。文件绝不会被上传至任何服务器，确保数据100%安全。
- **⚡ 极致速度**：基于 WebAssembly (WASM) 技术，为您提供媲美原生应用的处理性能。
- **🗂️ 全面的图片格式转换**：
  - 支持 JPG、PNG、WebP、HEIC、Base64 以及 SVG 等格式之间的无损转换。
  - **SVG 转换器**：支持位图转矢量图，或支持带透明度的图像直接嵌入。
  - **PDF 转换器**：批量将各种格式的图片转换为 PDF，支持自定义页面大小（A4, A3, Letter等）、方向、页边距以及添加自定义水印。
- **🛠️ 专业级实用工具**：
  - **AI 图像增强**：提供 GPU 加速的画质增强功能（支持1-4倍放大），显著提升图像清晰度。
  - **在线图片编辑器**：内置功能强大的在线图片编辑套件，轻松实现专业级操作。
  - **Markdown 编辑器**：全功能的 Markdown 编辑器，支持代码高亮、类 GitHub 渲染风格以及原生高精度的 PDF 导出。
  - **JSON 修复与格式化**：实时校验、格式化及深度修复有缺陷的 JSON 数据。
- **📱 PWA 离线支持**：可像原生应用一样安装，支持离线或弱网环境下缓存运行。
- **🌍 国际化支持**：内置多语言支持（目前提供英文、简体中文及繁体中文）。
- **🌓 深色模式**：现代化、响应式 UI 设计，自动适配系统黑夜/白天模式。
- **🆓 完全免费**：无需注册、无水印、无任何隐藏费用。

## 🚀 技术栈

- **前端框架**: Next.js (Pages Router)
- **开发语言**: TypeScript
- **样式框架**: Tailwind CSS
- **核心技术**: 借助 WebAssembly (WASM) 提供高性能的本地运算处理，支持 WebWorkers 提升纯前端执行效率，利用 PWA 机制实现离线稳定运行。
