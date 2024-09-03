# 🛸 Statusline

```lua
{
    enable = true,
    parts = {},

    custom = {}
}
```

## 🧩 Part: Mode

Shows the current mode with icons.

```lua
{
    -- Name of the part
    type = "mode",

    -- Default configuration table
    default = {
        corner_left = { " ", "BarsStatuslineNormal" },
        padding_left = nil,

        content = { " Normal" },

        padding_right = { " " },
        corner_right = { "", "BarsStatuslineNormalSep" }
    },

    -- Configuration table for various modes
    modes = {
        ["i"] = {
            corner_left = { " ", "BarsStatuslineInsert" },
            content = { " Insert" },
            corner_right = { "", "BarsStatuslineInsertSep" }
        },
        ["c"] = {
            corner_left = { " ", "BarsStatuslineCmd" },
            content = { " Command" },
            corner_right = { "", "BarsStatuslineCmdSep" }
        }
    }
}
```

## 🧩 Part: Bufname

Shows the buffer name.

```lua
{
    type = "bufname",

    -- Default configuration table
    default = {
        id = "BufName",

        corner_left = nil,
        padding_left = nil,

        padding_right = nil,
        corner_right = nil,

        click = function ()
            local diagMode = storage.get("statusline", "diagnosticMode");

            if diagMode and diagMode < 5 then
                storage.set("statusline", "diagnosticMode", diagMode + 1);
            elseif diagMode then
                storage.set("statusline", "diagnosticMode", 0);
            else
                storage.set("statusline", "diagnosticMode", 1);
            end

            vim.cmd("redraws");
        end
    },

    -- Configuration table for various file extensions
    extensions = {}
}
```

## 🧩 Part: Terminal

Shows the terminal's PID when possible.

```lua
{
    -- Part type
    type = "terminal",
    -- Highlight group name
    hl = "Comment"
}
```

## 🧩 Part: Diagnostic

Shows number of various diagnostics in a buffer.

```lua
{
    -- Part type
    type = "diagnostic",
    -- Mode, between 0 - 5
    mode = function ()
        return 5;
    end,

    -- Icons for diagnostic levels
    info = " 󰍣 ",
    hint = "  ",
    warn = "  ",
    error = "  ",
},
```

## 🧩 Part: Gap

Adds empty spaces.

```lua
{
    -- Part name
    type = "gap",

    -- Highlight group name
    hl = nil
}
```

## 🧩 Part: Git branch

Shows the git branch of the file's directory.

```lua
{
    -- Part name
    type = "git_branch",

    -- Default configuration
    default = {
        corner_left = { "󰊢 ", "Comment" },
        padding_left = nil,

        content = nil,

        padding_right = nil,
        corner_right = nil
    },

    -- Branch name based configuration
    branches = {
        {
            match = "dev",
            corner_left = { "󰊢 ", "CmdViolet" },
        }
    }
}
```

## 🧩 Part: Ruler

Shows a *clickable* ruler.

It has various modes,

- Cursor position(default)
- Visual ruler(lines)
- Visual ruler(columns)
- Visual ruler(lines & columns)
- Time

```lua
{
    -- Part name
    type = "ruler",

    -- Length of the visual ruler
    max_len = 10,

    -- Parts for the visual ruler
    parts = {
        default = "─",
        line = "◆",
        column = "◇",
        both = "◈",
    }
}
```

## 🧩 Part: Custom

Adds a custom part in the statusline.

```lua
{
    type = "custom",

    value = function (buffer, window, used_len)
        -- All of them are [ text, highlight_group ]
        return {
            corner_left = {},
            padding_left = {},

            content = {},

            padding_right = {},
            corner_right = {}
        };
    end
}
```


