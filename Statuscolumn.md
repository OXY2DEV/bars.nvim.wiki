# 👾 Statuscolumn

```lua
{
    enable = true,
    parts = {},

    custom = {}
}
```

## 🧩 Part: Sign

Shows the sign column.

```lua
{
    -- Part name
    type = "sign"
}
```

## 🧩 Part: Fold

Custom fold column.

```lua
{
    -- Part name
    type = "fold",

    markers = {
        default = {
            content = { "  " }
        },

        -- Configuration table(s) for various fold level
        -- Index is used to find configuration for a specific
        -- level
        open = {
            { " ", "BarsStatuscolumnFold1" }
        },
        close = {
            { "╴", "BarsStatuscolumnFold1" }
        },

        scope = {
            { "│ ", "BarsStatuscolumnFold1" }
        },
        divider = {
            { "├╴", "BarsStatuscolumnFold1" }
        },
        foldend = {
            { "╰╼", "BarsStatuscolumnFold1" }
        }
    }
}
```

## 🧩 Part: Number

Shows line numbers.

```lua
{
    -- Part name
    type = "number",

    -- Mode: absolute, relative or hybrid
    mode = "hybrid",

    hl = "LineNr",
    lnum_hl = "BarsStatusColumnNum",
    relnum_hl = "LineNr",
    virtnum_hl = "TablineSel",
    wrap_hl = "TablineSel"
},
```

## 🧩 Part: Custom

Shows a custom part.

```lua
{
    -- Part name
    type = "custom",
    value = {
        content = { " " }
    }
}
```

