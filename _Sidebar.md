<h1 align="center">𝚅𝚒𝚖 𝘤𝘰𝘮𝘮𝘢𝘯𝘥𝘴</h1>

* `:`＝enter Command-line (Ex) mode
* `/`＝search forward for pattern
* `?`＝search backward for pattern
* `#`＝search backward for word under cursor
* `*`＝search forward for word under cursor
* `0`＝move to first character of the line
* `^`＝move to first non-blank of the line
* `$`＝move to end of line
* `%`＝go to matching bracket/paren
* `(`＝move to beginning of sentence
* `)`＝move to next sentence
* `{`＝move to previous paragraph
* `}`＝move to next paragraph
* `,`＝repeat last `f`, `F`, `t`, or `T` in opposite direction
* `;`＝repeat last `f`, `F`, `t`, or `T`
* `<<`＝shift line left
* `<`＝shift {motion} left
* `=`＝filter/format {motion}
* `==`＝filter/format current line
* `>>`＝shift line right
* `A`＝append at end of line and enter Insert mode
* `a`＝append after cursor and enter Insert mode
* `B`＝move back to beginning of previous WORD
* `b`＝move back to beginning of previous word
* `C`＝change from cursor to end of line
* `c`＝change {motion} then enter Insert mode
* `cc`＝change (replace) entire line
* `ci"`＝change inside double quotes
* `ci'`＝change inside single quotes
* `ci(`＝change inside ()
* `ci[`＝change inside []
* `ci{`＝change inside {}
* `ci<`＝change inside <>
* `ciw`＝change inside word
* `caw`＝change around word
* `cl`＝change one character (alias for `s`)
* `D`＝delete from cursor to end of line
* `d`＝delete {motion}
* `dd`＝delete current line
* `de`＝delete to end of word (not including trailing space)
* `dw`＝delete to start of next word (including space)
* `dG`＝delete to end of file
* `dgg`＝delete to start of file
* `E`＝move to end of WORD
* `e`＝move to end of word
* `F{char}`＝move left to {char} on current line
* `f{char}`＝move right to {char} on current line
* `G`＝go to last line
* `g_`＝go to last non-blank character of line
* `g~`＝swap case over {motion}
* `g~~`＝swap case of current line
* `gU`＝make {motion} uppercase
* `gUU`＝make current line uppercase
* `gu`＝make {motion} lowercase
* `guu`＝make current line lowercase
* `gJ`＝join line below without inserting space
* `gg`＝go to first line
* `gi`＝enter Insert mode at last insertion point
* `gI`＝insert text in column 1
* `gq`＝format text {motion}
* `gqq`＝format current line
* `gt`＝go to next tab page
* `gT`＝go to previous tab page
* `ge`＝move back to end of previous word
* `gE`＝move back to end of previous WORD
* `H`＝move cursor to top of screen
* `h`＝move left
* `I`＝insert at beginning of line (first non-blank)
* `i`＝insert before cursor
* `J`＝join with next line (adding one space)
* `j`＝move down
* `K`＝lookup keyword under cursor with `:help` (by default)
* `k`＝move up
* `L`＝move cursor to bottom of screen
* `l`＝move right
* `M`＝move cursor to middle of screen
* `n`＝repeat last search forward
* `N`＝repeat last search backward
* `O`＝open new line above and enter Insert mode
* `o`＝open new line below and enter Insert mode
* `P`＝put (paste) before cursor / above line
* `p`＝put (paste) after cursor / below line
* `q{reg}`＝start recording macro into register {reg}
* `q`＝stop recording macro
* `R`＝replace mode (overwrite characters)
* `r{char}`＝replace character under cursor with {char}
* `S`＝substitute entire line (delete line, enter Insert)
* `s`＝substitute character (delete char, enter Insert)
* `T{char}`＝move left till before {char} on line
* `t{char}`＝move right till before {char} on line
* `U`＝undo all latest changes on one line
* `u`＝undo
* `V`＝Visual Line mode
* `v`＝Visual mode
* `W`＝move forward to next WORD
* `w`＝move forward to next word
* `X`＝delete character to left (backspace in Normal)
* `x`＝delete character under cursor
* `Y`＝yank to end of line
* `y`＝yank {motion}
* `yy`＝yank (copy) line
* `ZQ`＝quit without writing
* `ZZ`＝write current file and quit
* `[` `(` `{` text-object prefixes are used with `i`/`a` (see specific entries)
* `[c`＝previous change (in diff mode)
* `]c`＝next change (in diff mode)
* `[p`＝put before with indent adjustment
* `]p`＝put after with indent adjustment
* `[s`＝previous spelling error
* `]s`＝next spelling error
* `{`＝previous paragraph
* `}`＝next paragraph
* `~`＝swap case of character under cursor

### 𝚅𝚒𝚜𝚞𝚊𝚕‑mode specifics
* `o`＝move to other end of highlighted area
* `gv`＝reselect last visual selection
* `>`＝shift selection right
* `<`＝shift selection left
* `y`＝yank selection
* `d`＝delete selection
* `c`＝change selection (enter Insert)

