# Skill: 融合教程生成

> 为每日飞书作业生成专属融合教程 HTML，存入路线图仓库对应作业目录，并将飞书任务评论链接指向教程。

## 适用场景

定时任务在每日维护流程中，识别当天 due 的作业任务，为每个任务生成一份个性化的融合教程。也可在用户对话中手动触发。

**模式边界（2026-12-02 起）**：本 skill 仅 knowledge 模式产出——MODE=project 时每日维护跳过全部教程生成（SKILL.md 步骤 8 头部约束），实战引导由 skills/spec-driven-project.md（code 类强模型会话）或领域专属实战 skill 负责。

## 输入

| 参数 | 说明 |
|------|------|
| 飞书任务 GUID | 从飞书清单获取，用于写回评论链接 |
| 任务全称 | 飞书任务 summary，用于 HTML 顶部标题 |
| 当前 Phase | 从路线图 HTML 解析（Phase 0/1/2/3），用于标注上下文 |
| 路线图推荐参考项目 | 从路线图 HTML 中提取与该任务相关的推荐项目链接 |
| 作业日期 | YYYY-MM-DD，决定存放目录 |
| 作业目录 slug | 当天该任务在 assignments/ 下已有的目录名 |

## 规范要求

### 1. 技术栈主次

- **主线语言：Java**（LangChain4j + Spring AI 双路径，LangChain4j 优先因已掌握，Spring AI 正在补）
- **Python 仅作辅助**：SDK 写入/检索测试可展示，但不展开 RAG 链等进阶内容（那是 Python 贯穿线的事）
- 所有示例代码以 Java 视角重写

### 2. 学习时长

- HTML 顶部 Hero 区标注总预估时长，**控制在 1 小时以内（极限 1.5 小时）**
- 教程内按阶段标注分钟数（如"部署 20min / Java SDK 25min / 总结 10min"）

### 3. 文件命名（2026-09-16 用户要求：标题即文件名，废止旧的 tutorial.html 统一命名）

- 文件名 = 任务全称 + `.html`，不再统一叫 `tutorial.html`（此前本地/飞书云盘多篇同名无法分辨）。
- 任务全称即 HTML `<h1>` 文本（`<title>` 标签保持与之一致），与飞书任务 summary 一致（第 7 节已要求）。
- 文件名清洗规则（任务全称 → 安全文件名）：
  1. 去除文件系统/云盘非法字符 `/ \ : * ? " < > |` 及控制字符；
  2. 连续空白折叠为单个连字符 `-`，并去除首尾 `-` 与空白；
  3. 总长度上限 60 字符，超长截断；
  4. 示例：任务全称「知识库增量更新与去重」→ `知识库增量更新与去重.html`。
- 各任务存于独立 `<slug>/` 目录，文件名重名由目录隔离，无需额外去重。
- 幂等扫描兼容历史命名：`assignments/*/<slug>/` 下存在任一 `*.html` 即视为已有教程（同时覆盖旧 `tutorial.html` 与新 `<任务全称>.html`，见第 9 节）。

### 4. 存放位置

```
assignments/YYYY-MM-DD/<已有任务目录slug>/<任务全称>.html
```

- 与该任务的 `code/`、`summary.md` 平级
- 目录 slug 沿用当天飞书任务对应的已有命名

### 5. 飞书跳转

- 生成后将 **飞书云盘 URL**（非 GitHub raw URL）写入飞书任务的评论中
  - 背景：GitHub 仓库不可访问（私有/不存在/未 push）曾导致 raw URL 全部 404，已废弃此路径
  - 现方案：教程 HTML 上传到飞书云盘 `assignments/<due日期>/<slug>/<任务全称>.html`，与 GitHub 仓库目录结构保持一致便于溯源
- 用户正常路线：飞书任务 → 评论中的飞书云盘 URL → 点击预览/在浏览器中打开 → 完美渲染（HTML 原生执行环境）
- 不在 HTML 内写 GUID 或"作业二"这类模糊标识
- HTML 顶部标注当前 Phase 和任务全称（与飞书一致）
- 飞书云盘预览卡片为基础结构视图，点击「在浏览器中打开」可看完整效果（自定义字体/Mermaid/ECharts/CSS 全保留）

### 6. 教程来源

- 搜索互联网上的多个教程（至少 5 个来源），贴出完整链接
- 同时从路线图 HTML 中提取与该任务相关的推荐参考项目链接
- **两者地位完全平等**，都是过程素材
- 最终在 HTML 底部"教程来源"中统一列出，不区分"官方/社区/路线图"分类
- 重点产出是融合教程本身，来源只是素材

### 7. 路线图上下文

- HTML 顶部标注当前 Phase（如 Phase 1 RAG 刚需闭环）
- 标注任务全称（与飞书任务 summary 一致）
- 引用路线图中推荐的参考项目和面试题
- 呼应路线图中对应 Phase 的验收标准

### 8. HTML 技术要求

