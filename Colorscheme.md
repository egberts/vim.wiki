# Intro 
Look at
```
:edit $VIMRUNTIME/colors/README.txt
```

To test your color setup, a file has been included in the Vim [distribution](https://vimdoc.sourceforge.net/htmldoc/intro.html#distribution).
To use it, execute this command:
```
   :runtime syntax/colortest.vim
```
# Default Logic

This is an excerpt of the default.vim that Vim uses when there are no .vimrc available:

```vim
" Switch syntax highlighting on when the terminal has colors or when using the
" GUI (which always has colors).
if &t_Co > 2 || has("gui_running")
  " Revert with ":syntax off".
  " Enable syntax highlighting
  syntax on
endif
```
This disable the syntax for all the buffers when t_Co <= 2 and gui_running is false.

# Logic in `.vimrc` (for Vim end-users)
```vim
" Switch syntax highlighting on when the terminal has colors or when using the
" GUI (which always has colors).
if &t_Co > 2 || has("gui_running")
  " Revert with ":syntax off".
  " Enable syntax highlighting
  syntax on
endif
```

# Logic in a Vim plugin (for Vim Plugin developers)

If you want to disable only a given expensive syntax for a specific filetype I would do:

`~/vimfiles/ftplugin/myplugin.vim`

```vim
let g:force_syntax_x = 0
command! ForceSyntaxX let g:force_syntax_x = 1
```

`~/vimfiles/syntax/myplugin.vim`

```vim
if &t_Co > 2 || has("gui_running") || g:force_syntax_x
  " Syntax definition for x
  " ...
else
  echo 'run :ForceSyntaxX to enable syntax for x'
endif
```
