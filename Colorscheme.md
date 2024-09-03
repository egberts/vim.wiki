# Intro 
Look at
```
:edit $VIMRUNTIME/colors/README.txt
```

# Logic in `.vimrc`
```vim
" Switch syntax highlighting on when the terminal has colors or when using the
" GUI (which always has colors).
if &t_Co > 2 || has("gui_running")
  " Revert with ":syntax off".
  " Enable syntax highlighting
  syntax on
endif
```