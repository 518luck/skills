# 片段拼装规则

本文件处理使用 agents-snippets 片段库拼装项目 AGENTS.md 的任务。采用三层拼装模型：项目类型 → 代码风格 → 基础设施。

## 前置判断：是否适合片段拼装

在执行拼装前，先判断目标 AGENTS.md 的性质：

适合片段拼装的信号：

- 目录角色明确（前端/后端/CLI 等），片段库有对应项目类型。
- 用户明确说"帮我用片段组装"或"帮我初始化"。
- 项目使用了片段库中已有的基础设施（Redis、PG 等）。

不适合片段拼装的信号：

- 目录角色是"混合"，无法归入单一项目类型。
- 项目有独特的架构模式，片段库中没有对应片段。
- 用户说"按项目实际情况写"或"不要用模板"。

判断结果：

- 适合 → 执行本文件的拼装工作流。
- 不适合 → 交给手动定制 reference（`root-agents.md` 或 `nested-agents.md`）。
- 不确定 → 问用户。

## 片段库定位

执行拼装前先定位片段库：

1. 检查当前工作目录下是否存在片段库（默认位置：`.well-known/agents-snippets/`）。
2. 如果不存在，检查环境变量或项目配置中是否指定了片段库路径。
3. 如果片段库不存在，输出提示"片段库不可用，请使用手动定制模式"并中止拼装。
4. 片段库存在时，继续执行后续匹配流程。

## 三层拼装工作流

### 第一层：项目类型匹配（project-types/）

项目类型是拼装的核心，决定项目的结构规则。

匹配流程：

1. 从目录画像获取"目录角色"。
2. 检查片段库 `project-types/` 下是否有对应角色名的子目录。
   - 目录角色是"前端" → 查找 `project-types/frontend/`
   - 目录角色是"后端" → 查找 `project-types/backend/`
   - 目录角色是"CLI" → 查找 `project-types/cli/`
3. 如果有匹配的子目录：
   - 必须包含 `_base.md`（通用结构规则）。
   - 检查子目录下是否有匹配当前框架的细分文件（如 `web-nextjs.md`），有则追加。
   - 如果没有框架匹配的细分文件，只用 `_base.md`。
4. 如果没有匹配的子目录，第一层跳过。

框架匹配规则：

| 项目类型目录 | 细分文件 | 检测条件 |
|-------------|---------|----------|
| `frontend/` | `web-nextjs.md` | 存在 `next.config.*` 且有 `src/` 目录 |
| `frontend/` | `web-vite-react.md` | 存在 `vite.config.*` 且依赖中有 React |
| `frontend/` | `mobile-rn.md` | 依赖中有 `react-native` |

如果片段库中新增了细分文件，此处的匹配规则应同步更新。匹配时读取 `project-types/` 对应子目录的文件列表，不要硬编码。

### 第二层：代码风格匹配（style/）

语言决定代码风格，不影响项目结构。

匹配流程：

1. 从目录画像获取"语言"和"单一/多语言"。
2. **单一语言**：
   - 匹配该语言对应的风格文件（如 `typescript.md`）。
   - 始终匹配通用规范：`naming.md`、`comment.md`。
3. **多语言**：
   - 不匹配任何语言特定风格文件。
   - 只匹配通用规范：`naming.md`、`comment.md`。
   - 语言特定风格留给子目录 AGENTS.md。

匹配时读取 `style/` 目录列表，不要硬编码。

### 第三层：基础设施匹配（infrastructure/）

基础设施是附加规则，与项目类型和语言正交。

匹配流程：

1. 从目录画像获取"依赖的服务"列表。
2. 对每个检测到的服务：
   - 读取 `infrastructure/{service}/_base.md`（必须包含）。
   - 检查是否有匹配当前语言的 `{语言缩写}-{库名}.md`，有则追加。
   - 如果语言+包文件不存在，只用 `_base.md` 并在输出中说明缺失。

