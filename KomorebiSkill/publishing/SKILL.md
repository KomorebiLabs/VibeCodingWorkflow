---
name: publishing
description: Use when the user wants to generate a publishable article or social post from an Obsidian learning note - 推文、发布、写文章、小红书、掘金、CSDN、Hashnode、Reddit. Modes: zh-long (中文长文), en-long (英文长文), en-short (英文短文), xhs (小红书知识卡片), all (全部四份).
---

# Publishing

把 Obsidian 学习笔记转换为可发布的公开内容资产。原始笔记永不修改，只生成副本。

## When to Use

- 用户说"发一篇推文 / 写一篇文章 / 发小红书 / 发布到掘金/CSDN/Hashnode/Reddit"
- 用户提供一篇 Obsidian 笔记路径，要求转成公开文章

## Usage

```text
/publishing <mode> <笔记路径>
```

| mode | 产出 |
|---|---|
| `zh-long` | 中文公开长文 |
| `en-long` | 英文公开长文 |
| `en-short` | 英文短文（Reddit 用，不分 X/Reddit） |
| `xhs` | 小红书知识卡片 |
| `all` | 以上全部四份 |

笔记路径缺省时询问用户。相对路径以 cwd 为基准解析。

## Workflow

1. **定位笔记**：读取笔记路径，确认存在。
2. **计算 slug**：笔记文件名转 kebab-case（全中文笔记按主题意译英文）。
3. **建目录**：`<cwd>/articles/<slug>/zh|en/`。
4. **读取规则**：对应模式的规则文件在 `modes/<mode>.md`。
5. **派发 sub-agent**：每模式一个 sub-agent，`all` 时四份全并行。sub-agent 自行读取 `modes/<mode>.md` 与 `references/*.md`，主会话只协调不代写。
6. **收尾**：若 cwd 是发布仓库（存在 `publishing-index.md`），更新登记；否则不登记。

## 输出命名

| 模式 | 文件 |
|---|---|
| zh-long | `zh/<笔记原标题>.md` |
| en-long | `en/<英文标题>.md` |
| en-short | `en/<英文标题> - Short Version.md` |
| xhs | `zh/<笔记原标题>：小红书版.md` |

## 关键约束

- 原始笔记只读，绝不修改。
- 所有模式末尾附 Q&A 节（见 `references/qa-guidelines.md`）。
- 清理规则见 `references/cleanup-rules.md`。
- 生成后不内置验收检查，由用户自行验收。
