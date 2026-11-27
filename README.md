# 江南漫游 · 江浙沪7天6夜旅行手册

一个以 React + Vite 构建的响应式中文旅行手册。包含完整七日行程、四城目的地、美食、酒店、交通、可编辑门票预算、清单和旅行记录；编辑资料保存在浏览器 `localStorage`。

## 运行

```bash
npm install
npm run dev
```

构建生产版本：`npm run build`。

## 部署 Cloudflare

Cloudflare Pages：连接 GitHub 仓库，构建命令填写 `npm run build`，输出目录填写 `dist`。

Cloudflare Workers：项目也已附带 `wrangler.jsonc`，登录 Cloudflare 后运行 `npm run deploy` 即可发布。
