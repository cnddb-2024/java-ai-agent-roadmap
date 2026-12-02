# 专有名词白名单（融合教程术语解释控制表）

> 配套 `skills/tutorial-fusion.md` 第 12 节使用。随仓库版本化，用户与 agent 均可维护。
> 最后更新：2026-12-03

## 使用规则

1. **已掌握组**：用户明确已懂的术语。生成教程时**不强制解释**（不解释无罪），允许降低解释频率；同一篇教程至多给一次轻量提示。
2. **待观察组**：教程中解释过、待用户确认掌握的术语。**仍按非白名单对待——首次出现必须解释**。
3. **白名单外**（两组皆不在）：首次出现**必须解释，绝无例外**，且必须与已有知识桥接（类比 Java/Spring/MySQL/Redis 生态），自然融入行文，禁止百科式生硬定义。
4. **流转规则**：用户作业 summary 中体现已掌握的「待观察」术语，每日维护运行时移入「已掌握」组并随仓库提交；每篇教程新解释的术语自动进入「待观察」组。
5. 用户背景锚点：8 年 Java 后端（Spring/MySQL/Redis 熟练），Python 入门中，AI Agent 领域新手。

## 已掌握（无需每次解释）

### 后端基础（职业背景，直接使用）

Java, Spring Boot, Spring MVC, Spring 全家桶常见注解（@Autowired/@Service/@Controller 等）, MyBatis, MySQL, Redis, Maven, Gradle, Git, GitHub, RESTful API, JSON, HTTP/HTTPS, MVC, Bean, 依赖注入（DI/IoC）, AOP, 连接池, 索引, 事务, CRUD, JDBC, 单元测试（JUnit/Mockito）, 日志（SLF4J/Logback）, Linux 基础命令, Docker 基础, 面向对象（封装/继承/多态）, 设计模式（单例/工厂/策略等常见）

### AI/LLM 侧（已完成对应作业，2026-07-31 ~ 2026-08-22）

大语言模型（LLM）, Prompt（提示词）, Token, API Key, 流式输出（SSE）, RAG 基本概念（检索增强生成）, Function Calling / Tool Calling（函数调用/工具调用）, LangChain4j 基础（AiServices/@Tool）, Spring AI 基础（ChatClient/ChatModel）, Spring AI Advisor, Spring AI 可观测性（Micrometer/Actuator）, 文档解析（PDFBox/POI/Spring AI ETL）, 文本切分（Chunking/智能切分）, Embedding 基础与选型, 向量数据库基础概念, pgvector 基础, Ollama 本地部署, Python 基础语法/数据结构/OOP/模块包（入门级已练）

## 待观察（解释过或即将学到，仍必须解释）

