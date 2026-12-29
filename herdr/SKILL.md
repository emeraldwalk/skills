---
name: herdr
description: "Drives herdr-core through its `hc` CLI: runs programs and coding agents in persistent terminals, then sends to, waits on, reads and cleans them up. Use when asked to use herdr, herdr-core or hc; to start, delegate to, message, watch or stop another agent in a terminal; to run a dev server or slow build in an hc terminal; to run commands or edit files on another hc machine; or when a message arrives tagged `<hc from=...>`. Not for the older `herdr` multiplexer's commands (workspace, worktree, tab, pane)."
---

# herdr-core (`hc`)

Before the first other `hc` command in a session, load the manual:

```sh
hc --skill
```

Read all of it: do not pipe it through `head` or `grep`. It ships with the
installed `hc`, so follow it over this file or memory if they disagree. Use
`hc <command> --help` for exact arguments.

## `hc` is not `herdr`

Both may be installed. `herdr` is a separate, older program with its own
server and commands. When the user says "herdr" about running or talking to
agents and terminals, use `hc`. Use `herdr` only when they name one of its
commands or features, such as `herdr worktree create`.

If `hc` is missing, say so; do not fall back to `herdr`.
