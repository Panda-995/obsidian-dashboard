# Obsidian 知识库仪表盘

想知道最近写了多少、哪类文章最多，或者今天有哪些热点值得跟进？把下面的模板复制进 Obsidian，像打开普通笔记一样打开它们即可。两份模板相互独立，只统计自己的笔记时不需要申请 API Key。

| 模板 | 打开后能看到什么 | 额外要求 |
| --- | --- | --- |
| [知识库仪表盘](templates/仪表盘模板.md) | 字数、热力图、月度趋势、分类与标签、长文排行、最近更新 | 读取当前库的 Markdown 文件 |
| [热点追踪](templates/热点追踪仪表盘模板.md) | 多平台榜单、跨平台共振、热点走势、选题池和今日简报 | 联网及 RedFox API Key |

## 安装

1. 在 Obsidian 的社区插件中安装并启用 [Dataview](https://github.com/blacksmithgu/obsidian-dataview)，打开 **Dataview → Enable JavaScript Queries**。模板会执行 JavaScript，请先检查代码，只运行可信来源的模板。
2. 将 [dashboard-stats.css](snippets/dashboard-stats.css) 放入当前库的 `.obsidian/snippets/` 目录。在「设置 → 外观 → CSS 代码片段」刷新列表，启用 `dashboard-stats`。
3. 将需要的模板作为完整的 `.md` 文件放进库中，保留开头的 `cssclasses` 和整个 `dataviewjs` 代码块。切换到阅读视图，等待加载完成。

## 让统计读懂你的笔记

可在一篇笔记顶部加上这些属性，再打开知识库仪表盘：

```yaml
---
创建日期: 2026-06-22
更新时间: 2026-06-23
分类: NAS
tags: [Docker, 备份]
简介: 整理家里的备份方案
---
```

- **热力图不是逐日编辑记录。** 模板根据创建日期归集文章字数，不会还原每天实际新增的字数。缺少有效创建日期的文章可能不会显示在对应日期。
- **字数是字符数。** 模板去掉开头的属性区和首尾空白后计算文本长度，Markdown 标记也会计入。`字数统计` 和 `阅读时间` 属性另用于检查资料填写情况。
- **不必批量修改旧笔记。** 模板开头的 `const F` 管理属性名。比如习惯使用 `date`，把它加入 `created` 数组即可。默认依次识别 `创建时间`、`创建日期` 和 `ctime`。

## 用热榜整理选题

在热点追踪页填入 RedFox API Key，保存并刷新榜单。关注词会高亮命中内容，屏蔽词会过滤不想看到的条目。将有价值的话题加入选题池，进入「今日简报」，点「生成今日简报笔记」，新文件会写入 `Hot/今日简报/YYYY-MM/`。

热点数据来自外部服务。密钥与筛选配置保存在当前 Obsidian 的 `localStorage` 中，不要把密钥写在模板正文里。同步 Markdown 文件不会自动同步这些设置。

## 常见问题

- **只看到代码：** 检查 Dataview 的 JavaScript 查询开关和阅读视图。
- **有数字、没有布局：** 检查 CSS 片段是否已启用，并核对模板最上方的 `cssclasses`。
- **大库加载较慢：** 首次运行要分批读取文件，先等待扫描结束，避免连续刷新。

[更新记录](CHANGELOG.md) · [反馈问题](https://github.com/Panda-995/obsidian-dashboard/issues) · [MIT 许可证](LICENSE)
