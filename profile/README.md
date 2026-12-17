# Shabash

Running 10+ coding agents is too much to track. [Shabash](https://shabash.tech/?utm_source=github&utm_medium=d3), a free Mac app, lists every chat, waiting ones first, and gives each one your team's standards.

It's for engineers and teams who run many Claude Code, Codex and Cursor chats at once. You keep chatting in your own agent, and Shabash gives you:

- one list of every chat, with the one waiting on you at the top
- a checklist your agent keeps for each task you give it, ticked off as it works
- the same standards for every agent, such as "one branch per chat", "PRs under 400 lines" and "plan before the first edit"
- your teammates' branches from GitHub, before they open a PR; they see your branches too, never your chats or prompts
- a warning when a teammate's branch changes the same files as yours
- if you turn it on, your agent can't merge into main until a teammate approves its PR on GitHub
- your assigned GitHub, Linear and Jira issues in the same list

**Download it at [shabash.tech](https://shabash.tech/?utm_source=github&utm_medium=d3).** Needs macOS 13 or later.

## Docs

- [Quickstart](https://shabash.tech/docs/quickstart/?utm_source=github&utm_medium=d3)
- [Agents it works with](https://shabash.tech/docs/agents/?utm_source=github&utm_medium=d3)
- [See your team's work before there's a PR](https://shabash.tech/docs/team/?utm_source=github&utm_medium=d3)
- [Require approval before agents merge](https://shabash.tech/docs/main/?utm_source=github&utm_medium=d3)
- [What Shabash reads on your Mac](https://shabash.tech/docs/access/?utm_source=github&utm_medium=d3) and [what it sends](https://shabash.tech/security?utm_source=github&utm_medium=d3)

## Common questions

- [How do I turn Claude Code chats into pull requests?](https://shabash.tech/blog/claude-code-codex-chats-to-pull-requests/?utm_source=github&utm_medium=d3)
- [How do I manage multiple Claude Code sessions at once?](https://shabash.tech/blog/manage-multiple-claude-code-sessions/?utm_source=github&utm_medium=d3)
- [Do coding agents still need a to-do list?](https://shabash.tech/blog/do-coding-agents-need-a-todo-list/?utm_source=github&utm_medium=d3)
- [Which apps replace Conductor, the Mac app for parallel coding agents?](https://shabash.tech/blog/conductor-alternatives/?utm_source=github&utm_medium=d3)

## Free tools

- [skill-check](https://github.com/shabash-dev/skill-check) checks the skills, plugins, hooks and MCP servers your Claude Code or Codex will load. It points at hidden instructions, commands that run on their own, and lines that send data out or touch your keys.
- [shabash-plugins](https://github.com/shabash-dev/shabash-plugins) is a Claude Code and Codex plugin that writes your daily standup from the chats already on your Mac. It also finds and exports old sessions.
