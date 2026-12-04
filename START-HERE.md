# 以问题答案与成果为主的 AI 学习

按模块组织知识，每天带着一个问题去阅读、推演或操作，产出自己的答案与依据。每日记录本身就是内容原稿，后续个人主页和平台内容从同一份材料展示或改写。

当前于 2026-12-03 调整为模块与问题驱动。每周约 20 小时，不再按固定周次要求刷完知识；三个月左右回看内容、能力与项目机会。内容积累优先，求职并行，变现后置。

## 今天从这里开始

1. 从 [模块问题清单](learning/modules.md) 选一个主问题，参考 [首轮七天问题](learning/first-week.md)。
2. 打开 [第一条问题记录](content/entries/2026-12-03-ai-application-parts/index.md)，查看问题与已有答案，继续补充依据。
3. 补上自己的答案、例子或实际成果，核对来源，说明未解决部分。
4. 完成后更新 [内容索引](content/entries/README.md)，用本机 Git 提交。适合公开展示时再改状态。
5. 每周从这些记录精选一篇扩写或分发，完成 [回顾](learning/reviews/README.md)。

这条初始记录已补充个人答案与阅读链接，仍为草稿，待补具体任务示例与关系图。公开状态只决定官网是否收录，不为公开仓库提供隐私保护。

## 目录

| 位置 | 用途 |
| --- | --- |
| [learning/plan.md](learning/plan.md) | 每日学习与输出流程、时间安排与完成标准 |
| [learning/modules.md](learning/modules.md) | 各模块的主问题清单 |
| [learning/knowledge-map.md](learning/knowledge-map.md) | 完整知识范围与掌握深度，作为查阅地图 |
| [learning/resources.md](learning/resources.md) | 根据问题选择原始资料 |
| [learning/self-assessment.md](learning/self-assessment.md) | 已有经验与待补缺口 |
| [content/entries](content/entries/README.md) | 每日答案、实验成果与模块总结，也是未来主页内容源 |
| [content/templates/question.md](content/templates/question.md) | 问题记录模板 |
| [content](content/README.md) | 精选长文、平台改写与发布记录 |
| [projects](projects/README.md) | 专题代码与后续综合项目的安排 |
| [website](website/README.md) | 学习记录到个人官网的自动发布说明 |
| [career](career/README.md) | 按需要观察岗位与整理技能证据 |

专题实验开始时创建 experiments/主题名，综合项目选定后创建 projects/项目名。每日记录链接到代码与图片，不另抄写一份相同日志。

## 当前起点与边界

5 年多 Go 后端经验，会 OpenAI 标准格式调用，使用过 Ollama 本地部署。已有能力通过旧成果与短实验核对，重点补模型原理、提示词与结构化输出、检索、工具和评估。

综合项目目前不预设方向，从学习、工作中的重复问题和读者反馈寻找。分发程序继续后置。第一批入口是 GitHub、个人主页、小红书、掘金、知乎与即刻；每天有输出不要求每天多平台各发长文。

## 本地与 GitHub

使用本机 Git 和 GitHub CLI 操作 [Cenver-AI/Cenver-AI](https://github.com/Cenver-AI/Cenver-AI)，不绑定 GPT 账号。`content/entries/*/index.md` 中标记为 `published` 的记录，推送 `main` 后由官网约每 15 分钟自动同步到 [个人官网](https://cenver-ai.github.io/notes/)；草稿保持在学习仓库，不生成官网文章。具体见 [发布说明](website/README.md)。

公开仓库仅保存可公开内容，私人草稿、联系方式和未脱敏材料放在被忽略的 .private 目录中。资料保留原始链接与自己的理解，不搬运受限资料全文。
