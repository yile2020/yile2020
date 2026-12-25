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

[在线演示](https://fra.qihanglabs.com) · [文档](https://yile2020.github.io/fastapi-react-admin/)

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

<table>
  <tr>
    <td nowrap><b>Agent</b></td>
    <td><kbd>LangGraph</kbd> <kbd>pydantic-ai</kbd> <kbd>LangChain</kbd> <kbd>MCP 网关</kbd> <kbd>Tool Calling</kbd> <kbd>沙箱执行</kbd> <kbd>写操作预演 + 人工确认</kbd> <kbd>调用审计</kbd> <kbd>会话记忆压缩</kbd></td>
  </tr>
  <tr>
    <td nowrap><b>RAG</b></td>
    <td><kbd>Milvus</kbd> <kbd>Embedding</kbd> <kbd>按文档结构分块</kbd> <kbd>稠密 + 稀疏多路检索</kbd> <kbd>OCR 文档解析</kbd></td>
  </tr>
  <tr>
    <td nowrap><b>AI 协作开发</b></td>
    <td><kbd>Claude Code</kbd> <kbd>Codex</kbd> <kbd>Agent Skills</kbd> <kbd>CLAUDE.md / AGENTS.md</kbd></td>
  </tr>
  <tr>
    <td nowrap><b>后端 · Python</b></td>
    <td><kbd>FastAPI</kbd> <kbd>Pydantic 2</kbd> <kbd>SQLAlchemy 2（async）</kbd> <kbd>Alembic</kbd> <kbd>Celery</kbd> <kbd>Procrastinate</kbd> <kbd>Django / DRF</kbd></td>
  </tr>
  <tr>
    <td nowrap><b>后端 · Java</b></td>
    <td><kbd>Java 17</kbd> <kbd>Spring Boot 3</kbd> <kbd>Spring Security</kbd> <kbd>MyBatis-Plus</kbd> <kbd>Sa-Token</kbd></td>
  </tr>
  <tr>
    <td nowrap><b>前端</b></td>
    <td><kbd>React 19</kbd> <kbd>Vue 3</kbd> <kbd>TypeScript</kbd> <kbd>Vite</kbd> <kbd>TanStack</kbd> <kbd>Tailwind CSS</kbd> <kbd>shadcn/ui</kbd> <kbd>zustand</kbd> <kbd>Pinia</kbd> <kbd>Tiptap</kbd> <kbd>Astro</kbd> <kbd>GSAP</kbd></td>
  </tr>
  <tr>
    <td nowrap><b>可视化</b></td>
    <td><kbd>ECharts</kbd> <kbd>AntV X6</kbd> <kbd>GoJS</kbd> <kbd>AG-Grid</kbd></td>
  </tr>
  <tr>
    <td nowrap><b>多端</b></td>
    <td><kbd>Electron</kbd> <kbd>Expo / React Native</kbd> <kbd>小程序</kbd></td>
  </tr>
  <tr>
    <td nowrap><b>数据与存储</b></td>
    <td><kbd>PostgreSQL</kbd> <kbd>SQL Server</kbd> <kbd>MySQL</kbd> <kbd>KingbaseES</kbd> <kbd>MongoDB</kbd> <kbd>Redis</kbd> <kbd>S3 对象存储</kbd></td>
  </tr>
  <tr>
    <td nowrap><b>架构</b></td>
    <td><kbd>审批流引擎</kbd> <kbd>RBAC + 行级数据权限</kbd> <kbd>OAuth2 / OIDC</kbd> <kbd>事务性 Outbox</kbd> <kbd>Socket.IO 实时推送</kbd> <kbd>微前端</kbd> <kbd>Monorepo（pnpm + turbo）</kbd></td>
  </tr>
  <tr>
    <td nowrap><b>工程与测试</b></td>
    <td><kbd>Docker</kbd> <kbd>GitHub Actions</kbd> <kbd>GitLab CI</kbd> <kbd>OpenTelemetry</kbd> <kbd>Prometheus</kbd> <kbd>uv / ruff</kbd> <kbd>pytest</kbd> <kbd>Playwright</kbd></td>
  </tr>
</table>

<br/>

## 📊 GitHub 活动

<img src="./assets/stats.svg" width="100%" alt="GitHub 活动：近一年贡献、Commit、Pull Request、Star、Fork 与贡献热力图（每日自动更新）"/>

<br/>

<img src="./assets/footer.svg" width="100%" alt="热爱挑战，探究极致。"/>