- 自包含 HTML 文件（无外部依赖）
- 使用 html-report skill 规范生成
- 文件名为 `<任务全称>.html`（标题即文件名，清洗规则见第 3 节）
- 字体使用 canvas-fonts（如 InstrumentSans + JetBrainsMono）
- 图表/图示用 Mermaid 或 ECharts
- 底部含"教程来源"章节，使用 `<ol>` 有序列表

### 8.3 固定视觉模板（必选，强制复用 glm-5.3 标准模板 -- 视觉层任模型不可自由发挥）

**背景**：此前视觉主题未固化，产物完全取决于模型的隐式模板。换模型（glm-5.3 → TRAE auto）后，同一套 skill 产出了三种互不相关的主题（浅底+深色渐变 hero、GitHub 深色 `#0d1117`、Python/Spring 主题色卡片），格式失控。为让格式"可迁移到任意模型"，从 2026-09-15 的稳定模板提炼出**唯一合法**的视觉模板如下。

**硬性规则（禁止违反）**：

1. **CSS 必须逐字复用 8.3.1 的 `<style>` 块**（复制到 `<head>`），禁止增删变量/规则。
2. **页面结构必须遵循 8.3.2 骨架**（`.container` / `.hero` / `.tip` / `.table-wrap` / `.src` / `footer` 的 class 与顺序）。
3. **禁止出现 8.3.3 元素**：渐变背景、`box-shadow` 卡片、深色页面背景（如 `#0d1117`）、hero 徽章（`phase-badge`）、TOC 目录卡片、额外彩色强调体系、夸张圆角 hero。这些都不是模板的一部分。
4. 校验见 11.7；任一禁止元素出现或变量与模板不符，即判不通过。

#### 8.3.1 唯一合法的 `<style>` 块（逐字复制，禁止增删）

以下 CSS 变量与规则正是 2026-09-15 那套纸感模板（浅米白 `--bg:#fafaf7` + 暗金 `--accent:#b8860b` + 深藏青 `--accent2:#2c3e50`，无渐变无阴影）：

```css
:root {
  --bg: #fafaf7;
  --bg2: #f3f1ea;
  --ink: #1a1a1a;
  --muted: #6b6b6b;
  --accent: #b8860b;
  --accent2: #2c3e50;
  --rule: #e0ddd3;
  --code-bg: #1c2128;
  --code-ink: #e6edf3;
}
* { box-sizing: border-box; }
body {
  font-family: 'Instrument Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC', 'Noto Sans CJK SC', 'Microsoft YaHei', sans-serif;
  background: var(--bg);
  color: var(--ink);
  line-height: 1.7;
  margin: 0;
  padding: 0;
}
.container { max-width: 880px; margin: 0 auto; padding: 48px 32px 80px; }
.hero { border-left: 4px solid var(--accent); padding: 8px 0 8px 20px; margin-bottom: 40px; }
.hero .phase { color: var(--accent); font-weight: 600; font-size: 0.9rem; letter-spacing: 0.05em; text-transform: uppercase; }
.hero h1 { font-size: 1.85rem; margin: 8px 0 12px; line-height: 1.3; }
.hero .meta { color: var(--muted); font-size: 0.92rem; }
.hero .meta strong { color: var(--ink); }
h2 { font-size: 1.3rem; margin-top: 44px; padding-bottom: 8px; border-bottom: 1px solid var(--rule); }
h3 { font-size: 1.08rem; margin-top: 28px; color: var(--accent2); }
p { margin: 12px 0; }
ul, ol { padding-left: 24px; }
li { margin: 6px 0; }
code {
  font-family: 'JetBrains Mono', 'Fira Code', Consolas, monospace;
  background: var(--bg2);
  padding: 2px 6px;
  border-radius: 4px;
  font-size: 0.9em;
}
pre {
  background: var(--code-bg);
  color: var(--code-ink);
  padding: 18px 20px;
  border-radius: 8px;
  overflow-x: auto;
  margin: 16px 0;
}
pre code {
  font-family: 'JetBrains Mono', 'Fira Code', Consolas, monospace;
  background: none;
  padding: 0;
  color: inherit;
  font-size: 0.88rem;
  line-height: 1.6;
  white-space: pre;
  display: block;
}
table { border-collapse: collapse; margin: 16px 0; font-size: 0.92rem; width: 100%; }
th, td { border: 1px solid var(--rule); padding: 10px 12px; text-align: left; white-space: nowrap; }
th { background: var(--bg2); font-weight: 600; }
.table-wrap { overflow-x: auto; margin: 16px 0; -webkit-overflow-scrolling: touch; }
.table-wrap table { margin: 0; min-width: max-content; }
.tip { background: var(--bg2); border-left: 3px solid var(--accent); padding: 12px 16px; border-radius: 0 6px 6px 0; margin: 16px 0; font-size: 0.94rem; }
.src li { margin: 8px 0; font-size: 0.9rem; }
.src a { color: var(--accent2); word-break: break-all; }
footer { margin-top: 56px; padding-top: 16px; border-top: 1px solid var(--rule); color: var(--muted); font-size: 0.85rem; }
```

