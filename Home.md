**Welcome to the linux-config wiki!**

This repo contains a description of the Linux environment I've set up and various configurations and tools I am using on my machine. This is mainly for my future reference, but if it comes in handy to anyone else, feel free to use it or fork it and add more to it!

Note that I am currently using Ubuntu 20.04. I started with Ubuntu 16.04. Although I've used other linux distros like CentOS, Manjaro, RHEL, Arch (I've used Arch btw) and Kali, I keep coming back to Ubuntu because of the nice community support and it's ubiquity in general. Also, I know that KDE Plasma is faster and looks cooler than GNOME, Xfce is (ugly af but) faster than GNOME, I really love the out-of-my-way approach that GNOME gives me, particularly the interface given by Ubuntu. It might be a memory hog but it's nothing compared to Google Chrome lol.

# GNOME

![Screen](./images/screen.png)

GNOME Tweaks (`sudo apt install gnome-tweaks`) is a must have program for every GNOME user; it should really be included in all distros by default.

## Themes

| Category      |  Theme                                                                    |
| ------------- | ------------------------------------------------------------------------- |
| Applications  | [WhiteSur](https://www.gnome-look.org/p/1403328)                          |
| Cursor        | [Mac OS Big Sur](https://www.gnome-look.org/p/1408466/)                   |
| Shell         | Default (Adwaita)                                                                   |
| Icons         | [Papirus](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme)   |

## Fonts

| Category              |  Theme                                                                    |
| --------------------- | ------------------------------------------------------------------------- |
| Interface             | [Fira Sans Book](https://www.cufonfonts.com/font/fira-sans-book)          |
| Document              | [Roboto Slab](https://fonts.google.com/specimen/Roboto+Slab)              |
| Monospace             | [FiraCode NF](https://www.nerdfonts.com/font-downloads)                   |
| Legacy Window Titles  | [Fira Sans SemiBold](https://fonts.google.com/specimen/Fira+Sans)         |

## Shell Extensions

I try to avoid using too many extensions, to keep it fast.

I have changed the following settings:

- [x] Applications menu
- [ ] Auto move windows
- [x] Dash to dock (with customizations)
- [ ] Desktop icons (gives a nice minimalistic look when disabled)
- [x] Hide activities button
- [x] More columns in applications view (set to 8)
- [x] Places status indicator
- [x] Removable drive menu
- [ ] Screenshot window sizer
- [ ] Ubuntu appindicators
- [x] Ubuntu dock
- [ ] User themes (enable this if you want to change the default shell theme)
- [ ] Window list
- [x] Workspace indicator
- [ ] Windownavigator

# Terminal

![My Terminal](./images/terminal.png)

I use the `gnome-terminal` for all work with `zsh` as my default shell. I use the [Dracula Profile](https://draculatheme.com/gnome-terminal) for the terminal as it looks amazing.

I use oh-my-zsh with the Powerlevel10K theme to take it to a whole new level. I should add that there is a performance penalty to using Powerlevel10K, especially with too many plugins and display info, but it has never been a major issue and its really worth it.

I use a [NerdFont patched](https://github.com/ryanoasis/nerd-fonts/releases) MesloLGF NF in order to make full use of the Powerlevel10K features. In general, its good advice to use the NerdFonts, they are amazing and fix almost all icon display issues I've ever faced. Use the GNOME Font Manager (`sudo apt install font-manager`) to keep track of all your fonts. 


I use [lsd](https://github.com/Peltoche/lsd) in place of the `ls` command. It is an amazing drop-in replacement for `ls` with amazing color-coding. Moreover, `lsd` is written in Rust so it's really fast and snappy.

I have the following aliases in my `$ZSH_CUSTOM/aliases.zsh` file:

```bash
alias ls='lsd'
alias l='lsd -al'
alias gv='gvim -p'
alias gd='gvimdiff'
```

# Vim

I use `gvim` for almost everything. I prefer it over `vim` on the terminal, as it allows me much more freedom to play around with my fonts and colors. I have tried NeoVim too, particularly with `nvim-qt` and while I do think it is very promising but I haven't really found a real reason yet to switch to it. Even if I do, the same `.vimrc` should work perfectly fine 

## Appearance

Molokai, Dracula, Gruvbox are 3 of my all time favorite color-schemes. Molokai is clear and sharp and the contrast feels amazing. Dracula looks really cool and the fact there is a Dracula theme for everything keeps my experience consistent. Gruvbox is an amazing retro theme; I mainly love it because of the way the cursor color changes to match the syntax highlighting. I keep alternating between the three, depending on my mood

I normally use Fira Code. However, I also like the Hermit and the Cascadia Code. For all of them, I use the Nerd Font patched versions (https://www.nerdfonts.com/font-downloads), instead of the vanilla fonts

I use `vim-airline` to get a really funky status-bar. Its more lightweight than `powerline` and it has themes to integrate really well with the rest of my color-schemes. I have enabled powerline symbols to get some nice and concise characters. To get those to work, you'll have to use a NerdFont. Personally I use NerdFont patch for Fira Code.

## Plugins

`vim-plug` is my preferred plugin manager. It's parallel installation feature makes it really fast and it feels more lightweight than Vundle. Usage is pretty much the same for both.


I use [NERD Commenter](https://github.com/preservim/nerdcommenter) for commenting and [Auto Pairs](https://github.com/jiangmiao/auto-pairs) for auto-closing brackets and quotes. Both are quite straight forward and lightweight.

I use `plasticboy/vim-markdown` to get better syntax highlighting for markdown files
