# Agent Foreman

[English](README.md) · [Русский](README.ru.md)

Agent Foreman 是一个 Codex 技能，帮你在处理大任务时节省更强模型的使用额度。主代理先想清楚怎么做，再把实现交给使用更低成本模型的子代理。最后由主代理检查代码，确认工作是否完成。

主代理使用你在当前对话中选定的模型。随附的[执行代理配置](.codex/agents/agent_foreman_executor.toml)使用 **GPT-6 Luna**。子代理的推理强度建议设为 **extra high**。

## 从 GitHub 安装

1. **安装技能。** 在 Codex 中，让 `$skill-installer` 把 [GitHub 上的 `agent-foreman/` 文件夹](https://github.com/yarinka-yyy/agent_foreman/tree/main/agent-foreman)安装到 `~/.agents/skills/`。
2. **安装执行代理配置。** 下载 [`agent_foreman_executor.toml`](.codex/agents/agent_foreman_executor.toml)。要在所有项目中使用，请保存到 `~/.codex/agents/`。只在一个项目中使用时，请保存到该项目的 `.codex/agents/`。

## 怎么用

1. 调用 `$agent-foreman`，说说你想做什么。比如 `做一个记账应用`。
2. Codex 会先了解你的项目，再把计划写成 Markdown 文件，通常放在 `plans/` 目录。你可以看到要做哪些改动，以及怎么确认它们有效。
3. 确认计划后，说 `请按计划开始实施`。主代理会依次把任务交给子代理，再逐项检查。最后，它会确认各部分能一起正常工作。完成的应用或改动会直接交付到你的项目里。

## 这样分工有什么好处？

**节省使用额度。** 大部分工作由子代理完成，包括写代码、排查错误，以及根据反馈修改代码。更强模型的额度就能用在制定计划、决定关键做法和验收成果上。

**让另一个代理检查代码。** 模型评估自己写的代码时，可能对自己的成果更宽容，从而漏掉错误。在 Agent Foreman 中，子代理写代码，主代理负责验收。它会对照计划检查改动、运行测试，发现问题就把代码交回去修改。

在 Sword Health 2026 年的一项研究中，GPT-5 评估了自己和其他模型写的代码。当自己的代码未通过测试时，它有 **38%** 的情况误以为测试通过了。评估其他模型家族写的代码时，它把 **约 2%** 的未通过测试误判为通过。[研究解读、图表及各模型的结果](https://sword.com/research/judges-still-favor-themselves)。