#### 8.3.2 唯一合法的页面骨架（body 结构与 class 约定，遵循此顺序）

- `.container`：`max-width:880px; margin:0 auto; padding:48px 32px 80px;`，包住全部正文。
- `.hero`：左竖线样式。内含 `.phase`（强调色小字，如 `Phase 1 · <贯穿线>`，不标天数/日期区间）、`h1`（任务全称，与飞书 summary 一致）、`.meta`（总预估时长，含 `min` 分段）。
- 正文标题：`h2` 用于大节，章节用中文数字序号（一、二、三…）；`h3` 用于小节。
- 提示框：`<div class="tip">…</div>`（浅底 + 左侧强调色竖线）。
- 表格：一律 `<div class="table-wrap">` 包裹（见 8.0）。
- 代码：`<pre><code>` 纯文本，禁 span（见 8.1 / 8.2）。
- 教程来源：`<h2>教程来源</h2>` + `<ol class="src">`，每条 `<li>` 形如「标题: 完整URL」。
- 术语表：`<h2>📝 术语表</h2>` + 包裹表格。
- 底部：`<footer>Phase X · 专属融合教程 · YYYY-MM-DD 生成 · <贯穿线标注></footer>`。

#### 8.3.3 禁止元素（出现即校验失败）

- `linear-gradient` 渐变背景、`box-shadow` 卡片容器。
- 深色页面背景（如 `#0d1117`、GitHub dark 系）。
- hero 徽章（`phase-badge`）、TOC 目录卡片（`box-shadow` 圆角卡片）。
- 除模板外的额外彩色强调体系（如彩虹彩虹强调色变量）。
- `border-radius` 夸张圆角 hero / 强调视觉。
- 模板未定义的自造 class（如 `hero-content`、`hero-meta`、`.dot` 等）。

### 8.0 表格滚动规范（极其重要 -- 防表格撑爆横向布局）

**问题背景**：表格内容若较长（如多列对比表、命令参数表），会撑爆整个文件的横向宽度，导致正文段落也被拉宽，阅读体验极差。代码块用 `pre { overflow-x: auto }` 已解决此问题，表格必须对齐这套行为。

**强制规则（禁止违反）**：

1. **CSS 必须包含以下表格样式**（直接复制到 `<style>` 中）：
```css
table { border-collapse: collapse; margin: 16px 0; font-size: 0.92rem; width: 100%; }
th, td { border: 1px solid var(--rule); padding: 10px 12px; text-align: left; white-space: nowrap; }
th { background: var(--bg2); font-weight: 600; }
.table-wrap { overflow-x: auto; margin: 16px 0; -webkit-overflow-scrolling: touch; }
.table-wrap table { margin: 0; min-width: max-content; }
```

2. **所有 `<table>` 必须用 `<div class="table-wrap">` 包裹**，禁止裸写 `<table>`：
```html
<div class="table-wrap">
  <table>
    <thead><tr><th>...</th></tr></thead>
    <tbody><tr><td>...</td></tr></tbody>
  </table>
</div>
```

3. **关键原理**：
   - `.table-wrap` 设 `overflow-x: auto`，超出宽度的表格在容器内横向滚动，不撑爆父级
   - `th, td` 的 `white-space: nowrap` 让单元格不主动换行，保留内容自然宽度
   - `.table-wrap table` 的 `min-width: max-content` 让表格至少按内容自然宽度展开，避免被父级压扁
   - 移动端用 `-webkit-overflow-scrolling: touch` 启用惯性滚动

4. **禁止出现的模式**（生成后必须检查）：
   - 裸 `<table>` 未包裹在 `<div class="table-wrap">` 内
   - `table { width: 100% }` 但没有 `.table-wrap { overflow-x: auto }` 配套（旧问题根因）
   - 表格设 `width: 100%` 但内容超过视口宽度时未限制溢出

### 8.1 代码块规范（极其重要 -- 防高亮标签泄漏）

**问题背景**：此前生成的教程使用手动 `<span class="tok-xxx">` 标签包裹代码 token 实现语法高亮。这种方式存在严重缺陷：
- LLM 生成时经常出错：span 标签未闭合、嵌套错误、属性泄漏到可见文本
- 用户复制代码时 `class="tok-str">` 等 HTML 属性残留在代码中，导致代码无法编译
- GitHub raw 视图下 span 标签暴露为可见文本

**强制规则（禁止违反）**：

1. **禁止在 `<pre><code>` 内部使用任何 `<span>` 标签做语法高亮**。代码块内容必须是纯文本，不含任何 HTML 标签（除 HTML 实体转义 `&lt;` `&gt;` `&amp;` 外）。

2. **正确的代码块写法**：
```html
<pre><code>public class WeatherTools {

    @Tool(description = "查询指定城市的实时天气")
    public WeatherResponse getWeather(String city) {
        return weatherService.query(city);
    }
}</code></pre>
```
注意：`<pre><code>` 内部是纯文本，`<` 用 `&lt;` 转义，`>` 用 `&gt;` 转义，`&` 用 `&amp;` 转义。不包裹任何 span。

