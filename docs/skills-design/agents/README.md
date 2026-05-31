# Agents MD Skills 设计文档

## 背景

最初的 `agents-md-writer` 是一个单一的 Skill，负责所有 AGENTS.md 相关的任务。随着需求增长，拆分为三个独立 Skill。同时，项目中积累了大量跨项目可复用的规则，需要一个独立的片段库来存储和管理。

## 设计决策

### 拆分为三个独立 Skill

三个 Skill 平级独立，没有父子关系，各自在 `index.json` 中单独注册，AI 根据 description 各自匹配触发。

| Skill                | 职责                                               | 触发场景                             |
| -------------------- | -------------------------------------------------- | ------------------------------------ |
| `init-agents`        | 从零生成 AGENTS.md，支持片段拼装和手动定制两种模式 | 用户要求初始化、生成、创建 AGENTS.md |
| `update-agents`      | 维护已有 AGENTS.md，概念转规范，片段回流建议       | 用户要求补充、修正、更新已有规则     |
| `manage-snippets`    | 管理片段库本身，新建、更新、校验片段文件           | 用户要求提取规则到片段库、管理片段   |

### 冲突处理

通过 description 精准区分：

- `init-agents`：目标是项目 AGENTS.md，从零开始（初始化、生成、创建）
- `update-agents`：目标是已有 AGENTS.md，修改（补充、修正、更新）
- `manage-snippets`：目标是片段库，不是项目 AGENTS.md

### 片段库设计

#### 三层拼装模型

片段库按重要性分为三层：

```
第一层：project-types/   → 项目结构规则（代码怎么组织）— 最重要
第二层：style/            → 代码风格规则（代码怎么写）
第三层：infrastructure/   → 基础设施规则（服务怎么用）
```

核心思想：

- **项目类型决定项目结构** — 前端、后端、CLI、移动端的项目组织方式完全不同。
- **语言只决定代码风格** — 同是前端项目，TypeScript 和 Python 的结构相似，只是写法不同。
- **基础设施是附加规则** — 用了 Redis 就加 Redis 规则，与项目类型和语言正交。

#### 目录结构

```
agents-snippets/
├── AGENTS.md                          # 片段库规范
├── project-types/                     # 项目类型类（最重要）
│   └── frontend/
│       ├── _base.md                   # 前端通用结构规则
│       └── web-nextjs.md             # Web + Next.js 薄路由层
├── infrastructure/                    # 基础设施类
│   ├── redis/
│   │   └── _base.md
│   ├── postgresql/
│   │   └── _base.md
│   └── email/
│       └── _base.md
└── style/                             # 代码风格类
    ├── typescript.md
    ├── naming.md
    └── comment.md
```

#### 关键约定

- `project-types/` 按项目类型建子目录（`frontend/`、`backend/`、`cli/` 等），每个目录有 `_base.md`（通用结构规则），细分文件按 `{细分类型}-{框架}.md` 命名。
- `infrastructure/` 按服务名建子目录，有 `_base.md` 和 `{语言缩写}-{库名}.md`。
- `style/` 按语言或关注点分文件。
- 每个片段自包含，使用 `{变量}` 占位符。

### 技术栈扫描（init-agents 内部）

init-agents 从"AGENTS.md 要放在哪个目录"出发，扫描技术栈直接匹配片段库：

1. 扫描目标目录（最多 2 层）。
2. 检测技术栈：语言、框架、依赖的服务。
3. 直接拿扫描结果去片段库匹配（项目类型 → 代码风格 → 基础设施）。
4. 输出目录画像，根据匹配结果决定拼装还是手动定制。

不需要中间的"角色分类"层，片段库的目录结构本身就是分类体系。

## 目录结构

```
.well-known/
├── skills/
│   ├── index.json
│   ├── init-agents/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── project-analyzer.md     # 目录扫描 + 技术栈检测 + 片段匹配
│   │       ├── root-agents.md           # 根目录手动定制
│   │       ├── nested-agents.md         # 子目录生成 + 父链去重
│   │       └── snippets-assembler.md    # 三层拼装
│   ├── update-agents/
│   │   ├── SKILL.md
│   │   └── references/
│   │       └── maintain-agents.md
│   └── manage-snippets/
│       ├── SKILL.md
│       └── references/
│           └── snippet-writing.md
└── agents-snippets/
    ├── AGENTS.md
    ├── project-types/
    │   └── frontend/
    ├── infrastructure/
    └── style/
```

## 演进路线

### 阶段 1：Skill + 文件系统（当前）

- 片段库用 Git 仓库中的 `.md` 文件存储
- Skill 直接读文件系统做匹配和拼装
- 技术栈扫描直接匹配片段库，不需要中间角色分类

### 阶段 2：结构化索引

- 片段库增长到 50+ 时，引入 JSON 索引
- 片段库目录结构本身就是分类体系

### 阶段 3：MCP Server + 管理后台

- 核心逻辑迁移到 MCP Server
- 暴露 `search_snippets`、`get_snippet`、`validate_snippet` 等工具
- 管理后台支持动态新增项目类型和片段
- 存储可以迁移到数据库

## 设计讨论记录

### 为什么项目类型是最重要的维度

前端项目无论用 TypeScript 还是 Python，无论做网站还是浏览器扩展，核心结构问题都是一样的：UI 层与业务逻辑的解耦、路由层与组件的分离、状态管理的边界。语言只影响代码风格，不影响项目结构。因此片段库以 `project-types/` 为最顶层维度。

### 为什么不需要"角色分类"层

早期方案引入了 `directory-roles.md` 角色分类表，AI 先判断目录角色再映射到片段。实际上这是多余的一层间接：

1. AI 扫完目录后已经知道"这是 Next.js 前端项目，用了 TypeScript + Redis"。
2. 直接拿这些信息去片段库匹配即可，不需要先归类为"前端角色"再查表。
3. 片段库的目录结构（`project-types/frontend/`、`infrastructure/redis/`、`style/typescript.md`）本身就是最好的分类体系。

删除角色分类层后，流程简化为：扫描技术栈 → 直接匹配片段库。

### 为什么从"项目复杂度"改为"目录级扫描"

旧方案将项目分为 simple/mixed/complex 三种复杂度，问题是：

1. 复杂度是整个项目的属性，但 AGENTS.md 是目录级别的。
2. 子目录可能跟整体项目类型不同（如 Next.js 项目的 `src/shared/lib/infrastructure/` 是基础设施）。
3. AI 判断复杂度容易出错，引入不必要的分支逻辑。

新方案直接扫描目标目录的技术栈，输出目录画像，根据片段库匹配结果决定策略。

### 为什么选择"服务为主轴"而非"语言为主轴"（infrastructure/）

用户思考"我需要 Redis 片段"比"我需要 Go 语言片段"更自然。因此 infrastructure/ 下按服务建子目录，语言+包在文件名中区分。

### TTL 规则修正

初始版本的 `redis/_base.md` 中 TTL 规则过于绝对。实际上 Redis 有缓存层（必须 TTL）和主数据存储（可以不设 TTL）两种角色。已修正为区分场景。
