# 方案：知识学习 ↔ 实战项目双模式状态机 + spec 驱动实战流程（study-anything 通用化预备）

## 一、总结

1. **持久化配置 `.trae/study_mode.json`（核心交付物）**：`mode` 双模式状态（`knowledge` 小知识点学习 / `project` 实战项目）+ 全局项目注册表 + 判定规则所需字段。AI 每日维护运行时读取后能稳定、无歧义地判断当前该做什么、不该做什么。
2. **触发机制（灵活，非计数）**：进入实战的唯一判据 = 项目注册表中该项目的 `prerequisites`（前置知识任务）全部 completed 且验收自查通过。项目数量少而精（本路线图共 2 个：生产级 RAG 项目已完成、智能客服项目待触发）。"不会一直学不实战"由 Phase 7.3.6 验收门控兜底（项目是 Phase 验收项，不做完不推进 Phase）。
3. **实战模式行为**：冻结小知识点任务产出（不拆解新知识点任务、不生成知识点教程、窗口维护暂停、既有活跃任务冻结存档）；产出一份《实战 Spec 启动包》；实战本身由**更强的 AI 模型会话（人工启动）**按 spec 流程一次性产出完整项目：独立 GitHub 仓库 + 架构/选型文档归档 + 验收报告，产出必须符合学习考核目标（路线图验收标准）。
4. **实战结束恢复**：项目 `status=completed` 写回配置 → 解冻知识点任务 → 重锚定滑动窗口 → 恢复 knowledge 模式拆解与教程生成，Phase 门控照常。
5. **通用化预备（本次不建新仓库）**：配置 schema、模式判定逻辑、实战 spec 流程全部与领域无关；领域数据只留在路线图 HTML + task-generation.md Phase 索引 + 项目注册表数据。为后续提取 study-anything 通用项目铺路；通用产出边界 = 飞书任务 + 教程（文本版），"教程到代码"的领域 skill 不在通用范围。

## 二、现状分析

| 项 | 现状 | 与目标的差距 |
|---|---|---|
| `.trae/snapshot.json` | 顶层 `current_phase=2` / `phase_model="task_driven"` / `updated` / `tasks[53]`（每任务 guid/summary/due/created_at/completed/frozen） | 只有 Phase 状态，无"学习/实战"模式概念；snapshot 是每日全量重写的任务快照，不适合承载长周期节奏状态 |
| `skills/roadmap-daily-maintainer/SKILL.md` v1.3.0 | 步骤 7 滑动窗口拆解（始终拆知识点任务）、7.3.6 Phase 验收门控、步骤 8 教程生成、冻结机制（frozen）已成熟 | 无模式分流：知识点任务与项目类任务混排；实战进入无判定规则 |
| `skills/task-generation.md` | Phase 核心内容索引（领域数据硬编码）+ Phase 2 验收标准任务映射（项目 2 智能客服前置 = 意图路由 + 多轮记忆 + 流式 + 工具调用，已写明"暂缓，由后续飞书任务布置引出"） | 前置映射已存在雏形，但只是"暂缓"备注，无机器可判定的结构 |
| 路线图 HTML | 项目 1（生产级 RAG，2026-09-18 收官验收已满足）；第七节项目实战清单（20+ 参考项目含技术栈与学习重点）；Phase 2 段落含主线待办 | 无实战项目注册表、无双模式说明 |
| `skills/tutorial-fusion.md` | 教程幂等三信号、融合规范完整 | 未定义"实战模式下教程产出停止" |
| 飞书窗口 | 3+3+3 滑动窗口 + created_at 排序 + 锚定，机制稳定 | 实战模式下窗口如何处置未定义 |
| 通用化 | skill 文件中硬编码 Java AI Agent 领域内容 | 无领域/流程分离的架构约束 |

用户关键决策（2026-12-01 已确认）：
- 实战 = 强模型一次性 spec 驱动产出完整架构，独立 GitHub 仓库存储，架构选型等文档归档到该仓库；
- 节奏 = 灵活不固定，整个路线图约 2 个项目才是合理的，3、4 个以上太多。

