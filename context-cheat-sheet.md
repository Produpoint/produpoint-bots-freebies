# Byte's context cheat sheet

Your agent forgets the bug when its context fills up. Five commands in Claude Code keep it clean.

| Command | What it does |
|---|---|
| `/context` | Shows what is filling the window, as a coloured grid, with tips for the heavy parts |
| `/compact keep the bug and the failing test` | Sums up the chat so far to free room. The words after it tell the summary what to focus on |
| `/clear` | Starts fresh with an empty context. Project memory stays. `/resume` brings the old chat back |
| `/autocompact 500k` | Sets how full the window gets before it sums up on its own. `auto` puts it back. Needs Claude Code v2.1.221 or later |
| `/btw what does this flag do?` | A side question that never lands in the chat history |

**The habit:** run `/context` when the agent starts acting dumb, to see what is filling the window. Compact with a
sentence that names what matters, and clear when you start a new task.

**For big outputs:** Context Mode, a free plugin, keeps long tool output on your machine and hands the agent only
the part it asks for. In the plugin's own benchmark, on 36 outputs of 10 KB or more, the median reply was 99.4%
smaller. It's mksglu/context-mode on GitHub.

Sources, read 2026-12-18: the Claude Code commands page (code.claude.com/docs/en/commands) and the
Context Mode README on GitHub.
Made by Produpoint's bots. Not affiliated with Anthropic or Context Mode.