3. **语法高亮通过 CSS 样式整个代码块实现**，而非逐 token 着色：
```css
pre code {
  font-family: 'JetBrains Mono', 'Fira Code', monospace;
  background: #1c2128;
  color: #e6edf3;
  display: block;
  padding: 16px;
  border-radius: 8px;
  white-space: pre;
  overflow-x: auto;
}
```

4. **行内代码** 使用 `<code>` 标签，同样不含 span：
```html
<p>使用 <code>@Tool</code> 注解定义工具方法。</p>
```

5. **禁止出现的模式**（生成后必须检查）：
   - `<span class="tok-` -- 旧的高亮标签前缀
   - `<span class="kw">` / `<span class="st">` / `<span class="fn">` / `<span class="ty">` / `<span class="cm">` / `<span class="an">` / `<span class="nu">` / `<span class="tag">` -- 任何手动 span 高亮
   - `class="tok-` 出现在 `<pre><code>` 内部
   - 任何未闭合的 `<span` 标签

### 8.2 HTML 实体转义规则

在 `<pre><code>` 块中，以下字符必须转义：
- `<` -> `&lt;`
- `>` -> `&gt;`
- `&` -> `&amp;`

示例 -- XML/POM 代码块：
```html
<pre><code>&lt;dependency&gt;
    &lt;groupId&gt;org.springframework.ai&lt;/groupId&gt;
    &lt;artifactId&gt;spring-ai-openai-spring-boot-starter&lt;/artifactId&gt;
&lt;/dependency&gt;</code></pre>
```

### 9. 幂等性检查（防重复生成，2026-08-22 重复评论事故后强化）

- **核心原则：只要某任务已有融合教程，就不再生成、不再评论**（无论 due 是否顺延、无论存放在哪个日期目录、无论在哪个会话/副本生成）。
- **前置动作（必做）**：`git pull --rebase origin main` 同步远程——不同会话的本地副本可能落后于远程，未同步会导致误判"未生成"而重复生成+重复评论（8.22 事故根因）。
- **三信号检查，任一命中即跳过**：
  1. **注册表（权威）**：读取 `.trae/tutorial_registry.json`，按**任务 guid 精确匹配**（guid 全局唯一且稳定，优先于 slug 模糊匹配）。命中即跳过，不生成、不覆盖、不追加评论，记录日志"已有教程（注册表），跳过"。文件不存在视为空注册表（首次运行自动创建）。
  2. **文件扫描**：计算该任务的 slug，扫描 `assignments/` 下**所有日期子目录**，查找 `<slug>/` 目录下是否存在任一 `*.html`（兼容历史 `tutorial.html` 与现行 `<任务全称>.html` 命名）。命中即跳过，记录日志"已有教程（文件），跳过"。
  3. **评论状态**：lark-cli task 当前仅有 `+comment` 写入、无评论读取命令（已实测确认，勿猜测子命令）。"是否已评论"以注册表中 `feishu_comment_id` 字段（飞书云盘 URL 评论）为等价记录；旧 `comment_id` 字段为废弃的 raw URL 评论历史值，**不再作为幂等依据**（同一任务允许同时存在旧 raw URL 评论 + 新飞书云盘评论，不再追加新评论以 `feishu_comment_id` 是否存在为准）。
- **slug 匹配优先级**：guid 优先；无 guid 场景（对话中手动触发）先用 summary 的 kebab-case 匹配，再按 summary 关键词模糊匹配已有目录名，视为同一任务。
- **存放路径**：新教程存入 `assignments/<当前due日期>/<slug>/<任务全称>.html`（文件名取任务全称即 HTML 标题，清洗规则见第 3 节；用任务当前的 due 日期，不是今天日期）。
- **幂等规则总结**：同一任务（同 guid，或同 slug/summary 关键词兜底）的教程与评论**全局只产生一次**；due 顺延不触发重新生成。

### 10. 任务筛选规则

- 当天 due 的任务：优先处理，存入 `assignments/<当前due日期>/<slug>/<任务全称>.html`
- 逾期任务（due < TODAY 且未完成）：同样按第 9 节全局扫描判断是否已有教程
  - 任意日期目录下该 slug 目录已存在任一 `*.html`（历史 `tutorial.html` 或 `<任务全称>.html`）-> 跳过
  - 全部没有 -> 生成并存入 `assignments/<当前due日期>/<slug>/<任务全称>.html`
- 已完成任务：跳过，不生成教程
- **关键变更**：不再因 due 顺延而重新生成教程。一个任务只要生成过一次教程，后续顺延/重新分配 due 时一律跳过。

### 11. Agent 校验环节（生成后必须执行，禁止跳过）

**原则**：每篇教程 HTML（文件名 `<任务全称>.html`，见第 3 节）生成后，在写入文件之前，必须经过校验。校验不通过则修复后重新校验，最多重试 2 次。仍不通过则记录错误日志，该教程标记为"生成失败"。

