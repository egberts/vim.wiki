A placeholder where I keep my ultimate all-platform/all-terminal `.vimrc` here for ease of access.

```vim
" User's color settings (color default is default/light)
let s:my_colors_name="lunapeche"
let s:my_background="dark"

" let s:my_colors_name_tui='lunaperche'
" let s:my_background_tui='dark'
let s:my_colors_name_tui_vim='desert256'
let s:my_background_tui_vim='light'  " desert256 will revert this to 'dark'
let s:my_colors_name_tui_neovim='navajo-night'
let s:my_background_tui_neovim='dark'

let s:my_colors_name_gui='default'
let s:my_background_gui='light'
"let s:my_colors_name_gui_vim='default'
"let s:my_background_gui_vim='light'
let s:my_colors_name_gui_neovim='mickeysoft'
let s:my_background_gui_neovim='light'

"
set nocompatible              " be iMproved, required; Use Vim defaults instead of 100% vi compatibility
set re=0                      " hugh boost in .vim/syntax/nftables.vim performance
filetype off                  " required
filetype indent plugin on

" Enable Omnicomplete features
set omnifunc=syntaxcomplete#Complete

if has('nvim')
    " NeoVim Vim specific commands
else
    " Standard Vim specific commands
endif

" set the runtime path to include Vundle and initialize
set rtp+=~/.vim/bundle/Vundle.vim
call vundle#begin()
" alternatively, pass a path where Vundle should install plugins
"call vundle#begin('~/some/path/here')

" let Vundle manage Vundle, required
Plugin 'VundleVim/Vundle.vim'

" The following are examples of different formats supported.
" Keep Plugin commands between vundle#begin/end.
" plugin on GitHub repo
Plugin 'tpope/vim-fugitive'
" plugin from http://vim-scripts.org/vim/scripts.html
" Plugin 'L9'
" Git plugin not hosted on GitHub
"   Plugin 'git://git.wincent.com/command-t.git'
" git repos on your local machine (i.e. when working on your own plugin)
"   Plugin 'file:///home/gmarik/path/to/plugin'
" The sparkup vim script is in a subdirectory of this repo called vim.
" Pass the path to set the runtimepath properly.
"   Plugin 'rstacruz/sparkup', {'rtp': 'vim/'}
" Install L9 and avoid a Naming conflict if you've already installed a
" different version somewhere else.
" Plugin 'ascenator/L9', {'name': 'newL9'}

" All of your Plugins must be added before the following line
call vundle#end()            " required
filetype plugin indent on    " required
" To ignore plugin indent changes, instead use:
"filetype plugin on
"
" Brief help
" :PluginList       - lists configured plugins
" :PluginInstall    - installs plugins; append `!` to update or just :PluginUpdate
" :PluginSearch foo - searches for foo; append `!` to refresh local cache
" :PluginClean      - confirms removal of unused plugins; append `!` to auto-approve removal
"
" see :h vundle for more details or wiki for FAQ
" Put your non-Plugin stuff after this line
"

" ########## determine terminal encoding ##########
" windows default encoding is not supported
if ! has('win16') && ! has('win32') && ! has('win64')
  set encoding=utf-8    " editor encoding
  if has("multi_byte") && &term != 'builtin_gui'
    set termencoding=utf-8  " terminal encoding

    " unfortunately the normal xterm supports only latin1
    if $TERM == "xterm" 
          \ || $TERM == "xterm-color" 
          \ || $TERM == "screen" 
          \ || $TERM == "linux"
          \ || $TERM_PROGRAM == "GLterm"
      let propv = system("xprop -id $WINDOWID "
            \ "-f WM_LOCALE_NAME 8s ' $0' -notype WM_LOCALE_NAME")
      if propv !~ "WM_LOCALE_NAME .*UTF.*8"
        set termencoding=latin1  " terminal encoding
      endif
    endif
    " for the possibility of using a terminal to input and read chinese
    " characters
    if $LANG == "zh_CN.GB2312"
      set termencoding=euc-cn  " terminal encoding
    endif
  endif
endif

" If you using neovim and python isn't loading, copy your python setup 
" from your vimrc here:
"
" let g:python3_host_prog = '/path/to/python3/with/neovim/module'
"
" But remember that neovim is not officially supported, so please 
" reproduce in Vim.

" Enable debugging
let g:ycm_keep_logfiles = 1
let g:ycm_log_level = 'debug'

" If the base settings don't repro, paste your existing config for YCM only,
" here:
" let g:ycm_....

" Load YCM (only)
let &rtp .= ',' . expand( '<sfile>:p:h' )
filetype plugin indent on
"syntax on

let g:ycm_enable_semantic_highlighting=1
let g:ycm_enable_inlay_hints=1


" Hilinks.vim F10 key remapped
" This F10 key is MOST USEFUL in troubleshooting Vim syntax highlight logics
map <F10> :echo "hi<" . synIDattr(synID(line("."),col("."),1),"name") . '> trans<'
\ . synIDattr(synID(line("."),col("."),0),"name") . "> lo<"
\ . synIDattr(synIDtrans(synID(line("."),col("."),1)),"name") . ">"<CR>

" Toggle reload of syntax files
" Didn't have desired effect on reloading syntax files; noremap <F12> <Esc>:source $MYVIMRC<CR>
" This F12 key is MOST USEFUL in reloading new/updated Vim syntax highlight file
noremap <F12> <Esc>:source $MYVIMRC<CR>
inoremap <F12> <C-o>:source $MYVIMRC<CR>

" Start of masterful multi-colorscheme support across 
" 2/8/16/88/256/16M-color TUI/GUI
if ! exists('s:my_colors_name')
  if has('nvim')
    if has('nvim-0.10')
      let s:my_colors_name='vim'
    endif
  else
    let s:my_colors_name='default'
    let current_scheme = get(g:, 'colors_name', 'default')
  endif
endif

if ! exists('s:my_background') | let s:my_background='light' | endif
if ! exists('s:my_colors_name_tui') | let s:my_colors_name_tui=s:my_colors_name | endif
if ! exists('s:my_background_tui') | let s:my_background_tui=s:my_background | endif
if ! exists('s:my_colors_name_gui') | let s:my_colors_name_gui=s:my_colors_name | endif
if ! exists('s:my_background_gui') | let s:my_background_gui=s:my_background | endif
if ! exists('s:my_colors_name_tui_vim') | let s:my_colors_name_tui_vim=s:my_colors_name_tui | endif
if ! exists('s:my_background_tui_vim') | let s:my_background_tui_vim=s:my_background_tui | endif
if ! exists('s:my_colors_name_gui_vim') | let s:my_colors_name_gui_vim=s:my_colors_name_gui | endif
if ! exists('s:my_background_gui_vim') | let s:my_background_gui_vim=s:my_background_gui | endif
if ! exists('s:my_colors_name_tui_neovim') | let s:my_colors_name_tui_neovim=s:my_colors_name_tui | endif
if ! exists('s:my_background_tui_neovim') | let s:my_background_tui_neovim=s:my_background_tui | endif
if ! exists('s:my_colors_name_gui_neovim') | let s:my_colors_name_gui_neovim=s:my_colors_name_gui | endif
if ! exists('s:my_background_gui_neovim') | let s:my_background_gui_neovim=s:my_background_gui | endif

if exists('nft_debug') && nft_debug > 0
  echom printf("colorscheme: %s; TUI:%s %s %s; GUI:%s %s %s", 
      \ s:my_colors_name, 
      \ s:my_colors_name_tui, 
      \ s:my_colors_name_tui_vim, s:my_colors_name_tui_neovim, 
      \ s:my_colors_name_gui, 
      \ s:my_colors_name_gui_vim, s:my_colors_name_gui_neovim)
  echom printf("background: %s; TUI:%s %s %s; GUI:%s %s %s", 
      \ s:my_background, 
      \ s:my_background_tui, 
      \ s:my_background_tui_vim, s:my_background_tui_neovim, 
      \ s:my_background_gui, 
      \ s:my_background_gui_vim, s:my_background_gui_neovim)
endif


let g:hilinks_fmtwidth=23

" Got transparent background support?  
" (always do impact_transbg=1 BEFORE colorscheme)
let g:impact_transbg=1

" any customization of colors goes here and always before your `colorscheme`
" statement
"    let v:colornames['khaki'] = '#bdb76b'


" VIM colors script file has the primary responsibility for 
" the `&background` assignment, and not the `vimrc` file(s), 
" and not the Vim syntax (`~/.vim/syntax/*`)
"
"##############################################
"# In .vimrc, Order of settings for any-bit Colors
"#   0. &t_XXXX settings
"#   1. $TERM, only if !len($TERM) or empty($TERM)
"#   2. background=dark  (most colorschemes do this)
"#   3. `let g:impact_transbg=1` (only for `colorscheme impact3`)
"#   4. colorscheme (or 'colo')
"#   5. set t_Co=256 (if no $TERM is found or 'dumb')
"##############################################
"
" KiTTY-Python recommends the following:
" (from https://sw.kovidgoyal.net/kitty/faq/)
" Mouse support
set mouse=a
if ! has('nvim')
    " NeoVim Vim specific commands
    set ttymouse=sgr
    set balloonevalterm
endif
" Styled and colored underline support
let &t_AU = "\e[58:5:%dm"
let &t_8u = "\e[58:2:%lu:%lu:%lum"
" t_Us = underdouble
let &t_Us = "\e[4:2m"
" t_Cs = undercurl
let &t_Cs = "\e[4:3m"
" t_ds = underdotted
let &t_ds = "\e[4:4m"
" t_Ds = underdashed
let &t_Ds = "\e[4:5m"
" t_Ce = reset undercurl, underdotted, underdashed, underdouble
let &t_Ce = "\e[4:0m"
" Strikethrough
let &t_Ts = "\e[9m"
let &t_Te = "\e[29m"
" Truecolor support
let &t_8f = "\e[38;2;%lu;%lu;%lum"
let &t_8b = "\e[48;2;%lu;%lu;%lum"
let &t_RF = "\e]10;?\e\\"
let &t_RB = "\e]11;?\e\\"
" Bracketed paste
let &t_BE = "\e[?2004h"
let &t_BD = "\e[?2004l"
let &t_PS = "\e[200~"
let &t_PE = "\e[201~"
" Cursor control
let &t_RC = "\e[?12$p"
let &t_SH = "\e[%d q"
let &t_RS = "\eP$q q\e\\"
let &t_SI = "\e[5 q"
let &t_SR = "\e[3 q"
let &t_EI = "\e[1 q"
let &t_VS = "\e[?12l"
" Focus tracking
let &t_fe = "\e[?1004h"
let &t_fd = "\e[?1004l"
execute "set <FocusGained>=\<Esc>[I"
execute "set <FocusLost>=\<Esc>[O"
" Window title
let &t_ST = "\e[22;2t"
let &t_RT = "\e[23;2t"
" KiTTY-Python recommends the above^^^

" vim hardcodes background color erase even if the terminfo file does
" not contain bce. This causes incorrect background rendering when
" using a color theme with a background color in terminals such as
" kitty, xterm, konsole, gnome-terminal, xfce4-terminal, iterm2, 
" roxterm – on both Linux and OS X, also with gvim and macvim that 
" do not support background color erase.
" disable Background Color Erase (BCE) so that color schemes
" render properly when inside 256-color GNU screen.
if &term =~ '256color' | let &t_ut='' | endif

" These settings must be placed before setting the colorscheme. It is also important that the value of the vim term variable is not changed after these settings.
"
" Old TrueColor/256-color support for older terminal emulator/emulated-apps
if has('termguicolors')
  " Vim has compiled-in GUI color support
  " echom "Has termguicolors"
  if $TERM == "xterm-color" 
        \ || $TERM == "xterm-16color" 
        \ || $TERM == "xterm-88color"
    " echom printf("termguicolors : '%s'", &termguicolors)
    set termguicolors
  elseif $TERM == "xterm-256color" || $TERM == "xterm+256color"
    " TERM=xterm+256color is for macos/MacOS/OSX
    " echom "\$TERM has xterm-256color"
    " Deal with bad combo of xterm-256color AND COLORTERM=truecolor
    if $COLORTERM == "truecolor" || $COLORTERM == "24bit"
      " `=24bit` was originally used by KiTTY/iTerm2, no longer.
      " echom "\$COLORTERM has truecolor"
      if ! &termguicolors
        " echom printf("termguicolors : '%s'", &termguicolors)
        " if it has the `termguicolors` option, then 
        "
        " Activate GUI attributes `guifg` and `guibg`
        " Requires a ISO-8613-3 compatible terminal.
        set termguicolors
      endif
    endif
  elseif $TERM == "xterm-truecolor" 
    " Rare TERM setting
    " echom "\$TERM has xterm-truecolor"
      " Requires a ISO-8613-3 compatible terminal.
    set termguicolors
  endif
endif


" colorscheme should be responsible for the background setting variable
" If your favorite colorscheme could NOT mucks with background setting, 
" clear it here:
if exists('&background') | set background& | endif

if &t_RB is v:null
  " We want to know if we are unable to work with terminal emulator having
  " support for transparent background.
  echom "Supports for transparent Background"
" else
"   echom printf("Background is %s", &t_RB)
endif

" Switch syntax highlighting on when the terminal has colors or when using the
" GUI (which always has colors).
"
"if &background ==# "light"
"  highlight Comment ctermfg=darkblue guifg=NONE
"else
"  highlight Comment ctermfg=lightblue guifg=NONE
"endif

" 
" If and only if you are NOT using a colorscheme (thus
" not using any file in `vim/colors/*`, just `default`), 
" then you would set the 'let background='dark'`
" or `let background='light'` below:
if has('gui_running')
  if has('nvim')
    let s:vimrc_background = s:my_background_gui_neovim
    let s:vimrc_colors_name = s:my_colors_name_gui_neovim
  else 
    let s:vimrc_background = s:my_background_gui_vim
    let s:vimrc_colors_name = s:my_colors_name_gui_vim
  endif
else
  if has('nvim')
    let s:vimrc_background = s:my_background_tui_neovim
    let s:vimrc_colors_name = s:my_colors_name_tui_neovim
  else 
    let s:vimrc_background = s:my_background_tui_vim
    let s:vimrc_colors_name = s:my_colors_name_tui_vim
  endif
endif

execute("set background=" .. s:vimrc_background)
let s:current_background = &background
try
  execute("colorscheme " .. s:vimrc_colors_name)
  " echomsg printf("Successfully loaded '%s' colorscheme", s:vimrc_colors_name)
catch /^Vim\%((\a\+)\)\=:E185/
  let s:current_colors_name = execute("colorscheme")[1:]
  echom printf("WARNING: Colorscheme '%s' failed. Staying at '%s'",
\   s:vimrc_colors_name, s:current_colors_name)
endtry
let s:current_colors_name = execute("colorscheme")[1:]
let s:current_background = &background
if s:current_background != s:vimrc_background
  echom printf("WARN: Colorscheme '%s' background is " .
        \ "'%s' despite .vimrc '%s'.",
        \   s:current_colors_name, s:current_background, s:vimrc_background)
endif


" Rare cases
" Check if terminal has absolute NO color SUPPORT
let s:dumb_terminal_color=16
if &t_Co is v:null
  echom "Dumb terminal; t_Co is undefined"
  if &term =~? 'mlterm'
    set t_Co=256
  elseif &s:dumb_terminal_color >= 256
    echom "dumb_terminal >= 256"
    if has("terminfo")
      set t_AB=<Esc>[%?%p1%{8}%<%t25;%p1%{40}%+%e5;%p1%{32}%+%;%dm
      set t_AF=<Esc>[%?%p1%{8}%<%t22;%p1%{30}%+%e1;%p1%{22}%+%;%dm
    else
      set t_AB=<Esc>[48;5;%dm
      set t_AF=<Esc>[38;5;%dm
    endif
  elseif &dumb_terminal_color >= 16
      echom "dumb_terminal >= 16"
      if has("terminfo")
        set t_Co=16
        set t_AB=<Esc>[%?%p1%{8}%<%t%p1%{40}%+%e%p1%{92}%+%;%dm
        set t_AF=<Esc>[%?%p1%{8}%<%t%p1%{30}%+%e%p1%{82}%+%;%dm
      else
        set t_Co=16
        set t_Sf=<Esc>[3%dm
        set t_Sb=<Esc>[4%dm
      endif
  elseif s:dumb_terminal_color >= 8
    echom "dumb_terminal >= 8"
    if &term =~ "xterm"
      if has("terminfo")
        set t_Co=8
        set t_Sf=<Esc>[3%p1%dm
        set t_Sb=<Esc>[4%p1%dm
      else
        set t_Co=8
        set t_Sf=<Esc>[3%dm
        set t_Sb=<Esc>[4%dm
      endif
    endif
  endif
else
  " terminal does have color support (via existing &t_Co variable)
  if str2nr(&t_Co) > 2 || has("gui_running")
    if str2nr(&t_Co) >= 256
    elseif str2nr(&t_Co) >= 255
    elseif str2nr(&t_Co) >= 128
    elseif str2nr(&t_Co) >= 127
    elseif str2nr(&t_Co) >= 88
    elseif str2nr(&t_Co) >= 16
    elseif str2nr(&t_Co) >= 15
    elseif str2nr(&t_Co) >= 8
    elseif str2nr(&t_Co) >= 7
    elseif str2nr(&t_Co) > 2
    endif
  endif
endif

"##############################################
"# Order of settings for any-bit Colors
"#   0. &t_XXXX settings
"#   1. $TERM, only if !len($TERM) or empty($TERM)
"#   2. background=dark (try and not do this)
"#   3. let g:impact_transbg=1 (only for `colorscheme impact3`)
"#   4. colorscheme (or 'colo')
"#   5. `set t_Co=XX` (if no $TERM is found or 'dumb')
"##############################################
" check Vim's syntax OPTION if built-in or not
if ! has("syntax") || &compatible
  echohl ErrorMsg
  echomsg "nftables requires the +syntax features"
  echohl None
  finish
else
  if exists("syntax_on")
    " echom "syntax_on was on; doing syntax resetting..."
    syntax reset
  endif

  " Revert with ":syntax off".
  " Enable syntax highlighting
  " `syntax on` or `syntax enable` MUST be done BEFORE `set background=`
  syntax on
endif

set laststatus=2
set statusline=
set statusline+=%2*
set statusline+=%{StatuslineMode()}
set statusline+=%1*
set statusline+=\ 
set statusline+=<
set statusline+=<
set statusline+=\ 
set statusline+=%f
set statusline+=\ 
set statusline+=>
set statusline+=>
set statusline+=%=
set statusline+=%m
set statusline+=%h
set statusline+=%r
set statusline+=\ 
set statusline+=%3*
"set statusline+=%{b:gitbranch}
set statusline+=%1*
set statusline+=\ 
set statusline+=%4*
set statusline+=%F
set statusline+=:
set statusline+=:
set statusline+=%5*
set statusline+=%l
set statusline+=:
set statusline+=%c
set statusline+=/
set statusline+=%L
set statusline+=%1*
set statusline+=|
set statusline+=%y
hi User2 ctermbg=lightgreen ctermfg=black guibg=lightgreen guifg=black
hi User1 ctermbg=black ctermfg=white guibg=black guifg=white
hi User3 ctermbg=black ctermfg=lightblue guibg=black guifg=lightblue
hi User4 ctermbg=black ctermfg=lightgreen guibg=black guifg=lightgreen
hi User5 ctermbg=black ctermfg=magenta guibg=black guifg=magenta

" Set paper size from /etc/papersize if available (Debian-specific)
if ! has('nvim')
  if filereadable('/etc/papersize')
    let s:papersize = matchstr(system('/bin/cat /etc/papersize'), '\p*')
    if strlen(s:papersize)
      let &printoptions = "paper:" . s:papersize
    endif
    unlet! s:papersize
  endif
endif

function! StatuslineMode()
  let l:mode=mode()
  if l:mode==#"n"
    return "NORMAL"
  elseif l:mode==?"v"
    return "VISUAL"
  elseif l:mode==#"i"
    return "INSERT"
  elseif l:mode==#"R"
    return "REPLACE"
  elseif l:mode==?"s"
    return "SELECT"
  elseif l:mode==#"t"
    return "TERMINAL"
  elseif l:mode==#"c"
    return "COMMAND"
  elseif l:mode==#"!"
    return "SHELL"
  endif
endfunction

function! StatuslineGitBranch()
  let b:gitbranch=""
  if &modifiable
    try
      let l:dir=expand('%:p:h')
      let l:gitrevparse = system("git -C ".l:dir." rev-parse --abbrev-ref HEAD")
      if ! v:shell_error
        let b:gitbranch="(".substitute(l:gitrevparse, '\n', '', 'g').") "
      endif
    catch
    endtry
  endif
endfunction

augroup GetGitBranch
  autocmd!
  autocmd VimEnter,WinEnter,BufEnter * call StatuslineGitBranch()
augroup END

" utility function and mapping to assist with generating syntax assertions

function! SyntaxItem()
  return synIDattr(synID(line('.'),col('.'),1),'name')
endfunction

function! GetSyn()
  let matchgroup=SyntaxItem()
  let row=getcurpos()[1]
  let col=getcurpos()[2]
  echom printf("  AssertEqual SyntaxAt(%d,%d), '%s'", row, col, matchgroup)
endfunction


" vim: fdm=marker ts=2 sts=2 sw=2 fdl=0 et:

```