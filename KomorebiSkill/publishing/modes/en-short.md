# en-short — 英文短文

## 产出目标

英文短文是原始笔记的大规模总结，面向 Reddit 发布（**不用于 X**）。质量是运营重点，必须保证质量。

## 生成规则

1. **大规模总结**：提炼笔记的核心概念、关键关系与核心逻辑，不要逐段翻译。
2. **篇幅**：600–1000 英文单词。
3. **节奏**：一段话说明一个概念，一段话讲清一个关系，一段话说明白具体逻辑。不做长篇解释，不出现任何代码。
4. **统一版本**：内部不再分 X/Reddit 两段，就是一份适合 Reddit 正文的紧凑总结文。
5. **清理**：按 `references/cleanup-rules.md` 清理个人痕迹，真实绝对路径脱敏。
6. **补充 Q&A**：文末集中一节「Questions to Think About」，3–4 题，每题一句参考答案。见 `references/qa-guidelines.md`。
7. **Frontmatter**：`title`（英文）、`tags`、`status: draft`、`source_article: "<slug> (private source asset)"`、`updated`。

## 禁止

- ❌ 修改或删除原始笔记文件
- ❌ 在 frontmatter 或正文中暴露真实绝对路径
- ❌ 保留 Obsidian wikilink（`[[…]]`）
- ❌ 保留学习过程类 / 个人笔记导航类内容
- ❌ 出现任何代码块
- ❌ 拆成 X Thread / Reddit 两段
