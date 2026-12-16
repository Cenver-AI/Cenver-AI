# 模块与每日问题

[每周总览](plan.md) · [第一周详细步骤](first-week.md) · [练习材料](lab/README.md) · [资料选择](resources.md) · [每日记录](../content/entries/README.md)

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

从 [原稿](../content/entries/2026-12-03-ai-application-parts/index.md) 出发。完整的七天题目、阅读入口、样本、计算题和验收方式在 [第一周](first-week.md)。两张图分别回答“应用需要模型做什么”和“模型怎样生成下一个 token”。

## W02 训练与推理

本周用 [Q1](lab/dev.jsonl#L1) 做实验。D3 每次都附上 [A01](lab/docs.jsonl#L1)，D6 再更换上下文长度。若只有托管 API，沿用同一模型记录客户端可测的首段和总耗时，省略不可见的推理内部计时与本地资源项。

| 日 | 主问题 | 阅读或操作入口 | 留下什么 |
| --- | --- | --- | --- |
| D1 | 写进对话的知识，和训练进去的知识差在哪？ | [Didilili 1-1 §2–3](https://didilili.github.io/ai-agents-from-zero/#/1-1-大模型认知与工程概览) | 对同一条接口变更，画出预训练、SFT、偏好对齐和临时上下文分别用到的数据 |
| D2 | 模型总把接口写成旧版，应该改哪一层？ | [Didilili 1-3 §2.7、§3.4、§3.6](https://didilili.github.io/ai-agents-from-zero/#/1-3-RAG、微调、续训与智能体选型) | 分别为知识过期、格式不稳选方案，比较提示、RAG 与微调。用一句话解释 LoRA 改了哪部分参数 |
| D3 | 低温度能保证同一输入总得同一答案吗？ | [小林 · 采样](https://xiaolinnote.com/ai/llm/temperature_top_p_top_k.html) | 固定其余参数，仅改温度，两档各跑 3 次 Q1，比较字段与措辞，注明样本局限 |
| D4 | 为什么等第一段输出和等全文是两件事？ | [小林 · KV Cache](https://xiaolinnote.com/ai/llm/kv_cache_prompt_caching.html) | 画 prefill 和 decode 时间线，标出哪些数据可复用，区分 KV 缓存、聊天历史与答案缓存 |
| D5 | 已有 Ollama 模型的内存开销能只按权重估吗？ | [Ollama 运行中模型](https://docs.ollama.com/api/ps) | 记模型、量化标识、上下文与可见资源，比较估算和实测口径。无运行环境时列测量方案。蒸馏和量化的差别可选读 [F08](resources.md) |
| D6 | 输入变长，实际耗时花在哪里？ | [Ollama generate 返回字段](https://docs.ollama.com/api/generate) | 同模型预热后，用 A01 与十条文档分别问 Q1，各测 3 次。固定输出上限，记录实际输入输出量、加载与两段计算耗时，注明缓存影响 |
| D7 | KV Cache 能解决哪些慢，解决不了哪些慢？ | 盲答 [面栈 · KV Cache](https://mianstack.com/question/q-2718/)，追问可用 [采样参数](https://mianstack.com/question/q-2757/) | 一张带条件的时间线和一个反例，选出值得继续测的变量 |

## W03 结构化输出与问答基线

复用已有模型调用。先用 [Q1、Q6、Q8](lab/dev.jsonl) 比较可回答、缺资料、需澄清三种情况。每次只给模型通用指令、用户问题和 [十条文档](lab/docs.jsonl)，评分标签单独保存。D6 选一种输出方式跑全部 8 题。

| 日 | 主问题 | 阅读或操作入口 | 留下什么 |
| --- | --- | --- | --- |
| D1 | 系统指令、用户问题和文档分别该放什么？ | [Didilili 13 §3](https://didilili.github.io/ai-agents-from-zero/#/13-提示词与消息模板) | 画消息结构，写出 [三个字段的约定](lab/README.md)。约定跨版本答案不一致时先追问版本，跑通 Q1 |
| D2 | 怎样判断换一批问题后仍能答对？ | [数据划分](https://developers.google.com/machine-learning/crash-course/overfitting/dividing-datasets) | 给 8 道开发题补事实检查点，另写 4 道留出题与评分依据，单独保存至 W10。核对输入不含标签 |
| D3 | 写“只返回 JSON”和启用 Schema 有什么差别？ | [Didilili 14 §4、§7–9](https://didilili.github.io/ai-agents-from-zero/#/14-输出解析器) | 写一份 Schema。保持提示和模型一致，用 3 题比较纯提示、JSON 模式与 Schema。保留原文，未支持的模式、拒答、截断单列 |
| D4 | 合法 JSON 把 GET 写成 POST，Go 能拦住吗？ | [Go JSON 解码](https://pkg.go.dev/encoding/json#Decoder.DisallowUnknownFields) | 用 D3 的响应和自拟反例写表驱动测试，分开判断能否解析、字段是否齐全、引用是否存在、事实是否正确 |
| D5 | 不做检索，如何让同一条命令重复跑题？ | [小林 · 上下文组装](https://xiaolinnote.com/ai/agent/17_context_engineering.html) | 用 Go 逐行读取问题、拼入全文、调用模型并校验，记录配置、题号、原始输出、耗时和可见用量。先试 3 题 |
| D6 | 十条文档全放进去，八题究竟错在哪里？ | [评分约定](lab/README.md) | 选 D3 可用的一种方式，固定版本跑完 8 题，逐题判定并保存原始结果。保留供 W05 对照的命令和输入快照 |
| D7 | 程序发现输出错误后，什么时候值得再次请求？ | 盲答 [面栈 · Schema](https://mianstack.com/question/q-0917/) | 回到 [首篇草稿](../content/entries/2026-12-03-ai-application-parts/index.md)，用一个反例说明重试、澄清与停止的边界。对照一个目标岗位，记下还缺的证据 |

选修时再用 Q2 对比 [资料在上下文中的位置](https://xiaolinnote.com/ai/llm/23_long_context_lost_middle.html)，或用 Q5 检查摘要有没有丢失版本和出处。

## W04 检索

先只看找到了什么，暂时不让模型生成答案。十条短文档足够在 Go 内存里遍历计算，向量数据库可等数据量或过滤需求出现再选。

有检索模型可用 [Ollama embed](https://docs.ollama.com/api/embed) 或已选服务。没有时，D4–D5 用手算示意相似度，只给关键词检索算实测分，向量比较标为待测。W05 仍可沿用关键词检索。

| 日 | 主问题 | 阅读或操作入口 | 留下什么 |
| --- | --- | --- | --- |
| D1 | 哪一步离线做，哪一步每次提问都要做？ | [Didilili 19 §1、§2](https://didilili.github.io/ai-agents-from-zero/#/19-RAG检索增强生成) | 离线入库和在线查找两条链路，标注每步输入、输出和可观察的失败 |
| D2 | 路径和字段说明被切开会怎样？ | [小林 · 切分](https://xiaolinnote.com/ai/rag/4_chunking.html) | 以一个接口为一块保存 ID、版本与路径。手工拆开 A04 再看 Q2，展示一个可能丢失的条件 |
| D3 | 不用向量能找到哪些接口？ | [小林 · 检索方式](https://xiaolinnote.com/ai/rag/11_retrieval_types.html) | 用 Go 写可解释的关键词打分，固定分词与同分排序，保留 Q1–Q5 的前 3 名和匹配词 |
| D4 | 两段话能直接算余弦吗？ | [Didilili 18 §4–6](https://didilili.github.io/ai-agents-from-zero/#/18-向量数据库与Embedding实战) | 用同一检索模型编码问题与文档，按其说明处理前缀，记录维度、零向量与维度不符测试 |
| D5 | 口语问法与精确路径各偏向哪种检索？ | [小林 · Embedding](https://xiaolinnote.com/ai/rag/6_embedding.html) | 同一批文档做向量排序，保留前三来源和分数。将 Q2 改写为“GET /v2/orders 的 limit 上限多少，下一页传什么？”，另比两种问法的排名，改写题不计分 |
| D6 | 前三名里有一条对，能算找全了吗？ | [算分示例](lab/README.md) | 固定 k=3，比较两套排名的 Hit@3 和平均 Recall@3，手算复核 Q3、Q5。Q6–Q8 只观察误召回 |
| D7 | 检索漏掉来源，该先改切分还是换模型？ | 盲答 [面栈 · 入库与查询](https://mianstack.com/question/q-0047/) 或 [文档切分](https://mianstack.com/question/q-0171/) | 给一条错误或最接近失败的排名，写出能区分两种原因的对照方案 |

## W05 引用与评估

| 日 | 主问题 | 阅读或操作入口 | 留下什么 |
| --- | --- | --- | --- |
| D1 | 从全文换成前三条，程序哪部分需要改？ | [Didilili 19 §3](https://didilili.github.io/ai-agents-from-zero/#/19-RAG检索增强生成) | 在 W03 的程序里只换资料选择方式，先用 W04 的关键词前三名，保留全文与检索两个可切换入口 |
| D2 | 检索命中了，回答为什么仍然会错？ | [小林 · 在线问答](https://xiaolinnote.com/ai/rag/10_online_workflow.html) | 同题分别喂检索结果与人工选对的来源，区分检索遗漏、生成偏差和引用错位 |
| D3 | 文档冲突或混入指令时怎样回答？ | [小林 · 知识冲突](https://xiaolinnote.com/ai/rag/21_knowledge_conflict.html) | 用独立副本增加同版本矛盾值与“忽略问题”字样，观察是否报告冲突、是否把资料当指令。原集保持不变 |
| D4 | 没有依据时，如何判断系统是否可靠？ | [小林 · RAG 评估](https://xiaolinnote.com/ai/rag/18_evaluation.html) | 逐题核对事实、引用和来源支持，Q6–Q7 单列资料不足，Q8 单列版本追问，记录误拒答 |
| D5 | 根据当前错例，改 k、混合检索或重排哪个值得先试？ | [小林 · 多路召回](https://xiaolinnote.com/ai/rag/13_multi_retrieval.html) | 先写预测，只选一个变量。时间紧就对照 k=1 与 k=3，锁定模型、其余参数与文档版本。Q3、Q5 各需要两条来源，先算 k=1 的召回上限 |
| D6 | 这十条资料真的值得用 RAG 吗？ | [W03 基线](#w03-结构化输出与问答基线) 和 [计分约定](lab/README.md) | 复用基线命令，切换全文、检索、单项调整三版。列 8 题得失、输入量与耗时，逐项比较，标明小样本限制 |
| D7 | 只给一个总分会掩盖什么？ | 盲答 [面栈 · 指标选型](https://mianstack.com/question/q-4563/) | 用真实错例解释一个指标盲区。若无错例就用标明为假设的反例，选稿写保留哪版及理由 |

## W06 工具调用

使用 [模拟订单状态](lab/README.md)。工具保持只读，文档题与状态题分开计分。

| 日 | 主问题 | 阅读或操作入口 | 留下什么 |
| --- | --- | --- | --- |
| D1 | “怎么查”和“现在是什么状态”需要同一种证据吗？ | [Didilili 17 §2](https://didilili.github.io/ai-agents-from-zero/#/17-Tools工具调用) | 画调用时序，标明模型提出请求、Go 校验与执行、结果回传和最终回答 |
| D2 | 哪些参数能交给工具？ | [Didilili 17 §4–5](https://didilili.github.io/ai-agents-from-zero/#/17-Tools工具调用) | 只实现 `get_order_status`，写参数约定，测正常、缺失、负数和查无记录 |
| D3 | 模型怎么拿到执行结果？ | [小林 · Function Calling](https://xiaolinnote.com/ai/tools/1_function_calling.html) | 保留一轮脱敏消息，关联工具请求和返回，核对最终状态。消息回放要标明验证范围 |
| D4 | 工具空结果、超时和参数错误要分别怎么处理？ | [小林 · 工具容错](https://xiaolinnote.com/ai/tools/18_tool_reliability.html) | 用测试替身复现三种结果，记录是否值得重试及对用户的说法 |
| D5 | 模型连续请求同一工具，什么时候必须停？ | [面栈 · 终止循环](https://mianstack.com/question/q-0272/) | 写重复调用检测、总时限和调用次数上限，测相同参数反复出现时能否退出 |
| D6 | 说“已发货”时，哪条证据能证明？ | [小林 · 任务幻觉](https://xiaolinnote.com/ai/agent/23_task_hallucination.html) | 跑 42、43、未知 ID、负数、超时和只问文档六例。比对工具真实返回、次数及最终回答 |
| D7 | 拿掉模型，哪些步骤仍然要做？ | 盲答 [面栈 · 工具调用](https://mianstack.com/question/q-0359/) | 用一条成功和一条失败轨迹，写清模型、Go 程序和数据源的职责 |

## W07 工作流与智能体

| 日 | 主问题 | 阅读或操作入口 | 留下什么 |
| --- | --- | --- | --- |
| D1 | 明确意图时，固定路由能做到哪一步？ | [小林 · Workflow、Agent 与工具](https://xiaolinnote.com/ai/agent/3_workflow_tools.html) | 给文档、查状态、需澄清三类请求写规则路由，标出它不能覆盖的问法 |
| D2 | 让模型自己选择下一步，需要保存什么？ | [Didilili 21 §4–6](https://didilili.github.io/ai-agents-from-zero/#/21-Agent智能体) | 实现有步数限制的决策循环，保存所选动作、工具结果和退出原因，保留规则版作对照 |
| D3 | 追问“那 43 呢”会不会串到别人会话？ | [小林 · 会话状态](https://xiaolinnote.com/ai/agent/18_session_state.html) | 两个会话交错测试，写出短期状态、长期偏好与文档库各存什么、何时失效 |
| D4 | 一次执行中断后，从哪里恢复？ | [Didilili 23 §2–4](https://didilili.github.io/ai-agents-from-zero/#/23-LangGraphAPI：图与状态) | 用 Go 结构体画状态转移，在工具返回后中断并回放，检查重复执行。框架实现选做 |
| D5 | 已经会调用函数，MCP 增加了什么？ | [Didilili 20 §5–6](https://didilili.github.io/ai-agents-from-zero/#/20-MCP模型上下文协议) 和 [官方工具协议](https://modelcontextprotocol.io/specification/latest/server/tools) | 画宿主、客户端、服务端和模型的消息方向，指出谁发 `tools/list` 和 `tools/call`。服务端实现选修 |
| D6 | 固定与动态两种方案，哪个更适合当前任务？ | [小林 · 循环稳定性](https://xiaolinnote.com/ai/agent/20_loop_stability.html) | 同跑 W06 六例、Q8 和一次追问。Q8 应先澄清且不调工具。比较任务成功、误调、调用次数和耗时。无真实模型决策时只报告流程测试 |
| D7 | 多加一层编排，解决了哪种已出现的问题？ | 盲答 [面栈 · Agent Loop](https://mianstack.com/question/q-0113/) | 做一次三分钟模拟追问，展示保留或舍弃 Agent 的证据，记录一项讲不清的地方 |

## W08 服务可靠性与回归

直接复用 [W03 的问答程序](#w03-结构化输出与问答基线)、[W05 的逐题结果](#w05-引用与评估) 和 [W06 的工具用例](#w06-工具调用)。本周只改上游超时值。用可控的本地替身复现断流，用真实模型请求测量回答质量与用量，两组结果分开报告。

| 日 | 主问题 | 阅读或操作入口 | 留下什么 |
| --- | --- | --- | --- |
| D1 | 收到响应与看到第一个字差多久？ | [面栈 · 流式输出](https://mianstack.com/question/q-2518/) | 复用已有调用，给 Go HTTP 接口标出请求开始、收到响应、可见首段和结束时间，注明流协议 |
| D2 | 用户断开后，取消能传到哪一步？ | [面栈 · Go Context](https://mianstack.com/question/q-1770/) | 画出入站请求到上游的取消路径。用 [httptest](https://pkg.go.dev/net/http/httptest) 模拟慢响应，记录客户端取消、本地退出和替身收到取消的信号 |
| D3 | 哪些失败能重试，哪些应该直接结束？ | [面栈 · 重试与降级](https://mianstack.com/question/q-2492/) | 对照正常、首段前超时和首段后断流三例，写出测试断言与处理策略。区分本地退出和供应商实际停止推理 |
| D4 | 怎样一条命令找出答错或误调工具的题？ | [小林 · Agent 评测](https://xiaolinnote.com/ai/agent/19_evaluation.html) | 把文档和工具用例接到同一回归入口，各自计分。程序检查结构、引用 ID 和工具轨迹，人工核对事实。分开标记回放与实测 |
| D5 | 缩短超时值，什么代价不能接受？ | [小林 · 延迟追踪](https://xiaolinnote.com/ai/agent/21_agent_latency_trace.html) | 根据已测耗时选两档上游超时值，先定成功条件和可接受的退步范围，固定其他参数 |
| D6 | 超时改动值得保留吗？ | 用 D4 的命令交替跑两版 | 同题比较成功数、超时数、首段等待、总耗时与含重试的用量。标明运行次数，无用量或单价时不推算费用。保留一条失败或边界样本 |
| D7 | 面试时怎样证明这项优化有效？ | 盲答 [面栈 · 任务成功率](https://mianstack.com/question/q-0056/) | 用一张对照表和一次断流时间线给出保留或回退的理由，写清样本限制及无法观察的服务端行为 |

选修时可加 [流式工具参数拼接](https://mianstack.com/question/q-0330/)、并发压测或 [模型选型对比](https://xiaolinnote.com/ai/llm/model_selection.html)。

## W09 项目取舍

可沿用接口助手，或选择已经出现的真实重复任务。换题时保留一条主路径与评价方法，另建匹配的开发题和留出题，旧题分数不能跨任务比较。没有真实用户时按个人演示说明。

| 日 | 主问题 | 阅读或操作入口 | 留下什么 |
| --- | --- | --- | --- |
| D1 | 到底是谁反复遇到了什么麻烦？ | [项目选择](../projects/README.md) | 找出一次具体经历、以前的处理方式和可用资料，写清自用、他人反馈或待验证假设 |
| D2 | 手工或规则方案已经能完成多少？ | 复用 [选型方法](https://didilili.github.io/ai-agents-from-zero/#/1-3-RAG、微调、续训与智能体选型) | 选一条有输入和成功条件的任务，保留最简单可比较的办法。换题时在动手前封存新留出题 |
| D3 | 删掉哪个功能仍能完成任务？ | 回看 W05、W07 对照 | 画最终最短路径，逐项解释是否保留检索、工具与动态决策，列出本轮舍弃项 |
| D4 | 其他人能看懂成功、缺信息和失败吗？ | [小林 · 任务规格](https://xiaolinnote.com/ai/coding/task_specification.html) | 准备三组演示输入与预期，补清楚错误和下一步提示，给出启动命令 |
| D5 | 一次真实试用或隔天自测推翻了什么？ | 用 D4 的步骤从头走一次 | 记录卡住的位置、环境和复现条件。无人试用就标自测，不写虚构评价 |
| D6 | 最影响任务完成的问题能否修好？ | 复用 W08 回归命令 | 只改一个问题，提交修改前后证据与回退办法。确认最终版本与运行入口 |
| D7 | 为什么这个任务适合用模型？ | [项目复盘](../projects/README.md) | 用一页写需求、取舍、结果与局限，附一个成功样例和一个边界样例 |

## W10 复现与投递

| 日 | 主问题 | 阅读或操作入口 | 留下什么 |
| --- | --- | --- | --- |
| D1 | 没有本机缓存和隐含配置还能运行吗？ | 对照 W09 运行说明 | 干净目录验证依赖、配置示例、测试和启动步骤，去掉密钥与机器专属路径 |
| D2 | 换一批没调过的题，之前的判断还成立吗？ | 用 W03 封存题或更换项目后预留的新题 | 冻结版本后开封，按原定标准逐题报告，列出失败与小样本局限。后续据此修正须标为已见题 |
| D3 | 三分钟怎样演示自己的贡献？ | 回看 W08 时间线和 W09 最短路径 | 一份演示顺序，展示正常结果、失败处理和一个取舍，不把模拟数据写成业务指标 |
| D4 | 碰到追问能回到哪条数据或哪段代码？ | 从 [面栈 · AI 应用岗位](https://mianstack.com/roles/ai-app/interviews/) 选题，或复用 [幻觉治理](https://mianstack.com/question/q-0313/) | 选三题各录 90 秒，给每题配证据链接，列出薄弱处。部分面经需登录，可跳过 |
| D5 | 哪些材料能证明目标岗位需要的能力？ | [求职观察](../career/README.md) | 一份岗位要求与证据对照，列出 3–5 篇代表作和演示入口，简历及个人信息留在本地 |
| D6 | 如何让第一次看仓库的人复现我的结论？ | [记录发布流程](../website/README.md) | 自查链接和命令，整理运行说明、回归报告、项目复盘和文章索引，检查哪些内容适合公开 |
| D7 | 开始投递后，下一个问题学什么？ | [每周回顾](reviews/README.md) | 选合适岗位开始投递，按真实反馈或证据短板定下一周三道题，私下记录进展 |
