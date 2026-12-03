# 分层学习资料索引

先确定要回答的问题，再从这些原始资料中查相关段落。Google 与 Hugging Face 课程用于补模型基础，论文用于追查原理与架构，不要求按章节刷完或先读完再输出。模块问题见 [问题清单](modules.md)，答案保存在 [每日内容](../content/entries/README.md)。

基础来源于 2026-12-02 核对，沿用的检索与后端参考链接于 2026-12-01 核对。资料语言、接口和章节会变化，实践时选择与当前环境匹配的稳定版本；链接可访问不等于已经学完或运行验证。

## 基础与模型原理

| 编号 | 原始资料 | 阅读范围与任务 |
| --- | --- | --- |
| F01 | [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) | M00—M01 按问题查阅。按缺口选损失与梯度、泛化与过拟合、神经网络、embedding 和 LLM 相关模块。用一个数值例子解释计算与数据拆分，不要求先学完整套经典 ML。 |
| F02 | [Hugging Face 中文 LLM Course](https://huggingface.co/learn/llm-course/zh-CN/chapter1/1) | M00—M01 按问题查阅。先看第 1 章模型类型和工作方式，随后定向看第 2 章的 tokenizer 与模型输入；第 6 章分词细节按需。代码实验需要能读基础 Python，遇缺口再回查 F18。 |
| F03 | [Attention Is All You Need](https://arxiv.org/abs/1706.03762) | M01 辅助。先看结构图、attention 和位置表示，理解 Q/K/V 与掩码。原始架构与具体新模型可能不同，不要求复现全部训练。 |
| F04 | [InstructGPT](https://arxiv.org/abs/2203.02155)；[DPO](https://arxiv.org/abs/2305.18290) | M02 选读流程图与摘要，区分示范数据的监督微调和偏好对齐，认识不同对齐方法。无需本期实现强化学习训练。 |
| F05 | [Transformers Text generation](https://huggingface.co/docs/transformers/main/en/llm_tutorial)；[KV cache](https://huggingface.co/docs/transformers/main/en/kv_cache) | M02 认识生成、采样与缓存，部署问题出现时回看推理资源。文档 main 分支可能需要开发版本，实际安装时选匹配的稳定版本，不照抄模型名与版本。 |
| F06 | [LoRA 原始论文](https://arxiv.org/abs/2106.09685) | M02 了解冻结基座与低秩参数更新，说明数据和训练目标。先会判断是否需要，不强制跑训练。 |
| F07 | [Hugging Face PEFT](https://huggingface.co/docs/peft/index) | M02 浏览总览，区分微调方法与具体工具；只有确定训练需求后再读执行教程。 |
| F08 | [Transformers 量化概览](https://huggingface.co/docs/transformers/en/quantization/overview)；[蒸馏原始论文](https://arxiv.org/abs/1503.02531) | M02 认识量化与蒸馏的不同目的，部署问题出现时再结合硬件。各选相关概念阅读，不比较所有算法。 |

## 应用与工程

| 编号 | 原始资料 | 阅读范围与任务 |
| --- | --- | --- |
| F09 | [Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering)；[Structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs) | M03 重点。区分指令、示例、上下文、Schema 与业务校验，记录拒答与中断。OpenAI 格式兼容的服务未必支持相同特性，具体以所用模型文档和实验为准。 |
| F10 | [Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) | 全程参考。任务标准、基线、开发与留出样例、人工核对和持续回归；借鉴方法，不要求使用特定评估平台。 |
| F11 | [RAG 原始论文](https://arxiv.org/abs/2005.11401) | M04 先读整体架构，理解检索与生成组合。现代应用流水线未必复现论文中的联合训练方法。 |
| F12 | [Qdrant Semantic Search 101](https://qdrant.tech/documentation/tutorials-basics/search-beginners/)；[Hybrid Queries](https://qdrant.tech/documentation/search/hybrid-queries/) | M04 先看语义检索，优化问题出现时按失败原因选读混合检索。阅读不要求开通云服务，实际存储可采用自己的简单方案。 |
| F13 | [pgvector 官方仓库](https://github.com/pgvector/pgvector) | M04 按需查距离、查询和索引；决定使用 PostgreSQL 时再实践，小数据先确保正确性。 |
| F14 | [Building effective agents](https://www.anthropic.com/research/building-effective-agents)；[ReAct](https://arxiv.org/abs/2210.03629) | M05 理解固定工作流与动态决策。前者发表于 2024 年，工具细节需查当前文档；后者用于认识行动与观察的组织思路，不要求模型暴露内部推理。 |
| F15 | [Claude Tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) | M05 理解定义、请求、执行和结果回传；协议思想通用，具体消息字段按所用服务核对。 |
| F16 | [MCP 官方介绍](https://modelcontextprotocol.io/docs/getting-started/intro) | M05 理解客户端、服务端与工具的关系，实现 server 为选修；实际使用时核对协议版本。 |
| F17 | [Ollama 上下文与资源](https://docs.ollama.com/context-length)；[vLLM 文档](https://docs.vllm.ai/en/latest/) | M02、M06 复用已有 Ollama 经验，重点看上下文资源与部署取舍。vLLM 作为推理服务参考，不强制同时安装或购买 GPU。 |
| F18 | [Go 官方文档](https://go.dev/doc/)；[Python 官方教程](https://docs.python.org/3/tutorial/)；[MDN SSE](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events) | 全程按需回查。Go 的 context、HTTP 和测试；Python 的数据、模块、异常和 JSON；流式实验再查 SSE。不将已有后端基础重列为整周课程。 |

## 实际服务资料

已有 OpenAI 标准调用经验继续复用；实际供应商、模型、embedding、结构化输出和工具能力分别核实。保留 [DeepSeek 文档](https://api-docs.deepseek.com/) 作为可选供应商参考，不默认改用它，也不把聊天能力等同于 embedding 能力。

| 实际使用项 | 官方文档链接 | 当前用途 | 模型或版本 | 最近验证日期 |
| --- | --- | --- | --- | --- |
| 模型服务 | 待填 | 复用已有调用，核对功能 | 待填 | 待填 |
| 本地 Ollama 模型 | 待填 | 复用已有部署经验 | 待填 | 待填 |
| embedding 模型 | 待选择 | M04 检索实验 | 待填 | 待填 |

## 回答问题后留下什么

在问题记录中写原始链接、实际阅读日期、自己的答案、依据和未解决部分；操作问题关联代码与实际结果。状态可用“未读、已读未实践、已实践、需更新”。只存链接、摘要和自己的成果，不搬运受限资料全文。
