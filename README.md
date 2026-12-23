<div align="center">

<img src="./assets/hero.svg" width="100%" alt="壹樂 · Jerry —— 全栈工程师，把 AI Agent 做进真实业务 · 深圳"/>

<br/>

<a href="mailto:ita201125@gmail.com"><img src="https://img.shields.io/badge/Email-0c1222?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>

</div>

<br/>

### 👋 你好，我是壹樂

我做能在真实业务里用起来的 AI Agent：**能调工具，守得住权限，算得清成本**。坐标深圳。

> Agent 能做的事，不该超过正在用它的那个人。

- 🔭 **现在**：用 LangGraph + pydantic-ai 做 Agent 平台（MCP 网关 · 沙箱执行 · Milvus 知识库检索），后端 FastAPI / Spring Boot 3，前端 React 19 / Vue 3
- 🤖 **工作方式**：Claude Code / Codex 是日常搭档，项目约定和踩坑记录写进 AGENTS.md 与 Agent Skills，让 Agent 按规矩干活
- 💌 **联系**：[ita201125@gmail.com](mailto:ita201125@gmail.com)

<br/>

## 📌 代表作

### [fastapi-react-admin](https://github.com/yile2020/fastapi-react-admin) <img src="https://img.shields.io/github/stars/yile2020/fastapi-react-admin?style=flat-square&color=0c1222" alt="stars"/>

为 AI 协作设计的中后台底座，Web、桌面、手机在一个仓库里。

- **AI 不越权**：外部 Agent 经 MCP 以当前登录人的身份调工具；写操作先预演，本人确认才执行，全程留审计
- **权限细到数据行**：同一张表，每个人只看得到自己该看的
- **改动有兜底**：1600+ 条测试连真实数据库、跑真实浏览器，[测试报告公开](https://yile2020.github.io/fastapi-react-admin/e2e/)

[在线演示](https://fra.wubunan.com) · [文档](https://yile2020.github.io/fastapi-react-admin/)

**也在维护**：[agent-skills](https://github.com/yile2020/agent-skills)（我自己在用的 Agent Skills） · [helper-scripts](https://github.com/yile2020/helper-scripts)（24 个油猴脚本）

<br/>

## 🧭 我怎么做 Agent

- **权限跟着人走**：工具调用受当前用户的功能权限和数据范围约束，不给 Agent 单独开后门
- **写操作留给人确认**：预演 → 确认 → 执行 → 审计，每一步都查得到
- **检索和成本一起管**：按文档结构分块，稠密 + 稀疏多路检索；长会话自动压缩记忆，控制 Token
- **规矩写给 Agent 看**：约定按目录拆开，改到哪里就读到哪一份

<br/>

## 🛠️ 技术栈

<div align="center">

<img src="https://img.shields.io/badge/Claude_Code-0c1222?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code"/>
<img src="https://img.shields.io/badge/Codex-0c1222?style=for-the-badge" alt="Codex"/>
<img src="https://img.shields.io/badge/MCP-0c1222?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="MCP"/>
<img src="https://img.shields.io/badge/pydantic--ai-0c1222?style=for-the-badge&logo=pydantic&logoColor=white" alt="pydantic-ai"/>
<br/><br/>
<img src="https://skillicons.dev/icons?i=py,fastapi,django,java,spring,ts,react,vue,vite,tailwind&theme=dark" alt="语言与框架"/>
<br/>
<img src="https://skillicons.dev/icons?i=electron,postgres,mysql,mongodb,redis,docker,gitlab,githubactions,linux&theme=dark" alt="数据与工程化"/>

</div>

<br/>

| | |
| :-- | :-- |
| **Agent** | `LangGraph` `pydantic-ai` `LangChain` `MCP 网关` `Tool Calling` `沙箱执行` `写操作预演 + 人工确认` `调用审计` `会话记忆压缩` |
| **RAG** | `Milvus` `Embedding` `按文档结构分块` `稠密 + 稀疏多路检索` `OCR 文档解析` |
| **AI 协作开发** | `Claude Code` `Codex` `Agent Skills` `CLAUDE.md / AGENTS.md 分层上下文` |
| **后端 · Python** | `FastAPI` `Pydantic 2` `SQLAlchemy 2（async）` `Alembic` `Celery` `Procrastinate` `Django / DRF` |
| **后端 · Java** | `Java 17` `Spring Boot 3` `Spring Security` `MyBatis-Plus` `Sa-Token` |
| **前端** | `React 19` `Vue 3` `TypeScript` `Vite` `TanStack Router / Query / Table` `Tailwind CSS` `shadcn/ui` `zustand` `Pinia` `Tiptap` `Astro` `GSAP` |
| **可视化** | `ECharts` `AntV X6` `GoJS` `AG-Grid` |
| **多端** | `Electron` `Expo / React Native` `小程序` |
| **数据与存储** | `PostgreSQL` `SQL Server` `MySQL` `KingbaseES` `MongoDB` `Redis` `S3 对象存储` |
| **架构** | `审批流引擎` `RBAC + 行级数据权限` `OAuth2 / OIDC` `事务性 Outbox` `Socket.IO 实时推送` `微前端` `Monorepo（pnpm + turbo）` |
| **工程与测试** | `Docker` `GitHub Actions` `GitLab CI` `OpenTelemetry` `Prometheus` `uv / ruff` `pytest` `Playwright` |

<br/>

## 📊 GitHub 活动

<img src="./assets/stats.svg" width="100%" alt="GitHub 活动：近一年贡献、Commit、Pull Request、Star、Fork 与贡献热力图（每日自动更新）"/>

<br/>

<img src="./assets/footer.svg" width="100%" alt="热爱挑战，探究极致。"/>