ReAct, Agent Loop（智能体循环）, ToolCallingManager, ToolExecutionExceptionProcessor, returnDirect, Plan-Execute, Agent vs Workflow, Loop Engineering, MCP, JSON-RPC 2.0, Host/Client/Server（MCP 三层架构）, Tools/Resources/Prompts（MCP 三类能力）, stdio 传输, Streamable HTTP 传输, MCP Inspector, JSON Schema, initialize 握手（MCP 连接生命周期）, Multi-Agent, Supervisor（监督者模式）, Handoffs（交接模式）, Agent-as-Tool, SequentialAgent/ParallelAgent, LlmRoutingAgent, StateGraph/条件边, KeyStrategy（Append/Replace）, outputKey/占位符（Agent 编排）, includeContents/returnReasoningContent, A2A 协议, AgentCard, Planner（规划器）, Executor（执行器）, Replan（重规划）, 执行偏差, Reflection（反思范式）, Provider-Native Structured Output, Orchestrator-Workers, Human-in-the-loop, BM25, RRF（倒数排序融合）, 混合检索, Rerank（重排序）, 上下文组装, Token 预算控制, Lost-in-the-Middle, 引用溯源, Faithfulness（忠实度）, 幻觉/防幻觉, Recall@K, nDCG, LLM-as-Judge, RAG 评测, Milvus, Qdrant, Elasticsearch, tsvector, 全文检索, 向量相似度（余弦/欧氏）, 温度参数（Temperature）, 微调（Fine-tuning）, 多模态, 知识库问答, 技术决策日志（ADR）, Bi-Encoder（双编码器）, Cross-Encoder（交叉编码器）, ScoringModel（评分模型）, ReRankingContentAggregator（重排序内容聚合器）, relevance_score（相关性分数）, ONNX Runtime, QueryAugmenter（查询增强器）, ContextualQueryAugmenter, ContentInjector（内容注入器）, ContentAggregator（内容聚合器）, CompressionQueryTransformer（查询压缩器）, OpenAI 兼容接口, requests/Session（Python HTTP 客户端）, iter_lines, 瞬时错误/永久错误, 指数退避（backoff）, jitter（抖动）, tenacity, 金标集（golden set）, MRR, 分级相关性, RAGAS, Answer Relevancy, Context Precision/Recall, 自一致性（self-consistency）, A/B 对比实验, 结构化输出, 原子陈述（Atomic Statements）, 拒答（Refusal）, 阈值切点, Grounding（接地/依据约束）, DDD 分层, Maven 多模块, CI 门禁（Quality Gate）, Testcontainers, Profile 分层配置, DataFrame, Series, NaN 缺失值, 向量化（Vectorization）, split-apply-combine, transform（广播聚合）, pivot_table（数据透视表）, Simple/MADR 模板, 成本红线（Cost Threshold）, P95 延迟, 加权决策矩阵, 撤销条件, RewriteQueryTransformer（查询重写器）, MessageChatMemoryAdvisor（记忆顾问）, Conversation ID（会话标识）, RetrievalAugmentationAdvisor（检索增强顾问）, MessageWindowChatMemory（滑动窗口记忆）, ChatMemoryRepository（记忆存储仓库）, DecompositionQueryTransformer（查询分解器）, HNSW（分层导航小世界索引）, doc_version（文档版本号）, is_latest（最新版本标记）, 幂等入库, 向量 upsert, content hash（内容哈希）, 先删后增, 蓝绿索引（Blue-Green Index）, alias 切换, HuggingFace Hub, PyTorch, tokenizer（分词器）, input_ids, attention_mask, bfloat16, device_map, normalize_embeddings, DJL（Deep Java Library）, FAISS, pipeline（管道函数）, AutoTokenizer, AutoModel, sentence-transformers, RabbitMQ, 消息队列（MQ）, AMQP, Exchange（交换机）, routing key, Binding, 异步解耦, publisher-confirm/returns, 手动 ACK, prefetch, 幂等消费, 死信队列（DLQ）, TTL, at-least-once 投递语义, RedisVectorStore, 短期记忆/长期记忆, 全量覆盖语义（saveAll）, Jackson, 微服务, 注册中心/服务发现, Nacos, Spring Cloud, OpenFeign/声明式调用, @EnableFeignClients, Spring Cloud LoadBalancer, Ribbon, Gateway 网关, lb://, WebFlux/Mono, Reactor, Flux, 背压（Backpressure）, WebSocket, 令牌桶, 漏桶, RequestRateLimiter, Redis RateLimiter（Redis 令牌桶脚本）, KeyResolver, ServerWebExchange, SpEL, 429 状态码, EventSource, WebClient, JWT, GlobalFilter, bucket4j, TTFT（首 Token 时间）, 限流（Rate Limiting）, 路由断言（Predicate）, GatewayFilter（过滤器）, CircuitBreaker 熔断器, Resilience4J, 滑动窗口计数, 失败率阈值, 慢调用比例, 半开状态, 降级 fallback, fallbackUri, TimeLimiter, CallNotPermittedException, Bulkhead, BOM（依赖清单）

## 维护记录

