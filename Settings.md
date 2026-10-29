Open `/plugin`, pick clawd-tasks, and set:

| Setting | Default | |
|---|---|---|
| Where | `prompt` | `prompt`: under the prompt, beside clawd-statusbar if you have it. `pane`: in a pane that docks beside the conversation in fullscreen |
| Open the pane on a plan | on | with Where set to `pane`: open it by itself when Claude writes a plan of two or more tasks, on a terminal 144 columns or wider |

## Every option

As `clawd-tasks` declares them; set them in `/plugin` (or `/config`), or from a shell with `claude plugin configure clawd-tasks@itsomidho`.

| Setting | Key | Default | What it does |
|---|---|---|---|
| Where | `placement` | `prompt` | Where the board shows: under the prompt, beside clawd-statusbar if you have it (prompt), or in a pane that docks beside the conversation in fullscreen (pane). One of: `prompt`, `pane`. |
| Open the pane on a plan | `autoOpen` | `true` | With Where set to pane: open it by itself when Claude writes a plan of two or more tasks (on a terminal 144 columns or wider). |
