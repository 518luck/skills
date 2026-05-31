# 约定写作规范

本文件定义 `.well-known/agents-snippets/` 约定库中约定文件的写作规范。

## 约定定位

约定是一个自包含的 Markdown 文件，描述团队在某个具体关注点上的工作规则。约定不是完整的 AGENTS.md，而是按分类组织的规则积木。使用时原文复制到 AGENTS.md 的对应章节，只做变量替换，不改写措辞。

## 三个分类

```text
structure/        → 代码库结构约定（代码怎么组织）
style/            → 代码风格约定（代码怎么写）
infrastructure/   → 基础设施约定（服务怎么用）
```

| 分类 | 内容 | 对应 AGENTS.md 章节 |
|------|------|-------------------|
| `structure/` | 代码库结构、架构模式 | `## 代码库结构` / `## 项目结构` |
| `style/` | 代码风格、命名、注释 | `## 代码风格` |
| `infrastructure/` | 基础设施使用规则 | `## 基础设施规则` |

## 目录约定

- `structure/` 下按架构模式或框架命名：`fsd.md`、`nextjs-thin-route.md`、`clean-architecture.md`。
- `style/` 下按语言或关注点命名：`typescript.md`、`naming.md`、`comment.md`、`go.md`。
- `infrastructure/` 下按服务名命名：`redis.md`、`postgresql.md`、`email.md`、`oss.md`。

所有文件名只使用小写字母、数字和中划线，符合 `^[a-z0-9]+(-[a-z0-9]+)*$`。

## index.json 选择索引

约定库必须维护 `.well-known/agents-snippets/index.json`。该文件只存 AI、Skill、MCP 和后台用于筛选约定的元数据，不存会复制进项目 AGENTS.md 的正文。

约定 Markdown 不要写 YAML frontmatter，也不要写选择标签、适用条件等元数据；这些内容统一写入 `index.json`。

`index.json` 条目格式：

```json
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
```

字段规则：

- `id` 全局唯一，建议格式为 `{category}.{name}`。
- `file` 是相对 `agents-snippets/` 的路径，必须真实存在。
- `category` 必须是 `structure`、`style` 或 `infrastructure`，并与 `file` 的一级目录一致。
- `title` 和 `description` 用于 AI 初筛和后台展示。
- `tags` 用小写英文短词，便于检索。
- `appliesWhen` 记录采用该约定需要满足的项目信号。
- `notFor` 记录明确不适用场景；没有则写空数组。
- `variables` 记录约定正文中的变量名，不带 `{}`。

维护规则：

- 新增约定文件时，必须新增 `index.json` 条目。
- 删除约定文件时，必须删除 `index.json` 条目。
- 移动或重命名约定文件时，必须更新 `file` 和 `id`（如需要）。
- 修改约定适用范围、标题、描述、标签或变量时，必须同步更新对应条目。

## 自包含规则

每个约定文件必须独立可读，不假设其他约定的存在。如果规则依赖另一个服务的约定，在文件内部写明。

## 单一范围规则

每个约定文件必须有明确的适用范围：

- **通用约定**：不依赖特定语言或框架，适用于所有项目。
- **专属约定**：依赖特定语言、框架或服务。

如果一份约定中既有通用规则又有专属规则，拆成两个文件。

例：如果 `naming.md` 中写了"TypeScript 用 camelCase，Go 用 PascalCase"，应拆为 `naming.md`（通用原则）+ `typescript.md` 中补充 TS 特有规则。

## 原文复制规则

约定内容将被原文复制到 AGENTS.md 中，只做变量替换。因此：

- 措辞要面向 AGENTS.md 的读者（开发者 + AI），不要写"本约定说明..."这种元描述。
- 标题层级约定用 `#`，复制到 AGENTS.md 时由 skill 调整为对应层级。
- 每个文件的内容应该可以直接作为 AGENTS.md 的一个章节使用。

## 变量占位符

约定中项目特有的路径、命令、包名使用 `{变量名}` 标注。变量格式：`{snake_case_name}`。

变量在约定末尾的"变量"表格中列出：

```markdown
## 变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `{src_dir}` | `src` | 源码根目录 |
```

## 约定文件结构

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

## 写什么 vs 不写什么

写：

- 该分类特有的约束和约定
- 容易做错的项目特定事实
- 命令、路径、包名的精确要求
- 禁止事项和陷阱

不写：

- 通用编程概念
- 与其他分类的交叉规则（放项目特有 AGENTS.md）
- 空泛建议（"遵循最佳实践"）

## 新建约定流程

1. 确定关注点属于哪个分类（structure / style / infrastructure）。
2. 确定约定是通用的还是专属的。如果同时包含两种，拆成两个文件。
3. 按命名规则选择文件名。
4. 按约定文件结构写作。
5. 在文件中使用的变量必须在"变量"表格中列出。
6. 在 `index.json` 中新增对应条目。
7. 检查 `index.json` 的 `file`、`category`、`variables` 与约定文件一致。
8. 检查内容可以直接作为 AGENTS.md 的一个章节使用。

## 校验清单

- 文件名符合 `^[a-z0-9]+(-[a-z0-9]+)*$`。
- 约定自包含，不假设其他约定存在。
- 约定范围单一（通用或专属，不混合）。
- 变量在"变量"表格中列出。
- `index.json` 包含该约定条目。
- `index.json` 的 `file` 指向真实文件。
- `index.json` 的 `category` 与文件目录一致。
- `index.json` 的 `variables` 与约定文件变量一致。
- 放在正确的分类目录下。
- 没有 YAML frontmatter。
- 没有 `<占位符>`、`[待补充]`、`TODO`。
- 没有 HTML 注释。
- 内容可以直接作为 AGENTS.md 的一个章节使用。
