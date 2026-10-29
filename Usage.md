## What it shows

| | |
|---|---|
| `Plan · 2/4 done · 1m 16s` and a bar | how far the plan is, and how long it has run |
| `✓` `●` `○` | done, in progress, not started |
| `4m 05s` | how long the task took, or has taken so far |
| `+48 −3` | lines the task added and removed |
| `2 agents` | agents the task started |
| `│ Read tests/AuthTest.php` | the steps of the task in progress: the tool and what it worked on; red when it failed |

When every task is done the board leaves the screen; the next plan brings it back.

The plan comes from Claude's own task list (`TodoWrite`, or `TaskCreate` and `TaskUpdate`). In a session that has neither, the plugin gives Claude a tool of its own, `plan`, to keep the plan on the board; where they exist, that tool waits behind tool search so Claude is not offered two ways to do one thing. Calls a subagent makes are filed under the task in progress too, marked `(agent)`. Calls made while no task is in progress are counted at the bottom.

Line counts come from what Claude sent to the edit tools, so they are close, not a `git diff`.

## Commands

| | |
|---|---|
| `/board` | hide or show the board (in a pane: open it) |
| `/board export` | print the plan as Markdown and copy it to the clipboard, for an MR description |
| `/board clear` | empty the board |
| `/board close` | hide the board (in a pane: close it) |

`/clear` empties the board too.
