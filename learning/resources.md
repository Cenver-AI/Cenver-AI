# 学习资料索引

每周按问题阅读少量资料，读完要能在代码、实验或文章中使用。下面是候选阅读清单，链接于 2026-12-01 核对；“已核对链接”不代表已经学完，也不代表所有供应商功能相同。

## 核心资料

| 编号 | 原始资料 | 何时读 | 重点与读后任务 |
| --- | --- | --- | --- |
| R01 | [DeepSeek API 官方文档](https://api-docs.deepseek.com/) | W01—W03 | 作为一种可选服务的调用文档示例，读请求、响应、错误、用量和流式部分。实际使用其他供应商时换成其官方文档，不混用字段或默认值。完成一次成功和一次失败调用。 |
| R02 | [Python 官方教程](https://docs.python.org/3/tutorial/) | W01 起按需 | 已有编程经验，优先看函数、数据结构、模块、JSON 和异常处理。最多先花 2 小时，目标是读懂并改写一个实验，不从头刷完整课程。 |
| R03 | [Go 官方文档](https://go.dev/doc/) | W01、W02、W09 | 按需要查看标准库中的 `context`、`net/http`、`encoding/json` 和测试工具；已有基础跳过入门部分。用取消或超时实验验证理解。 |
| R04 | [MDN Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events) | W02 | 看事件流格式、连接结束和错误处理。用于理解 SSE；实际模型流式接口仍核对供应商协议。 |
| R05 | [OpenAI Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) | W03、W05、W06 | 借鉴任务定义、样例、评分与持续评估的方法；不要求使用该供应商或其评估平台。写出自己项目的通过条件和失败样例。 |
| R06 | [Qdrant Semantic Search 101](https://qdrant.tech/documentation/tutorials-basics/search-beginners/)；[Hybrid Queries](https://qdrant.tech/documentation/search/hybrid-queries/) | W04—W06 | 先读语义检索入门，理解文本、向量和检索结果；基线完成后再选读结果融合。阅读不要求开通云服务或必须部署 Qdrant，实际实验按自己的存储方案执行。 |
| R07 | [pgvector 官方仓库和说明](https://github.com/pgvector/pgvector) | W04 后按需 | 决定使用 PostgreSQL 时阅读距离、查询和索引部分；先把小数据集的正确性跑通，再考虑近似索引。 |
| R08 | [Anthropic Building effective agents](https://www.anthropic.com/research/building-effective-agents) | W07 | 理解固定工作流和动态工具选择的取舍。原文发表于 2024 年，架构思路可参考，工具和接口按当前文档核对。 |
| R09 | [Claude Tool use 官方文档](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) | W07 | 理解工具定义、调用请求、执行和结果回传。把流程映射到自己选择的模型服务，不能直接假设字段兼容。 |
| R10 | [MCP 官方介绍](https://modelcontextprotocol.io/docs/getting-started/intro) | W09 选修 | 先理解协议连接什么、客户端和服务端各做什么。有余力才实现一个只读工具，并核对当时的协议版本。 |

embedding 实验前，补录实际所选 embedding 模型的官方文档，核对向量维度、输入限制和相似度使用方法。此处不把聊天 API 默认视为已经提供 embedding 能力。

## 阅读后的最小记录

每份实际使用的资料在对应日志中写下：

- 原始链接和阅读日期。
- 它解决的具体问题，以及适合什么基础的读者。
- 自己已经验证的结论和未验证的部分。
- 关联代码、实验或文章。

遇到新教程，先判断它是否解决当前问题；没有使用场景就保留链接，不临时更换整条路线。公开视频和课程可以后续补充，优先选择能看到前置条件、示例代码和实际运行结果的材料。

## 后续补录

| 资料 | 原始链接 | 要解决的问题 | 阅读状态 | 关联成果 | 最近核对日期 |
| --- | --- | --- | --- | --- | --- |
| 待选择的模型服务与 embedding 文档 | 待填 | 实际调用与向量生成 | 未选择 | 待填 | 待填 |

状态使用“未读、已读未实践、已实践、需更新”。只存链接、摘要和自己的实践，不搬运受限资料全文。
