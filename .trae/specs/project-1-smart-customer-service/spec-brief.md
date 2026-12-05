# 实战 Spec 启动包：智能客服项目（含项目 1 微服务化改造）

> 由每日维护（SKILL.md 步骤 7.0 切入动作）于 2026-12-05 生成。执行体：用户人工启动的强模型实战会话（按 skills/spec-driven-project.md 规范执行）。本文件只读，缺项或歧义须向用户澄清，禁止自行臆断补齐。

## 1. 项目名与学习考核目标（照抄注册表 acceptance，逐条列出）

项目 ID：`project-1-smart-customer-service`（注册表名：智能客服项目（含项目 1 微服务化改造）），phase=2，kind=code。

1. 意图路由 + 多轮记忆 + 流式 SSE + 工具调用的可运行智能客服 demo（微服务架构，基于 springai2-demo 架构版本 Spring AI 2.0.1 GA）；
2. 独立 GitHub 仓库含 README / 架构选型文档 / ADR / 验收报告；
3. 能口述项目架构决策（选型理由 / 放弃了什么 / 代价是什么）。

## 2. 前置知识清单 + 已学教程索引（prerequisites 逐项 → assignments/ 教程路径）

| # | 前置主题（匹配关键词） | 完成凭证（飞书任务） | 已学教程路径 |
|---|---|---|---|
| 1 | 意图路由（SpringCloud 微服务） | 0fa7ef57 SpringCloud 微服务基础实战：Nacos + Gateway + OpenFeign（2026-12-03 完成） | assignments/2026-10-14/springcloud-microservice-basics/SpringCloud-微服务基础实战：Nacos-注册中心-+-Gateway-网关-+-OpenFeign.html |
| 2 | 多轮记忆（Redis 会话记忆与缓存） | 4642a9f0 Redis 会话记忆与缓存实战（完成） | assignments/2026-10-14/redis-chatmemory-cache/Redis-会话记忆与缓存实战：Spring-AI-ChatMemory-持久化到-Redis-+-会话状态缓存.html |
| 3 | 流式（流式输出 SSE/令牌桶限流） | ff5b5d22 流式输出 SSE 与令牌桶限流实战（完成） | assignments/2026-12-03/streaming-sse-token-bucket/流式输出-SSE-与令牌桶限流实战：Spring-AI-ChatClient-流式接口.html |
| 4 | 工具调用（ReAct Agent 实战） | 084bb411 ReAct Agent 实战：Spring AI Tool-Calling Loop（完成） | assignments/2026-12-01/react-agent-tool-calling-loop/ReAct-Agent-实战：Spring-AI-Tool-Calling-Loop-实现-思考-行动-观察-循环-+.html |
| 5 | MCP（MCP 协议实战） | a63ae1ea MCP 协议实战：Spring AI 写 MCP Server（完成） | assignments/2026-12-01/mcp-server-spring-ai/MCP-协议实战：Spring-AI-1.1.x-写一个能被任意客户端调用的-MCP-Server（Phase2-差异化.html |
| 6 | 异步（RabbitMQ 异步文档入库） | c3902111 RabbitMQ 异步文档入库实战（完成） | assignments/2026-10-14/rabbitmq-async-ingest/RabbitMQ-异步文档入库实战：消息队列解耦文档解析与向量入库-+-幂等消费-+-失败重试（Phase2-中间件补齐.html |
| 7 | 追踪（Micrometer 全链路追踪） | 0ed5d4f8 Micrometer 全链路追踪实战（2026-12-04 完成） | assignments/2026-12-04/micrometer-observability-tracing/Micrometer-全链路追踪实战：Spring-AI-Observation-接入-gen_ai-指标-+-Trac.html |

配套贯穿线决策日志（架构选型参照）：决策日志 #01（向量库选型）/ #02（Rerank 选型）/ #03（生产级五层升级评估）/ #04（微服务拆分边界 + 熔断限流选型 Gateway+Resilience4j vs Sentinel），见 assignments/ 各日期目录与技术决策日志篇教程。

## 3. 架构与选型要求（路线图第七节参考项目 3-5 个及其技术栈）

从路线图第七节「生产级项目实战清单」提取，按与本项目的相关度排序：

