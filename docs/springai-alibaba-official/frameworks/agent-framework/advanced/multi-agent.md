- Agent Framework

- 高级功能

- 多智能体（Multi-agent）

# 多智能体（Multi-agent）

**Multi-agent**  将复杂的应用程序分解为多个协同工作的专业化Agent。与依赖单个Agent处理所有步骤不同，**Multi-agent架构** 允许你将更小、更专注的Agent组合成协调的工作流。

Multi-agent系统在以下情况下很有用：

- 单个Agent拥有太多工具，难以做出正确的工具选择决策

- 上下文或记忆增长过大，单个Agent难以有效跟踪

- 任务需要**专业化** （例如：规划器、研究员、数学专家）

## Multi-agent模式

Spring AI Alibaba支持以下Multi-agent模式：

| 模式 | 工作原理 | 控制流 | 使用场景 |
|---|---|---|---|
| [**Tool Calling** ](https://java2ai.com/docs/frameworks/agent-framework/advanced/multi-agent/#tool-calling) | [Supervisor Agent将其他Agent作为*工具*调用](https://java2ai.com/docs/frameworks/agent-framework/advanced/agent-tool)。"工具"Agent不直接与用户对话——它们只执行任务并返回结果。 | 集中式：所有路由都通过调用Agent。 | 任务编排、结构化工作流。 |
| [**Handoffs** ](https://java2ai.com/docs/frameworks/agent-framework/advanced/multi-agent/#Handoffs) | 当前的Agent决定将控制权转移给另一个Agent。活动Agent随之变更，用户可以继续与新的Agent直接交互。 | 去中心化：Agent可以改变当前由谁来担当活跃Agent。 | 跨领域对话、专家接管。 |

## 选择模式

| 问题 | 工具调用 (Agent Tool) | 交接（Handoffs） |
|---|---|---|
| 需要集中控制工作流程？ | ✅ 是 | ❌ 否 |
| 希望Agent直接与用户交互？ | ❌ 否 | ✅ 是 |
| 专家之间复杂的、类人对话？ | ❌ 有限 | ✅ 强 |

你可以混合使用两种模式——使用**交接** 进行Agent切换，并让每个Agent**将子Agent作为工具调用** 来执行专门任务。

关于工具调用模式的使用请查看 [Agent Tool 文档](https://java2ai.com/docs/frameworks/agent-framework/advanced/agent-tool)。

## 自定义Agent上下文

Multi-agent设计的核心是**上下文工程** ——决定每个Agent看到什么信息。Spring AI Alibaba 为你提供细粒度的控制：

- 将对话或状态的哪些部分传递给每个Agent

- 为子Agent定制专门的提示

- 包含/排除中间推理

- 为每个Agent自定义输入/输出格式

系统的质量**在很大程度上取决于** 上下文工程。目标是确保每个Agent都能访问执行任务所需的正确数据，无论它是作为工具还是作为活动Agent。

## Instruction 占位符

在 Multi-agent 系统中，`instruction` 支持使用**占位符** 来动态引用状态中的数据。这是实现 Agent 之间数据传递的关键机制。

### 支持的占位符

| 占位符 | 说明 | 使用场景 |
|---|---|---|
| `{input}` | 用户输入的原始内容 | 第一个Agent或需要用户输入的 Agent |
| `{outputKey}` | 引用其他Agent通过 `outputKey` 存储的输出 | 顺序执行中，后续Agent引用前面Agent的输出 |
| `{stateKey}` | 引用状态中的任意键值 | 访问状态中的任何数据 |

### 占位符工作原理

1. **自动替换** ：系统会在执行 Agent 的 instruction 时，自动将占位符替换为对应的实际值

2. **状态查找** ：占位符会从当前状态（`OverAllState`）中查找对应的值

3. **类型安全** ：占位符的值会被转换为字符串并插入到 instruction 中

### 使用示例

```
// 第一个Agent：使用 {input} 获取用户输入

ReactAgent writerAgent = ReactAgent.builder()

    .name("writer_agent")

    .instruction("你是一个知名的作家。请根据用户的提问进行回答：{input}。")

    .outputKey("article")

    .build();

// 第二个Agent：使用 {article} 引用第一个Agent的输出

ReactAgent reviewerAgent = ReactAgent.builder()

    .name("reviewer_agent")

    .instruction("请对文章进行评审修正：\n{article}，最终返回评审修正后的文章内容")

    .outputKey("reviewed_article")

    .build();
```
### 最佳实践

1. **明确命名** ：使用有意义的 `outputKey`，便于后续Agent引用

2. **占位符格式** ：使用 `{keyName}` 格式，确保与 `outputKey` 一致

3. **错误处理** ：如果占位符对应的值不存在，系统会保留原始占位符文本

4. **多值引用** ：可以在一个 instruction 中使用多个占位符

💡 **提示** ：占位符机制使得 Agent 之间的数据传递变得简单直观，无需手动管理状态传递逻辑。

## 交接（Handoffs）

💡 **重要参数说明** ：在多 Agent 模式下，以下参数对于控制 Agent 行为和上下文传递至关重要：

1. **`instruction`** ：用于在当前 Agent 节点处插入新的问题说明，引导模型和流程运行。支持使用占位符（如 `{input}`、`{outputKey}` 等）来动态引用状态中的数据，实现 Agent 之间的数据传递。

2. **`returnReasoningContent`** ：控制子 Agent 的上下文是否返回父流程中。如果设置为 `false`，则其他 Agent 不会有机会看到这个子 Agent 内部的推理过程，它们只能看到这个 Agent 输出的内容（比如通过 `outputKey` 引用）。这对于减少上下文大小、提高效率非常有用。

3. **`includeContents`** ：父流程中可能包含非常多子 Agent 的推理过程、每个子 Agent 的输出等。`includeContents` 用来控制当前子 Agent 执行时，是只基于自己的 `instruction` 给到的内容工作，还是会带上所有父流程的上下文。设置为 `false` 可以让子 Agent 专注于自己的任务，不受父流程复杂上下文的影响。

4. **`outputKey`** ：指定输出内容的键名，可被后续 Agent 通过占位符引用（如 `{outputKey}`）。使用有意义的 `outputKey` 名称，便于后续 Agent 引用和状态管理。

5. **`systemPrompt` 和 `instruction`（Routing 和 Supervisor）** ：`LlmRoutingAgent` 和 `SupervisorAgent` 还支持定制 `systemPrompt` 和 `instruction`，用于覆盖默认实现，控制后续任务流转的行为。`systemPrompt` 定义路由决策的整体框架，`instruction` 提供具体的路由指导。

在**交接** 模式中，Agent可以直接将控制权传递给彼此。"活动"Agent会发生变化，用户与当前拥有控制权的Agent进行交互。

流程：

1. **当前Agent** 决定它需要另一个Agent的帮助

2. 它将控制权（和状态）传递给**下一个Agent**

3. **新Agent** 直接与用户交互，直到它决定再次交接或完成

### 顺序执行（Sequential Agent）

在**顺序执行** 模式中，多个Agent按预定义的顺序依次执行。每个Agent的输出成为下一个Agent的输入。

流程：

1. **Agent A** 处理初始输入

2. **Agent A** 的输出传递给**Agent B**

3. **Agent B** 处理并传递给**Agent C**

4. 最后一个Agent返回最终结果

![](https://aka.doubaocdn.com/s/KF7Kx4OLwf)

#### 实现

SequentialAgent 实现示例

[查看完整代码](https://github.com/alibaba/spring-ai-alibaba/tree/main/examples/documentation/src/main/java/com/alibaba/cloud/ai/examples/documentation/framework/advanced/MultiAgentExample.java)

```
import com.alibaba.cloud.ai.graph.agent.flow.agent.SequentialAgent;

import com.alibaba.cloud.ai.graph.OverAllState;

// 创建专业化的子Agent

ReactAgent writerAgent = ReactAgent.builder()

  .name("writer_agent")

  .model(chatModel)

  .description("专业写作Agent")

  .instruction("你是一个知名的作家，擅长写作和创作。请根据用户的提问进行回答：{input}。") 

  .outputKey("article") 

  .build();

ReactAgent reviewerAgent = ReactAgent.builder()

  .name("reviewer_agent")

  .model(chatModel)

  .description("专业评审Agent")

  .instruction("你是一个知名的评论家，擅长对文章进行评论和修改。" +

 "对于散文类文章，请确保文章中必须包含对于西湖风景的描述。待评论文章：

 {article}" + 

               "最终只返回修改后的文章，不要包含任何评论信息。")

  .outputKey("reviewed_article") 

  .build();

// 创建顺序Agent

SequentialAgent blogAgent = SequentialAgent.builder() 

  .name("blog_agent")

  .description("根据用户给定的主题写一篇文章，然后将文章交给评论员进行评论")

  .subAgents(List.of(writerAgent, reviewerAgent)) 

  .build();

// 使用

Optional<OverAllState> result = blogAgent.invoke("帮我写一个100字左右的散文");

if (result.isPresent()) {

  OverAllState state = result.get();

  // 访问第一个Agent的输出

 state.value("article").ifPresent(article -> { 

      if (article instanceof AssistantMessage) {

          System.out.println("原始文章: " + ((AssistantMessage) article).getText());

      }

  });

  // 访问第二个Agent的输出

 state.value("reviewed_article").ifPresent(reviewedArticle -> { 

      if (reviewedArticle instanceof AssistantMessage) {

          System.out.println("评审后文章: " + ((AssistantMessage) reviewedArticle).getText());

      }

  });

}
```
#### 关键特性

1. **按顺序执行** ：Agent按照 `subAgents` 列表中定义的顺序执行

2. **状态传递** ：每个Agent的输出通过 `outputKey` 存储在状态中，可被后续Agent访问

3. **消息历史** ：默认情况下，所有Agent共享消息历史

4. **推理内容控制** ：使用 `returnReasoningContents` 控制是否在消息历史中包含中间推理

#### 控制推理内容

控制推理内容示例

[查看完整代码](https://github.com/alibaba/spring-ai-alibaba/tree/main/examples/documentation/src/main/java/com/alibaba/cloud/ai/examples/documentation/framework/advanced/MultiAgentExample.java)

```
ReactAgent writerAgent = ReactAgent.builder()

  .name("writer_agent")

  .model(chatModel)

  .returnReasoningContents(true) 

  .outputKey("article")

  .build();

ReactAgent reviewerAgent = ReactAgent.builder()

  .name("reviewer_agent")

  .model(chatModel)

  .instruction("请对文章进行评审修正：

{article}，最终返回评审修正后的文章内容") 

  .includeContents(true) // 包含上一个Agent的推理内容 

  .returnReasoningContents(true) 

  .outputKey("reviewed_article")

  .build();

SequentialAgent blogAgent = SequentialAgent.builder()

  .name("blog_agent")

  .subAgents(List.of(writerAgent, reviewerAgent))

  .build();

Optional<OverAllState> result = blogAgent.invoke("帮我写一个100字左右的散文");

if (result.isPresent()) {

  // 消息历史将包含所有工具调用和推理过程

  List<Message> messages = (List<Message>) result.get().value("messages").orElse(List.of()); 

  System.out.println("消息数量: " + messages.size()); // 包含所有中间步骤

}
```
### 并行执行（Parallel Agent）

在**并行执行** 模式中，多个Agent同时处理相同的输入。它们的结果被收集并合并。

流程：

1. 输入同时发送给**所有Agent**

2. 所有Agent**并行** 处理

3. 结果被**合并** 成单一输出

![](https://aka.doubaocdn.com/s/P3aEgRUKVg)

#### 实现

ParallelAgent 实现示例

[查看完整代码](https://github.com/alibaba/spring-ai-alibaba/tree/main/examples/documentation/src/main/java/com/alibaba/cloud/ai/examples/documentation/framework/advanced/MultiAgentExample.java)

```
import com.alibaba.cloud.ai.graph.agent.flow.agent.ParallelAgent;

// 创建多个专业化Agent

ReactAgent proseWriterAgent = ReactAgent.builder()

  .name("prose_writer_agent")

  .model(chatModel)

  .description("专门写散文的AI助手")

  .instruction("你是一个知名的散文作家，擅长写优美的散文。" +

               "用户会给你一个主题：{input}，你只需要创作一篇100字左右的散文。") 

  .outputKey("prose_result") 

  .build();

ReactAgent poemWriterAgent = ReactAgent.builder()

  .name("poem_writer_agent")

  .model(chatModel)

  .description("专门写现代诗的AI助手")

  .instruction("你是一个知名的现代诗人，擅长写现代诗。" +

               "用户会给你的主题是：{input}，你只需要创作一首现代诗。") 

  .outputKey("poem_result") 

  .build();

ReactAgent summaryAgent = ReactAgent.builder()

  .name("summary_agent")

  .model(chatModel)

  .description("专门做内容总结的AI助手")

  .instruction("你是一个专业的内容分析师，擅长对主题进行总结和提炼。" +

               "用户会给你一个主题：{input}，你只需要对这个主题进行简要总结。") 

  .outputKey("summary_result") 

  .build();

// 创建并行Agent

ParallelAgent parallelAgent = ParallelAgent.builder() 

  .name("parallel_creative_agent")

  .description("并行执行多个创作任务，包括写散文、写诗和做总结")

  .mergeOutputKey("merged_results") 

  .subAgents(List.of(proseWriterAgent, poemWriterAgent, summaryAgent)) 

  .mergeStrategy(new ParallelAgent.DefaultMergeStrategy()) 

  .build();

// 使用

Optional<OverAllState> result = parallelAgent.invoke("以'西湖'为主题");

if (result.isPresent()) {

  OverAllState state = result.get();

  // 访问各个Agent的输出

 state.value("prose_result").ifPresent(r -> 

          System.out.println("散文: " + r));

 state.value("poem_result").ifPresent(r -> 

          System.out.println("诗歌: " + r));

 state.value("summary_result").ifPresent(r -> 

          System.out.println("总结: " + r));

  // 访问合并后的结果

 state.value("merged_results").ifPresent(r -> 

          System.out.println("合并结果: " + r));

}
```
#### 自定义合并策略

你可以实现自定义的合并策略来控制如何组合多个Agent的输出：

自定义合并策略完整示例

[查看完整代码](https://github.com/alibaba/spring-ai-alibaba/tree/main/examples/documentation/src/main/java/com/alibaba/cloud/ai/examples/documentation/framework/advanced/MultiAgentExample.java)

```
public class CustomMergeStrategy implements ParallelAgent.MergeStrategy {

  @Override

  public Map<String, Object> merge(Map<String, Object> mergedState, OverAllState state) { 

      // 从每个Agent的状态中提取输出

 state.data().forEach((key, value) -> {

          if (key.endsWith("_result")) {

              Message message = (Message) value;

              Object existing = mergedState.get("all_results");

              if (existing == null) {

 mergedState.put("all_results", message.getText());

              }

              else {

 mergedState.put("all_results", existing + "

---

" + message.getText());

              }

          }

      });

      return mergedState;

  }

}

// 使用自定义合并策略

ParallelAgent parallelAgent = ParallelAgent.builder()

  .name("parallel_agent")

  .subAgents(List.of(agent1, agent2, agent3))

  .mergeStrategy(new CustomMergeStrategy()) 

  .mergeOutputKey("final_merged_result") 

  .build();
```
### 路由（LlmRoutingAgent）

在**路由模式** 中，使用大语言模型（LLM）动态决定将请求路由到哪个子Agent。这种模式非常适合需要智能选择不同专家Agent的场景。

流程：

1. **路由Agent** 接收用户输入

2. **LLM** 分析输入并决定最合适的子Agent

3. **选中的子Agent** 处理请求

4. 结果返回给用户

![](https://aka.doubaocdn.com/s/xF23Cf2hnL)

#### 实现

LlmRoutingAgent 实现示例

[查看完整代码](https://github.com/alibaba/spring-ai-alibaba/tree/main/examples/documentation/src/main/java/com/alibaba/cloud/ai/examples/documentation/framework/advanced/MultiAgentExample.java)

```
import com.alibaba.cloud.ai.graph.agent.flow.agent.LlmRoutingAgent;

import com.alibaba.cloud.ai.graph.agent.ReactAgent;

// 创建专业化的子Agent

ReactAgent writerAgent = ReactAgent.builder()

  .name("writer_agent")

  .model(chatModel)

  .description("擅长创作各类文章，包括散文、诗歌等文学作品")

  .instruction("你是一个知名的作家，擅长写作和创作。请根据用户的提问进行回答。")

  .outputKey("writer_output")

  .build();

ReactAgent reviewerAgent = ReactAgent.builder()

  .name("reviewer_agent")

  .model(chatModel)

  .description("擅长对文章进行评论、修改和润色")

  .instruction("你是一个知名的评论家，擅长对文章进行评论和修改。" +

               "对于散文类文章，请确保文章中必须包含对于西湖风景的描述。")

  .outputKey("reviewer_output")

  .build();

ReactAgent translatorAgent = ReactAgent.builder()

  .name("translator_agent")

  .model(chatModel)

  .description("擅长将文章翻译成各种语言")

  .instruction("你是一个专业的翻译家，能够准确地将文章翻译成目标语言。")

  .outputKey("translator_output")

  .build();

// 创建路由Agent

LlmRoutingAgent routingAgent = LlmRoutingAgent.builder()

  .name("content_routing_agent")

  .description("根据用户需求智能路由到合适的专家Agent")

  .model(chatModel) 

  .subAgents(List.of(writerAgent, reviewerAgent, translatorAgent)) 

  .build();

// 使用 - LLM会自动选择最合适的Agent

Optional<OverAllState> result1 = routingAgent.invoke("帮我写一篇关于春天的散文");

// LLM会路由到 writerAgent

Optional<OverAllState> result2 = routingAgent.invoke("请帮我修改这篇文章：春天来了，花开了。");

// LLM会路由到 reviewerAgent

Optional<OverAllState> result3 = routingAgent.invoke("请将以下内容翻译成英文：春暖花开");

// LLM会路由到 translatorAgent
```
#### 关键特性

1. **智能路由** ：LLM根据输入内容和子Agent的描述自动选择最合适的Agent

2. **灵活扩展** ：可以轻松添加新的专家Agent，LLM会自动识别并路由

3. **描述驱动** ：子Agent的 `description` 非常重要，它告诉LLM何时应该选择该Agent

4. **单次执行** ：每次请求只路由到一个Agent执行

#### 优化路由准确性

为了提高路由的准确性，需要注意以下几点：

优化路由准确性示例

[查看完整代码](https://github.com/alibaba/spring-ai-alibaba/tree/main/examples/documentation/src/main/java/com/alibaba/cloud/ai/examples/documentation/framework/advanced/MultiAgentExample.java)

```
// 1. 提供清晰明确的Agent描述

ReactAgent codeAgent = ReactAgent.builder()

  .name("code_agent")

  .model(chatModel)

  .description("专门处理编程相关问题，包括代码编写、调试、重构和优化。" + 

               "擅长Java、Python、JavaScript等主流编程语言。") 

  .instruction("你是一个资深的软件工程师...")

  .build();

// 2. 明确Agent的职责边界

ReactAgent businessAgent = ReactAgent.builder()

  .name("business_agent")

  .model(chatModel)

  .description("专门处理商业分析、市场研究和战略规划问题。" + 

               "不处理技术实现细节。") 

