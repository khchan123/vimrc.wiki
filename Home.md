# How to setup Kelvin's personal vimrc
(Yes, vim is my favorite IDE for coding. The following instructions run on MacOs for MacVim)

**Install the Awesome version of Ultimate vimrc**
```
git clone --depth=1 https://github.com/amix/vimrc.git ~/.vim_runtime
sh ~/.vim_runtime/install_awesome_vimrc.sh
```


**Install vim-polyglot for syntax highlighting for different languages**
```
git clone --depth 1 https://github.com/sheerun/vim-polyglot ~/.vim/pack/plugins/start/vim-polyglot
```
**Customize vimrc in `~/.vim_runtime/my_configs.vim`**
```
colorscheme darkblue
set gfn=Monaco:h13,Menlo:h13

function! MyHighlights() abort
    highlight link ALEVirtualTextError Error
    "highlight ALEVirtualTextError guibg=#C00000 guifg=grey
endfunction

augroup MyColors
  autocmd!

  autocmd ColorScheme * call MyHighlights()
augroup END
```