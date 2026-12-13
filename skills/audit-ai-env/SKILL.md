---
name: audit-ai-env
description: Audit the AI environment and report the available skills, MCP, tools, etc.
disable-model-invocation: true
---

I want to audit all skills, mcp, tools, etc you have access to.
Both for codex and claude.
My goal: i want to reduce the context window from things I don't use.

Produce an HTML output where. I should be able to expand items to see:
* the raw text that is given to the model in every chat.
* your recommendation on things that can be removed or optimized, and why. To check what I use and what I don't, analyze the chat history of the last month.