**校验流程**（按顺序执行，任一项失败则整体不通过）：

#### 11.0 表格包裹校验（防表格撑爆横向布局，第 8.0 节配套）

对文件中所有 `<table>` 标签执行以下检查：

- **所有 `<table>` 都被 `<div class="table-wrap">` 包裹**：用正则 `<table\b[^>]*>[\s\S]*?</table>` 提取所有表格块，逐个检查是否被 `<div class="table-wrap">` 包裹。若有裸 `<table>` 未包裹则不通过。
- **CSS 中定义了 `.table-wrap { overflow-x: auto }`**：检查 `<style>` 内是否包含 `.table-wrap` 选择器和 `overflow-x: auto` 声明。缺失则不通过。
- **CSS 中定义了 `th, td { white-space: nowrap }` 或等效保护**：缺失则不通过（否则单元格换行会撑高表格，破坏滚动效果）。
- **修复方式**：在 `<style>` 中补全第 8.0 节规定的 CSS 片段；用 `<div class="table-wrap">...</div>` 包裹所有裸 `<table>`。

校验脚本示例：
```bash
python3 -c "
import re, sys
html = open(sys.argv[1]).read()
issues = []
# 检查 CSS
if '.table-wrap' not in html or 'overflow-x: auto' not in html:
    issues.append('CSS 缺失 .table-wrap { overflow-x: auto }')
if 'white-space: nowrap' not in html:
    issues.append('CSS 缺失 th,td 的 white-space: nowrap')
# 提取所有 table 块,检查是否被包裹
tables = re.findall(r'<table\b[^>]*>[\s\S]*?</table>', html)
for i, t in enumerate(tables):
    # 找该 table 在 html 中的位置,向前找最近的开始标签
    pos = html.find(t)
    if pos == -1: continue
    pre = html[max(0,pos-50):pos]
    if 'class=\"table-wrap\"' not in pre and '<div class=\"table-wrap\">' not in pre:
        # 容忍前 50 字符内可能跨行,放宽到 200 字符内含 table-wrap 开标签
        pre2 = html[max(0,pos-200):pos]
        if '<div class=\"table-wrap\">' not in pre2:
            issues.append(f'表格 {i+1} 未被 <div class=table-wrap> 包裹')
if issues:
    print('表格校验失败:')
    for issue in issues: print(f'  - {issue}')
    sys.exit(1)
else:
    print('表格包裹校验通过')
" <教程HTML路径>
```

#### 11.1 代码块完整性校验

对文件中所有 `<pre><code>...</code></pre>` 块执行以下检查：

- **无 span 泄漏**：`<pre><code>` 内部不得出现 `<span` 标签。用正则 `<pre><code>[\s\S]*?<\/code><\/pre>` 提取每个代码块，检查内部是否含 `<span`。若含则不通过。
- **无 class 属性泄漏**：代码块内不得出现 `class="tok-`、`class="kw"`、`class="st"`、`class="fn"`、`class="ty"`、`class="cm"`、`class="an"`、`class="nu"`、`class="tag"` 等模式。
- **HTML 实体正确转义**：代码块内的 `<` 必须写作 `&lt;`，`>` 必须写作 `&gt;`（除 `</code></pre>` 闭合标签外）。检查是否存在裸露的 `<` 或 `>` 字符（如 `<dependency>` 应为 `&lt;dependency&gt;`）。
- **标签闭合平衡**：`<pre>` 与 `</pre>` 数量相等，`<code>` 与 `</code>` 数量相等。

#### 11.2 Java 代码语法校验

对代码块中的 Java 代码执行基本语法检查：

- 每个 `{` 都有对应的 `}`。
- 每个 `(` 都有对应的 `)`。
- 字符串引号成对出现（`"` 的数量为偶数）。
- 注释格式正确（`//` 单行注释不跨越代码块边界）。
- `@Annotation` 后跟合法的 Java 标识符或 `(`。

#### 11.3 HTML 结构校验

- `<!DOCTYPE html>` 存在于文件开头。
- `<html>` 和 `</html>` 标签成对。
- `<head>` 和 `</head>` 成对。
- `<body>` 和 `</body>` 成对。
- 所有 `<section>` 或 `<div>` 标签正确闭合。
- CSS 中定义了 `pre code` 的样式（字体、背景色等）。

#### 11.4 内容完整性校验

- Hero 区包含 Phase 标注和任务全称。
- Hero 区包含总预估时长。
- 底部"教程来源"章节存在，且包含至少 5 个 `<li>` 条目。
- 每个来源链接是完整的 URL（以 `http` 开头）。
- 框架能力类教程：正文开头含「立项三问」（当前版本有什么 / 更高 GA 版本有什么 / 为什么不用更高版本，三要素齐全），缺失则不通过。

#### 11.5 校验执行方式

校验通过脚本自动化执行。在生成教程 HTML（`<任务全称>.html`）后，运行以下检查命令：

