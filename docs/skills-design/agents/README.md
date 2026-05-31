# Agents MD Skills 设计文档

## 背景

最初的 `agents-md-writer` 是一个单一的 Skill，负责所有 AGENTS.md 相关的任务。随着需求增长，拆分为三个独立 Skill。同时，项目中积累了大量跨项目可复用的规则，需要一个独立的约定库来存储和管理。

设计经历了三次迭代：
- **1.0**：单一 skill，手动定制为主。
- **2.0**：三个 skill + 片段库，三层拼装模型（project-types > style > infrastructure），`_base.md` + 子目录嵌套。
- **3.0（当前）**：三个 skill + 约定库，三个分类映射模型（structure / style / infrastructure），平铺文件，原文复制，四种范围模板。

## 设计决策

### 拆分为三个独立 Skill

三个 Skill 平级独立，没有父子关系，各自在 `index.json` 中单独注册，AI 根据 description 各自匹配触发。

| Skill | 职责 | 触发场景 |
|-------|------|---------|
| `init-agents` | 从零生成 AGENTS.md，8 步流程：目标目录→项目信号→范围模板→选择约定文件→填充→上下文感知加载→验证 | 用户要求初始化、生成、创建 AGENTS.md |
| `update-agents` | 维护已有 AGENTS.md，概念转规范，约定回流建议 | 用户要求补充、修正、更新已有规则 |
| `manage-snippets` | 管理约定库本身，新建、更新、校验约定文件 | 用户要求提取规则到约定库、管理约定 |

### 冲突处理

通过 description 精准区分：

- `init-agents`：目标是项目 AGENTS.md，从零开始（初始化、生成、创建）
- `update-agents`：目标是已有 AGENTS.md，修改（补充、修正、更新）
- `manage-snippets`：目标是约定库，不是项目 AGENTS.md

### 约定库设计

#### 三个分类

```text
structure/        → 代码库结构约定（代码怎么组织）
style/            → 代码风格约定（代码怎么写）
infrastructure/   → 基础设施约定（服务怎么用）
```

每个分类直接映射到 AGENTS.md 模板中的章节位置。

#### 为什么从三层拼装改为三个分类

2.0 的三层拼装模型（project-types > style > infrastructure）有这些问题：

1. **概念间接**：`project-types` 不是真正的分类维度，"前端项目结构"和"后端项目结构"本质上是不同的代码库结构约定，应该直接叫 `structure`。
2. **`_base.md` 嵌套增加复杂度**：每个约定都要建子目录 + `_base.md` + 框架文件，约定少时过度设计。
3. **"拼装"暗示可改写**：旧模型允许 skill 改写片段内容再拼装，导致同一约定在不同项目中措辞不一致。

3.0 的改进：
- 分类名直接对应 AGENTS.md 章节：`structure` → `## 代码库结构`，`style` → `## 代码风格`，`infrastructure` → `## 基础设施规则`。
- 平铺文件，无子目录嵌套。
- 约定内容原文复制，只做变量替换，不改写措辞。

#### 为什么去掉 `_base.md`

`_base.md` 原本用于存放"通用规则"，配合框架专属文件使用。问题：

1. 约定库当前规模小（8 个文件），嵌套增加的认知负担大于收益。
2. 每个约定文件应该自包含，"通用"和"专属"应该是文件级别的属性，不是目录级别的继承关系。
3. 去掉后，每个约定文件就是一个完整的 `.md`，更直观。

#### 目录结构

```
agents-snippets/
├── AGENTS.md                  # 约定库规范
├── index.json                 # 选择索引：供 AI、Skill、MCP 和后台初筛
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

#### 关键约定

- 每个约定文件自包含，使用 `{变量}` 占位符。
- `index.json` 存放选择元数据，约定 Markdown 只存会复制进 AGENTS.md 的正文。
- 约定内容原文复制到 AGENTS.md，不改写措辞。
- 每个约定文件必须有单一范围（通用或专属）。
- 混合项目根目录只选通用约定，专属约定留给子目录。

#### 选择索引

`agents-snippets/index.json` 是当前文件系统方案和未来 MCP/后台方案共用的数据模型雏形。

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

init-agents 的约定选择流程：

1. 先读取 `index.json`，用项目信号按 `tags`、`appliesWhen`、`notFor` 初筛候选。
2. 只读取候选约定 Markdown 正文。
3. 最终采用证据明确的约定文件。

这样约定库增长到几十或上百个文件时，不需要逐个读取全文。

### 四种范围模板

init-agents 根据目标目录和项目信号自动判断四种范围。A/B/C/D 是 skill 内部实现细节，不是用户交互概念。

这里仅保留设计概览，详细判断逻辑以 `.well-known/skills/init-agents/references/scope-templates.md` 为准。

| 范围 | 适用场景 | 模板特点 |
|------|---------|---------|
| A：根目录（单一） | 一种语言 + 一种框架 | 完整模板，所有分类约定都放入 |
| B：根目录（混合） | 多种语言或多个独立模块 | 只有通用 style 约定，维护上下文感知加载 |
| C：子目录（业务） | 前端/后端业务代码 | 声明继承，只放本目录相关约定 |
| D：子目录（基础设施） | Redis/PG 等适配层 | 声明继承，infrastructure 约定即全部内容 |

### init-agents 8 步流程

```
Step 1：确定目标目录
Step 2：收集项目信号
Step 3：判断范围并选模板（内部 A/B/C/D）
Step 4：基于项目信号自动选择适用的约定文件
Step 5：填充约定（按分类映射到模板位置）
Step 6：填充项目事实（从项目信号提取）
Step 7：更新上下文感知加载
Step 8：输出 + 验证
```

数据流：

```
① 用户输入 → 目标目录
② 目标目录 → 项目信号收集
③ 项目信号 → 范围判断 → 模板选择
④ 项目信号 → 自动选择适用的约定文件 → 按分类填入模板
⑤ 项目信号 → 提取项目事实 → 填入模板空位
⑥ 子目录 AGENTS.md 生成 → 回写根目录 `## 上下文感知加载`
```

### 上下文感知加载

根目录 `AGENTS.md` 用 `## 上下文感知加载` 说明不同工作区域应该额外读取哪个子目录 `AGENTS.md`。

