# today-journaling-prompts

```yaml
skill: journaling-prompts
repo: https://github.com/AlibabaDamo888/today-journaling-prompts
for: Today (todayai.cn) local skill
category: life
what: "给 5–8 个聚焦的日记题目（不是 50 个泛泛的问题），配套写多久、何时写、写完可以怎么用，并给每个题目预留深入追问；明确边界：这是自我梳理，不是治疗。"
use_when:
  - "面对空白页写不下去"
  - "想为某个具体困惑写一篇"
  - "想开始写日记但坚持不了"
not_for:
  - "心理治疗/危机干预（出现自伤念头要立即求助专业机构）"
  - "替你写完整日记"
triggers:
  - "给我几个日记题目"
  - "今天不知道写什么"
  - "帮我梳理下最近"
skill_path: ~/.today/skills/user/journaling-prompts/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-journaling-prompts.git ~/.today/skills/user/journaling-prompts
commands:
  - "读 references/upstream-skill.md 的框架"
input: "现在写日记想达到什么（梳理决定/情绪/目标/习惯/只是随便写）；今天心情（可选）"
output: "5–8 个题目（1 个主问 + 2–3 个可追问）→ 建议时长与频率 → 写完后怎么用这页"
runtime: "纯提示词"
upstream: https://github.com/mohitagw15856/pm-claude-skills
upstream_stars: "1,739"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [mohitagw15856/pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills)（2026-12-28：1,739 ★ · MIT）。

上游四类目的：决定、情绪、目标、习惯起步；Today 版保留「不是治疗」的边界提示，并加「危机情况先找人」。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-journaling-prompts.git ~/.today/skills/user/journaling-prompts
```

说一句「我想理理最近的一个决定」或「就是随便写」，题目会不一样。也可直接说「我写完了，你接着问我」。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词，无需脚本。已核对 YAML 摘要可解析、技能已装入 `~/.today/skills/user/journaling-prompts/`。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/
  upstream-skill.md
```

## 致谢

- 上游：[mohitagw15856/pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills)

## 许可证

MIT，见 `LICENSE`。
