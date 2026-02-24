# 🖼️ FMThub - 專業級網頁工具合集與圖片格式轉換器

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue.svg)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-14.0-black.svg)](https://nextjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.0-38B2AC.svg)](https://tailwindcss.com/)

[English](./README.md) | [简体中文](./README-ZH.md) | [繁體中文](./README-ZH-HK.md)

**一款專業、隱私優先、高性能的網頁工具合集，涵蓋圖片轉換、圖片編輯等多種功能，完全在您的瀏覽器本地運行。**

[線上體驗](https://www.fmthub.com)

</div>

## ✨ 核心特性

- **🔒 隱私優先**：所有資料處理均在您的瀏覽器本地運行。檔案絕不會被上傳至任何伺服器，確保資料 100% 安全。
- **⚡ 極致速度**：基於 WebAssembly (WASM) 技術，為您提供媲美原生應用的處理性能。
- **🗂️ 全面的圖片格式轉換**：
  - 支援 JPG、PNG、WebP、HEIC、Base64 以及 SVG 等格式之間的無損轉換。
  - **SVG 轉換器**：支援點陣圖轉向量圖，或支援帶透明度的圖像直接嵌入。
  - **PDF 轉換器**：批量將各種格式的圖片轉換為 PDF，支援自訂頁面大小（A4, A3, Letter 等）、方向、頁邊距以及添加自訂浮水印。
- **🛠️ 專業級實用工具**：
  - **AI 圖像增強**：提供 GPU 加速的畫質增強功能（支援 1-4 倍放大），顯著提升圖像清晰度。
  - **線上圖片編輯器**：內置功能強大的線上圖片編輯套件，輕鬆實現專業級操作。
  - **Markdown 編輯器**：全功能的 Markdown 編輯器，支援程式碼高亮、類 GitHub 渲染風格以及原生高精度的 PDF 匯出。
  - **JSON 修復與格式化**：即時校驗、格式化及深度修復有缺陷的 JSON 資料。
- **📱 PWA 離線支援**：可像原生應用一樣安裝，支援離線或弱網環境下快取運行。
- **🌍 國際化支援**：內置多語言支援（目前提供英文、簡體中文及繁體中文）。
- **🌓 深色模式**：現代化、響應式 UI 設計，自動適配系統黑夜/白天模式。
- **🆓 完全免費**：無需註冊、無浮水印、無任何隱藏費用。

## 🚀 技術棧

- **前端框架**: Next.js (Pages Router)
- **開發語言**: TypeScript
- **樣式框架**: Tailwind CSS
- **核心技術**: 藉助 WebAssembly (WASM) 提供高性能的本地運算處理，支援 WebWorkers 提升純前端執行效率，利用 PWA 機制實現離線穩定運行。