### 𝙸𝚗𝚜𝚎𝚛𝚝‑mode 𝘤𝘰𝘮𝘮𝘢𝘯𝘥𝘴
* `<Esc>`＝return to Normal mode
* `<C-[>`＝return to Normal mode
* `<C-o>`＝execute one Normal-mode command, then return to Insert
* `<C-r>{reg}`＝insert contents of register {reg}
* `<C-w>`＝delete word before cursor
* `<C-u>`＝delete to start of line
* `<C-h>`＝backspace
* `<C-t>`＝increase indent
* `<C-d>`＝decrease indent
* `<C-n>`＝keyword completion (next)
* `<C-p>`＝keyword completion (previous)
* `<C-x><C-l>`＝whole-line completion
* `<C-x><C-f>`＝file name completion
* `<C-x><C-o>`＝omni completion
* `<C-x><C-n>`＝next keyword completion
* `<C-x><C-p>`＝previous keyword completion
* `<C-x><C-k>`＝dictionary completion
* `<C-x><C-t>`＝thesaurus completion
* `<C-v>{ddd}`＝insert character by decimal/hex/octal code
* `<C-a>`＝insert previously inserted text
* `<C-y>`＝insert character from below the cursor
* `<C-e>`＝insert character from above the cursor

### 𝙲𝚘𝚖𝚖𝚊𝚗𝚍‑line (Ex) 𝘤𝘰𝘮𝘮𝘢𝘯𝘥𝘴
* `:w`＝write file
* `:wa`＝write all changed files
* `:q`＝quit
* `:q!`＝quit without saving
* `:wq`＝write and quit
* `:x`＝write if changed and quit
* `:wqa`＝write all and quit
* `:qa`＝quit all windows
* `:edit {file}`＝edit {file}
* `:e!`＝reload file, discard changes
* `:read {file}`＝read {file} into current buffer below cursor
* `:write {file}`＝write current buffer to {file}
* `:saveas {file}`＝save to {file} and edit it
* `:badd {file}`＝add file to buffer list
* `:bnext` / `:bn`＝next buffer
* `:bprev` / `:bp`＝previous buffer
* `:bfirst` / `:bf`＝first buffer
* `:blast` / `:bl`＝last buffer
* `:buffer {N}` / `:b {N}`＝go to buffer {N}
* `:ls` / `:buffers`＝list buffers
* `:bd`＝delete buffer
* `:help {topic}`＝open help for {topic}
* `:helpgrep {pat}`＝search help for pattern
* `:set {opt}`＝set option
* `:set {opt}?`＝show value of option
* `:set all`＝show all options
* `:map` / `:nmap` / `:vmap` / `:imap`＝list mappings
* `:nnoremap` / `:vnoremap` / `:inoremap`＝create non-recursive mappings
* `:unmap`＝remove mapping
* `:abbreviate` / `:iabbrev`＝abbreviations
* `:substitute` / `:s`＝substitute in line or range
* `:%s/{pat}/{repl}/g`＝global substitution in file
* `:global /{pat}/ {cmd}`＝run {cmd} on lines matching {pat}
* `:vglobal /{pat}/ {cmd}`＝run {cmd} on lines NOT matching {pat}
* `:sort`＝sort selected lines/range
* `:join`＝join lines in range
* `:yank`＝yank lines in range to register
* `:delete`＝delete lines in range
* `:move {addr}`＝move lines to address
* `:copy {addr}`＝copy lines to address
* `:t {addr}`＝copy (alias for `:copy`)
* `:m {addr}`＝move (alias for `:move`)
* `:normal {cmds}`＝execute Normal-mode {cmds}
* `:noh` / `:nohlsearch`＝clear search highlighting
* `:argdo {cmd}`＝run {cmd} on all args
* `:bufdo {cmd}`＝run {cmd} on all buffers
* `:windo {cmd}`＝run {cmd} in all windows
* `:tabdo {cmd}`＝run {cmd} in all tab pages
* `:make`＝build using `makeprg`; populate quickfix
* `:copen` / `:cclose`＝open/close quickfix window
* `:cnext` / `:cprev`＝next/previous quickfix entry
* `:lopen` / `:lclose`＝open/close location list
* `:lnext` / `:lprev`＝next/previous location entry
* `:lcd {path}`＝set local current directory
* `:cd {path}`＝change current directory
* `:pwd`＝print working directory
* `:registers`＝list registers
* `:marks`＝list marks
* `:jumps`＝list jump list
* `:changes`＝list change list
* `:undo` / `:redo`＝undo/redo via Ex
* `:earlier {N}s` / `:later {N}s`＝time-travel undo states
* `:terminal` (Neovim/Vim8)＝open terminal buffer
* `:diffthis`＝start diff for current window
* `:diffoff`＝stop diff for current window
* `:diffupdate`＝recompute diffs

