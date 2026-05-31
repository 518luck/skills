# 约定库规范

本目录维护可复用的团队约定（conventions）。`index.json` 提供选择元数据，约定 Markdown 提供可原文复制到项目 AGENTS.md 的正文。

## 约定是什么

约定是一个自包含的 Markdown 文件，描述团队在某个具体关注点上的工作规则。约定不是完整的 AGENTS.md，而是按分类组织的规则积木。使用时原文复制到 AGENTS.md 的对应章节，只做变量替换，不改写措辞。

## 目录结构

```text
agents-snippets/
├── AGENTS.md                  # 本文件：约定库规范
├── index.json                 # 约定选择索引：供 AI、Skill、MCP 和后台初筛
├── structure/                 # 分类：代码库结构
│   ├── fsd.md                 # FSD 架构约定
│   └── nextjs-thin-route.md   # Next.js 薄路由层约定
├── style/                     # 分类：代码风格
│   ├── typescript.md          # TypeScript 约定
│   ├── naming.md              # 命名约定
│   └── comment.md             # 注释约定
└── infrastructure/            # 分类：基础设施
    ├── redis.md               # Redis 约定
    ├── postgresql.md          # PostgreSQL 约定
    └── email.md               # 邮件服务约定
```

## 索引文件

`index.json` 是约定库的选择索引，只存给 AI、Skill、MCP 和后台使用的元数据，不存会复制进项目 AGENTS.md 的正文。

约定正文仍由对应 `.md` 文件维护。生成项目 AGENTS.md 时，AI 先读 `index.json` 初筛候选约定，再读取候选 `.md` 文件正文。

### index.json 结构

```json
{
  "version": 1,
  "conventions": [
    {
      "id": "structure.fsd",
      "file": "structure/fsd.md",
      "category": "structure",
      "title": "FSD 前端分层结构",
      "description": "适用于使用 features/shared 分层的前端项目。",
      "tags": ["frontend", "fsd", "src"],
      "appliesWhen": ["项目是前端项目", "存在 src/features 或 src/shared"],
      "notFor": ["纯后端项目"],
      "variables": ["src_dir", "features_dir", "shared_dir"]
    }
  ]
}
```

字段规则：

- `id`：全局唯一，格式建议为 `{category}.{name}`，如 `structure.fsd`。
- `file`：相对 `agents-snippets/` 的 Markdown 文件路径，必须真实存在。
- `category`：必须是 `structure`、`style` 或 `infrastructure`，并与 `file` 的一级目录一致。
- `title`：给 AI 和后台展示的短标题。
- `description`：一句话说明适用场景，用于初筛，不会写入项目 AGENTS.md。
- `tags`：用于检索和初筛的关键词，使用小写英文短词。
- `appliesWhen`：采用该约定需要满足的项目信号。
- `notFor`：明确不适用的场景；没有则写空数组。
- `variables`：约定正文中使用的变量名，不带 `{}`。

### 维护要求

每次新增、删除、移动、重命名约定文件，必须同步维护 `index.json`。

每次修改约定标题、适用范围、变量、标签或描述，也必须同步维护 `index.json`。

不要在约定 Markdown 中添加 YAML frontmatter 或选择元数据；约定 Markdown 只放会复制进项目 AGENTS.md 的正文。

AI 或用户维护约定库时，必须检查 `index.json` 与实际文件一致。

## 三个分类

| 分类 | 内容 | 对应 AGENTS.md 章节 | 适用的范围 |
|------|------|-------------------|-----------|
| `structure/` | 代码库结构、架构模式 | `## 代码库结构` / `## 项目结构` | A, B(子目录), C |
| `style/` | 代码风格、命名、注释 | `## 代码风格` | A, B, C |
| `infrastructure/` | 基础设施使用规则 | `## 基础设施规则` | A, C(如有), D |

核心思想：

- **代码库结构决定项目怎么组织** — FSD 分层、薄路由层等，是项目的骨架。
- **代码风格决定代码怎么写** — TypeScript 规范、命名、注释，是写法约束。
- **基础设施决定服务怎么用** — Redis、PostgreSQL、邮件等，是附加规则。

## 约定写作规则

### 自包含

