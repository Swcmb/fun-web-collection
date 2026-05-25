# 工作区目录整理 规范

## Why
当前工作区 `e:\Files\Desktop\a` 包含 5 个独立项目，存在命名不一致、目录嵌套冗余、构建产物残留、GitHub Actions 工作流路径错误等问题，需要规范化整理以提升项目的可维护性和可读性。

## What Changes
- 重命名 `LifeLIst/` → `life-list/`，统一命名风格
- 扁平化 `math24/game24/` 目录结构，消除不必要的一层嵌套
- 清理 `math24` 项目中的构建产物与重复文件（`.vue.js` 生成文件、`.js` 重复文件、`tsconfig.tsbuildinfo` 等）
- 迁移 `flower/.github/workflows/static.yml` 至仓库根目录并修正部署路径
- 在根目录创建统一的 `.gitignore` 文件
- 在根目录创建 `README.md` 作为项目索引入口
- **BREAKING**: `LifeLIst/` 文件夹路径变更
- **BREAKING**: `math24/game24/` 目录结构变更

## Impact
- Affected specs: 无（首次整理）
- Affected code: `LifeLIst/`, `math24/`, `flower/.github/`, 根目录

## ADDED Requirements

### Requirement: 统一命名规范
所有项目文件夹名称 SHALL 使用小写字母和连字符（kebab-case）命名。

#### Scenario: 重命名 LifeLIst（两步法，解决 Windows 大小写问题）
- **WHEN** 执行整理操作
- **THEN** 先将 `LifeLIst/` 重命名为 `LifeLIst_temp/`
- **AND** 再将 `LifeLIst_temp/` 重命名为 `life-list/`
- **AND** 检查 `life-list/` 内文件中是否包含硬编码的旧路径名 "LifeLIst"，如有则更新为 "life-list"

#### Scenario: 其他文件夹已符合规范
- **WHEN** 检查其他文件夹命名
- **THEN** `auto-responder/`、`flower/`、`math24/`、`tang-love/` 保持不变

### Requirement: 消除 math24 目录嵌套
`math24` 项目的实际内容在 `math24/game24/` 中，SHALL 将 `game24/` 内的所有内容上移一级到 `math24/` 根目录。

#### Scenario: 内容上移
- **WHEN** 执行扁平化操作
- **THEN** `math24/game24/` 下的所有文件和子目录移动到 `math24/` 下
- **AND** 删除空的 `game24/` 目录

#### Scenario: 路径引用更新
- **WHEN** 扁平化完成后
- **THEN** `math24/package.json` 中的 `name` 字段更新为 `math24`

### Requirement: 清理构建产物
`math24` 项目中 SHALL 删除由 TypeScript/Vue 编译产生的冗余文件。此为一次性清理操作，后续 `npm run build` 重新生成的文件由 `.gitignore` 规则管理（`.gitignore` 中已覆盖 `*.tsbuildinfo`）。

#### Scenario: 删除重复 JS 文件
- **WHEN** 执行清理操作
- **THEN** 删除 `src/components/expression-editor.vue.js`
- **AND** 删除 `src/components/number-cards.vue.js`
- **AND** 删除 `src/components/result-panel.vue.js`
- **AND** 删除 `src/App.vue.js`
- **AND** 删除 `src/main.js`
- **AND** 删除 `src/utils/eval24.js`
- **AND** 删除 `src/utils/random.js`

#### Scenario: 删除构建缓存
- **WHEN** 执行清理操作
- **THEN** 删除 `tsconfig.tsbuildinfo`

### Requirement: 迁移 flower GitHub Actions 工作流
`flower/.github/workflows/static.yml` 当前位于子目录内，GitHub 无法识别。SHALL 将其迁移至仓库根目录并修正部署路径。

#### Scenario: 迁移工作流
- **WHEN** 执行迁移操作
- **THEN** 将 `flower/.github/` 整体移动到仓库根目录 `.github/`
- **AND** 修正 `static.yml` 中的 `path` 字段为 `'flower'`（仅部署 flower 子目录内容）
- **AND** 原 `flower/.github/` 目录不再存在

### Requirement: 统一 .gitignore
根目录 SHALL 包含一个 `.gitignore` 文件，覆盖所有子项目的常见忽略规则。

#### Scenario: 创建根 .gitignore
- **WHEN** 执行整理操作
- **THEN** 在根目录创建 `.gitignore` 文件
- **AND** 内容覆盖：`node_modules/`、`dist/`、`.DS_Store`、`Thumbs.db`、`.vscode/`、`.idea/`、`*.swp`、`*.swo`、`*~`、`.env*`（排除 `.env.example`）、`*.tsbuildinfo`、`.wrangler/`、`.dev.vars`、`*.local`
- **AND** 原有 `math24/.gitignore`（位于 `math24/` 根级，与 `game24/` 并列）被移除，其内容已合并至根级 `.gitignore`
- **AND** `.trae/` 目录不被忽略（spec 文档纳入版本管理）

### Requirement: 其他项目完整性验证
整理操作 SHALL 不破坏未直接参与变更的项目文件，需在操作完成后验证其完整性。

#### Scenario: 验证 auto-responder、flower、tang-love 完整性
- **WHEN** 所有变更操作完成后
- **THEN** 验证 `auto-responder/` 下 `src/index.js`、`wrangler.toml`、`package.json` 存在且未变更
- **AND** 验证 `flower/` 下 `flower.html`、`bg.png` 存在且未变更（`.github/` 已被迁移除外）
- **AND** 验证 `tang-love/` 下 `index.html`、`script.js`、`style.css` 存在且未变更
- **AND** 验证 `tang-love/images/` 下 6 张图片完整

### Requirement: 项目索引 README
根目录 SHALL 包含一个 `README.md` 文件，列出所有子项目及其简要说明。

#### Scenario: 创建 README
- **WHEN** 执行整理操作
- **THEN** 在根目录创建 `README.md`
- **AND** 包含所有 5 个项目的名称、简介和技术栈信息

## 注意事项
- **回滚策略**：建议在执行整理操作前创建 Git 提交作为检查点，以便在出现问题时回滚
- **并发安全**：任务间存在依赖关系，需严格按 tasks.md 中声明的顺序执行