1. **spring-al-alibaba-customer**[15]（企业级客服，最直接参照）：Spring AI Alibaba + pgvector + tsvector；学习重点 = 意图识别路由、混合检索、两层记忆、自适应 rerank；面试考点 = 智能客服设计、混合检索。
2. **agent-openai-java-banking-assistant**[38]（Azure 官方多 Agent 参照）：Java + LangChain4j + Spring Boot + Azure OpenAI + React SPA；学习重点 = Multi-Agent Supervisor 架构（Agent Router 意图识别路由到领域 Agent）、业务 API 通过 MCP tools 暴露给 Agent。
3. **agent-long-term-memory-with-spring-ai**[39]（Redis 官方记忆方案）：Java + Spring AI + Redis（ChatMemory + RedisVectorStore）+ Docker Compose；学习重点 = 短期记忆（ChatMemory）+ 长期记忆双存储架构、双 Advisor 记忆增强。
4. **knowledgeops-agent**[16]（生产级平台，demo→生产差距最佳参照）：Spring AI + MySQL/Redis/RabbitMQ + OTel/Micrometer + Prometheus/Grafana/Loki/Tempo；学习重点 = Agent 工作流状态机、Redis Stream/RabbitMQ 异步入库（幂等键 + 重试 + DLQ）、评测与引用溯源。
5. **spring-ai-alibaba-multi-agent-demo**[41]（Nacos 分布式多智能体 Demo）：Spring AI Alibaba Agentic API + Nacos 3.1（A2A 注册中心）；学习重点 = Supervisor 按对话属性委派领域 Agent、Nacos Agent Registry 动态发现。

架构要求：微服务架构（沿用已学的 Nacos 注册中心 + Spring Cloud Gateway 网关 + OpenFeign 声明式调用 + Resilience4j 熔断限流体系，见决策日志 #04）；意图路由、多轮记忆、流式 SSE、工具调用四大能力必须全部落地且可运行演示。

## 4. 版本基线（硬性约束）

- Spring AI 锚定 **springai2-demo 架构版本（Spring AI 2.0.1 GA）**；对齐凭证：`docs/springai-official/_manifest.txt`（aligned: 2.0.1，latest GA verified via Maven metadata 2026-10-17；2.1.0-M1 milestone 不算）。
- Spring AI 相关代码一律基于 2.0.1 GA API；版本/能力断言走三级验证链（本地镜像 docs/springai-official/ → 官网抓取 → jar 实证，规则见 task-generation.md 原则 3）。
- 立项三问（框架能力类选型必答）：当前版本有什么 / 更高 GA 版本有什么（M 里程碑不算）/ 为什么不用更高版本。

## 5. 产出规范（独立 GitHub 仓库，不在路线图仓库内）

```
<project-repo>/
├── README.md                    # 项目简介、架构图、快速启动、验收对照表
├── docs/
│   ├── architecture.md          # 架构设计：选型对比（含立项三问）、模块划分、数据流
│   ├── adr/                     # 决策记录：每次技术选型记"为什么选它/放弃了什么/代价是什么"
│   └── acceptance.md            # 验收报告：逐条对照 acceptance + 学习考核目标自查结论
└── <源码>                       # 按 architecture.md 的模块划分组织
```

完成后：独立仓库 push 到 GitHub → `repo_url` 记入 `.trae/study_mode.json` 项目条目（status=completed、completed_at=当日）→ 下一次每日维护自动执行切出动作恢复 knowledge 模式。

## 6. 学习考核映射表（验收条目 ↔ 路线图验收标准 ↔ 面试题梯队）

| 验收条目 | 路线图验收标准/考点 | 面试题梯队（第八节） |
|---|---|---|
| 意图路由（微服务架构） | 智能客服设计、LLM 网关治理 | 第一梯队：Spring Cloud Gateway 承接 AI 应用流量的网关治理（LLM 网关）；Agent vs Workflow + 混合架构 |
| 多轮记忆 | 记忆工程实践 | 第一梯队：Agent 记忆系统设计；Redis 核心原理与缓存一致性治理（AI 应用缓存/会话记忆场景） |
| 流式 SSE | SSE/Flux 选型、令牌桶限流 | 第一梯队：Spring Cloud Gateway 网关治理（淘天"SSE 为啥不用 Flux"追问） |
| 工具调用 | 工具调用机制与训练原理 | 第一梯队：Function Calling 全链路与训练原理；Agent Loop 可靠性治理；MCP vs Function Call 本质区别 |
| MCP 工具暴露 | MCP 协议工程化 | 第一梯队：MCP vs Function Call 本质区别（协议标准化 vs 模型能力 + Host/Client/Server 三层） |
| 异步文档入库 | 消息可靠性四保障 | 第一梯队：AIGC 异步任务处理架构：MQ 解耦文档入库与消息可靠性 |
| 多 Agent 协作（可选增强） | Supervisor 委派与失效治理 | 第一梯队：Skill vs 子 Agent 能力边界与多 Agent 失效治理 |
| 架构口述 | 选型理由/放弃了什么/代价是什么 | 第二、三梯队 + 决策日志 #01–#04 体系 |
