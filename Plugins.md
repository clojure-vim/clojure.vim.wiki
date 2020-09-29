This is a list of Vim plugins which work well with
[Clojure.vim](https://github.com/clojure-vim/clojure.vim) that you may find
useful in your Clojure adventures.


## REPL integration

The REPL is the most important part of any Lisper's toolkit.


### Full-featured REPLs

If you want maximum power from your Clojure REPL, look no further than these
excellent plugins.


#### [Fireplace.vim](https://github.com/tpope/vim-fireplace)

The original nREPL client for Vim.  Fireplace also provides Omni completion
options.

#### [Conjure](https://github.com/Olical/conjure)

Sophisticated nREPL client for Neovim with everything you could ever need.

#### [Slimv](https://github.com/kovisoft/slimv)

SWANK client for Vim with Clojure support, similar to
[Emacs](https://www.gnu.org/software/emacs/)'
[SLIME](https://common-lisp.net/project/slime/).


### Simple/generic REPLs

> I like my REPLs like I like my Clojure code.  Simple.

These REPL integration plugins provide a way to send text from a buffer to
a running REPL and sometimes a little more.

#### [Reply.vim](https://github.com/rhysd/reply.vim)

Vim and Neovim REPL integration with good default per-filetype configs.
Suitable for new and experienced Vim users alike.

#### [Zepl.vim](https://github.com/axvr/zepl.vim)

A very small and extensible REPL plugin for both Vim and Neovim; designed to
feel like part of Vim.  _Not_ suitable for new Vim users.

#### [Vim-sendtowindow](https://github.com/karoliskoncevicius/vim-sendtowindow)

A Vim operator to send text from one window to another, which works well with
a REPL running in a `:terminal` buffer.

#### and even more...

- [Vim-slime](https://github.com/jpalardy/vim-slime)
- [Iron.nvim](https://github.com/hkupty/iron.nvim)
- [Screen.vim](https://github.com/ervandew/screen)
- [Neoterm](https://github.com/kassio/neoterm)
- [Vimux](https://github.com/benmills/vimux)
- [Slimux](https://github.com/esamattis/slimux)
- [Vim-sendtoterm](https://github.com/habamax/vim-sendtoterm)
- [Ripple](https://github.com/urbainvaes/vim-ripple)
- [Vim-repl](https://github.com/sillybun/vim-repl)


## Extended syntax highlighting

#### [Vim-clojure-highlight](https://github.com/guns/vim-clojure-highlight)

A plugin for [Fireplace.vim](#fireplacevim) to add syntax highlighting to
local, referred and aliased [vars](https://clojure.org/reference/vars) in
Clojure buffers.

#### [Rainbow Parentheses Improved](https://github.com/luochen1990/rainbow)

Tired of all those stacked parenthesis?  This plugin will colour each pair of
parenthesis a different colour by depth to produce a lovely bowl of
rainbow-paren soup — a Lisper's delight.


## Handling s-expressions

<!-- TODO: expand on these in detail -->

- [Paredit.vim](https://github.com/kovisoft/paredit)
- [Vim-sexp](https://github.com/guns/vim-sexp)
  - [vim-sexp mappings for regular people](https://github.com/tpope/vim-sexp-mappings-for-regular-people)
- [Vim-parinfer](https://github.com/bhurlow/vim-parinfer)


## Miscellaneous

<!-- TODO: expand on these in detail -->

- [Classpath.vim](https://github.com/tpope/vim-classpath)
- [Salve.vim](https://github.com/tpope/vim-salve)
- [Vim-jack-in](https://github.com/clojure-vim/vim-jack-in)
