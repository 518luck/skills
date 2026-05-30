---
name: manage-snippets
description: 管理 agents-snippets 片段库，新建、更新、校验片段文件，或把已有规则提取为可复用片段。Use ONLY when the target is the snippets library, not project AGENTS.md. 当用户要求提取规则到片段库、新建片段、更新片段或校验片段库时使用。
license: MIT
---

# Manage Snippets

管理 `.well-known/agents-snippets/` 片段库，包括新建片段、更新片段、校验片段格式。

## 使用场景

- 当用户要求把已有规则提取为可复用片段时使用。
- 当用户要求新建、更新或删除片段文件时使用。
- 当用户要求校验片段库格式是否正确时使用。
- 当用户要求查看片段库中有哪些片段时使用。
- 不要在用户要求生成或维护项目 AGENTS.md 时使用（那是 init-agents 或 update-agents 的职责）。

## 任务路由

- 新建片段：读取 `references/snippet-writing.md`。
- 更新已有片段：先读取目标片段，再读取 `references/snippet-writing.md`。
- 删除片段：确认目标文件存在，删除后更新文档。
- 校验片段库：遍历所有片段文件，按 `references/snippet-writing.md` 的规范检查。
- 查看片段列表：列出片段库目录结构。

## 通用工作流程

1. 确认任务类型：新建、更新、删除、校验或查看。
2. 读取 `references/snippet-writing.md` 获取片段写作规范。
3. 按任务类型执行操作。
4. 如果新增或删除了片段文件，检查 `.well-known/agents-snippets/AGENTS.md` 中的目录结构描述是否需要同步更新。
5. 输出操作结果。

## 通用规则

- 片段库路径：`.well-known/agents-snippets/`。
- 片段按三层模型组织：`project-types/`（最重要）> `style/`（次要）> `infrastructure/`（辅助）。
- 片段文件使用标准 Markdown，不要添加 YAML frontmatter。
- 片段必须自包含，不假设其他片段的存在。
- 片段中使用 `{变量名}` 标注项目特有路径/命令，变量在片段末尾的"变量"表格中列出。
- 文件命名符合 `^[a-z0-9]+(-[a-z0-9]+)*$`。
- 新建片段时，按目录约定选择正确的分类和文件名。

## 输出格式

```markdown
操作：<新建 | 更新 | 删除 | 校验 | 查看>
目标：`<path>`
片段分类：<project-types | infrastructure | style>
适用范围：<语言无关 | TypeScript | Go | ...>
依赖包：<库名，或"无">
变量：<使用的变量列表，或"无">
验证：<已检查的项目>
```

## 验证

- 文件名符合命名规则。
- 片段自包含，不依赖其他片段。
- 变量已在"变量"表格中列出。
- 文件放在正确的分类目录下。
- 如果涉及 `_base.md`，内容确实是通用规则。
- 目录结构描述与实际文件一致。
