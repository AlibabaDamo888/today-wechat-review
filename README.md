# today-wechat-review

```yaml
skill: wechat-review
repo: https://github.com/AlibabaDamo888/today-wechat-review
for: Today (todayai.cn) local skill
category: writing
what: "给公众号文章做发布前审查，按清单逐项过：红线词、错别字、标题党、AI 腔、结构和格式，最后给修改清单。"
use_when:
  - "公众号文章写完要发布前检查"
  - "要找敏感词、错别字、夸张表述"
  - "担心文章有 AI 味要挑出来"
not_for:
  - "起草或改写全稿（用 khazix / humanizer）"
  - "排版与配图"
triggers:
  - "审一下公众号稿"
  - "稿子能不能发"
  - "查敏感词"
  - "错别字检查"
  - "发布前检查"
skill_path: ~/.today/skills/user/wechat-review/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-wechat-review.git ~/.today/skills/user/wechat-review
commands:
  - "读 references/checklist.md、ai-flavor-check.md 逐项审"
input: "公众号文章全文（标题 + 正文）"
output: "审查清单：问题位置、问题类型、修改建议；结论（可发 / 改后发 / 不发）"
runtime: "纯提示词（零网络、零依赖）"
upstream: https://github.com/aiworkskills/wechat-article-skills
upstream_stars: "821"
upstream_license: Apache-2.0
license: Apache-2.0
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [aiworkskills/wechat-article-skills](https://github.com/aiworkskills/wechat-article-skills)（2026-12-28：821 ★ · Apache-2.0）。

上游是「公众号一条龙」套件里的审稿子技能，纯本地规则清单，不联网。只搬了审稿这一个（其余写、排、配图、发布子技能没搬），规则见 `references/`。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-wechat-review.git ~/.today/skills/user/wechat-review
```

把稿子贴进来说「审一下公众号稿」，会按清单输出问题表，并给出「能不能发」的结论。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词 + references，无需脚本。已核对 SKILL.md 与 references 随仓。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/
  ai-flavor-check-samples.md
  ai-flavor-check.md
  branches.md
  checklist.md
  output-format.md
  upstream-skill.md
```

## 致谢

- 上游：[aiworkskills/wechat-article-skills](https://github.com/aiworkskills/wechat-article-skills)

## 许可证

Apache-2.0，见 `LICENSE`。
