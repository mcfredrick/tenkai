---
title: "OpenCode vs Aider vs Goose: choosing an open-source terminal coding agent"
date: 2026-12-28
description: "How OpenCode, Aider and goose differ on install, local models, MCP, git handling and licence, checked against each project's own README and docs."
tags: [tutorials, dev-tools, open-source, llm]
---

You want an AI coding agent that runs in your terminal, is open source, and can point at either a hosted model or one on your own machine. Three names keep coming up in Tenkai's daily coverage: OpenCode, Aider and goose. They solve overlapping problems in quite different ways. This guide sets out the differences that decide which one fits, using only what each project says about itself.

## The short answer

- **Pick Aider** if you want a pair programmer that edits files in your git repo and commits each change, so you can review and undo with the git tools you already use.
- **Pick OpenCode** if you want a full terminal UI with a read-only planning mode next to a build mode, plus easy local models through Ollama or LM Studio.
- **Pick goose** if you want a general-purpose agent (coding and beyond) with a desktop app and CLI, MCP tools, and the option to embed it in your own app.

## Side by side

| | OpenCode | Aider | goose |
|---|---|---|---|
| Repo | [anomalyco/opencode](https://github.com/anomalyco/opencode) | [Aider-AI/aider](https://github.com/Aider-AI/aider) | [aaif-goose/goose](https://github.com/aaif-goose/goose) |
| Licence | MIT | Apache 2.0 | Apache 2.0 |
| Interfaces | Terminal UI, desktop app (beta) | Terminal, plus "watch" mode from your editor | Desktop app (macOS, Linux, Windows) and CLI |
| Local models | Ollama and LM Studio discovered automatically | "almost any LLM, including local models" | Loads supported local models in-process, no separate server |
| MCP | Yes, configurable MCP servers | Not listed in the README | Yes, tools and data through MCP |
| Git | Not its focus | Commits every change with a message | Not its focus |

## OpenCode

OpenCode calls itself "the open source AI coding agent". It installs through a script, npm, Homebrew, pacman, mise or Nix, and there is a beta desktop app. Two built-in agents sit a `Tab` key apart: **build**, the default full-access agent, and **plan**, which denies file edits by default and asks before running shell commands. That split is useful when you are exploring an unfamiliar codebase before letting anything change it.

For local models, OpenCode's providers docs say it probes `http://127.0.0.1:11434` for Ollama and adds what it finds to `/models`, and LM Studio and vLLM also have built-in discovery. Other OpenAI-compatible servers go through a custom provider. Its docs also cover connecting MCP servers. Recent releases covered here include [shared MCP connections in v2.2.6](/posts/2026-11-07/) and [web UI fixes in v2.6.1](/posts/2026-12-19/).

## Aider

Aider describes itself as "AI pair programming in your terminal". You install it with `pip install aider-install`, `cd` into your project and start it with a model and API key. Three things stand out:

- **Repo map.** It builds a map of your whole codebase to work better in larger projects.
- **Git integration.** It commits changes automatically with sensible messages, so `git diff` and `git revert` are your review and undo.
- **Lint and test loop.** It can run your linter and tests after each change and fix what they flag.

It also has a watch mode, where you write an instruction as a code comment in your editor and Aider picks it up, plus voice input and image or web page context. The README doesn't list MCP support. Aider's release history shows the v0.86 series as current ([v0.86.2 was covered on Dec 20](/posts/2026-12-20/)).

## goose

goose is a general-purpose agent for "coding, research, writing, automation, and data analysis", now part of the Agentic AI Foundation at the Linux Foundation. You get a native desktop app or a CLI installed with a script. It connects tools through MCP and to over 85 model providers, and it can load supported local models directly without Ollama or another server.

The part the other two don't offer is embedding: `goose acp` runs goose as the agent behind your own app over the Agent Client Protocol, and the same repo ships oi-kit, Rust components for building your own agent (alpha). Tenkai covered [deferred MCP tool loading in v1.59.0](/posts/2026-11-11/) and [secret MCP headers in v1.61.0](/posts/2026-11-25/).

## Which to try first

1. If your main worry is reviewing what the agent changed, start with **Aider** and its commit-per-change flow.
2. If you live in the terminal and want a polished UI with a safe planning mode, start with **OpenCode**.
3. If you want one agent for more than code, or to build it into a product, start with **goose**.

All three are free and open source; you pay only for hosted model usage, or nothing extra with a local model. For more on running models locally for coding, see the roundup [Local LLM setups for coding assistants](/posts/2026-08-03-local-llm-setups-for-coding-assistants/).

## FAQ

**Can all three run fully offline?** Each can use a local model: OpenCode through Ollama or LM Studio, Aider by connecting to a local LLM, and goose by loading supported local models in-process.

**Which one supports MCP servers?** OpenCode and goose document MCP support. Aider's README doesn't list it.

**Which one is easiest to undo?** Aider, because every change is a git commit.