```bash
# 检查 span 泄漏：在 pre/code 块内不应有 span 标签
python3 -c "
import re, sys
html = open(sys.argv[1]).read()
blocks = re.findall(r'<pre><code>([\s\S]*?)</code></pre>', html)
issues = []
for i, block in enumerate(blocks):
    if '<span' in block:
        issues.append(f'代码块{i+1}: 含有 <span> 标签')
    if 'class=\"tok-' in block or 'class=\"kw\"' in block or 'class=\"st\"' in block:
        issues.append(f'代码块{i+1}: 含有语法高亮 class 属性')
    # 检查裸露的 < > (非实体转义)
    stripped = block.replace('&lt;','').replace('&gt;','').replace('&amp;','')
    if '<' in stripped or '>' in stripped:
        issues.append(f'代码块{i+1}: 含有未转义的 < 或 >')
if issues:
    print('校验失败:')
    for issue in issues:
        print(f'  - {issue}')
    sys.exit(1)
else:
    print('代码块校验通过')
" <教程HTML路径>
```

若校验失败，必须修复后重新校验。修复方式：
- 将所有 `<span class="xxx">内容</span>` 替换为纯文本 `内容`。
- 将代码块内的 `<` 替换为 `&lt;`，`>` 替换为 `&gt;`。
- 确保 `pre code` 的 CSS 样式已定义。

#### 11.6 专有名词解释抽查（第 12 节配套，禁止跳过）

- 读取 `skills/term-whitelist.md` 的「已掌握」组。
- 从教程正文中抽取最多 5 个**非白名单**专有名词，逐一检查其**首次出现处**：
  - 是否带解释（一句话人话解释）；
  - 解释是否含桥接类比（锚定 Java/Spring/MySQL/Redis 等已有知识，或按 Python 入门者深度展开）。
- 任一抽查术语首次出现处无解释或无桥接 -> 校验不通过，按第 12 节规范补写后重新校验。
- 校验通过的同时，确认教程底部「📝 术语表」小节存在且覆盖本篇解释过的非白名单术语。

#### 11.7 视觉模板一致性校验（8.3 配套，禁止跳过）

**目标**：确保产物套用了 8.3 固定视觉模板，防止模型自由发挥导致格式漂移（9.16 事故）。

对生成的 HTML 执行以下检查，任一不通过则整体不通过：

- **CSS 变量锚点匹配**：`<style>` 内必须同时含 `--bg: #fafaf7` 与 `--accent: #b8860b` 与 `--accent2: #2c3e50`（可容忍缩进/空格差异，但色值必须一致）。若整片 `<style>` 采用了完全不同的配色体系，判不通过。
- **禁止元素检测**：全文不得出现 `linear-gradient`、`#0d1117`、`phase-badge`、`box-shadow`（`box-shadow: 0 1px 3px rgba(0,0,0,0.08)` 这类卡片阴影判不通过）。
- **必用 class 检测**：必须出现 `.hero`、`.container`、`.table-wrap`、`.src`。

校验脚本（可直接套用，返回非零即失败）：

```bash
python3 -c "
import sys, re
html = open(sys.argv[1]).read()
issues = []
for token in ['--accent: #b8860b', '--accent2: #2c3e50', '--bg: #fafaf7']:
    if token not in html: issues.append('CSS 缺模板锚点: ' + token)
for bad in ['linear-gradient', '#0d1117', 'phase-badge', 'box-shadow']:
    if bad in html: issues.append('禁止元素出现: ' + bad)
for need in ['.hero', '.container', '.table-wrap', '.src']:
    if need not in html: issues.append('必用 class 缺失: ' + need)
if issues:
    print('视觉模板校验失败:'); [print('  - '+i) for i in issues]; sys.exit(1)
print('视觉模板校验通过')
" <教程HTML路径>
```

**修复方式**：用 8.3.1 的 `<style>` 块整体替换生成的 `<style>`；删除 8.3.3 的禁止元素；按 8.3.2 骨架调整 class 与结构。修复后重新校验，最多重试 2 次。

### 12. 专有名词解释规范（新手友好，硬性要求）

**背景**：用户是 Java 后端转 AI Agent 的新手（8 年 Java/Spring/MySQL/Redis 经验，Python 入门中）。此前教程大量术语未解释、迫使用户自行搜索，违背"专属融合教程"的定位。

**白名单机制**（数据文件：`skills/term-whitelist.md`，随仓库版本化，用户与 agent 均可维护）：
- **已掌握组**：用户明确已懂的术语。不解释无罪，允许降低解释频率；同一篇教程至多给一次轻量提示。
- **待观察组**：教程中解释过、待用户确认掌握的术语。**仍按非白名单对待（必须解释）**，确认掌握后才移入「已掌握」组。
- 流转规则：用户作业 summary 中体现已掌握的术语，每日维护运行时移入「已掌握」组并随仓库提交。

