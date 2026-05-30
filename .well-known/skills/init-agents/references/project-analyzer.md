# 项目分析器

本文件负责扫描项目结构并输出"项目画像"，供 SKILL.md 根据画像决定生成策略。只做分析和判断，不做生成。

## 扫描流程

### 第一步：扫描技术栈

读取以下文件判断项目使用的技术：

1. 包管理文件：`package.json`、`go.mod`、`pyproject.toml`、`Cargo.toml`、`pom.xml`、`build.gradle` 等。
2. 目录结构：列出顶层和第二层目录，判断组织方式。
3. 配置文件：框架配置（`next.config.*`、`nuxt.config.*`、`nest-cli.*` 等）、工具配置（lint、test、CI）。

从扫描结果判断项目类型：

| 项目类型 | 判断依据 |
|---------|---------|
| 前端 | 依赖中有 React / Vue / Angular / Svelte 等，或目录中有 `src/` + 前端框架配置 |
| 后端 | 依赖中有 Express / NestJS / FastAPI / Spring Boot 等，或目录中有 `app/api/` + 服务端代码 |
| 包/库 | `package.json` 中没有 `main`/`scripts.start` 但有 `build`/`exports`，或目录中有 `src/index.ts` + `rollup`/`vite` 构建配置 |
| SDK | 目录中有 `examples/`、`docs/`，包名包含 `sdk`、`client` 等 |
| 插件 | 目录中有 `manifest.json`、`plugin.xml` 或类似插件描述文件 |
| 硬件/IoT | 依赖中有串口/GPIO/嵌入式相关库，或目录中有 `firmware/`、`hardware/` |
| 混合 | 检测到多种类型特征同时存在 |

### 第二步：判断复杂度

根据第一步的扫描结果，将项目分为三种复杂度：

**simple（单一项目）：**

- 检测到且仅检测到一种项目类型。
- 例如：纯前端、纯后端、纯包。

**mixed（混合项目）：**

- 检测到两种或以上项目类型融合在一起。
- 例如：Next.js 项目（前端 + 后端 + API）、monorepo（多个包）。
- 前后端使用不同语言时也属于混合。

**complex（超大型项目）：**

- 目录层级极深（4 层以上都有独立功能）。
- 多个独立子系统共存。
- AI 无法在合理时间内完成准确分析。

### 第三步：输出项目画像

按以下格式输出，供 SKILL.md 路由使用：

```markdown
## 项目画像

复杂度：<simple | mixed | complex>
项目类型：<前端 | 后端 | 包 | SDK | 插件 | 硬件 | 混合: 前端+后端 | ...>
语言：<TypeScript | Go | Python | Java | 混合: TS+Python | ...>
检测到的架构：<FSD | Next.js App Router | 普通 src | monorepo | 未知 | 空（新项目）>
检测到的依赖：<redis, prisma, resend, ... | 无>
片段匹配结果：<匹配到的片段列表 | 无匹配>

推荐策略：
- 生成方式：<snippets-assembler | root-agents | 询问用户>
- 代码风格：<统一到根目录 | 按语言拆分 | 仅通用规则到根目录>
```

## 按复杂度的处理逻辑

### simple（单一项目）

1. 检测架构模式：扫描目录结构，对照片段库 `architecture/` 下的可用片段。
   - 匹配到明确架构（如检测到 FSD 的 `entities/features/widgets/shared` 目录结构）→ 自动使用对应片段，不问用户。
   - 无法判断架构但项目已有代码 → 列出片段库中可选的架构片段，让用户选择。
   - 项目是空的（刚创建，没有源代码）→ 列出片段库中可选的架构片段，让用户选择。
2. 代码风格：从片段库 `style/` 按检测到的语言匹配。
3. 基础设施：从片段库 `infrastructure/` 按检测到的依赖匹配。
4. 推荐策略：生成方式 = `snippets-assembler`。

### mixed（混合项目）

1. 检查片段库 `architecture/` 下是否有完全匹配当前项目组合的片段。
   - 有完全匹配 → 使用，不问用户。
   - 无完全匹配 → 推荐策略：生成方式 = `root-agents`（从项目文件推导）。
2. 代码风格处理：
   - 单一语言（如前后端都是 TypeScript）→ 代码风格统一到根目录。
   - 多种语言 → 仅将通用规则（如 `naming.md`、`comment.md`）放到根目录，语言特定规则（如 `typescript.md`、`go.md`）留给子目录 AGENTS.md。
3. 子目录分析：如果混合项目的子目录各自是单一类型（如 `src/frontend/`、`src/backend/`），则子目录可以按 simple 逻辑走 `snippets-assembler`。
4. 推荐策略：根目录 = `root-agents`，子目录按情况 = `snippets-assembler` 或 `nested-agents`。

### complex（超大型项目）

1. 不自动决定策略。
2. 输出项目画像后，停下来问用户："项目结构较复杂，检测到以下特征：<列出检测到的类型和架构>。希望怎样组织 AGENTS.md？"
3. 根据用户回答决定策略。

## 架构匹配规则

对照片段库 `architecture/` 目录下的文件判断架构：

| 架构片段 | 检测条件 |
|---------|---------|
| `nextjs-thin-route.md` | 存在 `next.config.*` 且有 `src/` 目录 |
| `fsd/react.md` | `src/` 下同时存在 `entities/`、`features/`、`shared/` 中的至少两个 |
| 其他 | 按片段文件的描述和实际目录结构对比 |

如果片段库中新增了架构片段，此处的匹配规则应同步更新。匹配时读取 `architecture/` 目录列表，不要硬编码。

## 代码风格匹配规则

对照片段库 `style/` 目录下的文件：

| 风格片段 | 检测条件 |
|---------|---------|
| `typescript.md` | 依赖中有 TypeScript 或 `.ts` 文件存在 |
| `go.md` | 存在 `go.mod` |
| `naming.md` | 始终匹配（通用规则） |
| `comment.md` | 始终匹配（通用规则） |

如果片段库中新增了风格片段，此处的匹配规则应同步更新。匹配时读取 `style/` 目录列表，不要硬编码。

## 基础设施匹配规则

对照片段库 `infrastructure/` 目录下的子目录：

| 服务 | 检测条件 |
|------|---------|
| Redis | 依赖中有 `ioredis`、`redis`、`go-redis`、`jedis` 等 |
| PostgreSQL | 依赖中有 `prisma`、`typeorm`、`gorm`、`mybatis` 等 |
| Email | 依赖中有 `resend`、`nodemailer`、`react-email` 等 |

匹配时先读取 `infrastructure/` 目录列表获取所有可用服务，再按依赖匹配。每个匹配到的服务，先取 `_base.md`，再按检测到的语言匹配对应的 `{语言缩写}-{库名}.md`。

## 验证清单

- 项目类型判断有依据（从实际文件和依赖推导，不是猜测）。
- 复杂度判断合理。
- 架构匹配基于实际目录结构。
- 片段匹配结果列出所有匹配的文件路径。
- 推荐策略明确（生成方式 + 代码风格处理）。
