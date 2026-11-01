A task board for [Claude Code](https://claude.com/claude-code). When Claude makes a plan, the board lists its tasks under the prompt and, under the task in progress, the steps Claude takes for it: each tool call, what it worked on, and how long it ran.

With [clawd-statusbar](https://github.com/itsomidho/clawd-statusbar) installed, the board sits right above or below the bar, in a frame of the same width. Each plugin works on its own.

![The task board through one real plan: three tasks, each tool call filed under the task in progress, a failed test run that is retried, then all three done](https://raw.githubusercontent.com/itsomidho/clawd-tasks/main/docs/board.gif)

<sub>One real plan, recorded: Claude reads the cart code, adds applyCoupon, then writes a test; the first test run fails and the second passes. Once every task is done, the board leaves the screen.</sub>

## In this wiki

- [Installation](https://github.com/itsomidho/clawd-tasks/wiki/Installation): install, update, uninstall, and install problems
- [Usage](https://github.com/itsomidho/clawd-tasks/wiki/Usage): what it shows and how to use it
- [Settings](https://github.com/itsomidho/clawd-tasks/wiki/Settings): every option
- [How it works](https://github.com/itsomidho/clawd-tasks/wiki/How-it-works): what runs, and where
- [Troubleshooting](https://github.com/itsomidho/clawd-tasks/wiki/Troubleshooting): when something does not look right
- [Development](https://github.com/itsomidho/clawd-tasks/wiki/Development): tests, working copies and releases
- [Changelog](https://github.com/itsomidho/clawd-tasks/wiki/Changelog): every release

## The clawd family

| Plugin | |
|---|---|
| [clawd-statusbar](https://github.com/itsomidho/clawd-statusbar/wiki/) | A framed status bar under the prompt: context, usage limits with reset times, git state, MR/PR pipeline status, and Clawd frying an egg while Claude works |
| [clawd-tasks](https://github.com/itsomidho/clawd-tasks/wiki/) | A live task board: Claude's plan, and under each task the steps it took, how long it ran, the files it changed and the agents it started |
| [clawd-guard](https://github.com/itsomidho/clawd-guard/wiki/) | A safety net: stops risky shell commands, writes to secret files and leaked keys before they run |
| [clawd-notify](https://github.com/itsomidho/clawd-notify/wiki/) | Tells you when Claude is done or needs you: a desktop notification, a chime, and optionally a push to your phone |
| [clawd-git](https://github.com/itsomidho/clawd-git/wiki/) | A live git panel beside the conversation: the file tree, changes, colored diffs and the commit graph; marks what Claude changed, stages, commits and asks Claude to review |
| [clawd-logs](https://github.com/itsomidho/clawd-logs/wiki/) | Watches your project's error logs (WordPress debug.log, nginx, any log file): new errors show above the prompt, grouped, with a Fix button, and Claude hears about the ones its own work caused |
| [clawd-debug](https://github.com/itsomidho/clawd-debug/wiki/) | A step debugger beside the conversation: set a breakpoint, let Claude run your code with test data, and step line by line while every variable and line value shows |
| [clawd-rtl](https://github.com/itsomidho/clawd-rtl/wiki/) | Persian, Arabic and Hebrew in the conversation read right to left: Claude's replies and your prompts start on the right of the chat column, with side panels left in place |
