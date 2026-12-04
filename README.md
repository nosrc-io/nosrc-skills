# nosrc.io agent skills

[nosrc.io](https://nosrc.io) turns a SPEC and `handler.js` into a live HTTPS endpoint, driven by agents over MCP. This repository contains agent skills that help agents build and manage nosrc.io apps.

## Skills

- **nosrc-apps/** — Create, verify, deploy, update, roll back and debug nosrc.io apps through MCP.

## Install

Copy the skill folder (for example, `nosrc-apps/`) into your agent's skills directory, or upload its `SKILL.md` file wherever your agent accepts skills. The exact steps depend on the agent.

> Limits and the handler contract can change. The skill tells agents to call get_handler_contract; if this skill and the tool disagree, the tool is right.
