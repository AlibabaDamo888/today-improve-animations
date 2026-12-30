---
name: improve-animations
description: "审查并修已有动效：六个入口（review 评审 / audit 全站 / find 找问题 / remove 该删的 / plan 方案 / interrupt 打断问题），每个都有独立清单文件。用户说「帮我看看这段动画」时用。"
metadata:
  version: "today.1"
  today:
    category: design
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# improve-animations（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：动画卡、跳、掉帧
- **用**：diff/组件里已有动效要评审
- **用**：问 will-change 有没有用、为什么慢
- **不用**：从零做新动效设计
- **不用**：纯静态样式问题

## 怎么做

1. 先选定入口：改哪类问题读哪个文件（REVIEW / AUDIT / FIND / REMOVE / INTERRUPT）。
2. 按对应清单对照代码逐条查，标出位置与问题。
3. 给出修法：参数怎么调、该删就删。
4. 用 PERFORMANCE.md 核性能（GPU 属性、避免布局抖动）。

## 规则

- 评审入口只给结论不改代码：Block 或 Approve。
- 不为动而动：装饰性动画建议删。
- 尊重减少动态效果。
