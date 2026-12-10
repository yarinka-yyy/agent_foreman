# Agent Foreman

[Русский](README.ru.md) · [简体中文](README.zh-CN.md)

Agent Foreman is a Codex skill that helps you use less of your most capable model's quota on bigger tasks. The lead agent works out the plan and hands the implementation to subagents running on a cheaper model. Then it reviews their code and decides whether the work is ready.

The lead agent uses the model you picked for the chat. The included [executor profile](.codex/agents/agent_foreman_executor.toml) uses **GPT-6 Luna**. We recommend **extra high** reasoning effort for subagents.

## Install from GitHub

1. **Install the skill.** In Codex, ask `$skill-installer` to install the [`agent-foreman/` folder from GitHub](https://github.com/yarinka-yyy/agent_foreman/tree/main/agent-foreman) into `~/.agents/skills/`.
2. **Install the executor profile.** Download [`agent_foreman_executor.toml`](.codex/agents/agent_foreman_executor.toml) and save it in `~/.codex/agents/` for all projects, or in `.codex/agents/` in the project where you'll use the skill.

## How it works

1. Invoke `$agent-foreman` and describe what you want to build. For example, `Build an expense tracker app`.
2. Codex looks through your project and saves a Markdown plan, usually in `plans/`. The plan shows what will change and how to check that it works.
3. Once you've approved the plan, say `Go ahead and implement the plan`. The lead agent assigns work to subagents one at a time and reviews each part. Then it checks that the pieces work together. You get the finished app or change right in your project.

## Why split the work?

**Save your quota.** Subagents do most of the work. They write the code, debug it, and make revisions based on feedback. That saves the more capable model's quota for planning, project decisions, and reviewing the finished work.

**Fresh eyes on the code.** Models can give their own code the benefit of the doubt and miss bugs. With Agent Foreman, the lead agent reviews code written by subagents. It checks the changes against the plan, runs tests, and sends the work back when it finds a problem.

In a 2026 Sword Health study, GPT-5 reviewed its own code and code from other models. Of the tests its own code failed, GPT-5 mistakenly marked **38%** as passing. For code from other model families, it mistakenly marked **about 2%** of failed tests as passing. [Study write-up with charts and results by model](https://sword.com/research/judges-still-favor-themselves).