匹配时先读取 `infrastructure/` 目录列表获取所有可用服务，再按依赖匹配。

## 变量替换

匹配完成后，读取所有匹配的片段文件并替换变量：

1. 将片段中的 `{变量}` 替换为从项目文件中提取的实际值。
2. 无法自动确定的变量保留为 `{变量名}` 并在输出中列出。

常用变量自动提取逻辑：

| 变量 | 提取来源 |
|------|----------|
| `{src_dir}` | 检测是否存在 `src/` 目录 |
| `{pages_dir}` | 检测 `app/`（App Router）或 `pages/`（Pages Router） |
| `{components_dir}` | 检测 `src/components/` 或 `components/` |
| `{features_dir}` | 检测 `src/features/` 或 `features/` |
| `{shared_dir}` | 检测 `src/shared/` 或 `shared/` |
| `{infrastructure_dir}` | 检测 `src/shared/lib/infrastructure` 或类似目录 |
| `{pkg_manager}` | 检测锁文件（pnpm-lock.yaml → pnpm 等） |
| `{schema_dir}` | 检测 `prisma/schema/schema.prisma` 是否存在 |
| `{generate_cmd}` | 读取 `package.json` 的 scripts |
| `{migrate_cmd}` | 读取 `package.json` 的 scripts |

## 拼装顺序

```markdown
# {项目名} — AI Agent 开发指南

## 项目概览
（从项目文件提取的 1-3 句描述）

## 项目结构
（从实际目录结构生成）

[第一层：项目类型片段]
## 项目结构规则
（project-types/{type}/_base.md 内容）
（匹配的细分文件内容）

[第二层：代码风格片段]
## 代码风格
（style/typescript.md 内容）
（style/naming.md 内容）
（style/comment.md 内容）

[第三层：基础设施片段]
## Redis
（infrastructure/redis/_base.md 内容）
（infrastructure/redis/ts-ioredis.md 内容）

## PostgreSQL
（infrastructure/postgresql/_base.md 内容）
（infrastructure/postgresql/ts-prisma.md 内容）

[项目特有规则]
## 项目特定规则
（从项目文件提取的、片段库无法覆盖的规则）

## 验证命令
（从项目 scripts 提取）

## 子目录 AGENTS.md
（导航，如果项目有子目录 AGENTS.md）
```

## 拼装规则

- 片段内容按原样拼装，不要改写片段的措辞或结构。
- 多个片段之间用一个空行分隔，不要添加额外分隔线。
- 片段的标题层级可能需要调整：如果片段内部用 `#`，拼装到 AGENTS.md 时降为 `##` 或 `###`。
- 变量替换只替换能确定的值；不确定的保留 `{变量名}` 并在输出中说明。
- 如果项目特有规则与片段规则冲突，以项目特有规则为准，并在项目特有规则章节说明覆盖关系。

## 部分拼装

用户可能只需要拼装部分片段（如"只要 Redis 和 PG 的规则"）：

- 只拼装用户指定的片段。
- 未指定的片段不拼装，不提示，不报错。
- 如果用户指定了片段库中不存在的片段，提示并跳过。

## 混合型处理

当目录角色是"混合"时：

1. 如果混合角色可以拆分为主角色 + 附加章节，按主角色拼装，附加章节手动补充。
2. 如果无法确定主角色，不拼装，走手动定制模式。
3. 混合目录的子目录如果各自角色明确，可以独立走片段拼装。

## 验证清单

- 片段库已成功定位且可访问。
- 三层片段按顺序匹配，没有跳层。
- 第一层匹配的 `_base.md` 已包含。
- 第二层多语言时没有匹配语言特定风格文件。
- 第三层每个服务的 `_base.md` 已包含。
- 变量已替换为实际值或明确标注为待补充。
- 没有拼装不相关的片段。
- 项目特有规则与片段规则不重复。
- 拼装后的 AGENTS.md 结构连贯，标题层级正确。
