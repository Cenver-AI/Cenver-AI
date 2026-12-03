# 从 Git 仓库展示学习内容

目标是在本地写一份问题答案，推送 GitHub 后，由个人主页自动展示；GitHub 仓库也可以立即作为阅读入口。本轮先约定内容结构与展示方案，尚未建站、启用 Pages 或添加部署流程。

## 展示的是什么

正文来自 [content/entries](../content/entries/README.md) 中的学习答案、实验与总结。Git commit 用于追踪修改和来源，不直接当成文章正文；同一天多个提交不计为多篇成果。

未来首页可展示个人介绍、最新答案、模块入口与项目成果。每条内容页显示主问题、自己的答案、依据或实际结果、未知部分和原始文件链接。

## 推荐的自动展示流程

1. 本地编辑问题记录与对应图片，核对自己的答案与证据。
2. 准备公开时把 status 改为 published，使用本机 Git 提交并推送。
3. GitHub Actions 检出仓库，只读取约定的内容目录并校验字段。
4. 静态站点生成文章、模块列表与时间列表，成功后部署到 GitHub Pages。
5. 以后修正同一个文件并再次推送，主页重建，记录网址保持稳定。

GitHub Pages 可以从仓库托管静态网站，自定义 Actions 可连接构建与部署。[Pages 说明](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)、[自定义构建流程](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)。本流程为待实现方案，不表示推送已经触发网站更新。

## 如何选择展示方式

| 方式 | 适合情况 | 当前建议 |
| --- | --- | --- |
| GitHub 文档与索引 | 先开始写内容，接受仓库阅读界面 | 立即可用，无需另建后台 |
| 静态博客与个人主页 | 希望有个人介绍、最新内容、模块分类和文章页 | 后续优先路线，内容继续来自本仓库 |
| 文档型站点 | 更偏知识手册、左侧目录和系统阅读 | 可选，内容依然保留 Markdown |
| 已有自建官网接内容 | 未来已经有自己的前后端系统 | 构建时读取同一内容源，避免再维护一份正文 |

具体生成器到建站时再定：Astro 的内容集合适合组织带字段的内容，VitePress 默认偏技术文档。两者都能处理 Markdown，但需按本约定实现目录读取、状态过滤与链接处理，不是加字段就会自动生效。[Astro 内容集合](https://docs.astro.build/en/guides/content-collections/)、[VitePress 说明](https://vitepress.dev/guide/what-is-vitepress)。不需要同时采用两套工具。

## 未来构建应遵守的约定

- 只把 `content/entries/*/index.md` 作为文章源，读取 title、date、module、type、status、summary。
- 只为 published 内容生成正文、目录、模块页、搜索与订阅数据；草稿不能只是从首页隐藏却仍可直接访问。
- 目录名作为稳定网址标识，修改标题不改网址；日期按记录日期显示，Git 提交历史作为可选修订信息。
- 处理相对链接和同目录图片；实验与项目源码可以链接回 GitHub，不能假设本地路径在网站上直接有效。
- 构建校验失败时保留上一次成功部署，不把半成品作为新站点发布。
- 模板、私人文件与仓库管理文档不自动生成公开文章。公开 GitHub 仓库里的 draft 仍然能被阅读，status 不是访问控制。

初次建站只做个人介绍、内容列表、模块页与正文页；搜索、评论、订阅和复杂后台按实际需求增加。

## 域名与地址

当前仓库 `Cenver-AI/Cenver-AI` 承载 GitHub 个人资料介绍，但不自动拥有账号根站点地址。按 GitHub Pages 的命名规则，账号站点需要 `Cenver-AI.github.io` 仓库；当前仓库若启用项目站点，默认形态为 `https://cenver-ai.github.io/Cenver-AI/`，启用时还需核对仓库设置与构建基础路径。也可以以后绑定自有域名。[站点类型与地址规则](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)

具体地址以实际部署结果为准。本期没有创建托管站点、购买域名或开通额外服务。
