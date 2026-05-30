# Agents Snippets — 片段库规范

本目录维护可复用的 AGENTS.md 规则片段，供 init-agents skill 按需拼装到项目 AGENTS.md 中。

## 片段是什么

片段是一个自包含的 Markdown 块，描述一个特定关注点的 AI 工作规则。片段不是完整的 AGENTS.md，而是拼装的积木。

## 目录结构

```text
agents-snippets/
├── AGENTS.md                          # 本文件：片段库规范
├── directory-roles.md                 # 目录角色判断参考列表
├── project-types/                     # 项目类型类（按项目类型组织，最重要的维度）
│   └── frontend/                      # 前端项目
│       ├── _base.md                   # 前端通用项目结构规则（语言无关）
│       └── web-nextjs.md             # Web + Next.js App Router 薄路由层
├── infrastructure/                    # 基础设施类（Redis、PG、邮件等）
│   ├── redis/
│   │   └── _base.md                   # Redis 通用规则
│   ├── postgresql/
│   │   └── _base.md                   # PostgreSQL 通用规则
│   └── email/
│       └── _base.md                   # 邮件服务通用规则
└── style/                             # 代码风格类（按语言分文件）
    ├── typescript.md
    ├── naming.md
    └── comment.md
```

## 三层拼装模型

片段库按重要性分为三层，拼装时按以下顺序组装 AGENTS.md：

```text
第一层：project-types/   → 项目结构规则（代码怎么组织）— 最重要
第二层：style/            → 代码风格规则（代码怎么写）
第三层：infrastructure/   → 基础设施规则（服务怎么用）
```

核心思想：

- **项目类型决定项目结构** — 前端、后端、CLI、移动端的项目组织方式完全不同。
- **语言只决定代码风格** — 同是前端项目，TypeScript 和 Python 的结构相似，只是写法不同。
- **基础设施是附加规则** — 用了 Redis 就加 Redis 规则，与项目类型和语言正交。

## 目录分类约定

| 一级目录          | 内容                           | 二级组织方式                              | 重要性 |
| ----------------- | ------------------------------ | ----------------------------------------- | ------ |
| `project-types/`  | 按项目类型组织的结构规则       | 按项目类型建子目录，子目录内按框架/细分类型分文件 | 最高 |
| `infrastructure/` | 具体服务或中间件的使用规则     | 按服务名建子目录，子目录内按语言+包分文件 | 辅助 |
| `style/`          | 代码风格、命名、注释           | 按语言或跨语言关注点分文件                | 次要 |

## 文件命名格式

### `_base.md` 文件

`_base.md` 存放该分类的**通用规则**。拼装时必须包含。

适用场景：

- `project-types/` 下每个项目类型子目录必须有 `_base.md`，描述该类项目的通用结构规则（语言无关）。
- `infrastructure/` 下每个服务子目录必须有 `_base.md`，描述该服务的语言无关通用规则。
- `style/` 通常跟语言绑定，不需要 `_base.md`。

### 框架/细分类型文件（project-types/ 专用）

格式：`{细分类型}-{框架}.md`

示例：

- `web-nextjs.md` — Web 前端 + Next.js
- `web-vite-react.md` — Web 前端 + Vite + React
- `mobile-rn.md` — 移动端 + React Native
- `extension-browser.md` — 浏览器扩展

### 语言+包文件（infrastructure/ 专用）

格式：`{语言缩写}-{库名}.md`

| 语言缩写 | 含义                    |
| -------- | ----------------------- |
| `ts`     | TypeScript / JavaScript |
| `go`     | Go                      |
| `java`   | Java / Kotlin           |
| `py`     | Python                  |
| `rs`     | Rust                    |

示例：`ts-ioredis.md`、`go-goredis.md`、`ts-prisma.md`。

### 通用文件（style/ 专用）

当某个关注点不需要按语言拆分时，直接用描述性名称：`naming.md`、`comment.md`。

### 命名规则

所有文件名只使用小写字母、数字和中划线，符合 `^[a-z0-9]+(-[a-z0-9]+)*$`。

## 片段写作规则

### 自包含

每个片段必须独立可读，不假设其他片段的存在。如果规则依赖另一个服务的约定，在片段内部写明，而不是假设读者已看过另一个片段。

### 变量占位符

片段中项目特有的路径、命令、包名使用 `{变量名}` 标注。拼装时由 skill 或人替换为实际值。

变量格式：`{snake_case_name}`

常用变量：

| 变量                   | 含义                | 示例默认值                      |
| ---------------------- | ------------------- | ------------------------------- |
| `{src_dir}`            | 源码根目录          | `src`                           |
| `{pages_dir}`          | 路由目录            | `app`                           |
| `{components_dir}`     | 组件目录            | `src/components`                |
| `{features_dir}`       | 业务功能目录        | `src/features`                  |
| `{shared_dir}`         | 共享目录            | `src/shared`                    |
| `{infrastructure_dir}` | 基础设施适配层目录  | `src/shared/lib/infrastructure` |
| `{pkg_manager}`        | 包管理器            | `pnpm`                          |

### 片段结构模板

```markdown
# {分类名称}{— 框架/语言 + 包（可选）}

> 继承 `_base.md`（仅框架/语言+包文件需要此行）

## 具体约定

- 约定 1
- 约定 2

## 禁止事项

- 禁止 ...

## 变量

| 变量    | 默认值 | 说明 |
| ------- | ------ | ---- |
| `{var}` | 默认   | 说明 |

## 注意事项

- 容易出错的事实。
```

### 写什么 vs 不写什么

写：

- 该分类特有的约束和约定
- 容易做错的项目特定事实
- 命令、路径、包名的精确要求
- 禁止事项和陷阱

不写：

- 通用编程概念
- 与其他分类的交叉规则（放项目特有 AGENTS.md）
- 重复 `_base.md` 的内容（子文件只写增量）
- 空泛建议（"遵循最佳实践"）

## 哪些内容适合拆成片段

适合：

- 项目类型的通用结构规则（前端、后端、CLI、移动端等）
- 框架或架构模式的约定（Next.js、FSD、整洁架构等）
- 基础设施使用规则（Redis、PG、邮件、认证、OSS 等）
- 通用代码风格（TypeScript 规范、Go 规范、命名规范等）

不适合：

- 项目特有的业务逻辑约束
- 特定项目的目录结构描述（不属于任何通用类型）
- 与具体部署环境绑定的配置

## 如何新增片段

1. 确定关注点属于哪个一级分类（project-types / infrastructure / style）。
2. 确定是否需要建子目录：
   - `project-types/` 按项目类型建子目录（如 `frontend/`、`backend/`、`cli/`）。
   - `infrastructure/` 按服务名建子目录。
   - `style/` 直接按语言或关注点分文件。
3. 确定是否需要 `_base.md`（有跨语言/跨框架通用规则则需要）。
4. 确定细分文件的命名。
5. 按片段结构模板写作。
6. 在片段中使用的变量必须在"变量"表格中列出。