## 三、调整方案

### 3.1 新增 `.trae/study_mode.json`（持久化配置，本次核心交付物）

```json
{
  "version": 1,
  "updated": "2026-12-01",
  "mode": "knowledge",
  "active_project": null,
  "projects": [
    {
      "id": "project-1-production-rag",
      "name": "生产级 RAG 项目",
      "phase": 1,
      "status": "completed",
      "repo_url": null,
      "started_at": null,
      "completed_at": "2026-09-18",
      "prerequisites": [],
      "acceptance": ["验收已满足（2026-09-18 收官，见 task-generation.md Phase 1 索引）"]
    },
    {
      "id": "project-2-smart-customer-service",
      "name": "智能客服项目（含项目 1 微服务化改造）",
      "phase": 2,
      "status": "pending",
      "repo_url": null,
      "started_at": null,
      "completed_at": null,
      "prerequisites": [
        "意图路由（SpringCloud 微服务）",
        "多轮记忆（Redis 会话记忆与缓存）",
        "流式（SSE 流式输出与限流）",
        "工具调用（ReAct Agent 实战）",
        "MCP（MCP 协议实战）",
        "异步（RabbitMQ 异步文档入库）",
        "追踪（Micrometer 全链路追踪）"
      ],
      "acceptance": [
        "意图路由 + 多轮记忆 + 流式 SSE + 工具调用的可运行智能客服 demo（微服务架构）",
        "独立 GitHub 仓库含 README / 架构选型文档 / ADR / 验收报告",
        "能口述项目架构决策（选型理由 / 放弃了什么 / 代价是什么）"
      ]
    }
  ],
  "history": [],
  "notes": "判定规则见 skills/roadmap-daily-maintainer/SKILL.md 步骤 7.0；prerequisites 按 summary 关键词匹配 snapshot 中 completed 任务（模糊包含匹配，词组任一子串命中即算该任务覆盖该前置项，须至少存在一个 completed 命中任务且无同主题未完成任务）。"
}
```

设计要点：

- **为什么独立文件而非并入 snapshot.json**：snapshot 每日全量重写（任务快照、写者是步骤 7.7）；study_mode 是长周期节奏状态（增量演进、写者是模式判定与实战会话）。生命周期与写者均不同，独立文件避免每日重写时误覆盖；通用化提取时该文件整体带走即可。
- **prerequisites 表达为知识主题关键词**（不是 guid）：guid 需要预先知道任务 ID，不可维护；关键词匹配 snapshot 的 `summary`（completed 任务），语义上等价于"前置知识学完"。匹配规则写死在 notes 与 SKILL.md，保证 AI 判定稳定：前置项 → 在 summary 中找子串命中 → 命中的任务全部 completed 且该主题没有活跃未完成任务 → 该前置项满足。
- **项目注册表是唯一项目事实源**：数量刻意少（2 个），与用户"3、4 个以上就太多"对齐；新项目必须用户手动添加（每日维护无权新增项目，防止项目膨胀）。
- **通用化**：所有字段名与领域无关（id/name/phase/prerequisites/acceptance/repo_url/status），英语/音乐等学习路线可直接复用该 schema。

### 3.2 新增 skills/spec-driven-project.md（实战项目 spec 驱动执行规范，给强模型会话读）

新 skill 文件，定义强模型会话（人工启动，非每日维护定时任务）执行实战项目的全流程：

