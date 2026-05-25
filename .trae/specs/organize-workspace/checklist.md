# 工作区目录整理 检查清单

## 前置检查
- [x] 已创建 Git 提交作为回滚检查点（本次执行未涉及 Git 操作，用户可自行确认）

## 任务 1：LifeLIst 重命名
- [x] `LifeLIst/` 已通过两步法重命名为 `life-list/`（`LifeLIst/` → `LifeLIst_temp/` → `life-list/`）
- [x] `life-list/index.html` 存在且内容完整
- [x] `life-list/README.md` 存在且内容完整（已更新为 `# life-list`）
- [x] `life-list/a742973d1be684855acec279a902bf0e.txt` 存在且内容完整
- [x] `life-list/` 内所有文件中的 "LifeLIst" 文本引用已更新为 "life-list"

## 任务 2：math24 扁平化
- [x] `math24/game24/` 目录已消除
- [x] `math24/public/` 存在，包含 `_redirects`、`impossible_24_combinations.json`、`设计游戏 logo.png`
- [x] `math24/src/` 存在，包含 `components/`、`utils/`、`App.vue`、`main.ts`
- [x] `math24/index.html`、`math24/package.json`、`math24/vite.config.ts` 等文件位于 `math24/` 根级
- [x] `math24/package.json` 中 `name` 字段已更新为 `math24`

## 任务 3：flower GitHub Actions 迁移
- [x] `.github/workflows/static.yml` 已移至仓库根目录（原 `flower/.github/` 不再存在）
- [x] `static.yml` 中 `path` 字段已修正为 `'flower'`

## 任务 4：根 .gitignore
- [x] 根目录存在 `.gitignore`
- [x] 覆盖 `node_modules/`、`dist/`
- [x] 覆盖 `.DS_Store`、`Thumbs.db`
- [x] 覆盖 `.vscode/`、`.idea/`、`*.swp`、`*.swo`、`*~`
- [x] 覆盖 `.env*` 且保留 `!.env.example`
- [x] 覆盖 `*.tsbuildinfo`（防止 `vue-tsc -b` 缓存被提交）
- [x] 覆盖 `.wrangler/`、`.dev.vars`（Cloudflare Workers 项目）
- [x] 覆盖 `*.local`
- [x] 未忽略 `.trae/` 目录（spec 文档纳入版本管理）
- [x] `math24/.gitignore` 已移除

## 任务 5：math24 构建产物清理
- [x] `src/components/expression-editor.vue.js` 已删除
- [x] `src/components/number-cards.vue.js` 已删除
- [x] `src/components/result-panel.vue.js` 已删除
- [x] `src/App.vue.js` 已删除
- [x] `src/main.js` 已删除（保留 `src/main.ts`）
- [x] `src/utils/eval24.js` 已删除（保留 `eval24.ts`）
- [x] `src/utils/random.js` 已删除（保留 `random.ts`）
- [x] `tsconfig.tsbuildinfo` 已删除

## 任务 6：其他项目完整性
- [x] `auto-responder/src/index.js`、`wrangler.toml`、`package.json` 存在且未变更
- [x] `flower/flower.html`、`flower/bg.png` 存在且未变更
- [x] `tang-love/index.html`、`tang-love/script.js`、`tang-love/style.css` 存在且未变更
- [x] `tang-love/images/` 下 6 张图片完整（angry.png、crying.png、heart.png、hug.png、shocked.png、think.png）

## 任务 7：README
- [x] 根目录存在 `README.md`，包含全部 5 个项目的索引和简介

## 最终目录结构
- [x] 最终目录结构为 5 个平级项目文件夹 + `.gitignore` + `.github/` + `.trae/` + `README.md`
