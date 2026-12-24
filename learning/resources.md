# 三个主站怎么用

[从 D4 继续](first-week.md#d4-模型内部的向量和检索向量能直接互换吗) · [每天的问题与直达链接](modules.md) · [10 周总览](plan.md)

2026-12-16 按公开目录、相关章节和题目抽查。日常以每日表里的一节为起点，带着自己的问题看。能举例、能验证就停，不需要把相同内容在三站读三遍。

| 网站 | 用它做什么 | 优先看哪些部分 |
| --- | --- | --- |
| [Didilili · AI 智能体实战指南](https://didilili.github.io/ai-agents-from-zero/#/README) | 顺着案例拆输入、输出和执行流程。把 Python 案例里的数据结构、调用次序与故障分支画出来，再用 Go 实现 | 1-1 至 1-3 帮助选方案，13–14 看消息与解析，18–19 看检索，17、21、20 依次看工具、循环和协议。23 只看状态，30 只看损失和 LoRA |
| [小林 · 大模型面试题](https://xiaolinnote.com/ai/) | 看图解释机制，对照自己的例子，找一个能让回答失效的条件 | [Transformer](https://xiaolinnote.com/ai/llm/transformer_architecture.html)、[RAG 评估](https://xiaolinnote.com/ai/rag/18_evaluation.html)、[工具故障](https://xiaolinnote.com/ai/tools/18_tool_reliability.html)、[延迟追踪](https://xiaolinnote.com/ai/agent/21_agent_latency_trace.html) |
| [面栈](https://mianstack.com/) | 读题后先关掉答案，限时 90 秒讲清结论、依据和边界。再对照参考答案，记下漏掉的追问 | [模型推理](https://mianstack.com/knowledge/llm/)、[AI 工程](https://mianstack.com/knowledge/ai-engineering/)、[RAG](https://mianstack.com/knowledge/rag/)、[Agent](https://mianstack.com/knowledge/agent/)。第 10 周选看 [岗位面经](https://mianstack.com/roles/ai-app/interviews/) |

**怎么取舍**　[Didilili 的目录](https://didilili.github.io/ai-agents-from-zero/_sidebar.md) 也有 Coze、Dify、LangChain、LangGraph 和完整训练案例。先抓住一条能在 Go 里复现的流程。目标岗位明确要求 Python 框架时，可以用同一组输入复现第 17 或 19 章中的一个案例，再比较两版实现。面栈单题能读到参考内容，[部分面经](https://mianstack.com/interview/mj-nc-2026-7153/) 的全文需要登录，日常练习可直接用题目页。

## 遇到这些具体问题才加读

三站都涉及工程和评测。以下资料用于核对公式、版本相关行为或 Go 实现细节。每次只查卡住的一项。

| 什么时候查 | 先查哪一段 | 要核对什么 |
| --- | --- | --- |
| W01 能讲原理却不会算 | [动手学深度学习 · 注意力与掩码](https://zh.d2l.ai/chapter_attention/attention-scoring.html) 和 [softmax 与交叉熵](https://zh.d2l.ai/chapter_linear-classification/softmax-regression.html) | 手算两行注意力、两个候选的损失。想看到真实 token 边界再查 [分词器](https://huggingface.co/learn/llm-course/zh-CN/chapter2/4) |
| W02 分不清输入和输出时间 | [Ollama 生成接口](https://docs.ollama.com/api/generate) 与 [运行中模型](https://docs.ollama.com/api/ps) | 逐项解释 token 数、加载耗时、输入处理和生成耗时，记录单位和实际可见的字段 |
| W03 兼容接口的输出约束不确定 | [本地 Ollama 的 format](https://docs.ollama.com/capabilities/structured-outputs) 或 [OpenAI 结构化输出](https://developers.openai.com/api/docs/guides/structured-outputs)，再看 [Go JSON 解码器](https://pkg.go.dev/encoding/json#Decoder.DisallowUnknownFields) | 确认实际服务是否支持 Schema、如何表示拒答与截断。Go 拒绝未知字段后仍需另查必填项和事实 |
| W03–W05 如何公平比较检索前后 | [开发与测试数据划分](https://developers.google.com/machine-learning/crash-course/overfitting/dividing-datasets)、[Elastic 排名评估](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/search-rank-eval) | 对照 [邮轮规则题评分约定](../projects/cruise-agent/README.md) 手算多证据题。需要真实向量时查 [Ollama embed](https://docs.ollama.com/api/embed)，不需要安装 Elastic |
| W05–W07 分不清谁请求、谁执行 | [Ollama 工具调用](https://docs.ollama.com/capabilities/tool-calling) 与 [MCP 工具规范](https://modelcontextprotocol.io/specification/latest/server/tools) | 对照一次模型工具请求与 MCP 客户端调用，把执行权限、消息方向和工具错误标在图上 |
| W07–W08 怎样核对定金和尾款 | [Stripe 状态](https://docs.stripe.com/payments/paymentintents/lifecycle) · [PaymentIntent 字段](https://docs.stripe.com/api/payment_intents/object) · [Webhook](https://docs.stripe.com/webhooks) | 核对每期支付对象、目标金额和已收金额的差别。用重复、乱序、币种冲突样本检验核账结果 |
| W08 需要证明取消和回归有效 | [Go context](https://pkg.go.dev/context#WithTimeout)、[httptest](https://pkg.go.dev/net/http/httptest)、[评估实践](https://developers.openai.com/api/docs/guides/evaluation-best-practices) | 用可控慢服务重现断流，保存观察范围与断言。把发现的失败样本加进回归集 |

## 原有参考库

[知识地图](knowledge-map.md) 沿用 F01–F18 编号，方便追查原理。以下是备查材料，无需逐条打卡。

<details>
<summary>展开课程、论文、工具文档和编号</summary>

### 基础与模型原理

| 编号 | 原始资料 | 阅读范围与任务 |
| --- | --- | --- |
| F01 | [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) | M00—M01 按问题查阅。按缺口选损失与梯度、泛化与过拟合、神经网络、embedding 和 LLM 相关模块。用一个数值例子解释计算与数据拆分，不要求先学完整套经典 ML。 |
| F02 | [Hugging Face 中文 LLM Course](https://huggingface.co/learn/llm-course/zh-CN/chapter1/1) | M00—M01 按问题查阅。先看第 1 章模型类型和工作方式，随后定向看第 2 章的 tokenizer 与模型输入。第 6 章分词细节按需。代码实验需要能读基础 Python，遇缺口再回查 F18。 |
| F03 | [Attention Is All You Need](https://arxiv.org/abs/1706.03762) | M01 辅助。先看结构图、attention 和位置表示，理解 Q/K/V 与掩码。原始架构与具体新模型可能不同，不要求复现全部训练。 |
| F04 | [InstructGPT](https://arxiv.org/abs/2203.02155) · [DPO](https://arxiv.org/abs/2305.18290) | M02 选读流程图与摘要，区分示范数据的监督微调和偏好对齐，认识不同对齐方法。无需本期实现强化学习训练。 |
| F05 | [Transformers Text generation](https://huggingface.co/docs/transformers/main/en/llm_tutorial) · [KV cache](https://huggingface.co/docs/transformers/main/en/kv_cache) | M02 认识生成、采样与缓存，部署问题出现时回看推理资源。文档 main 分支可能需要开发版本，实际安装时选匹配的稳定版本，不照抄模型名与版本。 |
| F06 | [LoRA 原始论文](https://arxiv.org/abs/2106.09685) | M02 了解冻结基座与低秩参数更新，说明数据和训练目标。先会判断是否需要，不强制跑训练。 |
| F07 | [Hugging Face PEFT](https://huggingface.co/docs/peft/index) | M02 浏览总览，区分微调方法与具体工具。只有确定训练需求后再读执行教程。 |
| F08 | [Transformers 量化概览](https://huggingface.co/docs/transformers/en/quantization/overview) · [蒸馏原始论文](https://arxiv.org/abs/1503.02531) | M02 认识量化与蒸馏的不同目的，部署问题出现时再结合硬件。各选相关概念阅读，不比较所有算法。 |

### 应用与工程

| 编号 | 原始资料 | 阅读范围与任务 |
| --- | --- | --- |
| F09 | [Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering) · [Structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs) | M03 重点。区分指令、示例、上下文、Schema 与业务校验，记录拒答与中断。OpenAI 格式兼容的服务未必支持相同特性，具体以所用模型文档和实验为准。 |
| F10 | [Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) | 全程参考。任务标准、基线、开发与留出样例、人工核对和持续回归。借鉴方法，不要求使用特定评估平台。 |
| F11 | [RAG 原始论文](https://arxiv.org/abs/2005.11401) | M04 先读整体架构，理解检索与生成组合。现代应用流水线未必复现论文中的联合训练方法。 |
| F12 | [Qdrant Semantic Search 101](https://qdrant.tech/documentation/tutorials-basics/search-beginners/) · [Hybrid Queries](https://qdrant.tech/documentation/search/hybrid-queries/) | M04 先看语义检索，优化问题出现时按失败原因选读混合检索。阅读不要求开通云服务，实际存储可采用自己的简单方案。 |
| F13 | [pgvector 官方仓库](https://github.com/pgvector/pgvector) | M04 按需查距离、查询和索引。决定使用 PostgreSQL 时再实践，小数据先确保正确性。 |
| F14 | [Building effective agents](https://www.anthropic.com/research/building-effective-agents) · [ReAct](https://arxiv.org/abs/2210.03629) | M05 理解固定工作流与动态决策。前者发表于 2024 年，工具细节需查当前文档。后者用于认识行动与观察的组织思路，不要求模型暴露内部推理。 |
| F15 | [Claude Tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) | M05 理解定义、请求、执行和结果回传。协议思想通用，具体消息字段按所用服务核对。 |
| F16 | [MCP 官方介绍](https://modelcontextprotocol.io/docs/getting-started/intro) | M05 理解客户端、服务端与工具的关系，实现 server 为选修。实际使用时核对协议版本。 |
| F17 | [Ollama 上下文与资源](https://docs.ollama.com/context-length) · [vLLM 文档](https://docs.vllm.ai/en/latest/) | M02、M06 复用已有 Ollama 经验，重点看上下文资源与部署取舍。vLLM 作为推理服务参考，不强制同时安装或购买 GPU。 |
| F18 | [Go 官方文档](https://go.dev/doc/) · [Python 官方教程](https://docs.python.org/3/tutorial/) · [MDN SSE](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events) | 全程按需回查。Go 的 context、HTTP 和测试。Python 的数据、模块、异常和 JSON。流式实验再查 SSE。不将已有后端基础重列为整周课程。 |

</details>

## 实际服务资料

已有 OpenAI 标准调用经验继续复用。实际供应商、模型、embedding、结构化输出和工具能力分别核实。保留 [DeepSeek 文档](https://api-docs.deepseek.com/) 作为可选供应商参考，不默认改用它，也不把聊天能力等同于 embedding 能力。

| 实际使用项 | 官方文档链接 | 当前用途 | 模型或版本 | 最近验证日期 |
| --- | --- | --- | --- | --- |
| 模型服务 | 待填 | 复用已有调用，核对功能 | 待填 | 待填 |
| 本地 Ollama 模型 | 待填 | 复用已有部署经验 | 待填 | 待填 |
| embedding 模型 | 待选择 | M04 检索实验 | 待填 | 待填 |

## 笔记保留哪些信息

在问题记录中写原始链接、实际阅读日期、自己的答案、依据和未解决部分。操作问题关联代码与实际结果。状态可用“未读、已读未实践、已实践、需更新”。只存链接、摘要和自己的成果，不搬运受限资料全文。
