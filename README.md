# Zefang Min · [Personal website](https://zefangm.github.io/zfpw/)

The live site is maintained on **gh-pages**, using GitHub Pages and Jekyll. The master branch holds the former Quarto site. Running quarto publish from the old checkout will overwrite the new site.

## 写博客

1. [新建 Markdown 文章](https://github.com/zefangm/zfpw/new/gh-pages/_posts)。文件名用 `YYYY-MM-DD-short-english-slug.md`，例如 `2026-12-24-yunnan-roads.md`，日期换成发文当天。网址由日期和英文短名生成，发表后尽量不改文件名。
2. 复制模板，替换文字。英文用 `lang: en`，中文用 `lang: zh-CN`。description 是列表摘要。第一行直接写三个短横线。
3. 选择 Commit changes，提交至 gh-pages。首页自动列出最近三篇，博客按年归档，订阅源自动更新。请勿在公开仓库中存放私人草稿。未来日期的文章要等到发文日或之后重新构建才能显示。

```markdown
---
title: "文章标题"
description: "一两句简介"
lang: zh-CN
---

文章开头。

## 小标题

正文。[^1]

[^1]: 注释出处。
```

图片放在 assets/ 下，在文章里写 `![图片说明](/zfpw/assets/photo.jpg)`。修改已有文章时直接编辑 _posts 中对应的文件。

## 正在阅读

编辑 `_data/reading.yml`。有书时去掉 `[]`，按文件中的例子填写书名和作者。没有书时保留 `[]`。

## Pages

- index.html — homepage
- research/index.html — research
- cv/index.html — public CV
- john-leach/index.html — redirect to [standalone portfolio](https://github.com/zefangm/john-leach)
- assets/site.css — styles
- _layouts/ and _includes/ — shared templates
- blog/index.html — archive
