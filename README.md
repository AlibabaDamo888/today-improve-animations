# today-improve-animations

```yaml
skill: improve-animations
repo: https://github.com/AlibabaDamo888/today-improve-animations
for: Today (todayai.cn) local skill
category: design
what: "审查并修已有动效：六个入口（review 评审 / audit 全站 / find 找问题 / remove 该删的 / plan 方案 / interrupt 打断问题），每个都有独立清单文件。"
use_when:
  - "动画卡、跳、掉帧"
  - "diff/组件里已有动效要评审"
  - "问 will-change 有没有用、为什么慢"
not_for:
  - "从零做新动效设计"
  - "纯静态样式问题"
triggers:
  - "帮我看看这段动画"
  - "动画很卡"
  - "这个动效要不要留"
  - "为什么掉帧"
skill_path: ~/.today/skills/user/improve-animations/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-improve-animations.git ~/.today/skills/user/improve-animations
commands:
  - "读 REVIEW.md / AUDIT.md / PERFORMANCE.md 等对应清单"
input: "diff、组件或页面地址"
output: "问题清单 + 修改建议 + Block/Approve 结论"
runtime: "纯提示词"
upstream: https://github.com/emilkowalski/skills
upstream_stars: "68902"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [emilkowalski/skills](https://github.com/emilkowalski/skills)（2026-12-28：68902 ★ · MIT · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-improve-animations.git ~/.today/skills/user/improve-animations
```

把组件代码给它说「审一下这里的动画」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
AUDIT.md
FIND.md
INTERRUPT.md
LICENSE
NOTICE.md
PERFORMANCE.md
PLAN-TEMPLATE.md
REMOVE.md
REVIEW.md
RULES.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[emilkowalski/skills](https://github.com/emilkowalski/skills)

## 许可证

MIT，见 `LICENSE`。
