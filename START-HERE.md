# 从 Go 后端到 AI 应用开发

每天带一个问题阅读或实验，留下自己的答案和可核对的证据。10 周共 70 个每日问题，每周约 20 小时。持续输出优先，求职并行，分发程序和付费服务后置。

**今天的问题是“每个请求都要先让模型识别意图吗？”**

1. 打开 [12 月 3 日的原稿](content/entries/2026-12-03-ai-application-parts/index.md)。已有个人答案和阅读链接，仍是草稿。接着原文补例子与关系图即可。
2. 按 [第一周 D1](learning/first-week.md) 对比表单与自由提问。画清“怎么查 42 号订单”和“42 号订单现在发货了吗”分别需要哪些数据。
3. 写下自己现在的判断、依据，以及什么条件会改变这个判断。下一次从第一周 D2 开始，已会的题可以直接附上已有证据。

## 接下来用哪一页

| 我现在要做什么 | 入口 |
| --- | --- |
| 看 10 周怎么安排，怎样兼顾工作和输出 | [学习计划](learning/plan.md) |
| 选今天的问题、阅读章节和当天成果 | [首周详细步骤](learning/first-week.md) · [每日问题与模块编号](learning/modules.md) |
| 找到三站各自值得看的部分 | [Didilili、小林、面栈和按需补充资料](learning/resources.md) |
| 用同一组问题做对照实验 | [10 条虚构接口文档、8 道开发题与算分示例](learning/lab/README.md) |
| 确认哪些知识需要补 | [知识地图](learning/knowledge-map.md) · [能力自测](learning/self-assessment.md) |
| 写答案、做回顾或整理一篇公开文章 | [问题模板](content/templates/question.md) · [内容索引](content/entries/README.md) · [周回顾](learning/reviews/README.md) · [内容安排](content/README.md) |
| 从练习里选择真实任务、积累求职材料 | [项目选择](projects/README.md) · [求职准备](career/README.md) |

复用已有 OpenAI 兼容调用与 Ollama 经验，重点补模型原理、结构化输出、检索、工具调用和评估。接口助手是贯穿练习，综合项目可按真实需要另选。动手后在 `experiments/` 放代码，确立项目后再放 `projects/`。

## 写一次，在哪里展示

每个问题一份 `content/entries/YYYY-MM-DD-简短主题/index.md`。先用 `draft` 写答案和证据。核对正文与摘要后再改成 `published`，更新内容索引。用本机 Git 推送到 [学习仓库](https://github.com/Cenver-AI/Cenver-AI) 的 `main` 后，[个人官网](https://cenver-ai.github.io/notes/) 按 [现有同步规则](website/README.md) 收录已发布的记录。学习计划、题库和草稿不会生成个人文章页。

GitHub 仓库公开，推送后的草稿也能被阅读。私人内容留在本地 `.private/`，只分享有权公开的材料和脱敏结果。每周精选一篇，按需要改写到掘金、知乎、小红书或即刻。