示例：

```markdown
## 上下文感知加载

根据你正在工作的区域使用对应的 AGENTS.md：

- **Next.js 路由层**（`app/**`，不含 `app/api/**`）→ `app/AGENTS.md`
- **后端**（`app/api/**`）→ `app/api/AGENTS.md`
- **前端业务代码**（`src/**`）→ `src/AGENTS.md`
```

生成子目录 `AGENTS.md` 时，如果根目录 `AGENTS.md` 存在，init-agents 必须添加或更新对应条目。根目录不存在时不自动创建，除非用户明确要求。

### 混合项目通用约定判断

混合项目根目录的 `## 代码风格` 只放通用部分。判断"通用"的逻辑：

- 不依赖特定语言或框架 → 通用（如 `naming.md`、`comment.md`）
- 依赖特定语言或框架 → 专属（如 `typescript.md`）

判断由 `convention-matcher.md` 负责，模板只负责结构。约定库通过"单一范围规则"保证每个文件的范围明确。

## 目录结构

```
.well-known/
├── skills/
│   ├── index.json
│   ├── init-agents/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── scope-templates.md       # 四种范围模板
│   │       └── convention-matcher.md    # 收集项目信号 → 自动选择约定文件
│   ├── update-agents/
│   │   ├── SKILL.md
│   │   └── references/
│   │       └── maintain-agents.md
│   └── manage-snippets/
│       ├── SKILL.md
│       └── references/
│           └── snippet-writing.md       # 约定写作规范
└── agents-snippets/
    ├── AGENTS.md                        # 约定库规范
    ├── index.json                       # 约定选择索引
    ├── structure/
    ├── style/
    └── infrastructure/
```

## 演进路线

### 阶段 1：Skill + 文件系统（当前）

- 约定库用 Git 仓库中的 `.md` 文件存储
- `index.json` 存储选择元数据，供 AI 初筛约定文件
- Skill 先读文件系统收集项目信号，再判断范围、选择约定文件并填充模板
- 约定按三个分类组织，平铺文件

### 阶段 2：结构化索引

- 扩展 `index.json` 字段，如依赖关系、冲突关系、适用优先级
- 支持约定间的依赖关系声明

### 阶段 3：MCP Server + 管理后台

- 核心逻辑迁移到 MCP Server
- 暴露 `search_conventions`、`get_convention`、`validate_convention` 等工具
- 管理后台读写 `index.json` 和约定 Markdown，提供列表、详情、编辑和校验能力
- 存储可以迁移到数据库；`index.json` 字段可映射为 conventions 表，Markdown 正文可映射为 content 字段或 Git blob

## 设计讨论记录

### 为什么项目类型改为代码库结构

`project-types` 这个名字暗示"前端项目"、"后端项目"是第一分类维度。但实际上约定库里的内容不是"前端项目有什么"，而是"代码库怎么组织"。FSD 分层、薄路由层、整洁架构——这些都是结构约定，不是项目类型标签。

改名 `structure` 后：
- 分类名直接对应 AGENTS.md 的 `## 代码库结构` 章节。
- 未来新增"后端项目结构"约定时，直接加 `structure/clean-architecture.md`，不需要建 `project-types/backend/_base.md`。

### 为什么不需要"角色分类"层

早期方案引入了 `directory-roles.md` 角色分类表，AI 先判断目录角色再映射到片段。实际上这是多余的一层间接：

1. AI 扫完目录后已经知道"这是 Next.js 前端项目，用了 TypeScript + Redis"。
2. 直接拿这些信息去约定库选择适用文件即可，不需要先归类为"前端角色"再查表。
3. 约定库的分类结构（`structure/`、`style/`、`infrastructure/`）本身就是最好的分类体系。

### 为什么从"拼装"改为"原文复制"

旧模型允许 skill 改写片段内容再拼装，问题：

1. 同一约定在不同项目中措辞不一致，维护困难。
2. AI 改写可能引入错误或遗漏。
3. 约定的价值在于团队达成共识，原文复制保证一致性。

新模型：约定内容原文复制，只做变量替换。措辞在约定文件中统一维护。

### 为什么选择"服务为主轴"而非"语言为主轴"（infrastructure/）

用户思考"我需要 Redis 约定"比"我需要 Go 语言约定"更自然。因此 `infrastructure/` 下按服务名分文件，不按语言分文件。如果未来某个服务的约定需要区分语言（如 Redis 在 TS 和 Go 中的不同用法），可以在约定内部用二级标题区分，或拆为 `redis.md`（通用）+ `redis-ts.md`（TS 专属）。

### TTL 规则修正

初始版本的 Redis TTL 规则过于绝对（"所有 key 必须设置 TTL"）。实际上 Redis 有缓存层（必须 TTL）和主数据存储（可以不设 TTL）两种角色。已修正为区分场景。
