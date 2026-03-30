# Dpp Schemas

JSON Schema files for [dpp.vim](https://github.com/Shougo/dpp.vim)

## Usage

You can validate your [dpp-ext-toml](https://github.com/Shougo/dpp-ext-toml)'s TOML files with [tombi](https://tombi-toml.github.io/tombi).

```lua
vim.lsp.config("tombi", {
  settings = {
    tombi = {
      schemas = {
        {
          path = "https://cdn.jsdelivr.net/gh/4513ECHO/dpp-schemas/dpp-ext-toml.json",
          include = { "**/dpp/*.toml" },
        },
        {
          root = "plugins[*].extAttrs.foo",
          path = "/path/to/schemas/foo.json",
          include = { "**/dpp/*.toml" },
        },
      },
    },
  },
})
```