1. **输入**：`.trae/study_mode.json` 中 `active_project` + 路线图仓库中的《实战 Spec 启动包》（`.trae/specs/<project-id>/spec-brief.md`，由每日维护在切入实战时生成）。
2. **启动包内容规范**（每日维护产出）：项目名与学习考核目标（照抄 acceptance）；前置知识清单 + 已学教程索引（assignments/ 下对应教程路径）；架构与选型要求（从路线图第七节项目实战清单提取 3-5 个参考项目及其技术栈）；产出规范（独立 GitHub 仓库结构：README / docs/architecture 选型文档 / docs/ADR 决策记录 / docs/acceptance 验收报告 / 源码）；学习考核映射表（验收条目 ↔ 路线图验收标准 ↔ 对应面试题梯队）。
3. **执行流程（spec 步骤）**：spec 核对（启动包即 spec，缺项向用户澄清）→ 架构设计（选型对比写入 docs，呼应"架构选型等相关文档需要归档"）→ 任务规划（内部 tasks 清单）→ 实现（一次性产出稳定、符合架构的项目）→ 验收（逐条对照 acceptance + 学习考核目标自查）→ 归档（文档落仓库）→ **状态写回**：更新 `.trae/study_mode.json` 该项目 `status="completed"`、`repo_url`、`completed_at`，并提交路线图仓库（`git add .trae/study_mode.json` 显式路径）。
4. **边界**：强模型会话只做项目本身；不生成小知识点任务/教程；不推进 Phase（Phase 门控仍归每日维护 7.3.6）；实战期间路线图仓库每日维护照常运行但只做模式维持（见 3.3）。

### 3.3 修改 skills/roadmap-daily-maintainer/SKILL.md（每日维护接入模式状态机）

frontmatter：`version: "1.3.0" → "1.4.0"`，`updated: "2026-12-01"`。

- **改动 A：步骤 3 新增 3.6 初始化模式**：读 `.trae/study_mode.json` → `MODE` 变量（全程复用）。文件缺失时迁移兜底：按 3.1 初始值创建（mode=knowledge、项目注册表按 task-generation.md 验收映射初始化），记日志。
- **改动 B：新增步骤 7.0 模式判定（全文唯一模式切换入口，置于步骤 7 拆解之前）**：
  - `MODE=knowledge` 时：取项目注册表中 `status="pending"` 且 `phase <= 当前 PHASE` 的最早项目为候选（无候选 → 保持 knowledge，属合法状态）。候选项目的每个 prerequisite 按关键词匹配 snapshot：存在 completed 命中任务且无同主题活跃未完成任务 → 前置满足。**全部前置满足 + 该项目未列入 excluded → 切入 project 模式**：`mode="project"`、`active_project=<id>`、`started_at=<TODAY>` 写回 study_mode.json + 记日志 + 执行"切入动作"（见下）。任一前置不满足 → 维持 knowledge，继续现有步骤 7 逻辑。
  - `MODE=project` 时：检查 `active_project.status`。仍 pending → 步骤 7 整体短路（不拆解、不锚定、不新增任何知识点任务；现有活跃未完成任务保持现状——既不冻结也不动 due，因其实战前最后一批知识点任务教程已生成，用户可自行消化；记日志"实战进行中，窗口维护暂停"）。若发现 status=completed（强模型会话已写回）→ 执行"切出动作"，回到 knowledge 并继续步骤 7 正常逻辑。
  - **切入动作**：①生成《实战 Spec 启动包》（3.2 第 2 条规范，`.trae/specs/<project-id>/spec-brief.md`，一次性，幂等：已存在则不覆盖）+ git 提交；②飞书创建一个标记任务"实战：{项目名}（spec 驱动实战进行中）"（幂等：snapshot 中已存在同名未完成任务则不重复创建），该任务不参与窗口计数与 due 锚定；③today-marker 更新为 `当前：Phase 2 · 实战：{项目名} · 任务驱动（实战完成后恢复小知识点学习）`。
  - **切出动作**：①标记任务 patch 为 completed；②`mode="knowledge"`、`active_project=null`，项目条目与 `history`（记录起止/仓库名）写回；③today-marker 恢复 `当前：Phase X · 第 N 天 · 任务驱动`；④步骤 7 按现有逻辑重跑（解冻/锚定/按需拆解知识点任务补窗口）。