### Search＆Replace (𝙽𝚘𝚛𝚖𝚊𝚕‑mode helpers)
* `n`＝repeat last search forward
* `N`＝repeat last search backward
* `*`＝search forward for word under cursor
* `#`＝search backward for word under cursor
* `g*`＝search forward for word under cursor (as substring)
* `g#`＝search backward for word under cursor (as substring)
* `:s/pat/repl/`＝substitute first match in current line
* `:s/pat/repl/g`＝substitute all in current line
* `:%s/pat/repl/g`＝substitute all in file
* `:%s/pat/repl/gc`＝substitute all with confirm

### Windows, splits, tabs
* `<C-w>s`＝split window horizontally
* `<C-w>v`＝split window vertically
* `<C-w>q`＝quit current window
* `<C-w>c`＝close current window
* `<C-w>o`＝make current window the only one
* `<C-w>w`＝go to next window
* `<C-w>W`＝go to previous window
* `<C-w>h` / `<C-w>j` / `<C-w>k` / `<C-w>l`＝move to window left/down/up/right
* `<C-w>=`＝equalize window sizes
* `<C-w>_`＝maximize window height
* `<C-w>|`＝maximize window width
* `<C-w>x`＝exchange window with next
* `<C-w>r`＝rotate windows down/right
* `<C-w>R`＝rotate windows up/left
* `:tabnew`＝open new tab page
* `:tabclose`＝close current tab page
* `:tabonly`＝close all other tab pages
* `gt`＝go to next tab
* `gT`＝go to previous tab

### Scrolling＆screen‑positioning
* `<C-f>`＝scroll one screen forward
* `<C-b>`＝scroll one screen backward
* `<C-d>`＝scroll half screen down
* `<C-u>`＝scroll half screen up
* `<C-e>`＝scroll window down one line (cursor stays)
* `<C-y>`＝scroll window up one line (cursor stays)
* `zz`＝center cursor line
* `zt`＝cursor line at top
* `zb`＝cursor line at bottom
* `H`＝top of screen
* `M`＝middle of screen
* `L`＝bottom of screen

## Registers＆paste‑variants
* `"{reg}{op}`＝use register {reg} for operator/put (e.g. `"ap`, `"byw`)
* `"+`＝system clipboard register
* `"*`＝selection clipboard (X11/GUI)
* `"_`＝black-hole register (discard)
* `"0`＝yank register (last yank)
* `"1`..`"9`＝numbered delete/yank registers
* `:%y`＝yank entire file
* `p` / `P`＝put after/before
* `]p` / `[p`＝put with indent adjustment

### Marks＆Jumps
* `m{a-zA-Z}`＝set mark {a-z} (file-local) or {A-Z} (global)
* ``` `{mark}` ``＝jump to exact cursor position of mark
* `' {mark}`＝jump to start of line of mark
* ```` ````＝jump back to previous location
* `'.`＝jump to last change line
* `'^`＝jump to last inserted text position
* `'[` / `']`＝start/end of last changed/yanked/put text
* `:marks`＝list marks
* `:ju` / `:jumps`＝list jump list
* `:changes`＝list change list
* `<C-o>`＝older cursor position (back)
* `<C-i>`＝newer cursor position (forward)

### Folds
* `zf{motion}`＝create fold over {motion}
* `zd`＝delete fold under cursor
* `zD`＝delete fold recursively
* `zE`＝eliminate all folds
* `zo`＝open fold
* `zO`＝open all folds under cursor
* `zc`＝close fold
* `zC`＝close all folds under cursor
* `za`＝toggle fold
* `zA`＝toggle all folds under cursor
* `zr`＝reduce folding (open one level)
* `zm`＝more folding (close one level)
* `zR`＝open all folds
* `zM`＝close all folds

### Spelling
* `]s`＝next misspelled word
* `[s`＝previous misspelled word
* `zg`＝add word to good word list
* `zw`＝mark word as wrong
* `zug`＝undo `zg`
* `z=`＝suggest spellings

### 𝙳𝚒𝚏𝚏‑mode
* `:diffthis`＝put window in diff mode
* `:diffoff`＝turn off diff for window
* `:diffupdate`＝recompute diffs
* `[c` / `]c`＝previous/next change
* `do`＝obtain (take) change from other
* `dp`＝put (send) change to other

### Tags
* `<C-]>`＝jump to tag under cursor
* `<C-t>`＝jump back from tag
* `:tag {name}`＝jump to tag {name}
* `:tselect {name}`＝select from matching tags
* `:tnext` / `:tprev`＝next/previous tag match
* `:tfirst` / `:tlast`＝first/last tag match

### Misc
* `:help`＝open help
* `:version`＝show version information
* `ga`＝show ASCII value of character under cursor
* `:echo {expr}`＝echo expression (Vimscript)
* `:scriptnames`＝list sourced scripts
* `:verbose {cmd}`＝show where option/mapping is set