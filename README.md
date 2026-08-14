# Clarify Decisions

一个面向非技术管理者、创业者和业务负责人的决策澄清 Skill。

它通过短轮次、少量关键问题，把模糊想法整理成用户能够理解、确认和转交执行的决策摘要。它不会要求用户先写专业需求，也不会在用户确认之前擅自执行。

## 核心特点

- 每轮最多询问 3 个当前必须决定的问题
- 使用业务语言，并解释每个问题为什么重要
- 为问题提供选项、推荐答案和推荐理由
- 主动查找事实，只把真正的取舍留给用户决定
- 允许回答“不知道”，并将无法讨论清楚的问题转化成小实验
- 最终生成包含边界、假设、风险、下一步和停止条件的决策摘要

## 使用示例

```text
Use $clarify-decisions to help me decide whether our company should let
non-technical managers direct coding agents through conversation.
```

也可以直接说：

```text
我有一个还不成熟的业务想法。请使用 $clarify-decisions 帮我想清楚，
先不要制定执行计划，也不要开始实施。
```

## 安装

将 `skills/clarify-decisions` 文件夹复制到 Codex 的 Skills 目录中：

```text
~/.codex/skills/clarify-decisions
```

然后在新的对话中显式调用 `$clarify-decisions`，或者提出需要澄清业务决策的请求。

## 设计原则

这个 Skill 借鉴了 Matt Pocock 的 [`grilling`](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling) 方法中的决策依赖、分轮提问、事实与选择分离、确认后再行动等思想，并针对非技术管理者重新设计：减少单轮问题、使用普通语言、允许不确定、强调推荐理由和决策摘要。

本项目是独立重写，并以 MIT License 开源。

## License

[MIT](LICENSE)