- **改动 C：步骤 7 头部加硬性约束**："MODE=project 时禁止执行 7.1–7.5（见 7.0 短路）"；步骤 7.3 拆解仅限 MODE=knowledge。
- **改动 D：步骤 8 头部加硬性约束**："MODE=project 时步骤 8 跳过（不生成任何知识点教程；实战引导属强模型会话职责，不在每日维护范围）"。
- **改动 E：步骤 5.1 today-marker 文案**：knowledge 模式维持现有格式；project 模式按 7.0 切入动作格式（周度刷新按 "Phase X" 前缀推断阶段不受影响）。
- **改动 F：步骤 9.1 日志字段**：每次运行记录 `mode / active_project / 前置满足情况（逐项）`。
- **改动 G：步骤 7.3.6 补一句**："Phase 推进门控的验收映射任务中含实战项目的（如项目 2），其完成判据 = study_mode.json 项目注册表 `status="completed"`，与知识点任务 completed 并列检查。"

### 3.4 修改 skills/task-generation.md（拆解规则同步）

1. **新增原则 6「双模式节奏」**（置于原则 5 之后）：学习分两形态——小知识点学习（本 skill 拆解对象）与实战项目（spec 驱动、由 skills/spec-driven-project.md 执行，不从本 skill 拆解）。实战项目进入判定 = SKILL.md 7.0 前置齐备判定；实战期间（MODE=project）**禁止拆解任何小知识点任务**；实战结束后恢复。项目数量少而精（本路线图 2 个），新增项目仅由用户手动维护 study_mode.json 注册表。
2. **原则 1 循序渐进补充**："Phase 内部按 知识点学习 →（前置齐备）→ 实战项目 → 恢复知识点学习 循环推进；项目是 Phase 验收项，Phase 门控保证不会一直学习不实战。"
3. **Phase 2 验收标准任务映射第 3 条改写**："智能客服项目：意图路由 + 多轮记忆 + 流式 + 工具调用 → 已结构化为 study_mode.json 项目注册表 `project-2-smart-customer-service`（含项目 1 微服务化改造），由 SKILL.md 7.0 前置齐备自动触发 spec 驱动实战，不再'暂缓待引出'；前置关键词见注册表 prerequisites。"
4. 其余验收映射项（Agent 口述自测、Micrometer 实战等）保持知识点任务属性不变。

### 3.5 修改 skills/tutorial-fusion.md（教程边界声明）

- 头部"适用场景"追加一句："仅 knowledge 模式产出（MODE=project 时每日维护跳过全部教程生成，实战引导由 skills/spec-driven-project.md 强模型会话负责）。"
- 不改其余教程规范（教程本身仍是通用产出的文本形态）。

### 3.6 修改 java-ai-agent-roadmap.html（反馈层最小改动）

- Phase 2 段落（406 行）追加：`2026-12-01 起引入双模式节奏：小知识点学习与实战项目分治，实战项目（智能客服，含项目 1 微服务化）由前置知识齐备自动触发、强模型 spec 驱动产出独立仓库，实战期间暂停小知识点任务与教程产出。`
- 不动 today-marker 当前值（由每日维护按新文案格式更新）。

### 3.7 study-anything 通用化预备（本次仅架构约束，不建新仓库）

- **通用层**（未来可直接提取）：study_mode.json schema + SKILL.md 模式判定/切换/短路逻辑 + task-generation.md 原则 6 节奏规则 + spec-driven-project.md 全流程 + 教程生成流程。
- **领域层**（留在各学习项目）：路线图 HTML（Phase/核心内容/面试体系/参考项目清单）、task-generation.md 的 Phase 核心内容索引、term-whitelist、study_mode.json 中 projects 注册表的数据行。
- **产出边界**：通用产出到"飞书任务 + 教程（文本版）"为止；"教程到代码"类 skill（如 mc-pixel-texture-loop）属领域扩展，不进通用层。
- 后续提取动作（不在本次范围）：路线图数据结构化 → 通用 skill 参数化 → 附属小项目（英语/音乐/游戏开发）各自只有一份 roadmap 数据 + study_mode.json 注册表。

## 四、明确不做的事

