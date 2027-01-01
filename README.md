# vue-practice-build

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

- Chromium-based browsers (Chrome, Edge, Brave, etc.):
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```

### Lint with [ESLint](https://eslint.org/)

```sh
npm run lint
```

## 使用技術與框架

- 前端框架：Vue 3
- 建置工具：Vite
- 路由管理：Vue Router
- CSS 框架：Bootstrap 5.3+

## API 來源

- 來源：六角課程電商 API（LiveJS API）
- Base URL：`https://livejs-api.hexschool.io`
- 商品列表驗證端點：`GET /api/livejs/v1/customer/{api_path}/products`（已於 2026-12-30 外部驗證 `status: true`）

## 環境變數設定

1. 複製專案根目錄的 `.env.example` 並重新命名為 `.env`
2. 填入以下變數（本機開發用，`.env` 已加入 `.gitignore` 不會推上 Git）：
   - `VITE_API_BASE_URL`：API 基礎網址
   - `VITE_API_PATH`：個人或團隊共用的 API path（請向專案負責人索取或自行註冊）

## 頁面路由表（6 條前台路由）

| 路由用途             | 路徑             | 檔案元件                | 里程碑 6 要做到            |
| :------------------- | :--------------- | :---------------------- | :------------------------- |
| 首頁                 | `/`              | `HomeView.vue`          | 連得到，顯示頁面標題       |
| 商品列表             | `/products`      | `ProductsView.vue`      | Day 11～12 串 API 列出名稱 |
| 商品詳情（動態路由） | `/products/:id`  | `ProductDetailView.vue` | Day 8 取出並顯示 `id`      |
| 購物車               | `/cart`          | `CartView.vue`          | 連得到，顯示頁面標題       |
| 結帳                 | `/checkout`      | `CheckoutView.vue`      | 連得到，顯示頁面標題       |
| 購買成功             | `/order-success` | `OrderSuccessView.vue`  | 連得到，顯示頁面標題       |
