# 模块与每日问题

[每周总览](plan.md) · [第一周详细步骤](first-week.md) · [邮轮客服 Agent](../projects/README.md) · [练习材料](../projects/cruise-agent/README.md) · [资料选择](resources.md) · [每日记录](../content/entries/README.md)

先读当天问题，独立写初答，再点链接看相关段落。每行的成果都要加上**自己的答案和判断依据**。操作题记录输入、环境、运行步骤、实际结果和至少一种失败或限制。D6 把前五天连起来，D7 闭卷答题、纠错和选稿。已掌握的题可用旧证据通过。

| 官网模块字段 | 学习日 | 本轮要讲清的事 |
| --- | --- | --- |
| M00 `orientation` | [W01 D1–2](first-week.md) | 应用流程、程序与模型的分工 |
| M01 `llm-basics` | [W01 D3–7](first-week.md) | token、向量、注意力、生成与损失 |
| M02 `training-inference` | [W02](#w02-训练与推理) | 训练阶段、采样和推理资源 |
| M03 `prompt-context` | [W03](#w03-结构化输出与问答基线) | 消息、结构约束、业务判断、上下文 |
| M04 `rag` | [W04](#w04-检索) · [W05](#w05-引用与评估) | 找全依据与正确引用的区别 |
| M05 `tools-agents` | [W06](#w06-工具调用) · [W07](#w07-工作流与智能体) | 工具、循环、状态、MCP 与工作流取舍 |
| M06 `eval-delivery` | [W08](#w08-服务可靠性与回归) | 可靠性、评估与成本 |
| M07 `project` | [W09](#w09-项目取舍) · [W10](#w10-复现与投递) | 演示、反馈与求职证据 |

## W01 应用与模型基础

D1–D3 已完成，见 [学习记录](../content/entries/README.md)。从 [D4](first-week.md#d4-模型内部的向量和检索向量能直接互换吗) 继续。D4–D6 画出向量、注意力和生成过程，D7 把邮轮询价场景转成项目要验证的问题。

## W02 训练与推理

本周用 [Q1](../projects/cruise-agent/questions.jsonl#L1) 做实验。D3 每次都附上 [R01](../projects/cruise-agent/rules.jsonl#L1)，D6 再更换上下文长度。若只有托管 API，沿用同一模型记录客户端可测的首段和总耗时，省略不可见的推理内部计时与本地资源项。

| 日 | 主问题 | 阅读或操作入口 | 留下什么 |
| --- | --- | --- | --- |
| D1 | 写进对话的知识，和训练进去的知识差在哪？ | [Didilili 1-1 §2–3](https://didilili.github.io/ai-agents-from-zero/#/1-1-大模型认知与工程概览) | 对同一条岸上游规则变更，画出预训练、SFT、偏好对齐和临时上下文分别用到的数据 |
| D2 | 模型总引用旧版乘客规则，应该改哪一层？ | [Didilili 1-3 §2.7、§3.4、§3.6](https://didilili.github.io/ai-agents-from-zero/#/1-3-RAG、微调、续训与智能体选型) | 分别为知识过期、格式不稳选方案，比较提示、RAG 与微调。用一句话解释 LoRA 改了哪部分参数 |
| D3 | 低温度能保证同一输入总得同一答案吗？ | [小林 · 采样](https://xiaolinnote.com/ai/llm/temperature_top_p_top_k.html) | 复用 Go 调用，先固定输入，只改温度，两档各跑 3 次 Q1。记模型、配置与答案差异。服务不支持调温就固定配置复测 |
| D4 | 为什么等第一段输出和等全文是两件事？ | [小林 · KV Cache](https://xiaolinnote.com/ai/llm/kv_cache_prompt_caching.html) | 画 prefill 和 decode 时间线，标出哪些数据可复用，区分 KV 缓存、聊天历史与答案缓存 |
| D5 | 已有 Ollama 模型的内存开销能只按权重估吗？ | [Ollama 运行中模型](https://docs.ollama.com/api/ps) | 记模型、量化标识、上下文与可见资源，比较估算和实测口径。无运行环境时列测量方案。蒸馏和量化的差别可选读 [F08](resources.md) |
| D6 | 输入变长，实际耗时花在哪里？ | [Ollama generate 返回字段](https://docs.ollama.com/api/generate) | 复用 D3 的程序，预热后用 R01 与十条规则分别问 Q1，各测 3 次。固定输出上限，记录实际输入输出量和可测耗时，注明缓存影响。保留可复用的调用代码 |
| D7 | KV Cache 能解决哪些慢，解决不了哪些慢？ | 盲答 [面栈 · KV Cache](https://mianstack.com/question/q-2718/)，追问可用 [采样参数](https://mianstack.com/question/q-2757/) | 一张带条件的时间线和一个反例。为 W03 标出当前服务可用或待测的结构化输出、工具调用和流式能力 |

## W03 结构化输出与问答基线

从本周起在 `projects/cruise-agent/` 开发 [同一个 Go 项目](../projects/README.md)，复用 W02 调用代码。先用 [Q1、Q6、Q8](../projects/cruise-agent/questions.jsonl) 比较可回答、缺资料、需澄清三种情况。每次只给模型通用指令、用户问题和 [十条规则](../projects/cruise-agent/rules.jsonl)，评分标签单独保存。D6 选一种输出方式跑全部 8 题。项目用例先试条件抽取，W05 起接真实的工具执行流程。

| 日 | 主问题 | 阅读或操作入口 | 留下什么 |
| --- | --- | --- | --- |
| D1 | 系统指令、用户问题和文档分别该放什么？ | [Didilili 13 §3](https://didilili.github.io/ai-agents-from-zero/#/13-提示词与消息模板) | 画消息结构，写出 [三个字段的约定](../projects/cruise-agent/README.md)。先跑 Q1，再用 T1、T2 定义港口、人数、登船年龄、预算币种和必选项字段 |
| D2 | 怎样判断换一批问题后仍能答对？ | [数据划分](https://developers.google.com/machine-learning/crash-course/overfitting/dividing-datasets) | 给 8 道开发题补事实检查点，另写 4 道留出题与评分依据，单独保存至 W10。核对输入不含标签 |
| D3 | 写“只返回 JSON”和启用 Schema 有什么差别？ | [Didilili 14 §4、§7–9](https://didilili.github.io/ai-agents-from-zero/#/14-输出解析器) | 固定 3 题，比较纯提示和所用服务支持的 Schema 约束，额外的 JSON 模式选做。保留响应，标出不支持、拒答或截断。无 Schema 支持时用本地校验做对照并注明差异 |
| D4 | 合法 JSON 把未知年龄填成 0 岁，Go 能拦住吗？ | [Go JSON 解码](https://pkg.go.dev/encoding/json#Decoder.DisallowUnknownFields) | 用 [T1、T2](../projects/cruise-agent/cases.jsonl) 抽取搜索条件，区分缺失、零岁和负数。用 Go 测试人数与年龄数量、金额单位和必选项是否正确 |
| D5 | 不做检索，如何让同一条命令重复跑题？ | [小林 · 上下文组装](https://xiaolinnote.com/ai/agent/17_context_engineering.html) | 用 Go 逐行读取问题、拼入全文、调用模型并校验，记录配置、题号、原始输出、耗时和可见用量。先试 3 题 |
| D6 | 十条规则全放进去，八题究竟错在哪里？ | [评分约定](../projects/cruise-agent/README.md) | 选 D3 可用的一种方式，固定版本跑完 8 题，逐题判定并保存原始结果。保留供 W05 对照的命令和输入快照 |
| D7 | 程序发现输出错误后，什么时候值得再次请求？ | 盲答 [面栈 · Schema](https://mianstack.com/question/q-0917/) | 新写一条复盘，引用 [D1 的判断](../content/entries/2026-12-03-ai-application-parts/index.md)，用一个反例说明重试、澄清与停止的边界。对照一个目标岗位，记下还缺的证据 |

选修时再用 Q2 对比 [资料在上下文中的位置](https://xiaolinnote.com/ai/llm/23_long_context_lost_middle.html)，或用 Q5 检查摘要有没有丢失版本和出处。

## W04 检索

先只看找到了什么，暂时不让模型生成答案。十条短文档足够在 Go 内存里遍历计算，向量数据库可等数据量或过滤需求出现再选。

有检索模型可用 [Ollama embed](https://docs.ollama.com/api/embed) 或已选服务。没有时，D4–D5 用手算示意相似度，只给关键词检索算实测分，向量比较标为待测。W05 仍可沿用关键词检索。

| 日 | 主问题 | 阅读或操作入口 | 留下什么 |
| --- | --- | --- | --- |
| D1 | 哪一步离线做，哪一步每次提问都要做？ | [Didilili 19 §1、§2](https://didilili.github.io/ai-agents-from-zero/#/19-RAG检索增强生成) | 离线入库和在线查找两条链路，标注每步输入、输出和可观察的失败 |
| D2 | 年龄限制和适用活动被切开会怎样？ | [小林 · 切分](https://xiaolinnote.com/ai/rag/4_chunking.html) | 以一条规则为一块保存 ID、版本和主题。手工拆开 R05 再看 Q4，展示一个可能丢失的条件 |
| D3 | 不用向量能找到哪些条款？ | [小林 · 检索方式](https://xiaolinnote.com/ai/rag/11_retrieval_types.html) | 用 Go 写可解释的关键词打分，固定分词与同分排序，保留 Q1–Q5 的前 3 名和匹配词 |
| D4 | 两段话能直接算余弦吗？ | [Didilili 18 §4–6](https://didilili.github.io/ai-agents-from-zero/#/18-向量数据库与Embedding实战) | 用同一检索模型编码问题与文档，按其说明处理前缀，记录维度、零向量与维度不符测试 |
| D5 | 口语问法与精确活动编号各偏向哪种检索？ | [小林 · Embedding](https://xiaolinnote.com/ai/rag/6_embedding.html) | 同一批文档做向量排序，保留前三来源和分数。额外试“页面 699 美元能乘三吗”“孩子能参加吗”和“P1 最小年龄”，核对 W01 D4 的预测和 Q4 的排名。额外问法不计分 |
| D6 | 前三名里有一条对，能算找全了吗？ | [算分示例](../projects/cruise-agent/README.md) | 固定 k=3，比较两套排名的 Hit@3 和平均 Recall@3，手算复核 Q3、Q5。Q6–Q8 只观察误召回 |
| D7 | 检索漏掉来源，该先改切分还是换模型？ | 盲答 [面栈 · 入库与查询](https://mianstack.com/question/q-0047/) 或 [文档切分](https://mianstack.com/question/q-0171/) | 用一条排名解释漏召回风险。选定供 W05 调用的检索函数，写明如何返回前三条正文、来源 ID 及空结果 |

## W05 引用与评估

**项目第一版**　先对比全文和检索，再把同一个检索函数交给模型按需调用。两次实验分开记录，避免把检索效果和工具选择混在一起。

| 日 | 主问题 | 阅读或操作入口 | 留下什么 |
| --- | --- | --- | --- |
| D1 | 从全文换成前三条，哪里需要改？ | [Didilili 19 §3](https://didilili.github.io/ai-agents-from-zero/#/19-RAG检索增强生成) | 给 W03 的命令加检索模式，只换资料选择方式。默认用 W04 的关键词前三名，保留全文模式 |
| D2 | 资料找对了，回答为什么还会错？ | [小林 · 在线问答](https://xiaolinnote.com/ai/rag/10_online_workflow.html) | 先用 Q3 比较检索结果和人工选对的证据，区分漏检、生成偏差与引用错误 |
| D3 | 有冲突或缺资料，系统会怎样处理？ | [小林 · 知识冲突](https://xiaolinnote.com/ai/rag/21_knowledge_conflict.html) | 独立副本中加一条矛盾值或一条混入的指令，记录回答与风险。还原原始输入，检查 Q6–Q8 的资料不足与追问 |
| D4 | 这十条规则值得做检索吗？ | [小林 · RAG 评估](https://xiaolinnote.com/ai/rag/18_evaluation.html) 和 [评分约定](../projects/cruise-agent/README.md) | 用同一配置跑全文、检索两版各 8 题。对照事实、引用、拒答、输入量和耗时。注明小样本限制 |
| D5 | 怎么让模型自己提出查资料的请求？ | [Didilili 17 §2](https://didilili.github.io/ai-agents-from-zero/#/17-Tools工具调用) | 把 D1 函数包装为 `search_rules(query)`，限制查询非空、最多返回三条。拿到第一条模型请求，检查参数和回传格式 |
| D6 | 怎么把“问起价”和“找航次”分开处理？ | [项目用例 T6](../projects/cruise-agent/cases.jsonl#L6) 和 [小林 · 工具调用](https://xiaolinnote.com/ai/tools/1_function_calling.html) | T6 只查规则并引用 R01。用 Go 实现 `search_sailings`，根据 T2 的港口、出发月、晚数、舱型从 4 条缓存筛出 A、B。年龄和库存留到验价前后核对 |
| D7 | 是资料没找到，还是模型没有正确用工具？ | 盲答 [面栈 · 指标选型](https://mianstack.com/question/q-4563/) | 分别展示 D4 的检索证据和 D6 的轨迹，以一条失败或边界样本解释。未跑通时优先补这条路径 |

选修时再对照 k=1 与 k=3 或看 [多路召回](https://xiaolinnote.com/ai/rag/13_multi_retrieval.html)，一次只改一个变量。若当前模型没有原生工具调用，先让模型按 W03 的结构约定提出动作，程序照常验证。固定消息回放只验程序，不能计作模型选对工具。

## W06 工具调用

**第一次演示 · 为一家三口找可售方案。** 复用 W05 的两个工具，新增 `verify_offer`。以 [模拟航次和供应商返回](../projects/cruise-agent/mock.json) 为输入，不能从提示词读取预期结果。

| 日 | 主问题 | 阅读或操作入口 | 留下什么 |
| --- | --- | --- | --- |
| D1 | 为什么仅凭 699 美元起不能报家庭总价？ | [T1、T2](../projects/cruise-agent/cases.jsonl) | 画出追问年龄、筛选候选和核查报价的条件。另写一条新产品场景和一条分期差异，预期封存至 W10 |
| D2 | 什么样的报价才适用于这家人？ | [Didilili 17 §4–5](https://didilili.github.io/ai-agents-from-zero/#/17-Tools工具调用) | 用 Go 实现只读验价替身。校验航次、舱型、入住组合、活动门槛、余位和有效期，覆盖 T4、T12 |
| D3 | 如何阻止模型算错应付总额？ | [模拟金额与期次](../projects/cruise-agent/README.md) | 按美分汇总全舱价、港务费和三人活动费，验证币种及定金加尾款。两条报价按总价排序，另测缺费用和超预算 |
| D4 | 模型何时追问，何时继续查下一条候选？ | [Didilili 21 §4–6](https://didilili.github.io/ai-agents-from-zero/#/21-Agent智能体) | 用 W05 的工具回传扩展为循环。T1 缺年龄先追问。T2 对 A、B 分别验价。限制总时长、5 次工具和 6 次模型请求 |
| D5 | 售罄与超时能给同样的答复吗？ | [小林 · 工具容错](https://xiaolinnote.com/ai/tools/18_tool_reliability.html) | T3 排除售罄，T5 暂列未知。另测未知工具和重复相同请求是否被拦截。先串行调通 |
| D6 | 哪条航次应排在最前，为什么？ | [演示脚本](../projects/README.md) | 固定问法和缓存，跑 T2、T3、T5。保存筛选过程、报价依据和停止原因。复查 T1、T4、T6、T12。做一次三分钟演示 |
| D7 | 有哪些问题用表单和规则就能完成？ | [面栈 · 工具调用](https://mianstack.com/question/q-0359/) | 保留一版不经模型选择的固定工具流程，复用相同校验器。写《起价低的航次，全家出行一定便宜吗》 |

## W07 工作流与智能体

**第二次演示 · 核查已有订单的定金与尾款。** 读 [项目中的分期约定](../projects/README.md)。已有订单走 `check_installments`，不查新价格覆盖历史订单金额。使用本地模拟对象，无需真实凭据。

| 日 | 主问题 | 阅读或操作入口 | 留下什么 |
| --- | --- | --- | --- |
| D1 | 用户说“已付”，到底是哪一期、哪一个状态？ | [Stripe 支付状态](https://docs.stripe.com/payments/paymentintents/lifecycle) | 画本地付款计划、渠道记录、船方预订三组独立状态。区分目标金额、已收与本地入账 |
| D2 | 怎样把支付对象正确归到定金或尾款？ | [PaymentIntent 字段](https://docs.stripe.com/api/payment_intents/object) | 以授权订单为入口，按期次绑定的引用查模拟对象。Go 比对币种、状态和金额，对 T7、T8、T9 输出逐期差异 |
| D3 | 换一个客服或会话，哪些信息需要重新核验？ | [小林 · 会话状态](https://xiaolinnote.com/ai/agent/18_session_state.html) | T11 按权限拒绝。用 T4 追问“那就不限定 13 号了”，核对保留的硬条件和作废的报价。另开会话验证不串用乘客和金额 |
| D4 | 同一句“还要再付吗”，何时等待，何时转人工？ | [小林 · 工作流与工具](https://xiaolinnote.com/ai/agent/3_workflow_tools.html) | 接入分期核查工具。对比 T7、T8，只改本地定金入账额。分别输出客户可读说明、客服依据和 OPS 核查草稿 |
| D5 | 一条回调来了两遍，尾款会重复记账吗？ | [Stripe Webhooks](https://docs.stripe.com/webhooks) | 写出 T10 的投递时间线和去重条件。区分同一事件重送、不同事件指向同一笔收款、两笔不同的成功收款 |
| D6 | 付清后能向客户承诺船方已确认吗？ | [T7–T11](../projects/cruise-agent/cases.jsonl#L7) | 跑 5 组支付与权限用例，T10 先按已入账快照核对。补固定流程的支付路径，展示一个异常核查单和一个正常等待案例 |
| D7 | 如何解释 Agent 与支付系统的权限边界？ | [面栈 · Agent Loop](https://mianstack.com/question/q-0113/) | 用一个例子说明模型能决定查什么、哪些结论靠 Go 校验、哪些操作必须人工处理。记录一次失败与改法 |

想了解工具标准化时，选读 [Didilili 20](https://didilili.github.io/ai-agents-from-zero/#/20-MCP模型上下文协议) 和 [MCP 工具协议](https://modelcontextprotocol.io/specification/latest/server/tools)。先画现有只读工具如何接入，服务端实现选修。

## W08 服务可靠性与回归

本周把前面两次演示放进同一个服务。用测试替身复现故障。支付事件仅回放到本地测试副本，Agent 没有任何资金写入工具。

| 日 | 主问题 | 阅读或操作入口 | 留下什么 |
| --- | --- | --- | --- |
| D1 | 客服退出时，供应商查询会停吗？ | [面栈 · Go Context](https://mianstack.com/question/q-1770/) | 给已有处理函数增加本地 HTTP 入口，沿请求向下传递取消和超时。保留命令行入口 |
| D2 | 一家供应商慢，能否保留其他有效报价？ | [Go httptest](https://pkg.go.dev/net/http/httptest) | 用可控延迟复现 T5 和客户端断开，观察本地退出与结果保留。并发验价选做 |
| D3 | 成功后才收到旧的处理中事件怎么办？ | [Stripe Webhooks](https://docs.stripe.com/webhooks) 和 [对象查询](https://docs.stripe.com/api/payment_intents/retrieve) | 回放 T10，验证重复不加款、旧状态不覆盖成功。区分离线回放与真实验签。来源矛盾时标待核查 |
| D4 | 工具都成功但答案错了，怎样定位？ | [小林 · Agent 评测](https://xiaolinnote.com/ai/agent/19_evaluation.html) | 同一命令跑 8 道规则题和 12 个项目用例。分组核对检索、工具授权、金额、可售性和最终话术 |
| D5 | 哪个环节拖慢了客服响应？ | [小林 · 延迟追踪](https://xiaolinnote.com/ai/agent/21_agent_latency_trace.html) | 在缓存搜索、验价、分期查询和模型各段测时。记录调用次数、用量和有限样本下的耗时分布 |
| D6 | 采用 Agent 带来的收益值得额外调用吗？ | [固定流程和判分方法](../projects/cruise-agent/README.md) | 同跑 12 例，保存两版逐题差异，单列错误报价、重复收款建议和越权读取。失败时记录发生在哪一层 |
| D7 | 哪些请求应继续交给固定流程？ | [面栈 · 任务成功率](https://mianstack.com/question/q-0056/) | 根据证据写一份场景取舍表和一条回调故障复盘。资料不足时不推算线上收益 |

时间允许再做 [Stripe 沙箱联调](https://docs.stripe.com/testing) 或 [流式输出](https://mianstack.com/question/q-2518/)，选一项即可。

## W09 项目取舍

继续交付 [邮轮客服 Agent](../projects/README.md)，保留固定流程。目标是让客服能复核报价，让运营能定位分期差异。没有真实试用就注明个人自测。

| 日 | 主问题 | 阅读或操作入口 | 留下什么 |
| --- | --- | --- | --- |
| D1 | 客服怎样向运营说明 T7 的差异？ | [项目任务书](../projects/README.md) | 走一遍人工核对期次与渠道记录的过程。列出可简化的步骤和仍需人工核对的内容，注明模拟场景 |
| D2 | 手工或规则方案已经能完成多少？ | 复用 [选型方法](https://didilili.github.io/ai-agents-from-zero/#/1-3-RAG、微调、续训与智能体选型) | 用 W08 两版实测判断动态补查是否有收益，指出一个适合直接用规则处理的请求。两版共用的条件提取能力回看 W03 测试 |
| D3 | 删掉哪个功能仍能完成任务？ | 回看 W05 和 W08 的对照 | 画最终架构图，标注列表缓存、实时报价、分期账本和渠道对象的边界。去掉演示不需要的依赖 |
| D4 | 其他人能看懂成功、缺信息和失败吗？ | [小林 · 任务规格](https://xiaolinnote.com/ai/coding/task_specification.html) | 用 T2、T3、T7 和 T8 写最短演示步骤，附依赖、配置示例、启动命令和回归命令 |
| D5 | 一次真实试用或隔天自测推翻了什么？ | 用 D4 的步骤从头走一次 | 记录卡住的位置、环境和复现条件。无人试用就标自测，不写虚构评价 |
| D6 | 最影响任务完成的问题能否修好？ | 复用 W08 回归命令 | 只改一个问题，重跑 8 道规则题与 12 道项目用例，附逐题差异和回退办法，记录候选版本 |
| D7 | 为什么这个任务适合用模型？ | [项目复盘](../projects/README.md) | 用一页写需求、取舍、结果与局限，附一个成功样例和一个边界样例 |

## W10 复现与投递

| 日 | 主问题 | 阅读或操作入口 | 留下什么 |
| --- | --- | --- | --- |
| D1 | 没有本机缓存和隐含配置还能运行吗？ | 对照 W09 运行说明 | 干净目录验证依赖、配置示例、测试和启动步骤，去掉密钥与机器专属路径 |
| D2 | 换一批没调过的题，之前的判断还成立吗？ | 用 W03 的 4 道规则题与 W06 的 2 道 Agent 留出题 | 冻结版本后开封，分两组逐题核对事实、引用和工具轨迹。注明小样本局限，后续据此修正须标为已见题 |
| D3 | 三分钟怎样演示自己的贡献？ | 回看 W06 比价和 W08 对照 | 用 T2、T3 解释缓存和实时差异，用 T7、T8 解释分期核查。说清模型实调、支付回放、测试环境和真实职责的边界 |
| D4 | 碰到追问能回到哪条数据或哪段代码？ | 从 [面栈 · AI 应用岗位](https://mianstack.com/roles/ai-app/interviews/) 选题，或复用 [幻觉治理](https://mianstack.com/question/q-0313/) | 选三题各录 90 秒，给每题配证据链接，列出薄弱处。部分面经需登录，可跳过 |
| D5 | 哪些材料能证明目标岗位需要的能力？ | [求职观察](../career/README.md) | 一份岗位要求与证据对照，列出 3–5 篇代表作和演示入口，简历及个人信息留在本地 |
| D6 | 如何让第一次看仓库的人复现我的结论？ | [记录发布流程](../website/README.md) | 自查链接和命令，整理运行说明、回归报告、项目复盘和文章索引，检查哪些内容适合公开 |
| D7 | 开始投递后，下一个问题学什么？ | [每周回顾](reviews/README.md) | 选合适岗位开始投递，按真实反馈或证据短板定下一周三道题，私下记录进展 |
