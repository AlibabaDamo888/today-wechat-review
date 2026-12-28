---
name: wechat-review
description: "公众号审稿：发布前合规检查——敏感词、错别字、AI 味、平台规范，一次输出可执行的修改清单。用户说「审一下公众号稿 / 检查能不能发 / 敏感词查一下」时用。不用于起草文章或排版。"
metadata:
  version: "today.1"
  today:
    category: writing
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# wechat-review（公众号审稿 · Today 改造版）

规则与样例读 `references/checklist.md`、`references/ai-flavor-check.md`、`references/output-format.md`。

## 何时用 / 何时不用

- **用**：公众号稿发布前检查；找敏感表述、错别字、AI 味、标题党、排版硬伤。
- **不用**：起草或改稿（用 khazix / humanizer）；排版配图。

## 流程

1. **红线先查**：涉及政治、宗教、民族、医疗断言、绝对化用语、诱导分享的，一律标出并给替换说法。
2. **事实与错别字**：专名、数字、单位、错别字。
3. **AI 味**：按 `references/ai-flavor-check.md` 逐条比对（对仗三连、不是…而是…、空泛升华、破折号滥用）。
4. **结构**：标题是否标题党、首屏有没有钩子、段落是否过长。
5. **输出**：先给结论（可发 / 改后发 / 不建议发），再按「位置 → 原文 → 问题 → 建议」列问题，最后列 3 条最优先要改的。

## 规则

- 只挑问题、给改法，不重写全稿。
- 拿不准是否是敏感表述时，写「建议人工确认」而不是断定。
- 不为了显得严格而编问题。
