---
title: 关于本书
hide:
  - toc
---

# 关于本书

<div class="chap-en">About This Book</div>

C++ Primer 第 5 版（C++ Primer, Fifth Edition）的中文译注，收录原书第 1–19 章正文；附录 A（The Library）与索引未收录。本站把逐章翻译的 Markdown 组织成一本可在浏览器里连续阅读的电子书：统一的排版、可检索的全文、按卷编排的目录，以及随页面出现的插图。

## 体例

- 译文尽量忠实于原文，专业术语首次出现时以「中文（English）」标注，其后统一使用中文；C++ 关键字、标准库类型名、代码示例保留原文。
- 每章开头的「本章导读」交代该章的问题线索；全书术语集中收录在附录的[术语表](glossary.md)，按卷编排，不附在各章末尾。
- 表号沿用原书；代码清单以可复制的代码块呈现，代码字符保持原样，只译注释；程序输出用纯文本块保留。

## 技术实现

- 源文件：根目录下的 <code>cN.md</code> 与 <code>images/</code> 插图目录。
- 构建：<code>scripts/build_site.py</code> 生成章节页、目录、术语表与导航，MkDocs + Material 渲染。
- 部署：GitHub Actions 构建并发布到 GitHub Pages（见 <code>.github/workflows/deploy.yml</code>）。

本书译文仅供学习交流，不得用于商业用途。
