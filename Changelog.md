Every release of clawd-tasks, newest first, as published on [GitHub](https://github.com/itsomidho/clawd-tasks/releases).

## v0.5.2 · 2026-10-28

- The board uses the family colours: accent title and bar (green when all done), one frame colour.
- A plugin icon, and a workflow that tags and releases each version bump on main.

## v0.5.1 · 2026-10-28

- **Sessions open sooner**: `/board` and the plan tool are registered without holding up the session's start; they are still in place before the first prompt. A failed registration goes to the debug log.

## v0.5.0 · 2026-10-18

- **A clearer board**: a header with a progress bar, `✓` `●` `○` marks for done, running and waiting, each task's time and `+added −removed` right-aligned in green and red, and the running task's steps under a thin guide.
- **The board leaves when the plan is done**: instead of folding to a "Plan done" line that stayed until the next plan, it disappears; the next plan brings it back.
- **Lines up with clawd-statusbar**: the frame stretches across the row, as clawd-statusbar's does since 1.8.1, so the two match while a pane is docked.

## v0.4.0 · 2026-10-15

- The board's command is now `/board` (`/board export`, `/board clear`, `/board close`). `/tasks` is Claude Code's own command: 0.3 asked for it, was refused, and the refusal stopped the plugin's setup before the `plan` tool was registered, so the board never filled.
- A refused command name no longer stops the rest of the session's start.

## v0.3.1 · 2026-10-15

- When the board is under the prompt, a pane left open by 0.1.0 is closed as a session starts.

## v0.3.0 · 2026-10-14

- **A plan tool of its own**: in a session with neither `TodoWrite` nor `TaskCreate`, the board never showed, because Claude had no way to write a plan it could read. The plugin now gives Claude `mcp__clawd-tasks__plan`: Claude sends the whole plan each time, and the board shows it under the prompt.
- **No double offer**: where `TodoWrite` or `TaskCreate` exists, the tool waits behind tool search and the board reads those as before.

Update: `claude plugin update clawd-tasks@itsomidho`, then `/reload-plugins`.

## v0.2.0 · 2026-10-14

- **Under the prompt**: the board now shows under the prompt by default, in a frame the width of clawd-statusbar's, so with both installed it sits right above or below the bar. Each plugin still works on its own.
- **Short**: up to six tasks (past that the done ones fold into one line and the rest are counted), the last three steps of the task in progress, and one line once the plan is done. Nothing shows until Claude makes a plan.
- **`/tasks` hides and shows it**: a new plan shows it again. `/tasks close` hides it too.
- **The pane is a setting**: set Where to `pane` in `/plugin` to keep the board in a pane as in 0.1.0.

Update: `claude plugin update clawd-tasks@itsomidho`, then `/reload-plugins`.

## v0.1.0 · 2026-10-14

The first release.

- **Task board**: a pane that lists Claude's plan with each task's state (✓ ▶ ○), how long it ran, the files it changed with lines added and removed, and the agents it started.
- **Steps under the task in progress**: each tool call, what it worked on and how long it took; a running step reads `running…`, a failed one is red. Calls a subagent makes are filed there too.
- **Both kinds of plan**: from `TodoWrite`, or from `TaskCreate` and `TaskUpdate`.
- **Commands**: `/tasks` opens the board, `/tasks export` copies it as Markdown for an MR description, `/tasks clear` and `/tasks close`.
- **Opens on a plan**: by itself when Claude writes a plan of two or more tasks, on a terminal 144 columns or wider; off in `/plugin` under "Open on a plan".

Install: `/plugin install clawd-tasks --marketplace itsomidho/claude-plugins`
