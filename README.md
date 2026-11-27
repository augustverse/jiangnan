# 江南漫游 · 江浙沪 7 天 6 夜

一个 React + Vite 制作的中文互动旅行手册。它采用本地 `localStorage` 保存勾选状态、收藏、美食筛选、旅行笔记和可编辑门票预算；不依赖后端。依赖版本已经固定，便于 Cloudflare 构建稳定复现。

## 运行

```bash
npm install
npm run dev
```

生产构建：`npm run build`。

## Cloudflare Pages

在 Cloudflare Dashboard → Workers & Pages → Create application → Pages → Connect to Git 中选择本仓库。构建命令填写 `npm run build`，输出目录填写 `dist`。部署前请确认 Node.js 版本为 18 或更高。

如果使用 Workers Builds（要求 Deploy command / Preview command 的界面），本项目同样已配置：Build command 为 `npm run build`、Deploy command 为 `npm run deploy`、Preview command 为 `npm run preview:worker`。

## 主要功能

- 7 日折叠式行程、地图导航、完成标记
- 四城景点、美食筛选、酒店与交通资料
- 可编辑成人/儿童票价与人民币/马币换算
- 清单、旅行笔记与恢复默认资料
- 移动/桌面响应式布局与浏览器打印

