```haskell
" quit if terminal is a black and white
"
if &t_Co == 0
  finish
endif

" quit when a syntax file was already loaded
"
if version < 600
  syntax clear
elseif !exists('main_syntax')
  if exists('b:current_syntax')
    finish
  endif
  let main_syntax='nftables'
endif

syn case match

" iskeyword severly impacts '\<' and '\>' atoms
"
setlocal iskeyword=.,48-58,A-Z,a-z,\_,\/,-
setlocal isident=.,48-58,A-Z,a-z,\_,\/,-

let s:cpo_save = &cpo
set cpo&vim  " Line continuation '\' at EOL is used here

" syn sync match nftablesSync grouphere NONE \"^(table|chain|set)\"
"
syn sync fromstart

let s:save_cpo = &cpoptions
set cpoptions-=C


"""""""""""""""""""""" SYNTAX BEGIN """"""""""""""""""""""""""""
hi link nft_Cmd Command  " Command is a built-in color"
syntax match "\vtable" skipwhite

"""""""""""""""""""""" END OF SYNTAX """"""""""""""""""""""""""""


let b:current_syntax = 'nftables'

let &cpoptions = s:save_cpo
unlet s:save_cpo

if main_syntax ==# 'nftables'
  unlet main_syntax
endif

" Google Vimscript style guide
" vim: ts=2 sts=2 ts=80

```
