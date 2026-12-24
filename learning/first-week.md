# W01 · 从一次请求到下一个 token

[10 周总览](plan.md) · [练习输入](lab/README.md) · [问题记录模板](../content/templates/question.md) · [下一周](modules.md#w02-训练与推理)

D1、D2 用 `orientation`，D3–D7 用 `llm-basics`。按实际学习日推进。每天先写两三句自己的判断，再看链接。周末要能脱稿画出应用层与模型内部的两张图，并指出一次实测和一处还没验证的推断。

## D1 每个请求都要先让模型识别意图吗？

继续写 [12 月 3 日的草稿](../content/entries/2026-12-03-ai-application-parts/index.md)。先保留原答案，今天只补一个例子和一张职责图。阅读 [Didilili 1-3](https://didilili.github.io/ai-agents-from-zero/#/1-3-RAG、微调、续训与智能体选型) 第 1 节的诊断方法。

1. **10 分钟**　写下你会在哪一步第一次调模型，以及理由。
2. **30 分钟**　对照 [接口 A01](lab/docs.jsonl#L1) 与“在 v1 里，查 42 号订单详情用哪个接口？”。分别假设请求来自已选好版本和操作的表单、自由文本输入框。
3. **50 分钟**　画两条路径，标明每一步的输入、输出、责任方和模型调用次数。把问题换成“42 号订单现在发货了吗？”，标出缺少的数据。此时只画设计，不接真实接口。
4. **30 分钟**　在原稿中补自己的判断、支持它的例子和一个会改变选择的条件。把“得到错误 JSON 后是否重试”留给 [W03](modules.md#w03-结构化输出与问答基线)。

**验收**　别人只看图，能指出哪一步可以跳过，谁有依据确认任务完成。图里还没跑过的分支标为设想。

## D2 大模型在这个应用里能做哪一类工作？

读 [Didilili 1-1](https://didilili.github.io/ai-agents-from-zero/#/1-1-大模型认知与工程概览) §1、§3.1。概念混淆再看 [小林 · 大语言模型](https://xiaolinnote.com/ai/llm/what_is_llm.html)。

把 AI、机器学习、深度学习、生成式 AI、LLM 画在一张图上，说明哪些是方法，哪些是任务或模型。再用“判断提问类型、找到接口、写出回答”举例，标出哪些做法会更新权重。**输出**一张概念图和一个不用生成模型也能做的步骤，说明它的局限。

## D3 中文、英文和 Go 代码一样长吗？

读 [小林 · Tokenizer](https://xiaolinnote.com/ai/llm/tokenizer.html)。固定同一模型和模板，先猜下面三行的 token 数排序，再逐条输入。它们只是三份样本，不能据此推断某种语言普遍更省。

```text
查询订单 42 的状态。
Get the status of order 42.
status, err := GetOrderStatus(ctx, 42)
```

- 复用已有调用，记下模型标识、输入原文、UTF-8 字节数、Go 的 rune 数和接口报告的输入 token 数。服务若使用消息模板，记录的是整个请求的口径。
- 本地可查 [Ollama generate](https://docs.ollama.com/api/generate) 的 `prompt_eval_count`。若想看具体切分，按 [Hugging Face 分词器示例](https://huggingface.co/learn/llm-course/zh-CN/chapter2/4) 用相匹配的 tokenizer。只看到计数就不要猜分词边界。
- 再重复一次相同输入，检查差异。无法取到计数时记下缺失的字段和实际返回，另做一次指定分词器的独立演示，分别标明来源。

**输出**一张实测表和一句对预测的修正。解释为什么直接拿 Go 的 `len(s)` 估算输入可能有偏差。

## D4 模型内部的向量和检索向量能直接互换吗？

**从 [D3 的实测](../content/entries/2026-12-22-token-count/index.md) 继续，今天用 2 小时。** 先用 10 分钟猜一猜，同一句“查询订单 42 的状态。”在生成模型的输入端有几个向量，交给检索模型做一次查询时又会得到几个？D3 的 7 个 token 只代表当时计算器的口径，换模型时用 n 表示待测个数。

用 30 分钟读 [Didilili 18](https://didilili.github.io/ai-agents-from-zero/#/18-向量数据库与Embedding实战) §1、§4–5。结合 [小林的 Transformer 输入层图解](https://xiaolinnote.com/ai/llm/transformer_architecture.html)，假定检索模型给每个查询和每个文档块各生成一个稠密向量。画出同一段文本在生成模型输入层和检索端的表示，标出个数、维度和用途。再画一条从查询到文档块的相似度比较路径。

用 50 分钟完成画图与计算。拿自拟向量 `q=(1,0)`、`a=(2,0)`、`b=(1,1)` 手算点积和余弦相似度，再把 b 放大 3 倍。最后 30 分钟写自己的判断，附图和计算表。从这里换到 [邮轮客服项目](../projects/README.md)。看 [R01](../projects/cruise-agent/rules.jsonl#L1) 和 [R05](../projects/cruise-agent/rules.jsonl#L5)，预测“页面的 699 美元能乘三吗”和“孩子能参加 P1 吗”各应找哪条。把手算与预测分开，留给 [W04](modules.md#w04-检索) 实测。

## D5 生成时哪些位置能互相看见？

读 [小林 · Transformer](https://xiaolinnote.com/ai/llm/transformer_architecture.html)。计算卡住时看 [动手学深度学习 · 注意力评分与掩码](https://zh.d2l.ai/chapter_attention/attention-scoring.html)。

在 2 小时内先用两个分数 `[0, 1]` 算一次 softmax，检查归一化后总和。再用两个位置做单头示意，取 `Q=K=[[1,0],[0,1]]`、`V=[[2,0],[0,4]]`。算 `QKᵀ/√2`，在按行 softmax 前遮住未来位置，再乘 V。去掉掩码重算第一行。**输出**两行权重和前后对照，检查每行总和及未来项权重，用例子解释 Q、K、V 各影响哪一步。

## D6 下一个 token 的概率从哪里来？

今天分两段，每段 2 小时，余下 2 小时补算或复查 D4–D5。先闭卷画图，再对照 [面栈 · Transformer](https://mianstack.com/question/q-0625/) 和 [Didilili 30](https://didilili.github.io/ai-agents-from-zero/#/30-模型训练原理与高效微调) §1。只读损失与参数更新。

- 前半段在 D3–D5 的结果之间补上位置、注意力、前馈层、logits 与解码。画出生成第一个 token 后，下一轮输入如何变。
- 后半段复用 D5 的两个候选 logits `[0, 1]`，指定第二个是训练目标。算 softmax 和目标的负对数概率。把第二项改为 2，比较损失方向。可用纸笔或 Go 测试，公式查 [动手学深度学习 · softmax 回归](https://zh.d2l.ai/chapter_linear-classification/softmax-regression.html)。

**输出**一张生成图和一张两次计算的表。在图上另标训练时才涉及的目标、梯度和更新步骤，明确哪些数字是示意。

## D7 面对追问，我能从请求一直讲到生成吗？

合上资料，用 90 秒回答“港口、日期和人数都已填好，哪些列表搜索条件可由程序直接判断？”再用 90 秒回答“同一行 Go 代码进模型后发生了什么？”卡住的点回到对应证据修正。

用 1 小时完成口述和纠错，2 小时写一条 `review`，链接图和表，注明一项修正与一个未解问题。最后 1 小时看 [邮轮 Agent 任务书](../projects/README.md)，给“起价能直接报吗”“两大一小能住同一舱吗”“定金已扣还需要付款吗”各写一行所需证据与停止条件，暂时只做预测。

下次从 [训练与推理](modules.md#w02-训练与推理) 继续，前三天的记录保留原样。
