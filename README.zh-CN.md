<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=190&color=0:0F172A,50:4F46E5,100:06B6D4&text=XY&fontColor=FFFFFF&fontSize=54&fontAlignY=34&desc=AI%20Agent%20%26%20Application%20Engineer&descAlignY=60&descSize=18" alt="XY — AI Agent 与应用工程师" />

[English](README.md) · [**简体中文**](README.zh-CN.md) · [日本語](README.ja.md)

### AI Agent 与应用工程师

**我构建实用的 AI 应用与可靠的 Agent 工作流。**<br />
计算机科学本科生，关注可靠、可控的 AI 系统。

[![GitHub](https://img.shields.io/badge/GitHub-XY--code1-181717?style=flat-square&logo=github)](https://github.com/XY-code1)
[![X](https://img.shields.io/badge/X-@XY__code1-000000?style=flat-square&logo=x)](https://x.com/XY_code1)
[![Email](https://img.shields.io/badge/Email-Contact-2563EB?style=flat-square&logo=gmail)](mailto:xyuzzz123456@gmail.com)

</div>

## 技术方向

`Agent 工程` · `Harness 工程` · `MCP 与工具调用` · `Agent 编排`<br />
`AI 应用后端` · `RAG 与知识检索` · `工作流可靠性` · `AI 安全`

## 技术栈

| 类别 | 技术 |
| --- | --- |
| 编程语言 | Python · TypeScript · JavaScript · Java · C |
| 前端 | React · Next.js · Vite · Tailwind CSS |
| 后端 | FastAPI · Pydantic · SQLAlchemy |
| 数据 | PostgreSQL · JSONB |
| AI 工程 | Agent 工作流 · MCP · 工具调用 · RAG · Provider Adapter |
| 工程化 | Git · GitHub Actions · Docker · pytest · Vitest |

## 精选项目

| 项目 | 项目简介 | 经核验的当前状态 |
| --- | --- | --- |
| **[Exporbit](https://github.com/XY-code1/exporbit)** | AI 外贸商务智能平台，覆盖询盘理解、客户与产品智能、知识研究、证据管理和商务行动建议。 | 全栈原型已实现从询盘到行动的核心流程；文档中的部分生产架构仍处于规划阶段。 |
| **[Nexora](https://github.com/XY-code1/Nexora)** | Local-first 个人知识工作空间，提供用户确认记忆、权限感知 MCP 访问与生命周期审计。 | Core、本地 API、审核 UI、MCP Gateway、安全控制与 Windows 工作流均已实现。 |
| **[AI Live Copilot](https://github.com/XY-code1/AI-Live-Copilot)** | 面向直播的内容智能平台，支持产品研究、竞品分析、结构化脚本生成与事实核验。 | 浏览器工作台及 P1–P6 应用流程已实现；实时语音 Copilot 与桌面封装属于后续工作。 |
| **[Nexora Anna Edition](https://github.com/XY-code1/Nexora-Anna-Edition)** | 面向 Anna AI OS 的轻量记忆应用，包含候选记忆审核、权限级别、最小披露和 APS 持久化。 | 处于功能性重建与本地验证阶段，尚未发布到 Anna App Store。 |
| **[Schedule Guardian](https://github.com/XY-code1/plan-guardian)** | 遵循**观察 → 规划 → 审批 → 执行 → 验证**的日程 Agent。 | 已实现基于模拟日历数据的确定性本地流程；真实 Provider 与持续监控仍在规划中。 |
| **[LvLing Travel Agent](https://github.com/XY-code1/LvLing-Travel-Agent)** | 多城市 AI 旅行 Agent 与数字人平台，包含工具调用、本地 RAG、Provider Adapter 和可追溯回答。 | Web、后端、Agent、检索与 Provider 接入主链路已实现；外部能力需配置相应 Provider。 |

## 开源贡献

以下为按项目分组、已核验合并状态的 Pull Request：

- **[Tencent/teamai-cli](https://github.com/Tencent/teamai-cli)** — 强化命名空间选择、平台菜单、迁移与推送限制等 CLI 输入边界（[#2169](https://github.com/Tencent/teamai-cli/pull/2169)、[#2188](https://github.com/Tencent/teamai-cli/pull/2188)、[#2168](https://github.com/Tencent/teamai-cli/pull/2168)、[#2149](https://github.com/Tencent/teamai-cli/pull/2149)）；澄清团队引用约束（[#2135](https://github.com/Tencent/teamai-cli/pull/2135)、[#2121](https://github.com/Tencent/teamai-cli/pull/2121)）；新增 ZCode 模型 I/O rollout 的只读导入（[#1877](https://github.com/Tencent/teamai-cli/pull/1877)）。
- **[REA](https://github.com/morluto/rea)** — 改进 Windows CLI 测试诊断（[#5019](https://github.com/morluto/rea/pull/5019)），并在生成的 Evidence 中保留浏览器 Bundle 的来源域范围（[#4413](https://github.com/morluto/rea/pull/4413)）。
- **[Future AGI](https://github.com/future-agi/future-agi)** — 在 tracer 通过率中排除未完成解析的评估（[#4409](https://github.com/future-agi/future-agi/pull/4409)）。
- **[Exporbit](https://github.com/XY-code1/exporbit/pulls?q=is%3Apr+is%3Amerged)** — 通过已合并的项目 PR 交付询盘工作台、客户/产品智能、证据化研究、商务行动、部署与可靠性改进。
- **[Nexora](https://github.com/XY-code1/Nexora)** — 新增面向 MCP 记忆搜索的本地 BM25、CJK 与双语检索（[#78](https://github.com/XY-code1/Nexora/pull/78)），以及可轮换、增量验证的审计日志（[#79](https://github.com/XY-code1/Nexora/pull/79)）。

## 研究兴趣

- Agent Harness 与工作流可靠性
- AI Agent 评测与基准测试
- 时间与来源感知的 RAG
- AI 应用安全

## GitHub 活跃度

<p align="center">
  <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=XY-code1&theme=github_dark" alt="XY-code1 GitHub 活跃度" />
</p>

## 联系方式

欢迎交流 AI Agent 工程、可靠工作流与开源协作。<br />
[GitHub](https://github.com/XY-code1) · [X](https://x.com/XY_code1) · [邮箱](mailto:xyuzzz123456@gmail.com)
