# Skill: spec 驱动实战项目（code 类实战）

> 知识/实战双模式中 `kind=code` 实战项目的专属执行规范，与 tutorial-fusion.md（教程 skill）同构——"独立的行为封装成 skill"。由用户人工启动的更强 AI 模型会话按本规范一次性产出完整实战项目。非代码类实战（kind=text，如英语大测验）不适用本 skill，由对应领域的"小学习/大测验" skill 承接。

## 适用场景

- `.trae/study_mode.json` 中 `mode="project"` 且 `active_project` 指向 `kind="code"` 的项目（由每日维护 SKILL.md 步骤 7.0 前置齐备判定切入）。
- 每日维护（无人值守定时任务）**不执行本 skill**；本 skill 仅在用户人工启动的强模型会话中执行。

## 输入

| 参数 | 说明 |
|------|------|
| 项目条目 | `.trae/study_mode.json` 中 `active_project` 对应的注册表条目（id/name/acceptance/prerequisites） |
| 实战 Spec 启动包 | `.trae/specs/<project-id>/spec-brief.md`，由每日维护在切入实战时生成（内容规范见下） |
| 路线图仓库 | 当前仓库（面试体系 / 项目实战清单 / 验收标准的最终参照） |

### 《实战 Spec 启动包》内容规范（由每日维护产出，本 skill 只读）

1. 项目名与学习考核目标：照抄注册表 `acceptance`，逐条列出；
2. 前置知识清单 + 已学教程索引：prerequisites 逐项 → assignments/ 下对应教程路径；
3. 架构与选型要求：从路线图第七节项目实战清单提取 3-5 个参考项目及其技术栈；
4. 版本基线：Spring AI 锚定 springai2-demo 架构版本（**Spring AI 2.0.1 GA**），`docs/springai-official/_manifest.txt`（aligned: 2.0.1，2026-10-17）为对齐凭证；
5. 产出规范：独立 GitHub 仓库结构（见下节）；
6. 学习考核映射表：验收条目 ↔ 路线图验收标准 ↔ 对应面试题梯队。

## 独立仓库产出规范

实战项目代码与文档全部落在**独立 GitHub 仓库**（不在路线图仓库内）：

```
<project-repo>/
├── README.md                    # 项目简介、架构图、快速启动、验收对照表
├── docs/
│   ├── architecture.md          # 架构设计：选型对比、模块划分、数据流
│   ├── adr/                     # 决策记录：每次技术选型记"为什么选它/放弃了什么/代价是什么"（与技术决策日志贯穿线同构）
│   └── acceptance.md            # 验收报告：逐条对照 spec-brief 的 acceptance + 学习考核目标自查结论
└── <源码>                       # 按 architecture.md 的模块划分组织
```

## 执行流程（spec 步骤，顺序强制）

1. **spec 核对**：读 `.trae/study_mode.json` 确认 `active_project`（kind=code、status=pending）→ 读 `.trae/specs/<project-id>/spec-brief.md`；启动包缺项或 acceptance 有歧义 → 向用户澄清后再动工，禁止自行臆断补齐。
2. **架构设计**：按启动包的架构与选型要求 + 版本基线完成架构设计，选型对比（含立项三问：当前版本有什么 / 更高 GA 版本有什么 / 为什么不用更高版本）写入 `docs/architecture.md`；版本/能力断言走三级验证链（本地镜像 → 官网抓取 → jar 实证，规则见 task-generation.md 原则 3）。
3. **任务规划**：将 acceptance 拆为内部实现任务清单（本清单只在实战会话内使用，不创建飞书任务、不写回路线图仓库）。
4. **实现**：一次性产出稳定、符合架构、符合学习考核目标的完整项目；遵循开箱优先（官方有开箱实现禁止手写）；Spring AI 相关代码一律基于 2.0.1 GA API。
5. **验收**：逐条对照 `acceptance` 与学习考核映射表自查，结论写入 `docs/acceptance.md`；未通过项当场修复或向用户明示缺口。
6. **归档与状态写回**：
   - 独立仓库 push 到 GitHub，`repo_url` 记入；
   - 更新路线图仓库 `.trae/study_mode.json`：该项目 `status="completed"`、`repo_url`、`completed_at=<当日>`；
   - 显式路径提交：`git add .trae/study_mode.json && git commit -m "feat(project): <项目名> 实战完成，状态写回"`；push 失败则本地 commit 并告知用户（仓库惯例）。
   - 写回成功后，下一次每日维护将自动执行"切出动作"恢复 knowledge 模式。

## 边界（硬性约束）

- **只做项目本身**：不生成小知识点任务、不生成知识点教程、不做飞书窗口操作（锚定/冻结/拆解均不碰）。
- **不推进 Phase**：Phase 门控唯一归每日维护 SKILL.md 7.3.6；本项目完成后由该门控自然判定。
- **不动路线图仓库其他内容**：除 `.trae/study_mode.json` 状态写回外，不修改 skills/、assignments/、路线图 HTML。
- **实战期间每日维护照常运行**：其行为已由 SKILL.md 7.0 短路为"模式维持"，与本 skill 互不干扰。
- **kind=text 项目不适用本 skill**：非代码类实战由领域专属 skill 产出文本任务与测验（通用化后落地，见 task-generation.md 原则 6）。
