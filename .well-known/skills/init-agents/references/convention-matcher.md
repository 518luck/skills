# 约定文件选择规则

本文件定义如何扫描项目技术栈，并从 `.well-known/agents-snippets/` 中选择应该写入 AGENTS.md 的约定文件。init-agents 的 Step 4 使用本文件。

## 约定库位置

默认位置：`.well-known/agents-snippets/`

三个分类目录：

- `structure/` — 代码库结构约定
- `style/` — 代码风格约定
- `infrastructure/` — 基础设施约定

## 扫描流程

### 第一步：扫描技术栈

扫描目标目录，最多深入 2 层：

1. 列出目标目录的子目录名和文件名。
2. 读取技术栈文件（`package.json`、`go.mod`、`pyproject.toml`、`Cargo.toml` 等）。
3. 读取框架配置（`next.config.*`、`nuxt.config.*`、`nest-cli.*` 等）。
4. 如果是根目录，额外扫描顶层目录结构判断整体布局。

从扫描结果提取：

| 检测项 | 判断依据 |
|--------|---------|
| 主语言 | 文件扩展名 + 依赖文件（`.ts`/`.tsx` 多 → TypeScript，`go.mod` → Go，等等） |
| 单一/多语言 | 统计文件扩展名种类，1 种 → 单一，2+ 种 → 多语言 |
| 框架 | 依赖中的框架名（React、Vue、Next.js、NestJS、FastAPI 等） |
| 包管理器 | 锁文件（`pnpm-lock.yaml` → pnpm，`yarn.lock` → yarn，等等） |
| 依赖的服务 | `package.json` dependencies / `go.mod` require 中的服务相关包 |

### 第二步：选择约定文件

读取约定库的三个分类目录，拿扫描结果选择适用的约定文件。

#### structure/ 选择

| 检测信号 | 采用约定 |
|---------|---------|
| 前端项目（React/Vue/Svelte 等）+ `src/` 下有分层目录 | `structure/fsd.md` |
| Next.js 项目 + `app/` 目录存在 | `structure/nextjs-thin-route.md` |

选择时读取 `structure/` 目录列表获取所有可用约定，不要硬编码。

#### style/ 选择

选择规则取决于内部范围类型：

**单一项目（范围 A）：**
选择所有适用的 style 约定，包括语言专属的。

| 检测信号 | 采用约定 |
|---------|---------|
| TypeScript | `style/typescript.md` |
| 任何语言 | `style/naming.md` |
| 任何语言 | `style/comment.md` |

**混合项目根目录（范围 B）：**
只选择所有子目录共用的通用约定，不选择语言专属约定。

| 检测信号 | 采用约定 |
|---------|---------|
| 任何语言 | `style/naming.md` |
| 任何语言 | `style/comment.md` |

语言专属约定（如 `typescript.md`）留给对应的子目录 AGENTS.md。

**子目录（范围 C/D）：**
选择该子目录技术栈对应的 style 约定，规则同单一项目。

#### infrastructure/ 选择

| 检测信号 | 采用约定 |
|---------|---------|
| `ioredis` / `redis` / `go-redis` 等依赖 | `infrastructure/redis.md` |
| `prisma` / `typeorm` / `pg` / `gorm` 等依赖 | `infrastructure/postgresql.md` |
| `nodemailer` / `@sendgrid/mail` / `aws-sdk SES` 等依赖 | `infrastructure/email.md` |

选择时先读取 `infrastructure/` 目录列表获取所有可用约定，再按依赖选择。

### 第三步：确定采用列表

默认自动采用所有证据明确的约定文件，不把候选列表作为必选交互发给用户。内部记录采用列表，格式：

```
## 采用约定

根据技术栈扫描结果，采用以下约定：

### structure/
- [x] fsd.md — 检测到前端项目 + src/ 分层目录
- [x] nextjs-thin-route.md — 检测到 Next.js + app/ 目录

### style/
- [x] typescript.md — 检测到 TypeScript
- [x] naming.md — 通用命名约定
- [x] comment.md — 通用注释约定

### infrastructure/
- [x] redis.md — 检测到 ioredis 依赖
- [x] postgresql.md — 检测到 prisma 依赖
- [ ] email.md — 未检测到相关依赖

```

只有以下情况才询问用户：

- 扫描证据冲突。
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