每个约定文件必须独立可读，不假设其他约定的存在。如果规则依赖另一个服务的约定，在文件内部写明，而不是假设读者已看过另一个文件。

### 单一范围

每个约定文件必须有明确的适用范围：

- **通用约定**：不依赖特定语言或框架，适用于所有项目（如 `naming.md`、`comment.md`）。
- **专属约定**：依赖特定语言、框架或服务（如 `typescript.md`、`redis.md`、`nextjs-thin-route.md`）。

如果一份约定中既有通用规则又有专属规则，拆成两个文件。

### 原文复制

约定内容将被原文复制到 AGENTS.md 中，只做变量替换。因此：

- 措辞要面向 AGENTS.md 的读者（开发者 + AI），不要写"本约定说明..."这种元描述。
- 标题层级约定用 `#`，复制到 AGENTS.md 时由 skill 调整为对应层级。
- 每个文件的内容应该可以直接作为 AGENTS.md 的一个章节使用。

### 变量占位符

约定中项目特有的路径、命令、包名使用 `{变量名}` 标注。使用时由 skill 替换为从项目中提取的实际值。

变量格式：`{snake_case_name}`

常用变量：

| 变量 | 含义 | 示例默认值 |
|------|------|-----------|
| `{src_dir}` | 源码根目录 | `src` |
| `{pages_dir}` | 路由目录 | `app` |
| `{components_dir}` | 组件目录 | `src/components` |
| `{features_dir}` | 业务功能目录 | `src/features` |
| `{shared_dir}` | 共享目录 | `src/shared` |
| `{infrastructure_dir}` | 基础设施适配层目录 | `src/shared/lib/infrastructure` |
| `{pkg_manager}` | 包管理器 | `pnpm` |
| `{schema_dir}` | ORM schema 文件路径 | `prisma/schema` |
| `{generate_cmd}` | 生成 Client 的命令 | `pnpm run generate` |
| `{migrate_cmd}` | 执行迁移的命令 | `pnpm run migrate` |
| `{typecheck_cmd}` | 类型检查命令 | `pnpm run typecheck` |
| `{lint_cmd}` | Lint 命令 | `pnpm run lint` |

### 约定文件结构

```markdown
# {约定名称}

## 具体约定

- 约定 1
- 约定 2

## 禁止事项

- 禁止 ...

## 变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `{var}` | 默认 | 说明 |

## 注意事项

- 容易出错的事实。
```

按实际情况增减章节，不要保留空章节。

### 写什么 vs 不写什么

写：

- 该分类特有的约束和约定
- 容易做错的项目特定事实
- 命令、路径、包名的精确要求
- 禁止事项和陷阱

不写：

- 通用编程概念
- 与其他分类的交叉规则（放项目特有 AGENTS.md）
- 空泛建议（"遵循最佳实践"）

## 文件命名

所有文件名只使用小写字母、数字和中划线，符合 `^[a-z0-9]+(-[a-z0-9]+)*$`。

- `structure/` 下按架构模式或框架命名：`fsd.md`、`nextjs-thin-route.md`、`clean-architecture.md`。
- `style/` 下按语言或关注点命名：`typescript.md`、`naming.md`、`comment.md`、`go.md`。
- `infrastructure/` 下按服务名命名：`redis.md`、`postgresql.md`、`email.md`、`oss.md`。

## 哪些内容适合拆成约定

适合：

- 代码库结构约定（FSD 分层、薄路由层、整洁架构等）
- 代码风格约定（TypeScript 规范、Go 规范、命名规范等）
- 基础设施使用约定（Redis、PG、邮件、认证、OSS 等）

不适合：

- 项目特有的业务逻辑约束
- 特定项目的目录结构描述（不属于任何通用类型）
- 与具体部署环境绑定的配置

## 如何新增约定

1. 确定关注点属于哪个分类（structure / style / infrastructure）。
2. 确定约定是通用的还是专属的。如果同时包含两种，拆成两个文件。
3. 按命名规则选择文件名。
4. 按约定文件结构写作。
5. 在文件中使用的变量必须在"变量"表格中列出。
6. 在 `index.json` 中新增或更新对应条目。
7. 检查 `index.json` 中的 `file`、`category`、`variables` 与约定文件一致。
8. 检查内容可以直接作为 AGENTS.md 的一个章节使用。
