# 从 Go 后端到 AI 应用开发

每天带一个问题阅读或实验，留下自己的答案和可核对的证据。10 周共 70 个每日问题，每周约 20 小时。持续输出优先，求职并行，分发程序和付费服务后置。

**下一题 · 模型内部的向量和检索向量能直接互换吗？**

1. 回看 [D3 的实测表和结果边界](content/entries/2026-12-22-token-count/index.md)。
2. 按 [第一周 D4](learning/first-week.md#d4-模型内部的向量和检索向量能直接互换吗) 画同一段文本在生成模型输入层和检索查询时的向量表示。
3. 手算 `q=(1,0)`、`a=(2,0)`、`b=(1,1)` 的点积和余弦相似度，再判断维度相同是否足以直接比较。

**本期主项目是 [海外邮轮预订客服 Agent](projects/README.md)。** 从 D4 起，用家庭选舱、供应商实时报价、岸上游余位和 Stripe 定金尾款异常串起学习任务。全程使用模拟数据。

## 接下来用哪一页

| 我现在要做什么 | 入口 |
| --- | --- |
| 看 10 周怎么安排，怎样兼顾工作和输出 | [学习计划](learning/plan.md) |
| 选今天的问题、阅读章节和当天成果 | [首周详细步骤](learning/first-week.md) · [每日问题与模块编号](learning/modules.md) |
| 找到三站各自值得看的部分 | [Didilili、小林、面栈和按需补充资料](learning/resources.md) |
| 用同一组问题做对照实验 | [10 条模拟规则、8 道问答与验收说明](projects/cruise-agent/README.md) |
| 确认哪些知识需要补 | [知识地图](learning/knowledge-map.md) · [能力自测](learning/self-assessment.md) |
| 写答案、做回顾或整理一篇公开文章 | [问题模板](content/templates/question.md) · [内容索引](content/entries/README.md) · [周回顾](learning/reviews/README.md) · [内容安排](content/README.md) |
| 按用例验收项目、积累求职材料 | [12 个 Agent 用例](projects/cruise-agent/cases.jsonl) · [求职准备](career/README.md) |

复用已有 OpenAI 兼容调用与 Ollama 经验，重点补模型原理、结构化输出、检索、工具调用和评估。项目代码放在 `projects/cruise-agent/`，独立小实验放在 `experiments/`。

## 写一次，在哪里展示

每个问题一份 `content/entries/YYYY-MM-DD-简短主题/index.md`。先用 `draft` 写答案和证据。核对正文与摘要后再改成 `published`，更新内容索引。用本机 Git 推送到 [学习仓库](https://github.com/Cenver-AI/Cenver-AI) 的 `main` 后，[个人官网](https://cenver-ai.github.io/notes/) 按 [现有同步规则](website/README.md) 收录已发布的记录。学习计划、题库和草稿不会生成个人文章页。

GitHub 仓库公开，推送后的草稿也能被阅读。私人内容留在本地 `.private/`，只分享有权公开的材料和脱敏结果。每周精选一篇，按需要改写到掘金、知乎、小红书或即刻。
