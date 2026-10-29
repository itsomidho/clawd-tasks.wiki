**The board doesn't show.** It appears only once Claude makes a plan, so ask for work with a few steps ("make a plan and then …"). If it still doesn't show:

- `/board` hides and shows it; you may have hidden it. A new plan shows it again too.
- With Where set to `pane`, the board is in a pane: `/board` opens it.
- After installing or updating, restart Claude Code. The plan tool, which Claude needs in a session without `TodoWrite` or `TaskCreate`, reaches Claude only once the plugin loads at a session's start.

**`/tasks` shows background tasks, not the board.** `/tasks` is Claude Code's own command. Since 0.4.0 the board's command is `/board`; 0.3 asked for `/tasks`, was refused, and in that refusal also lost the plan tool, so the board never filled. Update: `claude plugin update clawd-tasks@itsomidho`, then restart Claude Code.

**The board is above the status bar, not below it (or the other way round).** The two plugins each add their frame under the prompt, and their order depends on which one Claude Code loads first; neither plugin can choose it.
