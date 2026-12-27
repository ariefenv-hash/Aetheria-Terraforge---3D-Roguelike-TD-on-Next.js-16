# Aetheria: Terraforge · Vite 重构版

3D 地形重塑 Roguelike 塔防。原 Next.js 16 `output: export` 工程，现全量迁移到
**TypeScript + React 19 + Vite 8 + Tailwind CSS 4**，玩法、数值与 UI 源码逐字节保留。

## 迁移边界

- 删掉 App Router 外壳：`src/app/layout.tsx`（next/font、Metadata/Viewport）与
  `src/app/page.tsx`（next/dynamic ssr:false）→ `index.html` + `src/main.tsx`
  （`React.lazy` + `Suspense` 等价换掉动态导入，splash 逐字保留）。
- `next/font/google` 的 45 条 `@font-face` 与 18 个自托管 woff2 从原 gh-pages 产物
  逐值搬到 `src/styles/`，Vite 本地打包，**零外链、离线可用、子路径兼容**。
- 构建链：`next.config.ts`（output:export / basePath / assetPrefix）→ `vite.config.ts`
  的 `base: './'`；`@tailwindcss/vite` 接管 v4 `@theme inline`，删掉 v3 风格
  `tailwind.config.ts` 与 `postcss.config.mjs`。
- `tsconfig.json` 去掉 `next` 插件、`next-env.d.ts`、`.next/types`，改 `vite/client`。

## 排除的模板文件

`.env`、`bun.lock`、`next.config.ts`、`postcss.config.mjs`、`tailwind.config.ts`、
`eslint.config.mjs`（eslint-config-next）、`vercel.json`、`Caddyfile`、`.zscripts/`、
`prisma/`、`db/custom.db`、`src/lib/db.ts`、`mini-services/`、`examples/`、
`scripts/fix-imports.py`，以及 37 个**零引用**的 shadcn/ui 模板组件。
`package.json` 从 73 个依赖收敛到实际引用的 16 个运行时包 + 10 个构建包，
React 19 / three 0.186 / Tailwind 4 / TS 5 版本一个没降。

`download/`（历史截图与部署说明）、`upload/`（最初上传的原始包与提取副本）、`worklog.md`、
`components.json` 按历史资料保留，不参与构建。

## 运行

```bash
npm install
npm run dev        # http://localhost:3000
npm run lint       # tsc --noEmit
npm run build      # → dist/
```

CI 在 push main 时构建并把 `dist/` 推到 `gh-pages`（legacy Pages 源不变）。
站点：https://ariefenv-hash.github.io/Aetheria-Terraforge---3D-Roguelike-TD-on-Next.js-16/
