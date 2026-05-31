---
name: manage-snippets
description: 管理约定库（agents-snippets），新建、更新、校验约定文件，或把已有规则提取为可复用约定。Use ONLY when the target is the convention library, not project AGENTS.md. 当用户要求提取规则到约定库、新建约定、更新约定或校验约定库时使用。
license: MIT
---

# Manage Snippets

管理 `.well-known/agents-snippets/` 约定库，包括新建约定、更新约定、校验格式和维护 `index.json`。

## 使用场景

- 当用户要求把已有规则提取为可复用约定时使用。
- 当用户要求新建、更新或删除约定文件时使用。
- 当用户要求校验约定库格式是否正确时使用。
- 当用户要求查看约定库中有哪些约定时使用。
- 不要在用户要求生成或维护项目 AGENTS.md 时使用（那是 init-agents 或 update-agents 的职责）。

## 任务路由

- 新建约定：读取 `references/snippet-writing.md`。
- 更新已有约定：先读取目标约定，再读取 `references/snippet-writing.md`。
- 删除约定：确认目标文件存在，删除后更新 `index.json` 和文档。
- 校验约定库：遍历所有约定文件，按 `references/snippet-writing.md` 的规范检查。
- 查看约定列表：列出约定库目录结构。

## 通用工作流程

1. 确认任务类型：新建、更新、删除、校验或查看。
2. 读取 `references/snippet-writing.md` 获取约定写作规范。
3. 按任务类型执行操作。
4. 如果新增、删除、移动或重命名了约定文件，必须同步维护 `.well-known/agents-snippets/index.json`。
5. 如果修改了约定标题、适用范围、变量、描述或标签，必须同步维护 `.well-known/agents-snippets/index.json`。
6. 如果新增或删除了约定文件，检查 `.well-known/agents-snippets/AGENTS.md` 中的目录结构描述是否需要同步更新。
7. 输出操作结果。

## 通用规则

- 约定库路径：`.well-known/agents-snippets/`。
- 约定索引路径：`.well-known/agents-snippets/index.json`。
- 约定按三个分类组织：`structure/`（代码库结构）、`style/`（代码风格）、`infrastructure/`（基础设施）。
- 约定文件使用标准 Markdown，不要添加 YAML frontmatter。
- 约定必须自包含，不假设其他约定的存在。
- 每个约定文件必须有单一范围（通用或专属），不混合。
- 约定内容将被原文复制到 AGENTS.md，措辞要面向 AGENTS.md 读者。
- 约定中使用 `{变量名}` 标注项目特有路径/命令，变量在约定末尾的"变量"表格中列出。
- 约定选择元数据只写入 `index.json`，不要写入 Markdown frontmatter。
- 文件命名符合 `^[a-z0-9]+(-[a-z0-9]+)*$`。
- 新建约定时，按分类约定选择正确的目录和文件名。

## 输出格式

```markdown
操作：<新建 | 更新 | 删除 | 校验 | 查看>
目标：`<path>`
约定分类：<structure | style | infrastructure>
适用范围：<通用 | TypeScript | Next.js | Redis | ...>
变量：<使用的变量列表，或"无">
索引：<已更新 index.json | 无需更新>
验证：<已检查的项目>
```

## 验证

- 文件名符合命名规则。
- 约定自包含，不依赖其他约定。
- 约定范围单一（通用或专属）。
- 变量已在"变量"表格中列出。
- `index.json` 中的 `variables` 与约定文件变量一致。
- `index.json` 中的 `file` 指向真实文件，`category` 与目录一致。
- 文件放在正确的分类目录下。
- 内容可以直接作为 AGENTS.md 的一个章节使用。
- 目录结构描述与实际文件一致。
