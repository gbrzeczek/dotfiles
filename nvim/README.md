# A simple nvim config

This is a simple nvim config that I use for my daily work, mostly Angular and TypeScript.

Plugins are managed by [lazy.nvim](https://github.com/folke/lazy.nvim), language servers by
[mason.nvim](https://github.com/williamboman/mason.nvim).

## Requirements

- Neovim 0.11 or newer
- `git` and a C compiler (`xcode-select --install`) - for installing plugins and building treesitter parsers
- `node` and `npm` - for the language servers and Copilot
- `fzf`, `ripgrep` and `fd` - for fzf-lua
- a [Nerd Font](https://www.nerdfonts.com) - for icons

With Homebrew:

```sh
brew install neovim node fzf ripgrep fd
```

## Installation

1. Run `setup.sh` from the root of this repo. It links this directory to `~/.config/nvim`, along with the other dotfiles.
2. Open `nvim`. lazy.nvim installs itself and the plugins on the first start, then mason installs the language servers
   and `prettierd`. Use `:Lazy` and `:Mason` to check the progress.
3. Run `:Copilot setup` to sign in to Copilot.

## Structure

- `init.lua` - options, autocommands and custom commands
- `lua/config/lazy.lua` - lazy.nvim bootstrap
- `lua/plugins/main.lua` - plugins and their key mappings
- `lua/plugins/language-servers.lua` - language servers and formatting
- `plugin/angular.lua` - filetype detection for Angular templates
- `lazy-lock.json` - pinned plugin versions
