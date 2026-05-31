# 项目信号收集与约定文件选择

本文件定义两件事：先扫描目标目录产出项目信号，再用这些信号从 `.well-known/agents-snippets/` 中选择应该写入 AGENTS.md 的约定文件。

项目信号会被多个步骤复用：`scope-templates.md` 用它判断范围和选择模板，本文件后半部分用它选择约定文件，`SKILL.md` Step 6 用它填充项目事实。

## 约定库位置

默认位置：`.well-known/agents-snippets/`

必须存在选择索引：`.well-known/agents-snippets/index.json`

三个分类目录：

- `structure/` — 代码库结构约定
- `style/` — 代码风格约定
- `infrastructure/` — 基础设施约定

## 项目信号收集

### 扫描范围

扫描目标目录，最多深入 2 层：

1. 列出目标目录的子目录名和文件名。
2. 读取技术栈文件（`package.json`、`go.mod`、`pyproject.toml`、`Cargo.toml` 等）。
3. 读取框架识别文件（`next.config.*`、`vite.config.*`、`nuxt.config.*`、`nest-cli.*` 等），用于辅助判断项目框架，不直接写入 AGENTS.md。
4. 如果是根目录，额外扫描顶层目录结构判断整体布局。

从扫描结果提取项目信号：

| 信号 | 判断依据 | 后续用途 |
|------|---------|---------|
| 是否仓库根目录 | 目标目录与 Git root 对比 | 判断范围 A/B/C/D |
| 主语言 | 文件扩展名 + 依赖文件（`.ts`/`.tsx` 多 → TypeScript，`go.mod` → Go，等等） | 判断单一/混合项目，选择 style 约定 |
| 单一/多语言 | 统计文件扩展名种类，1 种 → 单一，2+ 种 → 多语言 | 判断范围 A/B |
| 框架 | 依赖中的框架名 + 框架识别文件（React、Vue、Next.js、NestJS、FastAPI 等） | 判断范围，选择 structure 约定 |
| 包管理器 | 锁文件（`pnpm-lock.yaml` → pnpm，`yarn.lock` → yarn，等等） | 填充命令和变量 |
| 依赖的服务 | `package.json` dependencies / `go.mod` require 中的服务相关包 | 选择 infrastructure 约定，判断范围 D |
| 目录结构 | 目录名和关键路径（`app/`、`src/`、`features/`、`shared/` 等） | 判断范围，选择 structure 约定，填充项目结构 |
| 已有 AGENTS.md | 目标目录和祖先目录中的 `AGENTS.md` | 避免重复父级规则，维护上下文感知加载 |
| 开发命令 | `package.json` scripts、Makefile、justfile 等 | 填充构建与测试命令 |

项目信号是内部中间结果，不要直接原样写入 AGENTS.md。

## 约定文件选择

### 第一步：读取索引

读取 `.well-known/agents-snippets/index.json`，不要遍历读取所有约定 Markdown 正文。

如果 `index.json` 不存在、JSON 无效、字段缺失或引用了不存在的 Markdown 文件，停止选择约定文件并提示先修复索引。

### 第二步：校验索引

逐项检查：

- `file` 指向的 Markdown 文件真实存在。
- `category` 是 `structure`、`style` 或 `infrastructure`。
- `category` 与 `file` 的一级目录一致。
- `variables` 中的变量名能在对应 Markdown 的 `## 变量` 表格中找到，或 Markdown 不需要变量。
- `tags`、`appliesWhen`、`notFor` 是给 AI 选择用的元数据，不会写入项目 AGENTS.md。

### 第三步：按项目信号初筛

使用项目信号对 `index.json` 条目做初筛：

- `tags` 与语言、框架、服务、目录结构等项目信号相符。
- `appliesWhen` 能被项目信号支持。
- `notFor` 没有命中当前项目。
- 内部范围 B（混合项目根目录）只选择通用 style 约定；语言、框架、服务专属约定留给对应子目录 AGENTS.md。
- 内部范围 D（基础设施子目录）优先选择当前服务对应的 infrastructure 约定。

不要因为文件名相似就采用约定，必须有项目信号支撑。

### 第四步：读取候选正文

只读取初筛后的候选 Markdown 文件正文，检查内容是否确实适用于当前项目。

如果多个约定同时适用且不冲突，可以同时采用。如果约定互斥，只采用证据更强的一个；无法判断时询问用户具体事实。

### 确定采用列表

默认自动采用所有证据明确的约定文件，不把候选列表作为必选交互发给用户。内部记录采用列表，格式：

```
## 采用约定

根据项目信号，采用以下约定：

### structure/
- [x] <file>.md — <采用依据>

### style/
- [x] <file>.md — <采用依据>

### infrastructure/
- [x] <file>.md — <采用依据>

```

只有以下情况才询问用户：

- 项目信号冲突。
- 多个互斥约定同时适用。
- 某个约定可能适用，但缺少决定性证据。
- 用户明确要求手动选择约定。

提问时问具体事实，不要要求用户理解内部分类或范围类型。例如：`检测到 Prisma 配置，但没有数据库连接说明，是否将 PostgreSQL 约定加入 AGENTS.md？`

## 变量自动提取

选择完成后，读取所有采用的约定文件，提取其中的变量并从项目中收集实际值：

| 变量 | 提取来源 |
|------|---------|
| `{src_dir}` | 检测是否存在 `src/` 目录 |
| `{pages_dir}` | 检测 `app/`（App Router）或 `pages/`（Pages Router） |
| `{components_dir}` | 检测 `src/components/` 或 `components/` |
| `{features_dir}` | 检测 `src/features/` 或 `features/` |
| `{shared_dir}` | 检测 `src/shared/` 或 `shared/` |
| `{infrastructure_dir}` | 检测 `src/shared/lib/infrastructure` 或类似目录 |
| `{api_dir}` | 检测 `src/shared/api` 或类似目录 |
| `{lib_dir}` | 检测 `src/shared/lib` 或类似目录 |
| `{pkg_manager}` | 检测锁文件（pnpm-lock.yaml → pnpm 等） |
| `{schema_dir}` | 检测 `prisma/schema/schema.prisma` 是否存在 |
| `{generate_cmd}` | 读取 `package.json` 的 scripts |
| `{migrate_cmd}` | 读取 `package.json` 的 scripts |
| `{typecheck_cmd}` | 读取 `package.json` 的 scripts |
| `{lint_cmd}` | 读取 `package.json` 的 scripts |

无法自动确定的变量保留为 `{变量名}` 并在输出中说明。

## 分类映射到模板

采用的约定按分类填入模板的对应位置：

| 约定分类 | 模板中的位置 |
|---------|------------|
| `structure/` | `## 代码库结构`（模板 A）、`## 项目结构`（模板 C） |
| `style/` | `## 代码风格`（模板 A/B/C） |
| `infrastructure/` | `## 基础设施规则`（模板 A/C/D） |

多个 infrastructure 约定在模板 A 中每个服务一个三级标题。