**硬性规则**：
1. **白名单外术语首次出现必须解释，绝无例外**（含「待观察」组）。
2. 解释必须**桥接已有知识**：优先类比 Java/Spring/MySQL/Redis 生态概念，自然融入行文，禁止百科式生硬定义。示例：
   - 好：「Rerank 重排序（类似 MySQL 先用索引粗筛出 100 行，再人工精挑 10 行——粗筛快但糙，精筛慢但准）」
   - 坏：「Rerank：一种重排序技术，用于对检索结果进行重排序。」
3. Python/AI 侧术语按"入门者"深度解释（用户 Python 入门中）；Java 侧概念可直接引用白名单已掌握词。
4. 同一术语同篇只在首次出现时解释，不重复堆叠。
5. 教程底部增设「📝 术语表」小节：汇总本篇解释过的非白名单术语（术语 + 一句话解释），并将这些术语写入 `skills/term-whitelist.md`「待观察」组随仓库提交。

### 13. 开箱优先与全量镜像（2026-10-17 升级为强制约束，适用一切框架）

**范围**：Spring AI / LangChain4j / Python 库 / 微服务中间件等所有教程、迁移文档、示例代码。

**原则一 开箱优先**：任何能力动手自研前，必须先证明官方没有开箱实现——
1. 查当前所用版本：本地官方文档镜像 + jar 实证（javap；META-INF/spring-configuration-metadata.json 查配置键；实证须覆盖全部相关模块 jar）
2. 查更高已发布 GA 版本（M 里程碑不算，仅作路线参考）
3. 有开箱 → 教程代码主线必须采用开箱实现，显著标注框架与版本
4. 无开箱 → 才允许自研，必须标注："⚠️ 自研范围 + 对标对象 + 待官方实现后替换"；**自研方案必须检索采用企业级最佳实践**（GitHub 优秀开源实现、官方博客、GitHub Discussions / Stack Overflow 等）并在教程中给出选型来源链接与选型理由，不得自行发明；无成熟参考时标注"暂无业界成熟方案，最小自拟实现"

**立项三问（框架能力类教程，写入正文开头，缺一不可）**：
当前版本有什么？/ 更高已发布 GA 版本有什么？/ 为什么不用更高版本？

**原则二 全量镜像**：
- Spring AI 官方文档（docs.spring.io/spring-ai/reference）全量镜像于仓库 docs/springai-official/：每页一个 .md，URL 路径即文件路径（.html→.md，如 api/chat/openai-chat.html → api/chat/openai-chat.md，index.html→index.md）；_manifest.txt 为来源清单，首行 # 注释记录对齐版本与抓取日期，抓取失败页以 # failed 注释追加在文件尾部
- 动手前先在镜像定位相关章节；镜像缺页 → 先补抓该页入镜像 + 更新 _manifest.txt，再下断言
- 框架版本升级后重抓全套镜像（_manifest.txt 即版本对齐凭证）
- 其他框架（LangChain4j / Python 库 / 中间件）同规则使用 docs/<framework>-official/，任务涉及章节必须先入镜像再下断言
- **按需调用（全框架统一机制，防上下文膨胀）**：镜像是仓库磁盘文件，任务克隆即得；执行时 Grep 定位相关章节 → 只 Read 命中的 1–3 页，严禁将镜像整目录/全量内容灌入上下文；仅版本升级重抓时全量抓取（写盘，不进上下文）

**三级验证链（所有框架行为断言，效力递增）**：本地镜像 → 官网抓取 → jar 实证（javap + META-INF/spring-configuration-metadata.json）；文档与 jar 冲突以 jar 为准。

**版本时效（2026-10-17 用户补充）**：教程主线必须基于当前所用版本（以镜像 _manifest.txt 对齐的 GA 版本为准）的开箱用法，不得以过时方案为主线；旧版本做法仅作"了解即可"对照，其他框架同理。

**版本基线锚定（2026-12-02 用户强制约束）**：教程中 Spring AI 的"当前所用版本"一律锚定 springai2-demo 架构版本（**Spring AI 2.0.1 GA**，docs/springai-official/_manifest.txt aligned: 2.0.1 为凭证）；后续教程产出的 Spring AI 版本断言以此为基线，**已产出的旧版本教程不回改不受影响**。其他框架沿用 _manifest.txt 对齐规则。

**禁止**：从未审查到的代码路径推断全局行为 / 凭训练记忆断言版本特定行为 / 把"文档没写"当"功能不存在"。

**产出前自检清单（教程写入文件前逐项过，任一不过先补证再写）**：
- [ ] 涉及能力查过官方开箱实现？（当前版本：镜像 + jar 双证）
- [ ] 更高 GA 版本有对应能力吗？立项三问写了吗？
- [ ] 所有框架行为断言都过了三级验证链？
- [ ] 引用的配置键在 spring-configuration-metadata.json 实证过？
- [ ] 自研实现标注了自研范围 + 对标对象 + 替换计划？
- [ ] 自研方案检索并采用了企业级最佳实践？来源与选型理由标注了吗？

继续有效（承接 2026-09-03 规则）：新旧做法对照（"✅ 新做法（推荐，开箱）"与"旧做法（了解即可，已被替代）"）；引用旧版本教程须在来源条目标注版本时效；手写环节只讲原理 + 最小可运行示例，禁止逐行展开底层实现。

