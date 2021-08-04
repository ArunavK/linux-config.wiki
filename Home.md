Welcome to the linux-config wiki!

This repo contains a description of the Linux environment I've set up and various configurations and tools I am using on my machine. This is mainly for my future reference, but if it it comes in handy to anyone else, feel free to use it or add more to it!

# Vim

I use `gvim` for almost everything. I prefer it over `vim` on the terminal, as it allows me much more freedom to play around with my fonts and colors. I have tried NeoVim too, particularly with `nvim-qt` and while I do think it is very promising but I haven't really found a real reason yet to switch to it. Even if I do, the same `.vimrc` should work perfectly fine 

## Appearance

Molokai, Dracula, Gruvbox are 3 of my all time favorite color-schemes. Molokai is clear and sharp and the contrast feels amazing. Dracula looks really cool and the fact there is a Dracula theme for everything keeps my experience consistent. Gruvbox is an amazing retro theme; I mainly love it because of the way the cursor color changes to match the syntax highlighting. I keep alternating between the three, depending on my mood

I use `vim-airline` to get a really funky status-bar. Its more lightweight than `powerline` and it has themes to integrate really well with the rest of my color-schemes. I have enabled powerline symbols to get some nice and concise characters. To get those to work, you'll have to use a NerdFont. Personally I use NerdFont patch for Fira Code.

## Plugins

`vim-plug` is my preferred plugin manager. It's parallel installation feature makes it really fast and it feels more lightweight than Vundle. Usage is pretty much the same for both.


I use (NERD Commenter)[https://github.com/preservim/nerdcommenter] for commenting and (Auto Pairs)[https://github.com/jiangmiao/auto-pairs] for auto-closing brackets and quotes. Both are quite straight forward and lightweight.

I use `plasticboy/vim-markdown` to get better syntax highlighting for markdown files
