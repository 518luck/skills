# 前端项目结构约定（FSD 分层）

## 核心原则

前端项目的核心矛盾是"UI 层与业务逻辑的耦合"。好的前端结构将 UI 组件、状态管理、数据获取、路由配置分层解耦，让每个文件职责单一。

## 分层约定

无论使用什么框架，前端项目应遵循以下分层：

```
{src_dir}/
├── {pages_dir}/          # 路由入口 — 只做页面组装，不写业务逻辑
├── {components_dir}/     # UI 组件 — 纯展示，不直接调用 API
├── {features_dir}/       # 业务功能模块 — 按 feature 聚合组件+状态+API
├── {shared_dir}/         # 跨 feature 共享的工具、类型、UI 基础组件
├── {api_dir}/            # API 客户端 — 封装所有后端通信
└── {lib_dir}/            # 第三方服务适配层（基础设施）
```

目录名因框架而异（`app/` vs `pages/`、`src/` vs 无 `src/`），但分层思想不变。

## 路由层规则

路由文件是薄层，只负责：

- 页面入口组件挂载
- 布局定义
- 加载/错误状态声明
- SEO 元数据导出

路由文件中禁止：

- 直接写业务逻辑（状态管理、数据转换）
- 直接调用 API
- 定义可复用组件

业务实现必须委托给 `{features_dir}/` 或 `{components_dir}/` 下的模块。

## 组件规则

- UI 组件（`{components_dir}/`）只接收 props，不直接获取数据。
- 业务组件（`{features_dir}/`）可以组合 UI 组件、调用状态管理、触发 API。
- 组件文件导出一个主组件；辅助函数、类型定义放在同目录或 `shared/`。

## 状态管理

- 全局状态集中管理，放在 `{shared_dir}/` 或专用 store 目录。
- 局部状态（组件内 useState/useReducer）不提取到全局。
- 服务端状态（API 数据）使用数据获取库（React Query、SWR 等），不手动管理 loading/error。

## 数据获取

- 所有 API 调用统一通过 `{api_dir}/` 下的函数，禁止在组件中直接写 fetch/axios。
- API 函数的请求路径和参数在 `{api_dir}/` 中定义，组件只调用函数。
- 后端返回的数据结构转换在 API 层完成，组件接收已转换的数据。

## 禁止事项

- 禁止在路由文件中写业务逻辑或直接访问后端服务。
- 禁止在 UI 组件中直接调用 API 或管理服务端状态。
- 禁止跨 feature 直接引用内部模块；需要共享时提升到 `{shared_dir}/`。
- 禁止在组件文件中定义全局常量或配置；放到 `{shared_dir}/` 或配置文件。

## 变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `{src_dir}` | `src` | 源码根目录 |
| `{pages_dir}` | `app` | 路由目录（Next.js App Router）或 `pages`（Pages Router） |
| `{components_dir}` | `src/components` | UI 组件目录 |
| `{features_dir}` | `src/features` | 业务功能模块目录 |
| `{shared_dir}` | `src/shared` | 跨 feature 共享目录 |
| `{api_dir}` | `src/shared/api` | API 客户端目录 |
| `{lib_dir}` | `src/shared/lib` | 第三方服务适配层目录 |

## 注意事项

- 目录名因框架和项目约定而异，拼装时必须从实际目录结构提取，不要假设默认值。
- 有些项目使用 Feature-Sliced Design（FSD）的 `entities/features/widgets/shared` 分层，此时变量值不同但分层原则一致。
- Monorepo 中的前端包可能在 `packages/` 下，此时 `{src_dir}` 相对于包根目录。