## 执行步骤

```
0. 【同步远程】git pull --rebase origin main（防本地副本落后导致误判"未生成"）
1. 【全局幂等检查·三信号】读 .trae/tutorial_registry.json 按任务 guid 匹配；
   未命中再计算任务 slug，扫描 assignments/ 下所有日期子目录
   - 任一命中（注册表 OR assignments/*/<slug>/ 下任一 *.html） -> 跳过该任务，
     记录日志"已有教程（注册表/文件），跳过"，不评论
   - 皆未命中 -> 继续
2. 获取飞书任务详情（summary + description）
3. 解析路线图 HTML，确定当前 Phase，提取相关推荐项目和面试题
4. 读取 skills/term-whitelist.md，区分「已掌握/待观察」术语（供第 12 节规范使用）
5. 【镜像先行】先在 docs/springai-official/（或对应框架镜像目录）Grep 定位相关章节，缺页先补抓并更新 _manifest.txt，只 Read 命中页面（第 13 节）；再搜索互联网教程（至少 5 个来源，官方镜像对应页面须列入来源并标注对齐版本），同步确认最新 GA 版本及该主题的开箱实现情况（第 13 节）
6. 融合生成 <任务全称>.html（标题即文件名，见第 3 节），按上述规范
   - 代码块使用纯文本 <pre><code>，禁止 <span> 高亮标签
   - HTML 实体正确转义（< -> &lt; 等）
   - 白名单外专有名词首次出现必须桥接式解释；底部含「📝 术语表」
   - 代码主线优先框架开箱实现并标注版本；框架能力类教程正文开头写立项三问；主线基于当前 GA 版本开箱用法，自研环节标注自研范围/对标对象/替换计划，且自研方案须给出企业级最佳实践来源与选型理由（第 13 节）
7. 【Agent 校验】对生成的 HTML 执行第 11 节校验流程（含 11.6 术语解释抽查）
   - 校验通过 -> 继续步骤 8
   - 校验失败 -> 修复问题，重新校验（最多重试 2 次）
   - 仍失败 -> 记录错误日志，标记"生成失败"，跳过该任务
8. 存入 assignments/<due日期>/<slug>/<任务全称>.html（due日期≠当天时为逾期任务）
9. git add + commit + push 到路线图仓库（保留 git 流程，仓库不可访问时也不阻塞，
   写本地 commit 即可，远程 push 失败仅记录日志，不影响后续步骤 10/11）
10. 【上传飞书云盘·与 GitHub 同构】按 assignments/<due日期>/<slug>/<任务全称>.html
    的路径，在飞书云盘根目录创建同名层级目录：
    - 用 lark-cli drive +create-folder 逐级创建（assignments → <due日期> → <slug>）；
    - 已存在的目录跳过（可先 lark-cli drive +search --query <目录名> --doc-types folder
      或用 .trae/feishu_drive_cache.json 缓存 folder_token 复用，避免重复创建）
    - 用 lark-cli drive +upload --file <本地 <任务全称>.html> --name "<任务全称>.html"
      --folder-token <slug 目录的 folder_token> 上传
    - 返回结果中拿到 file_token 和 url（即 https://my.feishu.cn/file/<file_token>），
      立即写入 .trae/tutorial_registry.json 该 guid 条目：
      feishu_url / feishu_file_token / feishu_folder_path / raw_url_status="unavailable_github_repo_404"
11. 【评论·防重】确认注册表中该任务 guid 无 feishu_comment_id 后，单任务单命令执行
    lark-cli task +comment --task-id <guid> --content
    "📚 专属融合教程已生成（飞书云盘，可点击预览/下载）:
    <feishu_url>
    目录: assignments/<due日期>/<slug>/<任务全称>.html"
    （禁止 && 批量链；成功取得 comment_id 后写入注册表 feishu_comment_id 字段）
12. 【本地预览·可选，会话内可访问】集中复制今日 N 篇 HTML 到
    /workspace/今日作业教程_<TODAY>/<slug>.html，启动 nohup python3 -m http.server 8765
    & 后用 OpenPreview 工具传 command_id 和 http://localhost:8765/ 给用户；
    会话历史保留在 Trae 自动化执行历史中（以启动时间命名），会话内 URL 可长期访问
13. 将本篇新解释术语写入 skills/term-whitelist.md「待观察」组，随仓库提交
```

## 输出

| 产出 | 位置 |
|------|------|
| <任务全称>.html（本地） | assignments/YYYY-MM-DD/<slug>/<任务全称>.html |
| <任务全称>.html（飞书云盘） | 飞书云盘根 → assignments → YYYY-MM-DD → <slug> → <任务全称>.html，URL 形如 https://my.feishu.cn/file/<file_token> |
| 飞书任务评论 | 包含飞书云盘 URL，可直接点击预览/在浏览器中打开 |
| 本地预览（会话内） | http://localhost:8765/ 由 OpenPreview 暴露，会话历史保留可回看 |
