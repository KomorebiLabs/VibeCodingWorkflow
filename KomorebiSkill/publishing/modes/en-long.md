# en-long — 英文公开长文

## 产出目标

英文公开长文几乎等同于笔记全文的忠实翻译，只做面向公众的必要清理，并补充 Q&A。读者：Hashnode、Substack 的英文开发者。

## 生成规则

1. **忠实翻译 + 轻润色**：逐段对应原文结构，不重排章节。以中文长文（或原始笔记）为骨架翻译成英文，保留全部技术内容，对翻译腔做润色（拆长句、补过渡、改被动为主动）。
2. **不压缩**：长文就是长文，全文翻译，不合并、不删减技术段落。
3. **代码与图原样保留**：TypeScript 等代码结构、变量名、函数名保留；**Mermaid 图、代码注释、表格内容保留原始中文，不翻译**（英文版不翻译图表文字）。
4. **清理**：按 `references/cleanup-rules.md` 清理个人痕迹，真实绝对路径脱敏。
5. **补充 Q&A**：文末集中一节「Questions to Think About」，3–5 题（按内容浮动），理解类为主，每题附简短参考答案/讨论方向。与中文版题目对齐。见 `references/qa-guidelines.md`。
6. **Frontmatter**：`title`（英文）、`tags`、`status: draft`、`source_article: "<slug>/zh (private source asset)"`、`updated`。绝不暴露真实本地路径。

## 禁止

- ❌ 修改或删除原始笔记文件
- ❌ 在 frontmatter 或正文中暴露真实绝对路径
- ❌ 保留 Obsidian wikilink（`[[…]]`）——转为普通可读文本
- ❌ 保留学习过程类 / 个人笔记导航类内容
- ❌ 翻译 Mermaid 节点标签 / 代码注释 / 表格内容
- ❌ 重排原文章节顺序
