---
name: init-agents
description: 从零生成项目 AGENTS.md。当用户要求初始化、生成、创建 AGENTS.md，或新项目需要写 AI 规则时使用。自动扫描项目并选择最合适的生成策略。
license: MIT
---

# Init Agents

从零生成项目 `AGENTS.md`。自动扫描项目特征，选择片段拼装或手动定制策略，支持根目录和子目录生成。

## 使用场景

- 当用户要求初始化、生成、创建根目录 `AGENTS.md` 时使用。
- 当用户要求生成某个子目录的 `AGENTS.md`，并需要继承父级规则且避免重复时使用。
- 不要在目标 `AGENTS.md` 已存在且用户要求修改时使用（那是 update-agents 的职责）。
- 不要在用户要求管理片段库时使用（那是 manage-snippets 的职责）。

## 工作流程

### 第一步：扫描项目

读取 `references/project-analyzer.md`，执行项目扫描，输出项目画像。

项目画像包含：复杂度（simple / mixed / complex）、项目类型、语言、架构、依赖、片段匹配结果、推荐策略。

### 第二步：根据画像路由

根据项目画像中的推荐策略，读取对应的 reference 文件执行生成：

**simple（单一项目）+ 片段有匹配：**
- 读取 `references/snippets-assembler.md`，用片段拼装生成。
- 如果架构明确匹配（如检测到 FSD），直接使用对应片段，不问用户。
- 如果架构无法判断或项目是空的，列出片段库中可选的架构片段让用户选择。

**simple（单一项目）+ 片段无匹配：**
- 读取 `references/root-agents.md`，从项目文件手动推导。

**mixed（混合项目）：**
- 根目录：如果片段库有完全匹配的组合 → 读取 `references/snippets-assembler.md`；否则 → 读取 `references/root-agents.md`。
- 代码风格：单一语言统一到根目录；多种语言只放通用规则（naming、comment）到根目录，语言特定规则留给子目录。
- 子目录如果各自是单一类型 → 可按 simple 逻辑走 `references/snippets-assembler.md`。

**complex（超大型项目）：**
- 停下来问用户："项目结构较复杂，检测到以下特征：<列出类型和架构>。希望怎样组织 AGENTS.md？"
- 根据用户回答决定策略。

**子目录生成：**
- 同时读取 `references/nested-agents.md` 和对应的模式 reference。
- 子目录生成时先判断该子目录是否本身是一个"单一项目"，如果是，可以走 snippets-assembler。

### 第三步：生成并验证

1. 按第二步选定的 reference 执行生成。
2. 只写能从项目文件或用户明确说明推导出的规则，不要凭模板编造命令或约定。
3. 写入后按对应 reference 的验证清单检查。

## 通用规则

- 必须使用全大写文件名 `AGENTS.md`。
- `AGENTS.md` 使用标准 Markdown，不要添加 YAML frontmatter 或客户端专有字段。
- 规则必须具体、可执行、可验证；不要写"写好代码""遵循最佳实践""确保测试通过"这类空泛表述。
- 子目录 `AGENTS.md` 只写局部补充、局部覆盖和局部命令，不重复父级规则。

## 输出格式

```markdown
已生成：`<path>/AGENTS.md`
项目画像：<复杂度 + 项目类型 + 语言>
生成模式：<片段拼装 | 手动定制>
任务类型：<根目录 | 子目录>
参考规则：<读取的 references 文件>
片段匹配：<匹配的片段文件列表，或"不适用">
验证：<已检查的项目>
```

## 验证

- 检查项目画像是否已输出。
- 检查生成策略与画像推荐策略一致。
- 检查已读取与策略匹配的 reference 文件。
- 检查目标文件名是 `AGENTS.md`。
- 检查内容没有保留 `<占位符>`、`[待补充]`、`TODO` 等未完成内容。
- 检查所有命令都能从项目文件或用户明确说明中找到依据。
- 子目录场景没有重复已有规则。
- 片段拼装模式检查片段匹配结果和变量替换是否完整。
