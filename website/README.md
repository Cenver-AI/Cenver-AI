# 学习记录到个人官网

官网：[cenver-ai.github.io](https://cenver-ai.github.io/) · 全部记录：[学习记录](https://cenver-ai.github.io/notes/)

官网源代码及生成器位于独立仓库 [Cenver-AI/Cenver-AI.github.io](https://github.com/Cenver-AI/Cenver-AI.github.io)，本机目录为 `../../Cenver-AI.github.io/`。后续官网布局在独立仓库修改；学习正文继续在本仓库维护。

## 日常发布

1. 在 `content/entries/YYYY-MM-DD-简短主题/index.md` 写记录，图片放在同目录的 `assets/`。
2. 使用 [问题模板](../content/templates/question.md) 中的元数据。草稿保持 `status: draft`。
3. 核对自己的答案、依据和摘要后，改为 `status: published`，提交并推送本仓库的 `main` 分支。
4. 官网仓库的 [Sync learning records and deploy](https://github.com/Cenver-AI/Cenver-AI.github.io/actions/workflows/publish-learning.yml) 约每 15 分钟拉取本仓库 `main`，校验记录并生成网页。
5. 生成成功后自动部署 GitHub Pages，进度以官网仓库的 Actions 为准。需要立即同步时，可在该工作流页面手动运行。

```yaml
---
title: "你的主问题"
date: 2026-12-04
module: orientation
type: concept
status: published
summary: "用自己的话概括本次实际得到的答案与局限。"
---
```

这是字段示例，不是待发布的文章。未完全解决的问题也可以公开，但正文和摘要需如实说明已有调查结果及未知部分。

## 官网会展示什么

| 入口 | 展示方式 |
| --- | --- |
| 首页“最新学习记录” | 日期倒序，最新 5 条 |
| `/notes/` | 全部已发布记录 |
| `/notes/modules/<module>/` | 已发布记录的模块列表 |
| `/notes/<原稿目录名>/` | 文章正文、日期、模块和 GitHub 原稿链接 |

标题调整不改变网址；目录名作为稳定标识。列表按元数据 `date` 排序，不把 Git 提交次数当文章数。

## 发布检查与撤回

- 只读取 `content/entries/*/index.md`，只生成 `published` 内容；草稿不生成可直接访问的文章页。
- 已发布内容必须有标题、日期、模块、类型、摘要和正文。类型为 `concept`、`experiment`、`review`，日期为有效的 `YYYY-MM-DD`。
- 支持 Markdown 标题、表格、代码块和图片；不执行原始 HTML。站内标题锚点会加 `section-` 前缀。
- 本地相对链接必须存在且位于本仓库内。指向另一篇已发布记录的链接转为官网地址，指向学习材料或源码的链接保留 GitHub 阅读入口。
- 同目录引用的 PNG/JPEG/GIF/WebP/AVIF/SVG 图片随文章复制；仅复制已发布文章实际引用的图片。
- 已发布文章不能链接到草稿或 `.private` 文件。校验或生成失败时，不推送半成品，线上保留上次成功版本。
- 删除原稿或把状态改回 `draft` 并推送后，会从官网移除文章及对应图片。

公开 GitHub 仓库中的草稿仍然可读，`status` 不是隐私控制。私人原稿放在被忽略的 `.private/`，不要推送。

## 自动同步配置

工作流位于官网仓库的 [`.github/workflows/publish-learning.yml`](https://github.com/Cenver-AI/Cenver-AI.github.io/blob/main/.github/workflows/publish-learning.yml)。每 15 分钟读取本仓库公开的 `main`，也支持官网源码推送触发和手动运行。GitHub 排队可能延迟检查，不承诺推送后立即展示。

不新增个人 token、SSH deploy key 或跨仓库写权限。官网工作流只读两个仓库，使用 GitHub 自动签发的本仓库临时权限部署 Pages，生成内容不回写仓库。生成器、依赖、回归测试和故障排查见 [官网仓库说明](https://github.com/Cenver-AI/Cenver-AI.github.io#readme)。

公开官网仓库若 60 天无活动，GitHub 可能自动停用定时工作流；届时在 Actions 重新启用。

当前继续使用免费的 GitHub Pages 和默认域名，未购买服务器或自有域名。搜索、评论、订阅和文章分发到其他平台尚未实现。
