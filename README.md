# 校园生活通

“校园生活通”是 AI 辅助编程课程的期末作业，整合课程表、自习室查询和二手书信息板三个模块。项目采用前后端分目录 Monorepo 结构（根目录 npm workspaces 统一管理）：前端使用 Vue 3 + TypeScript（MVVM 分层），后端基于 Cloudflare Workers，存储使用 D1、KV 和 R2。

## 目录结构

```text
finalwork/
├─ .editorconfig    编辑器格式规范
├─ .gitignore       Git 忽略规则
├─ .nvmrc           Node 基线版本（22.14.0）
├─ AGENTS.md        项目入口指引与协作约束
├─ README.md        项目说明
├─ package.json     根 npm workspaces 与统一脚本
├─ docs/            需求、技术栈、分工、实现计划与执行方案
├─ frontend/        Vue 3 + TS + Vite + Tailwind 前端工程（T0-1 骨架）
└─ worker/          Cloudflare Workers 后端（源码、D1 迁移、种子数据与绑定配置）
```

## 当前进度

- 后端（`worker/`）已完成阶段 0～5 的必做接口与数据隔离专项验证，包含账号鉴权、课程、教室与占用分布、二手书、收藏、学期配置、个人偏好、封面上传与读取、备份导出/导入/清空接口。
- 前端（`frontend/`）已完成 T0-1 工程骨架初始化，阶段 1 公共框架与业务页面待实现。
- 验证记录见 [docs/tech-stack-plan.md](docs/tech-stack-plan.md) 第 10 节。

## 本地运行

项目基线 Node 版本为 `22.14.0`，`worker/package.json` 已将 `wrangler` 锁定为 `4.170.0`（4.172.1 要求 Node ≥ 22.19.0）。以下命令均在仓库根目录执行：

```bash
# 安装全部工作区依赖
npm install

# 应用本地 D1 迁移
npm run worker:migrate:local

# 启动后端本地开发服务（http://127.0.0.1:8787）
npm run dev:worker

# 启动前端开发服务（http://127.0.0.1:5173，/api 代理到 8787）
npm run dev:frontend

# 前后端类型检查
npm run typecheck

# 前端构建
npm run build

# 后端打包检查（不实际部署）
npm run worker:deploy:dry
```

`worker/wrangler.toml` 中 D1 的 `database_id` 与 KV 的 `id` 当前为占位值，Cloudflare 账号就绪后创建对应资源并替换。调整绑定后执行 `npm run worker:types` 并提交 `worker/worker-configuration.d.ts`。

## 文档入口

- [AGENTS.md](AGENTS.md)：项目规则、约束与文档目录。
- [docs/tech-stack.md](docs/tech-stack.md)：技术栈与架构约束。
- [docs/common.md](docs/common.md)：公共基础功能与数据划分边界。
- [docs/interactions.md](docs/interactions.md)：通用交互规则与边界场景。
- [docs/schedule.md](docs/schedule.md)、[docs/classroom.md](docs/classroom.md)、[docs/books.md](docs/books.md)：三个模块的功能说明。
- [docs/team.md](docs/team.md)：四人团队分工与协作约定。
- [docs/implementation-plan.md](docs/implementation-plan.md)：实现计划。
- [docs/tech-stack-plan.md](docs/tech-stack-plan.md)：技术栈职责细化与执行方案。


1