- **不创建 study-anything 新仓库/目录**（用户明示"后续"）；本次只保证 schema 与流程领域无关。
- **不实现计数阈值触发**（用户明示"灵活不固定"；防呆由 Phase 门控 + 前置齐备即触发双保险承担）。
- **本次不切入实战模式、不生成 Spec 启动包**（项目 2 前置未齐：MCP/ReAct/Multi-Agent/SSE/Micrometer 等任务未完成，7.0 判定自然维持 knowledge；启动包由每日维护在未来某次运行触发时自动生成）。
- 不生成任何教程、不创建/修改/冻结任何飞书任务、不动 snapshot.json 任务数据。
- 不动窗口 3+3+3 机制与 7.3.6 Phase 门控本体（只加模式分流层）。
- 不动 assignments/ 历史教程、tutorial_registry.json、charts.js、excluded.json。

## 五、验证步骤

1. `python3 -m json.tool .trae/study_mode.json` 合法；两项目条目字段完整，project-1 status=completed、project-2 status=pending 且 prerequisites 为 7 项。
2. `grep -n "MODE\|study_mode\|7.0" skills/roadmap-daily-maintainer/SKILL.md`：步骤 3.6、7.0、7/8 头部短路约束、9.1 日志字段、7.3.6 补句全部命中；`grep -n "spec-driven-project" skills/task-generation.md skills/tutorial-fusion.md` 命中。
3. `skills/spec-driven-project.md` 存在且含启动包内容规范、执行流程六步、状态写回（study_mode.json + 显式 git add）。
4. **判定干跑（本次方案的关键验证）**：以当前 snapshot.json 53 任务数据模拟 7.0——project-2 的 prerequisites 逐项关键词匹配："RabbitMQ 异步文档入库"等任务 completed=false → 存在同主题未完成任务 → 前置不满足 → 判定结果应输出"维持 knowledge"。写一段一次性 python 校验脚本跑通并输出逐项判定表（脚本跑完即删，不进仓库）。
5. HTML：Phase 2 段落含双模式说明句；today-marker 未被本次改动（文案规则在 SKILL.md 5.1）。
6. git：`git add skills/roadmap-daily-maintainer/SKILL.md skills/task-generation.md skills/tutorial-fusion.md skills/spec-driven-project.md .trae/study_mode.json java-ai-agent-roadmap.html` 显式路径提交 `refactor(phase): 引入知识/实战双模式状态机与 spec 驱动实战流程（study-anything 通用化预备）`；push 失败则本地 commit + 记日志（仓库惯例）。严格禁止 `git add .`。

## 六、假设与决策

| 决策点 | 结论 | 依据 |
|---|---|---|
| 配置载体 | 独立 `.trae/study_mode.json`，不并入 snapshot | snapshot 每日全量重写 vs 模式状态长周期增量演进，写者/生命周期均不同；通用化提取整体带走 |
| 进入实战判据 | 前置知识关键词全部 completed 且无同主题活跃任务；无计数阈值 | 用户："灵活，而不是固定；路线图只有两个项目才合理"；Phase 门控兜底防"一直学不实战" |
| 实战执行者 | 更强 AI 模型会话，人工启动，读 spec-driven-project.md 流程 | 用户："一次性使用更强的 ai 模型…按流程产出"；每日维护为无人值守定时任务无法切换模型 |
| 实战产出 | 独立 GitHub 仓库 + README/选型/ADR/验收报告归档；符合学习考核目标 | 用户明示 |
| 项目完成信号 | study_mode.json `status="completed"` 为唯一权威，由实战会话结束时写回 | 每日维护只读该字段；避免依赖外部 GitHub 探测的不稳定 |
| 实战期间既有活跃任务 | 保持现状（不冻结不动 due），仅停止新增 | 用户禁止的是"再产出"；既有任务及其教程留给实战期间自行消化 |
| 实战期间飞书可见性 | 一个"实战：{项目名}（进行中）"标记任务，不参与窗口计数 | 用户需在飞书侧感知实战状态；幂等创建 |
| 窗口与 Phase 关系 | knowledge 模式窗口/门控机制完全不变；模式层是纯增量分流 | 改动最小、机制已稳定 |
| 贯穿线任务 | 实战期间随知识点拆解一并暂停 | 实战期间禁止产出小知识点任务，贯穿线属于知识点形态 |
| 通用化边界 | 本次仅 schema/流程领域无关化，不建 study-anything | 用户："后续我会根据路线图终态版本提取" |
