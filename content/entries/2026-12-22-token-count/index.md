---
title: "中文、英文和 Go 代码一样长吗？"
date: 2026-12-22
module: llm-basics
type: experiment
status: draft
summary: "在同一款 Token 计算器中测得 Go 代码 12、英文 8、中文 7 个 token。结果只适用于这组三个样本和所选 tokenizer，不能直接推广到所有模型。"
---

## 今天的问题

中文、英文和 Go 代码的字符串长度，能不能用来估算模型输入 token 数？Go 的 `len(s)` 能不能直接作为 token 数？

## 学习前的预测

我最初预测 token 数从多到少是中文文本、代码、英文。理由是中文的字节数可能更多，英文有空格分隔，代码看起来比英文复杂。

我确认 `len(s)` 不能直接当作 token 数。后来根据分词方式修正了预测，中文应该较少，代码应该最多。

## 实测结果

三条输入分别使用同一款 AI Token 计算器，截图中选择的模型为 `GPT-6.2 Astra`。

| 输入 | UTF-8 字节数 | Go rune 数 | 计算器 token 数 |
| --- | ---: | ---: | ---: |
| `查询订单 42 的状态。` | 28 | 12 | 7 |
| `Get the status of order 42.` | 27 | 27 | 8 |
| `status, err := GetOrderStatus(ctx, 42)` | 38 | 38 | 12 |

本轮样本的 token 数从多到少是：

```text
Go 代码 12 > 英文 8 > 中文 7
```

这修正了我的初始预测。代码中的标识符、符号和空格组合被切成了更多 token。中文字符数和 UTF-8 字节数都不直接决定 token 数，英文的空格也不会让它天然比代码更省。

## 我的理解

token 是特定 tokenizer 按自己的词表和规则切分出来的单位。它可能是一个字、一个词的一部分、标点或代码片段。模型不同，tokenizer 可能不同。同一个字符串换一个模型后，token 计数也可能变化。

Go 的 `len(s)` 返回字符串的 UTF-8 字节数。对这三条输入，Go rune 数分别是 12、27、38，但 token 数分别是 7、8、12。即使改用 rune 数，也只能描述字符数量，不能替代 tokenizer 的计数。

“1000 个汉字大约对应 1000–1500 个 token”只能作为特定 tokenizer 和文本分布下的粗略经验，不能当作通用换算公式。需要估算上下文和成本时，应使用目标模型的 tokenizer 或接口返回的计数。

## 结果边界

本轮是独立的 Token 计算器演示，不是实际模型 API 返回的 `prompt_eval_count`。截图没有展示完整的消息模板、系统提示词或服务端计数口径，所以结果只能证明这组三个原始字符串在该工具中的相对关系。

## 依据与成果

- 三条原始输入保持一致，计算器截图记录了 7、8、12 的 token 数。
- UTF-8 字节数由 Python 独立计算。
- Go rune 数按 Unicode code point 计数，和这三条输入的字符数一致。
- 已确认字符串长度、字节数、rune 数和 token 数是四种不同指标。

## 还没解决与下一步

还没有用实际 Ollama 或模型 API 的返回字段复核这三个计数，也没有查看具体的 token 切分边界。下一题进入 D4，比较模型内部的向量和检索用的 embedding 是否可以直接互换。

## 参考资料

- [小林 · Tokenizer](https://xiaolinnote.com/ai/llm/tokenizer.html)
- [Ollama generate 返回字段](https://docs.ollama.com/api/generate)
- [Hugging Face 分词器示例](https://huggingface.co/learn/llm-course/zh-CN/chapter2/4)
- [第一周学习安排](../../../learning/first-week.md)
