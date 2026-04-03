# Neovim + tmux Beginner Guide

A practical, workflow-first guide for getting productive with Neovim (LazyVim) and tmux.

---

## Table of Contents

1. [Neovim Basics — Survival Kit](#1-neovim-basics--survival-kit)
2. [Moving Around](#2-moving-around)
3. [Editing Text](#3-editing-text)
4. [Working with Files — Neo-tree](#4-working-with-files--neo-tree)
5. [Buffers, Windows, and Tabs](#5-buffers-windows-and-tabs)
6. [Search and Find](#6-search-and-find)
7. [LSP — Code Intelligence](#7-lsp--code-intelligence)
8. [Formatting and Saving](#8-formatting-and-saving)
9. [Git with Lazygit](#9-git-with-lazygit)
10. [Surround (mini.surround)](#10-surround-minisurround)
11. [Diagnostics and Trouble](#11-diagnostics-and-trouble)
12. [Terminal Inside Neovim](#12-terminal-inside-neovim)
13. [tmux — The Basics](#13-tmux--the-basics)
14. [tmux + Neovim Together](#14-tmux--neovim-together)
15. [Daily Workflow Example](#15-daily-workflow-example)
16. [Cheat Sheet](#16-cheat-sheet)

---

## 1. Neovim Basics — Survival Kit

Neovim is a **modal editor**. You're always in one of these modes:

| Mode | How to enter | What it's for |
|---|---|---|
| **Normal** | `Esc` or `jk` | Navigate, run commands, manipulate text |
| **Insert** | `i`, `a`, `o` | Type text like a normal editor |
| **Visual** | `v`, `V`, `Ctrl-v` | Select text |
| **Command** | `:` | Run commands (save, quit, search-replace) |

### The golden rule: you spend most time in Normal mode. Enter Insert mode only to type, then get back to Normal.

### Opening Neovim

```bash
nvim                    # Open Neovim (shows dashboard)
nvim filename.ts        # Open a specific file
nvim .                  # Open current directory
```

### Quitting

| Command | Action |
|---|---|
| `:q` | Quit (fails if unsaved changes) |
| `:q!` | Force quit (discard changes) |
| `:w` | Save |
| `:wq` or `:x` | Save and quit |
| `:qa` | Quit all open buffers |
| `:qa!` | Force quit everything |

### Entering Insert Mode

| Key | Where it inserts |
|---|---|
| `i` | Before cursor |
| `a` | After cursor |
| `I` | Beginning of line |
| `A` | End of line |
| `o` | New line below |
| `O` | New line above |

### Getting Back to Normal Mode

| Key | Action |
|---|---|
| `Esc` | Back to Normal mode |
| `jk` | Back to Normal mode (custom keymap, faster than reaching for Esc) |

### Undo / Redo

| Key | Action |
|---|---|
| `u` | Undo |
| `Ctrl-r` | Redo |

---

## 2. Moving Around

### Basic Movement (Normal Mode)

```
     k          ↑
   h   l    ←       →
     j          ↓
```

| Key | Movement |
|---|---|
| `h` | Left |
| `j` | Down |
| `k` | Up |
| `l` | Right |

### Word Movement

| Key | Movement |
|---|---|
| `w` | Jump to start of next word |
| `b` | Jump to start of previous word |
| `e` | Jump to end of current/next word |
| `W` / `B` / `E` | Same but treats punctuation as part of word |

### Line Movement

| Key | Movement |
|---|---|
| `0` | Beginning of line |
| `^` | First non-blank character |
| `$` | End of line |
| `f{char}` | Jump to next occurrence of {char} on line |
| `F{char}` | Jump to previous occurrence of {char} on line |
| `t{char}` | Jump to just before next {char} |
| `;` | Repeat last f/F/t/T |

### Screen/File Movement

| Key | Movement |
|---|---|
| `gg` | Top of file |
| `G` | Bottom of file |
| `{number}G` | Go to line number (e.g. `42G`) |
| `Ctrl-d` | Scroll down half page (centered — custom) |
| `Ctrl-u` | Scroll up half page (centered — custom) |
| `%` | Jump to matching bracket `(){}[]` |
| `{` / `}` | Jump to previous/next empty line (paragraph) |

### Flash.nvim (Quick Jump)

LazyVim includes flash.nvim for fast jumping:

| Key | Action |
|---|---|
| `s` | Flash jump — type 2 chars, then the highlight label to jump there |
| `S` | Flash treesitter — select a syntax node |

Example: Press `s`, type `fu`, and all matches highlight with labels. Press the label key to jump instantly.

---

## 3. Editing Text

### Operators + Motions

Neovim editing follows this pattern: **operator + motion** (or **operator + text object**)

| Operator | What it does |
|---|---|
| `d` | Delete |
| `c` | Change (delete + enter Insert mode) |
| `y` | Yank (copy) |
| `>` | Indent right |
| `<` | Indent left |

Combine with motions:

| Command | Action |
|---|---|
| `dw` | Delete word |
| `d$` or `D` | Delete to end of line |
| `dd` | Delete entire line |
| `diw` | Delete inner word (word under cursor) |
| `di"` | Delete inside quotes |
| `di{` | Delete inside curly braces |
| `da{` | Delete around curly braces (including the braces) |
| `ci"` | Change inside quotes (delete + insert) |
| `ciw` | Change inner word |
| `ct)` | Change up to `)` |
| `yy` | Yank (copy) entire line |
| `yiw` | Yank inner word |
| `p` | Paste after cursor |
| `P` | Paste before cursor |
| `>>` | Indent line right |
| `<<` | Indent line left |

### Text Objects

The `i` (inner) and `a` (around) modifiers work with:

| Object | Meaning |
|---|---|
| `w` | Word |
| `"` / `'` / `` ` `` | Quoted strings |
| `(` or `)` or `b` | Parentheses |
| `{` or `}` or `B` | Curly braces |
| `[` or `]` | Square brackets |
| `<` or `>` | Angle brackets |
| `t` | HTML/XML tag |

Examples:
- `ci"` → Change the text inside `"hello"` → you're now typing inside the quotes
- `da(` → Delete the parentheses and everything inside
- `vit` → Visually select inside an HTML tag

### Visual Mode

| Key | Action |
|---|---|
| `v` | Character-wise visual select |
| `V` | Line-wise visual select |
| `Ctrl-v` | Block (column) visual select |

Once selected:
- `d` to delete
- `c` to change
- `y` to yank
- `>` / `<` to indent/dedent
- `J` to join lines (custom: keeps cursor position)

### Other Useful Edits

| Key | Action |
|---|---|
| `x` | Delete character under cursor |
| `r{char}` | Replace character under cursor with {char} |
| `~` | Toggle case of character |
| `.` | Repeat last edit (very powerful!) |
| `<leader>p` | Paste over selection without losing clipboard (custom) |

---

## 4. Working with Files — Neo-tree

Neo-tree is the file explorer sidebar.

### Opening and Closing

| Key | Action |
|---|---|
| `<leader>e` | Toggle the file explorer sidebar |
| `<leader>E` | Toggle explorer (root dir) |

(`<leader>` is Space by default)

### Inside Neo-tree

Once the explorer is focused (cursor is in the sidebar):

| Key | Action |
|---|---|
| `Enter` or `o` | Open file / expand folder |
| `l` | Open file / expand folder |
| `h` | Collapse folder / go to parent |
| `a` | Create new file (type name, end with `/` for folder) |
| `d` | Delete file/folder |
| `r` | Rename file/folder |
| `c` | Copy file |
| `m` | Move file |
| `y` | Copy file path |
| `Y` | Copy relative path |
| `/` | Filter/search files |
| `H` | Toggle hidden files |
| `q` | Close Neo-tree |
| `?` | Show help with all keybindings |
| `P` | Preview file (stay in Neo-tree) |

### Typical Workflow

1. Press `Space e` to open the file explorer
2. Navigate with `j`/`k` to move up/down the tree
3. Press `l` or `Enter` to open a file — it opens in the editor and focus moves there
4. Press `Space e` again to toggle the explorer off
5. To create a new file: focus Neo-tree → press `a` → type the path (e.g. `components/Button.tsx`)

---

## 5. Buffers, Windows, and Tabs

### Buffers (Open Files)

A buffer is a file loaded in memory. You can have many buffers open.

| Key | Action |
|---|---|
| `<leader>,` | Browse open buffers (fuzzy picker) |
| `<leader>bb` | Switch to other buffer |
| `<leader>bd` | Close current buffer |
| `<leader>bo` | Close all other buffers |
| `[b` / `]b` | Previous / next buffer |
| `H` / `L` | Previous / next buffer (Shift-h / Shift-l) |

### Windows (Splits)

Split your view to see multiple files at once.

| Key | Action |
|---|---|
| `<leader>-` | Split window horizontally (top/bottom) |
| `<leader>\|` | Split window vertically (left/right) |
| `Ctrl-h/j/k/l` | Move between splits (also works with tmux panes) |
| `<leader>wd` | Close current window/split |
| `<leader>wm` | Maximize/toggle current window |

### Tabs

Tabs hold window layouts. Most people use buffers instead, but tabs are available:

| Key | Action |
|---|---|
| `<leader><tab>l` | Last tab |
| `<leader><tab>f` | First tab |
| `<leader><tab><tab>` | New tab |
| `<leader><tab>d` | Close tab |
| `<leader><tab>[` / `]` | Previous / next tab |

---

## 6. Search and Find

### Search in Current File

| Key | Action |
|---|---|
| `/` | Search forward (type pattern, press Enter) |
| `?` | Search backward |
| `n` | Next match (centered — custom) |
| `N` | Previous match (centered — custom) |
| `*` | Search for word under cursor (forward) |
| `#` | Search for word under cursor (backward) |
| `<leader>ur` | Toggle search highlighting |

### Find Files (Telescope/Picker)

| Key | Action |
|---|---|
| `<leader><space>` | Find files by name |
| `<leader>ff` | Find files |
| `<leader>fr` | Find recent files |
| `<leader>/` | Live grep (search text across all files) |
| `<leader>sg` | Grep (same as above) |
| `<leader>sw` | Search current word across files |
| `<leader>sb` | Search in current buffer |
| `<leader>ss` | Search symbols (LSP) |
| `<leader>sh` | Search help tags |
| `<leader>sk` | Search keymaps |

### Inside the Picker

| Key | Action |
|---|---|
| `Ctrl-j` / `Ctrl-k` | Move up/down in results |
| `Enter` | Open selected |
| `Ctrl-s` | Open in horizontal split |
| `Ctrl-v` | Open in vertical split |
| `Esc` | Close picker |

### Search and Replace

| Command | Action |
|---|---|
| `:%s/old/new/g` | Replace all in file |
| `:%s/old/new/gc` | Replace all with confirmation |
| `:s/old/new/g` | Replace on current line |
| `<leader>sr` | Search and replace (spectre UI) |

---

## 7. LSP — Code Intelligence

LSP (Language Server Protocol) gives you IDE features. The language extras auto-configure these.

### Navigation

| Key | Action |
|---|---|
| `gd` | Go to definition |
| `gr` | Go to references |
| `gI` | Go to implementation |
| `gy` | Go to type definition |
| `gD` | Go to declaration |
| `K` | Hover documentation (press again to enter the hover window) |
| `Ctrl-o` | Jump back (after any go-to) |
| `Ctrl-i` | Jump forward |

### Actions

| Key | Action |
|---|---|
| `<leader>ca` | Code action (quick fix, refactor) |
| `<leader>cr` | Rename symbol (across all files) |
| `<leader>cA` | Source action |

### Info

| Key | Action |
|---|---|
| `:LspInfo` | Show active LSP servers |
| `<leader>cl` | LSP info |

### Typical LSP Workflow

1. Hover over a function → press `K` to see docs
2. Want to see where it's defined? → press `gd`
3. Want to go back? → press `Ctrl-o`
4. Want to see all usages? → press `gr`
5. Want to rename? → press `<leader>cr`, type new name, Enter
6. See a squiggly line? → press `<leader>cd` to see the diagnostic

---

## 8. Formatting and Saving

### Format on Save

Formatting happens automatically when you save (`:w`). The formatter used depends on the filetype:

| Filetype | Formatter | Notes |
|---|---|---|
| TS / JS / TSX / JSX | Biome or prettier | Biome if `biome.json(c)` exists in project, otherwise prettier |
| Go | goimports + gofumpt | Auto-organizes imports and formats |
| SQL | sql-formatter | PostgreSQL dialect |
| Markdown | prettier | Standard markdown formatting |

### Manual Format

| Key | Action |
|---|---|
| `<leader>cf` | Format current file |
| `:ConformInfo` | See which formatter is active for current file |

### Toggle Format on Save

| Key | Action |
|---|---|
| `<leader>uf` | Toggle auto-format on save |

---

## 9. Git with Lazygit

LazyVim integrates with lazygit for a full Git UI.

| Key | Action |
|---|---|
| `<leader>gg` | Open Lazygit (full Git UI) |
| `<leader>gf` | Lazygit file history |
| `<leader>gl` | Lazygit log |
| `<leader>gb` | Git blame line |
| `<leader>gB` | Git browse (open in browser) |

### Inside Lazygit

| Key | Action |
|---|---|
| `j` / `k` | Move up/down |
| `h` / `l` | Switch panels (files, branches, commits, stash) |
| `Space` | Stage/unstage file |
| `a` | Stage all |
| `c` | Commit |
| `P` | Push |
| `p` | Pull |
| `Enter` | View file diff |
| `q` | Quit lazygit |
| `?` | Help |

### Inline Git Signs (gitsigns)

In the editor, you'll see signs in the gutter for changed/added/deleted lines:

| Key | Action |
|---|---|
| `]h` / `[h` | Next / previous hunk (changed block) |
| `<leader>ghs` | Stage hunk |
| `<leader>ghr` | Reset hunk |
| `<leader>ghp` | Preview hunk |

---

## 10. Surround (mini.surround)

Quickly add, delete, or change surrounding characters.

### Add Surrounding

`gsa{motion}{char}`

| Example | Result |
|---|---|
| `gsaiw"` | Surround word with `"` → `"word"` |
| `gsa2w(` | Surround 2 words with `()` |
| `gsait<div>` | Surround inner tag content with `<div>` |

### Delete Surrounding

`gsd{char}`

| Example | Result |
|---|---|
| `gsd"` | `"hello"` → `hello` |
| `gsd(` | `(hello)` → `hello` |

### Replace Surrounding

`gsr{old}{new}`

| Example | Result |
|---|---|
| `gsr"'` | `"hello"` → `'hello'` |
| `gsr({` | `(hello)` → `{hello}` |

### Find Surrounding

| Key | Action |
|---|---|
| `gsf{char}` | Find next surrounding |
| `gsF{char}` | Find previous surrounding |
| `gsh{char}` | Highlight surrounding |

---

## 11. Diagnostics and Trouble

### Quick Diagnostics

| Key | Action |
|---|---|
| `<leader>cd` | Show diagnostic message for current line |
| `]d` / `[d` | Next / previous diagnostic |
| `]e` / `[e` | Next / previous error |
| `]w` / `[w` | Next / previous warning |

### Trouble (Diagnostics Panel)

| Key | Action |
|---|---|
| `<leader>xx` | Toggle all diagnostics |
| `<leader>xX` | Buffer diagnostics |
| `<leader>xL` | Location list |
| `<leader>xQ` | Quickfix list |

---

## 12. Terminal Inside Neovim

| Key | Action |
|---|---|
| `<leader>ft` | Float terminal |
| `<leader>fT` | Float terminal (root dir) |
| `Ctrl-/` | Toggle terminal |

Inside the terminal:
- You're in **Terminal mode** — type normally
- Press `Esc Esc` (double Esc) to exit to Normal mode in the terminal buffer
- Press `Ctrl-/` to hide the terminal (it stays running)

---

## 13. tmux — The Basics

tmux is a terminal multiplexer — it lets you create multiple terminal sessions, split panes, and detach/reattach sessions.

### Key Concept: Prefix Key

All tmux commands start with the **prefix key**: `Ctrl-b` (hold Ctrl, press b, release, then press the command key).

### Sessions

A session is a workspace. You can have multiple sessions and switch between them.

```bash
tmux                          # Start new session
tmux new -s project-name      # Start named session
tmux ls                       # List sessions
tmux attach -t project-name   # Reattach to session
tmux kill-session -t name     # Kill a session
```

| Key | Action |
|---|---|
| `Prefix d` | Detach from session (it keeps running!) |
| `Prefix s` | List and switch sessions |
| `Prefix $` | Rename current session |

**Detach is the killer feature**: You can detach from a session, close your terminal, come back later, and `tmux attach` to pick up exactly where you left off.

### Windows (like browser tabs)

Inside a session, you can have multiple windows.

| Key | Action |
|---|---|
| `Prefix c` | Create new window |
| `Prefix ,` | Rename current window |
| `Prefix n` | Next window |
| `Prefix p` | Previous window |
| `Prefix 0-9` | Switch to window by number |
| `Prefix &` | Close current window |
| `Prefix w` | List all windows (navigate and pick) |

### Panes (splits within a window)

| Key | Action |
|---|---|
| `Prefix %` | Split vertically (left/right) |
| `Prefix "` | Split horizontally (top/bottom) |
| `Prefix x` | Close current pane |
| `Prefix z` | Zoom/toggle current pane to full screen |
| `Prefix Space` | Cycle through pane layouts |
| `Prefix {` / `}` | Swap pane left/right |
| `Prefix q` | Show pane numbers (press number to jump) |

### Resizing Panes

| Key | Action |
|---|---|
| `Prefix Ctrl-Arrow` | Resize pane in that direction |
| `Prefix Alt-Arrow` | Resize pane (bigger steps) |

### Copy Mode (scrolling and selecting text)

| Key | Action |
|---|---|
| `Prefix [` | Enter copy mode (scroll with j/k or arrows) |
| `q` | Exit copy mode |
| `/` | Search in copy mode |
| `Space` | Start selection (in copy mode) |
| `Enter` | Copy selection and exit (in copy mode) |

---

## 14. tmux + Neovim Together

### Seamless Navigation

With vim-tmux-navigator configured, `Ctrl-h/j/k/l` works across both Neovim splits and tmux panes:

```
┌──────────────────────────────────────────────┐
│ tmux pane          │ tmux pane               │
│ (Neovim)           │ (terminal)              │
│                    │                         │
│  ┌──────┬───────┐  │  $ npm run dev          │
│  │ file │ file  │  │  Server running on      │
│  │  .ts │  .go  │  │  localhost:3000          │
│  │      │       │  │                         │
│  └──────┴───────┘  │                         │
│     Ctrl-l ──────────→                       │
│     ←──────────── Ctrl-h                     │
└──────────────────────────────────────────────┘
```

- `Ctrl-l` from Neovim's rightmost split → moves to tmux pane on the right
- `Ctrl-h` from the terminal pane → moves back into Neovim
- It just works — no thinking about "am I in tmux or Neovim?"

### Recommended tmux Layout for Development

```bash
# Session: myproject
# Window 1: "editor" — Neovim (full width)
# Window 2: "terminal" — split into server + test runner
# Window 3: "git" — for git operations if not using Lazygit
```

Quick setup:

```bash
tmux new-session -s myproject -n editor
# Opens in window "editor" — launch nvim here

# Create a second window for servers/commands
# Prefix c → names it, then split as needed
```

### Tips

- **Use tmux sessions per project**: `tmux new -s frontend`, `tmux new -s backend`
- **Detach and switch**: `Prefix s` shows all sessions — jump between projects instantly
- **Zoom a pane**: `Prefix z` toggles a pane to full screen — great for focusing on Neovim then zooming back out
- **Keep servers running**: Run `npm run dev` in a tmux pane, detach, close terminal. It keeps running. Come back with `tmux attach`.

---

## 15. Daily Workflow Example

### Starting Work

```bash
# Start or reattach to your project session
tmux new -s myproject || tmux attach -t myproject

# Open Neovim in the project directory
cd ~/dev/myproject
nvim
```

### Finding and Opening Files

1. `Space Space` → fuzzy find a file by name → Enter to open
2. `Space /` → search for text across all files → Enter to jump to match
3. `Space e` → open file explorer → navigate → Enter to open
4. `Space fr` → find recently opened files

### Editing Code

1. Navigate with `w`, `b`, `f{char}`, or flash (`s`)
2. `ciw` → change the word under cursor
3. `di"` → delete inside quotes
4. `.` → repeat the last edit at another location
5. `<leader>cr` → rename a symbol everywhere

### Checking Your Work

1. `]d` → jump to next diagnostic (error/warning)
2. `<leader>cd` → read the error message
3. `<leader>ca` → apply a code action / quick fix
4. `K` → hover over something to see docs
5. `gd` → jump to definition, `Ctrl-o` to jump back

### Committing

1. `Space gg` → open Lazygit
2. Use `j`/`k` to browse changed files
3. `Space` to stage individual files (or `a` to stage all)
4. `c` → type commit message → `Esc` then `:wq`
5. `P` to push
6. `q` to close Lazygit

### Switching Context

- `Space ,` → switch between open buffers
- `H` / `L` → quickly flip between buffers
- `Prefix n` / `Prefix p` → switch tmux windows
- `Prefix s` → switch tmux sessions (different projects)

### End of Day

```bash
# Just detach — everything stays running
# Prefix d

# Or close Neovim (:qa) and detach the tmux session
```

---

## 16. Cheat Sheet

### Most Used Keys (80% of daily usage)

```
NAVIGATION                          EDITING
──────────                          ───────
h j k l     Move cursor             i / a       Insert before/after cursor
w / b       Word forward/back       o / O       New line below/above
gg / G      Top / bottom of file    dd          Delete line
Ctrl-d/u    Scroll half page        cc          Change line
gd          Go to definition        ciw         Change inner word
gr          Go to references        di" / da"   Delete in/around quotes
Ctrl-o      Jump back               yy          Yank (copy) line
s           Flash jump              p           Paste
/           Search                  u / Ctrl-r  Undo / Redo
n / N       Next / prev match       .           Repeat last edit
*           Search word at cursor   >>  / <<    Indent / dedent

LEADER (Space) COMMANDS             TMUX (Prefix = Ctrl-b)
───────────────────────             ──────────────────────
Space Space   Find files            Prefix c      New window
Space /       Live grep             Prefix %      Split vertical
Space ,       Switch buffers        Prefix "      Split horizontal
Space e       File explorer         Prefix z      Zoom pane
Space gg      Lazygit               Prefix d      Detach session
Space ca      Code action           Prefix s      Switch session
Space cr      Rename symbol         Prefix n/p    Next/prev window
Space cf      Format file           Prefix x      Close pane
Space cd      Line diagnostic       Prefix w      List windows
Space bd      Close buffer
Space -       Split horizontal      NAVIGATE (tmux + vim)
Space |       Split vertical        ────────────────────
Space uf      Toggle format-on-save Ctrl-h/j/k/l  Move between all panes

SURROUND (gs prefix)
────────────────────
gsa{motion}{char}    Add surrounding    e.g. gsaiw" → "word"
gsd{char}            Delete surrounding e.g. gsd"   → word
gsr{old}{new}        Replace surrounding e.g. gsr"' → 'word'
```