- 2026-08-22：初始版本。后端基础按职业背景录入；AI 侧按 07-31~08-22 已完成作业录入；待观察组为 Phase1 剩余任务及 Phase2 预计涉及术语。
- 2026-08-23：新增 Rerank / 上下文组装两篇教程解释的 12 个术语至待观察组（Bi-Encoder、Cross-Encoder、ScoringModel、ReRankingContentAggregator、relevance_score、ONNX Runtime、QueryAugmenter、ContextualQueryAugmenter、ContentInjector、ContentAggregator、CompressionQueryTransformer 等）。
- 2026-08-27：新增当日三篇教程解释的 20 个术语至待观察组。引用与防幻觉篇：结构化输出、原子陈述、拒答、阈值切点、Grounding；RAG 评测篇：金标集、MRR、分级相关性、RAGAS、Answer Relevancy、Context Precision/Recall、自一致性、A/B 对比实验；Python requests 篇：OpenAI 兼容接口、requests/Session、iter_lines、瞬时错误/永久错误、指数退避、jitter、tenacity。
- 2026-09-15：新增当日三篇教程解释的 17 个术语至待观察组。生产级工程化篇：DDD 分层、Maven 多模块、CI 门禁、Testcontainers、Profile 分层配置；pandas 篇：DataFrame、Series、NaN 缺失值、向量化、split-apply-combine、transform、pivot_table；Rerank 决策日志篇：Simple/MADR 模板、成本红线、P95 延迟、加权决策矩阵、撤销条件。
- 2026-09-16：新增当日三篇教程解释的 30 个术语至待观察组。多轮对话 RAG 篇：RewriteQueryTransformer、MessageChatMemoryAdvisor、Conversation ID、RetrievalAugmentationAdvisor、MessageWindowChatMemory、ChatMemoryRepository、DecompositionQueryTransformer；知识库增量更新篇：HNSW、doc_version、is_latest、幂等入库、向量 upsert、content hash、先删后增、蓝绿索引、alias 切换；Python transformers 篇：HuggingFace Hub、PyTorch、tokenizer、input_ids、attention_mask、bfloat16、device_map、normalize_embeddings、DJL、FAISS、pipeline、AutoTokenizer、AutoModel、sentence-transformers。
- 2026-10-14：新增当日三篇教程解释的 28 个术语至待观察组。RabbitMQ 异步入库篇：RabbitMQ、消息队列（MQ）、AMQP、Exchange、routing key、Binding、异步解耦、publisher-confirm/returns、手动 ACK、prefetch、幂等消费、死信队列（DLQ）、TTL、at-least-once 投递语义；Redis 会话记忆篇：RedisVectorStore、短期记忆/长期记忆、全量覆盖语义（saveAll）、Jackson；SpringCloud 微服务篇：微服务、注册中心/服务发现、Nacos、Spring Cloud、OpenFeign/声明式调用、@EnableFeignClients、Spring Cloud LoadBalancer、Ribbon、Gateway 网关、lb://、WebFlux/Mono。
- 2026-12-01：新增当日两篇教程解释的 15 个术语至待观察组（Agent/ReAct/MCP 术语保留，Agent 泛称已随任务完成移入 AI/LLM 已掌握组的语义范畴不再单列）。ReAct 篇：Agent Loop（智能体循环）、ToolCallingManager、ToolExecutionExceptionProcessor、returnDirect、Plan-Execute、Agent vs Workflow、Loop Engineering；MCP 篇：JSON-RPC 2.0、Host/Client/Server（MCP 三层架构）、Tools/Resources/Prompts（MCP 三类能力）、stdio 传输、Streamable HTTP 传输、MCP Inspector、JSON Schema、initialize 握手（MCP 连接生命周期）。
- 2026-12-02：新增当日两篇教程解释的 20 个术语至待观察组。Multi-Agent 篇：Multi-Agent、Supervisor（监督者模式）、Handoffs（交接模式）、Agent-as-Tool、SequentialAgent/ParallelAgent、LlmRoutingAgent、StateGraph/条件边、KeyStrategy（Append/Replace）、outputKey/占位符（Agent 编排）、includeContents/returnReasoningContent、A2A 协议、AgentCard；Plan-Execute 篇：Planner（规划器）、Executor（执行器）、Replan（重规划）、执行偏差、Reflection（反思范式）、Provider-Native Structured Output、Orchestrator-Workers、Human-in-the-loop（结构化输出/Token 预算/Plan-Execute 已在组内不重复录入）。
- 2026-12-03：新增当日两篇教程解释的 28 个术语至待观察组。流式 SSE+令牌桶限流篇：Reactor、Flux、背压（Backpressure）、WebSocket、令牌桶、漏桶、RequestRateLimiter、Redis RateLimiter（Redis 令牌桶脚本）、KeyResolver、ServerWebExchange、SpEL、429 状态码、EventSource、WebClient、JWT、GlobalFilter、bucket4j、TTFT（首 Token 时间）、限流（Rate Limiting）（WebFlux/Mono、Gateway 网关已在组内不重复录入）；项目1 Gateway 熔断降级篇：路由断言（Predicate）、GatewayFilter（过滤器）、CircuitBreaker 熔断器、Resilience4J、滑动窗口计数、失败率阈值、慢调用比例、半开状态、降级 fallback、fallbackUri、TimeLimiter、CallNotPermittedException、Bulkhead、BOM（依赖清单）（令牌桶已在流式篇录入不重复）。
