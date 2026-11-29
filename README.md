
# shaunsingh/nord.nvim

## Neovim theme based off of the [Nord Color Palette.](https://www.nordtheme.com/docs/colors-and-palettes)

![118406380-d78ad580-b649-11eb-945c-5988fa717f39](https://user-images.githubusercontent.com/71196912/128029391-ad55fd41-d5f9-43bd-a795-c11b562f9d6d.jpg)

## About this fork: improved light mode

This is a fork of [shaunsingh/nord.nvim](https://github.com/shaunsingh/nord.nvim). The only functional change is to
the light theme palette in `lua/nord/colors.lua`.

**Problem:** upstream light mode swaps only the background and foreground slots (`nord0`–`nord6`). The accent slots
(`nord7`–`nord15`) keep the dark-mode pastel values, so syntax colors have very low contrast against the light
background (`#ECEFF4`). Yellow is the worst case, at about 1.35:1.

**Change:** the accent slots in `light_colors` now use darker, more saturated values, with the
[Nord Light VS Code theme](https://github.com/huytd/vscode-nord-light) as the visual reference. Yellow (`nord13`) is
replaced by orange, which keeps the warm hue but is readable on a light background. Dark mode is unchanged.

**Before** (upstream light mode):

![Upstream light mode, low contrast](assets/light-mode-before.png)

**After** (this fork):

![Light mode with improved contrast](assets/light-mode-improved.png)

| Slot   | Used for (examples)                            | Upstream  | This fork | Contrast before → after |
| ------ | ---------------------------------------------- | --------- | --------- | ----------------------- |
| nord7  | teal                                           | `#8FBCBB` | `#2A8E8C` | 1.81 → 3.41             |
| nord8  | cyan (functions, punctuation)                  | `#88C0D0` | `#289FCC` | 1.74 → 2.63             |
| nord9  | blue (keywords, types)                         | `#81A1C1` | `#3F78B5` | 2.34 → 3.99             |
| nord10 | blue                                           | `#5E81AC` | unchanged | 3.50                    |
| nord11 | red                                            | `#BF616A` | unchanged | 3.55                    |
| nord12 | salmon / terracotta                            | `#D08770` | `#BE6A50` | 2.47 → 3.39             |
| nord13 | yellow → orange (constants, special chars)     | `#EBCB8B` | `#C06A1E` | 1.35 → 3.42             |
| nord14 | green (strings)                                | `#A3BE8C` | `#509546` | 1.77 → 3.18             |
| nord15 | purple                                         | `#B48EAD` | `#A769BD` | 2.46 → 3.37             |

Contrast is the WCAG ratio against `#ECEFF4`. Most accents now sit around 3.2–4:1, which is a deliberate trade-off
between legibility and the softer look of the Nord palette. They do not reach the 4.5:1 level recommended for body
text, and `nord8` is below 3:1.

### Using the light theme

Set the background before loading the colorscheme. The palette is selected when `nord.colors` is first loaded, so
changing `background` afterwards in the same session is not expected to switch palettes (not tested).

```lua
vim.o.background = "light"
vim.cmd[[colorscheme nord]]
```

To install the fork instead of upstream, replace the repository name in your plugin manager, for example with
[lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
{ "YOUR_GITHUB_USER/nord.nvim" }
```

### Known limitations

Only `lua/nord/colors.lua` was changed. Some highlight groups outside the syntax colors still use fixed dark values
in light mode, for example `Headline1`–`Headline6` in `lua/nord/theme.lua` and `buffer_bg_visible` in the
bufferline defaults (`#2A2F3A`).

## Features

Nord.nvim is meant to be a modern colorscheme written in lua for NeoVim that supports a lot of the new features
added to NeoVim like built-in LSP and [TreeSitter](https://github.com/nvim-treesitter/nvim-treesitter)

+ Supported plugins:
  + [TreeSitter](https://github.com/nvim-treesitter/nvim-treesitter)
  + [LSP Diagnostics](https://neovim.io/doc/user/lsp.html)
  + [Lsp Saga](https://github.com/glepnir/lspsaga.nvim)
  + [LSP Trouble](https://github.com/folke/lsp-trouble.nvim)
  + [Git Gutter](https://github.com/airblade/vim-gitgutter)
  + [git-messenger](https://github.com/rhysd/git-messenger.vim)
  + [Git Signs](https://github.com/lewis6991/gitsigns.nvim)
  + [Telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)
  + [Nvim-Tree.lua](https://github.com/kyazdani42/nvim-tree.lua)
  + [NERDTree](https://github.com/preservim/nerdtree)
  + [vim-which-key](https://github.com/liuchengxu/vim-which-key)
  + [Indent-Blankline.nvim](https://github.com/lukas-reineke/indent-blankline.nvim)
  + [Dashboard](https://github.com/glepnir/dashboard-nvim)
  + [BufferLine](https://github.com/akinsho/nvim-bufferline.lua)
  + [Lualine](https://github.com/hoob3rt/lualine.nvim)
  + [Neogit](https://github.com/TimUntersberger/neogit)
  + [vim-sneak](https://github.com/justinmk/vim-sneak)
  + [lightspeed.nvim](https://github.com/ggandor/lightspeed.nvim)
  + [barbar.nvim](https://github.com/romgrk/barbar.nvim)
  + [nvim-notify](https://github.com/rcarriga/nvim-notify)
  + [leap.nvim](https://github.com/ggandor/leap.nvim)
  + [mini.nvim](https://github.com/echasnovski/mini.nvim)
  + [aerial.nvim](https://github.com/stevearc/aerial.nvim)
  + [headlines.nvim](https://github.com/lukas-reineke/headlines.nvim)
  + [rainbow-delimiters.nvim](https://github.com/HiPhish/rainbow-delimiters.nvim)

+ Ability to change background on sidebar-like windows like Nvim-Tree, Packer, terminal etc.

## ⚡️ Requirements

+ Neovim >= 0.5.0

## 🌙 Installation

Install via your favourite package manager:

```vim
" If you are using Vim-Plug
Plug 'shaunsingh/nord.nvim'
```

```lua
-- If you are using Packer
use 'shaunsingh/nord.nvim'
```

## 🌓 Usage

Enable the colorscheme:

```vim
"Vim-Script:
colorscheme nord
```

```lua
--Lua:
vim.cmd[[colorscheme nord]]
```

To enable the `nord` theme for `Lualine`, simply specify it in your lualine settings:

```lua
require('lualine').setup {
  options = {
    -- ... your lualine config
    theme = 'nord'
    -- ... your lualine config
  }
}
```

## ⚙️ Configuration

| Option                              | Default     | Description                                                                                                                                                     |
| ----------------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| nord_contrast                   | `false`      | Make sidebars and popup menus like nvim-tree and telescope have a different background                                                                                       |
| nord_borders                    | `false`     | Enable the border between verticaly split windows visable
| nord_disable_background         | `false`     | Disable the setting of background color so that NeoVim can use your terminal background
| nord_cursorline_transparent     | `false`     | Set the cursorline transparent/visible
| nord_enable_sidebar_background  | `false`     | Re-enables the background of the sidebar if you disabled the background of everything
| nord_italic                     | `true`      | enables/disables italics
| nord_uniform_diff_background    | `false`     | enables/disables colorful backgrounds when used in *diff* mode
| nord_bold                       | `true`      | enables/disables bold

```lua
-- Example config in lua
vim.g.nord_contrast = true
vim.g.nord_borders = false
vim.g.nord_disable_background = false
vim.g.nord_italic = false
vim.g.nord_uniform_diff_background = true
vim.g.nord_bold = false

-- Load the colorscheme
require('nord').set()
```

```vim
" Example config in Vim-Script
let g:nord_contrast = v:true
let g:nord_borders = v:false
let g:nord_disable_background = v:false
let g:nord_italic = v:false
let g:nord_uniform_diff_background = v:true
let g:nord_bold = v:false

" Load the colorscheme
colorscheme nord
```

### headlines support

To support [headlines]("https://github.com/lukas-reineke/headlines.nvim"), you should add these code to your settings:

```lua
require("headlines").setup({
    markdown = {
        headline_highlights = {
            "Headline1",
            "Headline2",
            "Headline3",
            "Headline4",
            "Headline5",
            "Headline6",
        },
        codeblock_highlight = "CodeBlock",
        dash_highlight = "Dash",
        quote_highlight = "Quote",
    },
})

```

It should look like this

![26B3E551-FD57-458C-BE85-C8945BCE37DF](https://user-images.githubusercontent.com/61075605/197376829-43c30172-2528-47a0-b23f-ab63f73c0851.png)

### bufferline support

To support [BufferLine](https://github.com/akinsho/nvim-bufferline.lua), you can add these code to your settings:

```lua
local highlights = require("nord").bufferline.highlights({
    italic = true,
    bold = true,
})

require("bufferline").setup({
    options = {
        separator_style = "thin",
    },
    highlights = highlights,
})

```

It should look like this

<img width="891" alt="image" src="https://user-images.githubusercontent.com/61075605/189152634-6d309903-90e6-4ffe-a7bc-f65b19eb4c43.png">
or you want to use slant separator

```lua
local highlights = require("nord").bufferline.highlights({
    italic = true,
    bold = true,
    fill = "#181c24"
})

require("bufferline").setup({
    options = {
        separator_style = "slant",
    },
    highlights = highlights,
})

```


<img width="866" alt="image" src="https://user-images.githubusercontent.com/61075605/189151983-0cbf1f13-e62b-4b01-b6ce-a1c00a5f8ef3.png">

The default setting of bufferline highlights is

```lua
{
    fill = colors.nord0_gui,
    indicator = colors.nord9_gui,
    bg = colors.nord0_gui,
    buffer_bg = colors.nord0_gui,
    buffer_bg_selected = colors.nord1_gui,
    buffer_bg_visible = "#2A2F3A",
    bold = true,
    italic = true,
}
```
