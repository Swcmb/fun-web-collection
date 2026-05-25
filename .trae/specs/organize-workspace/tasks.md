# 工作区目录整理 任务列表

- [x] 任务 1：重命名 LifeLIst 文件夹
  - [x] 1.1 两步重命名：`LifeLIst/` → `LifeLIst_temp/` → `life-list/`（避免 Windows NTFS 大小写冲突）
  - [x] 1.2 验证内容完整性，确认 `index.html`、`README.md`、`a742973d1be684855acec279a902bf0e.txt` 均存在
  - [x] 1.3 检查 `life-list/` 内文件中是否存在硬编码的 "LifeLIst" 文本引用，如存在则更新为 "life-list"

- [x] 任务 2：扁平化 math24 目录结构
  - [x] 2.1 将 `math24/game24/` 下所有内容移动到 `math24/` 根目录
  - [x] 2.2 删除空的 `math24/game24/` 目录
  - [x] 2.3 更新 `math24/package.json` 中的 `"name": "game24"` 为 `"name": "math24"`
  - [x] 2.4 验证 `math24/` 下扁平化后的目录结构完整性，确认 `public/`、`src/`、`index.html`、`package.json` 等关键文件位于 `math24/` 根级

- [x] 任务 3：迁移 flower GitHub Actions 工作流到根目录
  - [x] 3.1 确认根目录下当前不存在 `.github/` 目录（本工作区根目录无此目录，仅作安全确认）
  - [x] 3.2 将 `flower/.github/` 移动到仓库根目录 `.github/`
  - [x] 3.3 修正 `.github/workflows/static.yml` 中的 `path` 字段为 `'flower'`

- [x] 任务 4：创建根目录 .gitignore
  - [x] 4.1 在根目录创建 `.gitignore`，包含以下规则：
    - `node_modules/`、`dist/`
    - `.DS_Store`、`Thumbs.db`
    - `.vscode/`、`.idea/`、`*.swp`、`*.swo`、`*~`
    - `.env*`（保留 `!.env.example`）
    - `*.tsbuildinfo`
    - `.wrangler/`、`.dev.vars`（Cloudflare Workers）
    - `*.local`
  - [x] 4.2 移除 `math24/.gitignore`（内容已合并至根级）

- [x] 任务 5：清理 math24 构建产物
  - [x] 5.1 删除 `src/components/expression-editor.vue.js`
  - [x] 5.2 删除 `src/components/number-cards.vue.js`
  - [x] 5.3 删除 `src/components/result-panel.vue.js`
  - [x] 5.4 删除 `src/App.vue.js`
  - [x] 5.5 删除 `src/main.js`
  - [x] 5.6 删除 `src/utils/eval24.js`
  - [x] 5.7 删除 `src/utils/random.js`
  - [x] 5.8 删除 `tsconfig.tsbuildinfo`

- [x] 任务 6：验证其他项目的完整性
  - [x] 6.1 验证 `auto-responder/src/index.js`、`wrangler.toml`、`package.json` 存在且未变更
  - [x] 6.2 验证 `flower/flower.html`、`flower/bg.png` 存在且未变更（`.github/` 已被迁移除外）
  - [x] 6.3 验证 `tang-love/index.html`、`tang-love/script.js`、`tang-love/style.css` 存在且未变更
  - [x] 6.4 验证 `tang-love/images/` 下 6 张图片（angry.png、crying.png、heart.png、hug.png、shocked.png、think.png）存在且未变更

- [x] 任务 7：创建根目录 README.md
  - [x] 7.1 在根目录创建 `README.md`，列出所有 5 个项目及其简介

# 任务依赖
- 任务 1 和任务 2 无实质依赖，可完全并行执行
- 任务 3 可与任务 1-2 并行
- 任务 4 可与任务 1-3 并行（`math24/.gitignore` 位于 `math24/` 根级，不受扁平化影响）
- 任务 5 依赖任务 2（扁平化后文件路径才能定位）
- 任务 6 依赖任务 1-3（确保重命名和迁移完成后验证其他项目）
- 任务 7 可与任务 1-6 并行
