# 🚀 Usage: Statuscolumn

>[!TIP]
> You can disable this module for a buffer via `vim.b[buffer].bars_winbar = false`.
> You can also disable this module for a window via `vim.w[buffer].bars_winbar = false`.

Usage guide for the Statuscolumn module.

The relevant files are shown below,

```txt
📂 bars.nvim
├── 🔐 ///////
├── 📂 lua
│   ├── 📂 bars
│   │   ├── 📂 components
│   │   │   ├── 📄 //////////////
│   │   │   ├── 📄 ///////////
│   │   │   ├── 📄 //////////
│   │   │   └── 📄 winbar.lua          # Components
│   │   ├── 📄 global.lua              # Click functions
│   │   ├── 📄 ////////////////        # Winbar module
│   │   ├── 📄 //////////////
│   │   ├── 📄 ///////////
│   │   ├── 📄 utils.lua               # Utilities
│   │   └── 📄 winbar.lua
│   ├── 📄 ////////
│   └── 📂 definitions
│       ├── 📄 ////////
│       ├── 📄 ////////////////        # Type definitions
│       ├── 📄 //////////////
│       ├── 📄 ///////////
│       └── 📄 winbar.lua
├── 📂 plugin
│   └── 📄 ////////
└── 📄 /////////
```

## 🧭 Configuration

The winbar module can be configured via the `winbar` key in `require("bars").setup()` or `require("bars.winbar").setup()`.

<details>
    <summar>See type definition</summary>

```lua
--- Configuration for the winbar module.
---@class winbar.config
---
--- Filetypes to ignore.
---@field ignore_filetypes string[]
---
--- Buftypes to ignore.
---@field ignore_buftypes string[]
---
--- Additional condition for attaching to
--- windows.
---@field condition? fun(buffer: integer, window: integer): boolean | nil
---
--- Default style.
---@field default winbar_component[]
---
--- Style named `string`
---@field [string] winbar_component[]


---@alias winbar_component
---| winbar.component.node
---| winbar.component.path
```

</details>

```lua
---@class winbar.config
winbar.config = {
    ignore_filetypes = { "blink-cmp-menu" },
    ignore_buftypes = { "nofile", "help" },

    default = {
        components = {
            ---|fS

            {
                kind = "path",
                condition = function (buffer)
                    local check_parsers, parser = pcall(vim.treesitter.get_parser, buffer);

                    if check_parsers == false then
                        return true;
                    elseif parser == nil then
                        return true;
                    else
                        return false;
                    end
                end,

                separator = " → ",
                separator_hl = "Comment",

                default = {
                    dir_icon = "󰉋 ",
                    icon = "󰈔 ",

                    hl = "Special"
                }
            },
            {
                kind = "node",
                depth = 3,

                separator = " → ",
                separator_hl = "Comment",

                default = {
                    __lookup = {
                        padding_left = " ",
                        padding_right = " ",

                        icon = "󱎓",

                        hl = "Color7R"
                    },

                },

                ["^luadoc$"] = {
                    ---|fS

                    documentation = {
                        icon = "󱪙 ",
                        hl = "Title"
                    },

                    class_annotation = {
                        icon = " ",
                        hl = "@keyword.luadoc"
                    },

                    type_annotation = {
                        icon = "󰐫 ",
                        hl = "@keyword.luadoc"
                    },

                    param_annotation = {
                        icon = "󰡱 ",
                        hl = "@keyword.luadoc"
                    },

                    alias_annotation = {
                        icon = "󰔌 ",
                        hl = "@keyword.luadoc"
                    },

                    continuation = {
                        icon = "󰌑 ",
                        hl = "@keyword.luadoc"
                    },

                    return_annotation = {
                        icon = " ",
                        hl = "@keyword.luadoc"
                    },

                    field_annotation = {
                        icon = " ",
                        hl = "@keyword.luadoc"
                    },

                    qualifier_annotation = {
                        icon = "󰙴 ",
                        hl = "@keyword.luadoc"
                    },

                    generic_annotation = {
                        icon = " ",
                        hl = "@keyword.luadoc"
                    },

                    vararg_annotation = {
                        icon = " ",
                        hl = "@keyword.luadoc"
                    },

                    diagnostic_annotation = {
                        icon = " ",
                        hl = "@keyword.luadoc"
                    },

                    deprecated_annotation = {
                        icon = " ",
                        hl = "@error"
                    },

                    meta_annotation = {
                        icon = "󰐱 ",
                        hl = "@keyword.luadoc"
                    },

                    module_annotation = {
                        icon = " ",
                        hl = "@keyword.luadoc"
                    },

                    source_annotation = {
                        icon = " ",
                        hl = "@keyword.luadoc"
                    },

                    version_annotation = {
                        icon = "󰯏 ",
                        hl = "@keyword.luadoc"
                    },

                    package_annotation = {
                        icon = "󰏖 ",
                        hl = "@keyword.luadoc"
                    },

                    operator_annotation = {
                        icon = " ",
                        hl = "@keyword.luadoc"
                    },

                    nodiscard_annotation = {
                        icon = "󰌾 ",
                        hl = "@keyword.luadoc"
                    },

                    cast_annotation = {
                        icon = "󱦈 ",
                        hl = "@keyword.luadoc"
                    },

                    async_annotation = {
                        icon = "󰦖 ",
                        hl = "@keyword.luadoc"
                    },

                    overload_annotation = {
                        icon = "󱐋 ",
                        hl = "@keyword.luadoc"
                    },

                    enum_annotation = {
                        icon = " ",
                        hl = "@keyword.luadoc"
                    },

                    language_injection = {
                        icon = " ",
                        hl = "@keyword.luadoc"
                    },

                    see_reference = {
                        icon = "󰈈 ",
                        hl = "@keyword.luadoc"
                    },

                    link_reference = {
                        icon = " ",
                        hl = "@keyword.luadoc"
                    },

                    since_annotation = {
                        icon = "󰔚 ",
                        hl = "@keyword.luadoc"
                    },

                    as_annotation = {
                        icon = "󰤖 ",
                        hl = "@keyword.luadoc"
                    },

                    [".+%_type"] = {
                        icon = " ",
                        hl = "@type.luadoc"
                    },

                    identifier = {
                        icon = "󰮄 ",
                        hl = "Special"
                    },

                    ["^comment$"] = {
                        icon = "󱀡 ",
                        hl = "@comment.lua"
                    },

                    comment_content = {
                        icon = "󱀢 ",
                        hl = "@comment.lua"
                    },

                    parameter = {
                        icon = " ",
                        hl = "@variable.parameter.luadoc"
                    },

                    ---|fE
                },

                ["^lua$"] = {
                    ---|fS

                    chunk = {
                        icon = "󰢱 ",
                        hl = "@function.lua"
                    },

                    variable_declaration = {
                        icon = "󰏖 ",
                        hl = "@variable"
                    },

                    function_declaration = {
                        icon = "󰡱 ",
                        hl = "@function"
                    },


                    binary_expression = {
                        icon = "󱃲 ",
                        hl = "Comment"
                    },

                    ["false"] = {
                        icon = "󰌶 ",
                        hl = "@boolean"
                    },

                    function_call = {
                        icon = "󰡱 ",
                        hl = "@function.call.lua"
                    },

                    function_definition = {
                        icon = "󰡱 ",
                        hl = "@function.lua"
                    },

                    ["nil"] = {
                        icon = "󰆧 ",
                        hl = "@constant.builtin.lua"
                    },

                    number = {
                        icon = " ",
                        hl = "@number.lua"
                    },

                    parenthesized_expression = {
                        icon = "󰅲 ",
                        hl = "Comment"
                    },

                    ["string"] = {
                        icon = "󰛓 ",
                        hl = "@string.lua"
                    },

                    string_content = {
                        icon = "󰴓 ",
                        hl = "@string.lua"
                    },

                    table_constructor = {
                        icon = " ",
                        hl = "@constructor.lua"
                    },

                    ["true"] = {
                        icon = "󱠂 ",
                        hl = "@boolean"
                    },

                    unary_expression = {
                        icon = "󰋙 ",
                        hl = "Comment"
                    },

                    vararg_expression = {
                        icon = "󰋘 ",
                        hl = "Comment"
                    },

                    variable = {
                        icon = "󰋘 ",
                        hl = "@variable.lua"
                    },


                    assignment_statement = {
                        icon = "󰆦 ",
                        hl = "@operator.lua"
                    },

                    break_statement = {
                        icon = "󰆋 ",
                        hl = "@keyword.lua"
                    },

                    declaration = {
                        icon = "󰆨 ",
                        hl = "@keyword.lua"
                    },

                    do_statement = {
                        icon = "󰣖 ",
                        hl = "@keyword.lua"
                    },

                    empty_statement = {
                        icon = "󰆧 ",
                        hl = "@keyword.lua"
                    },

                    for_statement = {
                        icon = "󰓦 ",
                        hl = "@keyword.lua"
                    },

                    goto_statement = {
                        icon = "󱤬 ",
                        hl = "@keyword.lua"
                    },

                    if_statement = {
                        icon = "󰘬 ",
                        hl = "@keyword.lua"
                    },

                    elseif_statement = {
                        icon = "󰘬 ",
                        hl = "@keyword.lua"
                    },

                    else_statement = {
                        icon = "󰘬 ",
                        hl = "@keyword.lua"
                    },

                    label_statement = {
                        icon = "󰓽 ",
                        hl = "@label.lua"
                    },

                    repeat_statement = {
                        icon = " ",
                        hl = "@keyword.lua"
                    },

                    while_statement = {
                        icon = "󰅐 ",
                        hl = "@keyword.lua"
                    },

                    bracket_index_expression = {
                        icon = "󰅪 ",
                        hl = "@punctuation.bracket.lua"
                    },

                    dot_index_expression = {
                        icon = "󱦜 ",
                        hl = "@punctuation.delimiter.lua"
                    },

                    identifier = {
                        icon = "󰮄 ",
                        hl = "Special"
                    },


                    arguments = {
                        icon = "󰅲 ",
                        hl = "@punctuation.bracket.lua"
                    },

                    expression = {
                        icon = "󱓝 ",
                        hl = "@punctuation.bracket.lua"
                    },


                    expression_list = {
                        icon = "󱇂 ",
                        hl = "@punctuation.bracket.lua"
                    },

                    variable_list = {
                        icon = "󱇂 ",
                        hl = "@punctuation.bracket.lua"
                    },


                    attribute = {
                        icon = "󱈝 ",
                        hl = "@attribute.lua"
                    },

                    block = {
                        icon = "󰴓 ",
                        hl = "Special"
                    },


                    return_statement = {
                        icon = " ",
                        hl = "@keyword.lua"
                    },

                    hash_bang_line = {
                        icon = " ",
                        hl = "Comment"
                    },


                    ["^comment$"] = {
                        icon = "󱀡 ",
                        hl = "@comment.lua"
                    },

                    comment_content = {
                        icon = "󱀢 ",
                        hl = "@comment.lua"
                    },


                    field = {
                        icon = "󱏒 ",
                        hl = "@property.lua"
                    },


                    for_numeric_clause = {
                        icon = " ",
                        hl = "@keyword.lua"
                    },

                    for_generic_clause = {
                        icon = " ",
                        hl = "@keyword.lua"
                    },


                    method_index_expression = {
                        icon = " ",
                        hl = "@method.lua"
                    },


                    parameters = {
                        icon = " ",
                        hl = "@variable.parameter.luadoc"
                    },

                    ---|fE
                },

                ["^lua_patterns$"] = {
                    chunk = {
                        icon = "󰛪 ",
                        hl = "@comment"
                    },


                    start_assertion = {
                        icon = "󰾺 ",
                        hl = "@keyword"
                    },

                    end_assertion = {
                        icon = "󰾸 ",
                        hl = "@keyword"
                    },


                    zero_or_more = {
                        icon = " ",
                        hl = "@keyword.operator"
                    },

                    one_or_more = {
                        icon = " ",
                        hl = "@keyword.operator"
                    },

                    lazy = {
                        icon = " ",
                        hl = "@keyword.operator"
                    },

                    optional = {
                        icon = " ",
                        hl = "@keyword.operator"
                    },


                    literal_character = {
                        icon = "󱄽 ",
                        hl = "@character"
                    },

                    character_reference = {
                        icon = " ",
                        hl = "@constant.builtin"
                    },

                    any_character = {
                        icon = " ",
                        hl = "@variable.member"
                    },


                    character_class = {
                        icon = "󰏗 ",
                        hl = "@variable.builtin"
                    },

                    character_range = {
                        icon = "󰊱 ",
                        hl = "@comment"
                    },

                    character_set = {
                        icon = "󱉓 ",
                        hl = "@label"
                    },

                    character_set_content = {
                        icon = "󰆦 ",
                        hl = "@comment"
                    },

                    caprure_group = {
                        icon = " ",
                        hl = "@label"
                    },


                    escaped_character = {
                        icon = "󰩈 ",
                        hl = "@string.escape"
                    },

                    escape_sequence = {
                        icon = "󰩈 ",
                        hl = "@character.special"
                    },
                }
            }

            ---|fE
        }
    }
};
```

## 🧩 Components

By default, `bars.nvim` ships with a bunch of components. These components are,

### 💡 Node hierarchy(node)

Shows the hierarchy of the node under the cursor.

<details>
    <summar>See type definition</summary>

```lua
--- Shows the current node's hierarchy.
---@class winbar.component.node
---
---@field kind "node"
---
--- Condition for this component
---@field condition? fun(buffer: integer, window: integer, winbar: string): boolean | nil
---
--- Update delay(in milliseconds).
---@field throttle? integer
---
--- Maximum node depth.
---@field depth? integer
---
--- Separator between nodes.
---@field separator? string
---
--- Highlight group for the separator.
---@field separator_hl? string
---
--- Default configuration for languages.
---@field default node.opts
---
--- Configuration for language named `string`.
---@field [string] node.opts


---@class node.opts
---
--- Default configuration for nodes.
---@field default winbar.section
---
--- Configuration for the ellipsis.
---@field __lookup table
---
--- Configuration for nodes named `string.
---@field [string] winbar.section


---@class winbar.section
---
---@field corner_left? string
---@field padding_left? string
---
---@field icon? string
---@field text? string
---
---@field padding_right? string
---@field corner_right? string
---
---@field corner_left_hl? string
---@field padding_left_hl? string
---
---@field icon_hl? string
---@field hl? string
---
---@field padding_right_hl? string
---@field corner_right_hl? string
```

</details>

```lua
{
    kind = "node",
    depth = 3,

    separator = " → ",
    separator_hl = "Comment",

    default = {
        __lookup = {
            padding_left = " ",
            padding_right = " ",

            icon = "󱎓",

            hl = "Color7R"
        },

    },

    ["^luadoc$"] = {
        ---|fS

        documentation = {
            icon = "󱪙 ",
            hl = "Title"
        },

        class_annotation = {
            icon = " ",
            hl = "@keyword.luadoc"
        },

        type_annotation = {
            icon = "󰐫 ",
            hl = "@keyword.luadoc"
        },

        param_annotation = {
            icon = "󰡱 ",
            hl = "@keyword.luadoc"
        },

        alias_annotation = {
            icon = "󰔌 ",
            hl = "@keyword.luadoc"
        },

        continuation = {
            icon = "󰌑 ",
            hl = "@keyword.luadoc"
        },

        return_annotation = {
            icon = " ",
            hl = "@keyword.luadoc"
        },

        field_annotation = {
            icon = " ",
            hl = "@keyword.luadoc"
        },

        qualifier_annotation = {
            icon = "󰙴 ",
            hl = "@keyword.luadoc"
        },

        generic_annotation = {
            icon = " ",
            hl = "@keyword.luadoc"
        },

        vararg_annotation = {
            icon = " ",
            hl = "@keyword.luadoc"
        },

        diagnostic_annotation = {
            icon = " ",
            hl = "@keyword.luadoc"
        },

        deprecated_annotation = {
            icon = " ",
            hl = "@error"
        },

        meta_annotation = {
            icon = "󰐱 ",
            hl = "@keyword.luadoc"
        },

        module_annotation = {
            icon = " ",
            hl = "@keyword.luadoc"
        },

        source_annotation = {
            icon = " ",
            hl = "@keyword.luadoc"
        },

        version_annotation = {
            icon = "󰯏 ",
            hl = "@keyword.luadoc"
        },

        package_annotation = {
            icon = "󰏖 ",
            hl = "@keyword.luadoc"
        },

        operator_annotation = {
            icon = " ",
            hl = "@keyword.luadoc"
        },

        nodiscard_annotation = {
            icon = "󰌾 ",
            hl = "@keyword.luadoc"
        },

        cast_annotation = {
            icon = "󱦈 ",
            hl = "@keyword.luadoc"
        },

        async_annotation = {
            icon = "󰦖 ",
            hl = "@keyword.luadoc"
        },

        overload_annotation = {
            icon = "󱐋 ",
            hl = "@keyword.luadoc"
        },

        enum_annotation = {
            icon = " ",
            hl = "@keyword.luadoc"
        },

        language_injection = {
            icon = " ",
            hl = "@keyword.luadoc"
        },

        see_reference = {
            icon = "󰈈 ",
            hl = "@keyword.luadoc"
        },

        link_reference = {
            icon = " ",
            hl = "@keyword.luadoc"
        },

        since_annotation = {
            icon = "󰔚 ",
            hl = "@keyword.luadoc"
        },

        as_annotation = {
            icon = "󰤖 ",
            hl = "@keyword.luadoc"
        },

        [".+%_type"] = {
            icon = " ",
            hl = "@type.luadoc"
        },

        identifier = {
            icon = "󰮄 ",
            hl = "Special"
        },

        ["^comment$"] = {
            icon = "󱀡 ",
            hl = "@comment.lua"
        },

        comment_content = {
            icon = "󱀢 ",
            hl = "@comment.lua"
        },

        parameter = {
            icon = " ",
            hl = "@variable.parameter.luadoc"
        },

        ---|fE
    },

    ["^lua$"] = {
        ---|fS

        chunk = {
            icon = "󰢱 ",
            hl = "@function.lua"
        },

        variable_declaration = {
            icon = "󰏖 ",
            hl = "@variable"
        },

        function_declaration = {
            icon = "󰡱 ",
            hl = "@function"
        },


        binary_expression = {
            icon = "󱃲 ",
            hl = "Comment"
        },

        ["false"] = {
            icon = "󰌶 ",
            hl = "@boolean"
        },

        function_call = {
            icon = "󰡱 ",
            hl = "@function.call.lua"
        },

        function_definition = {
            icon = "󰡱 ",
            hl = "@function.lua"
        },

        ["nil"] = {
            icon = "󰆧 ",
            hl = "@constant.builtin.lua"
        },

        number = {
            icon = " ",
            hl = "@number.lua"
        },

        parenthesized_expression = {
            icon = "󰅲 ",
            hl = "Comment"
        },

        ["string"] = {
            icon = "󰛓 ",
            hl = "@string.lua"
        },

        string_content = {
            icon = "󰴓 ",
            hl = "@string.lua"
        },

        table_constructor = {
            icon = " ",
            hl = "@constructor.lua"
        },

        ["true"] = {
            icon = "󱠂 ",
            hl = "@boolean"
        },

        unary_expression = {
            icon = "󰋙 ",
            hl = "Comment"
        },

        vararg_expression = {
            icon = "󰋘 ",
            hl = "Comment"
        },

        variable = {
            icon = "󰋘 ",
            hl = "@variable.lua"
        },


        assignment_statement = {
            icon = "󰆦 ",
            hl = "@operator.lua"
        },

        break_statement = {
            icon = "󰆋 ",
            hl = "@keyword.lua"
        },

        declaration = {
            icon = "󰆨 ",
            hl = "@keyword.lua"
        },

        do_statement = {
            icon = "󰣖 ",
            hl = "@keyword.lua"
        },

        empty_statement = {
            icon = "󰆧 ",
            hl = "@keyword.lua"
        },

        for_statement = {
            icon = "󰓦 ",
            hl = "@keyword.lua"
        },

        goto_statement = {
            icon = "󱤬 ",
            hl = "@keyword.lua"
        },

        if_statement = {
            icon = "󰘬 ",
            hl = "@keyword.lua"
        },

        elseif_statement = {
            icon = "󰘬 ",
            hl = "@keyword.lua"
        },

        else_statement = {
            icon = "󰘬 ",
            hl = "@keyword.lua"
        },

        label_statement = {
            icon = "󰓽 ",
            hl = "@label.lua"
        },

        repeat_statement = {
            icon = " ",
            hl = "@keyword.lua"
        },

        while_statement = {
            icon = "󰅐 ",
            hl = "@keyword.lua"
        },

        bracket_index_expression = {
            icon = "󰅪 ",
            hl = "@punctuation.bracket.lua"
        },

        dot_index_expression = {
            icon = "󱦜 ",
            hl = "@punctuation.delimiter.lua"
        },

        identifier = {
            icon = "󰮄 ",
            hl = "Special"
        },


        arguments = {
            icon = "󰅲 ",
            hl = "@punctuation.bracket.lua"
        },

        expression = {
            icon = "󱓝 ",
            hl = "@punctuation.bracket.lua"
        },


        expression_list = {
            icon = "󱇂 ",
            hl = "@punctuation.bracket.lua"
        },

        variable_list = {
            icon = "󱇂 ",
            hl = "@punctuation.bracket.lua"
        },


        attribute = {
            icon = "󱈝 ",
            hl = "@attribute.lua"
        },

        block = {
            icon = "󰴓 ",
            hl = "Special"
        },


        return_statement = {
            icon = " ",
            hl = "@keyword.lua"
        },

        hash_bang_line = {
            icon = " ",
            hl = "Comment"
        },


        ["^comment$"] = {
            icon = "󱀡 ",
            hl = "@comment.lua"
        },

        comment_content = {
            icon = "󱀢 ",
            hl = "@comment.lua"
        },


        field = {
            icon = "󱏒 ",
            hl = "@property.lua"
        },


        for_numeric_clause = {
            icon = " ",
            hl = "@keyword.lua"
        },

        for_generic_clause = {
            icon = " ",
            hl = "@keyword.lua"
        },


        method_index_expression = {
            icon = " ",
            hl = "@method.lua"
        },


        parameters = {
            icon = " ",
            hl = "@variable.parameter.luadoc"
        },

        ---|fE
    },

    ["^lua_patterns$"] = {
        chunk = {
            icon = "󰛪 ",
            hl = "@comment"
        },


        start_assertion = {
            icon = "󰾺 ",
            hl = "@keyword"
        },

        end_assertion = {
            icon = "󰾸 ",
            hl = "@keyword"
        },


        zero_or_more = {
            icon = " ",
            hl = "@keyword.operator"
        },

        one_or_more = {
            icon = " ",
            hl = "@keyword.operator"
        },

        lazy = {
            icon = " ",
            hl = "@keyword.operator"
        },

        optional = {
            icon = " ",
            hl = "@keyword.operator"
        },


        literal_character = {
            icon = "󱄽 ",
            hl = "@character"
        },

        character_reference = {
            icon = " ",
            hl = "@constant.builtin"
        },

        any_character = {
            icon = " ",
            hl = "@variable.member"
        },


        character_class = {
            icon = "󰏗 ",
            hl = "@variable.builtin"
        },

        character_range = {
            icon = "󰊱 ",
            hl = "@comment"
        },

        character_set = {
            icon = "󱉓 ",
            hl = "@label"
        },

        character_set_content = {
            icon = "󰆦 ",
            hl = "@comment"
        },

        caprure_group = {
            icon = " ",
            hl = "@label"
        },


        escaped_character = {
            icon = "󰩈 ",
            hl = "@string.escape"
        },

        escape_sequence = {
            icon = "󰩈 ",
            hl = "@character.special"
        },
    }
}
```

### 💡 Path

Shows the various parts of the path.

<details>
    <summar>See type definition</summary>

```lua
--- Configuration for file path.
---@class winbar.component.path
---
--- What kind of component is this?
---@field kind "path"
---
--- Condition for this component
---@field condition? fun(buffer: integer, window: integer, winbar: string): boolean | nil
---
--- Update delay(in milliseconds).
---@field throttle? integer
---
--- Separator between path components.
---@field separator? string
---
---Highlight group for separator.
---@field separator_hl? string
---
--- Default configuration for path segment.
---@field default winbar.section
---
--- Configuration for segments matching `string`.
---@field [string] winbar.section


---@class winbar.section
---
---@field corner_left? string
---@field padding_left? string
---
---@field icon? string
---@field text? string
---
---@field padding_right? string
---@field corner_right? string
---
---@field corner_left_hl? string
---@field padding_left_hl? string
---
---@field icon_hl? string
---@field hl? string
---
---@field padding_right_hl? string
---@field corner_right_hl? string
```

</details>

```lua
{
    kind = "path",
    condition = function (buffer)
        local check_parsers, parser = pcall(vim.treesitter.get_parser, buffer);

        if check_parsers == false then
            return true;
        elseif parser == nil then
            return true;
        else
            return false;
        end
    end,

    separator = " → ",
    separator_hl = "Comment",

    default = {
        dir_icon = "󰉋 ",
        icon = "󰈔 ",

        hl = "Special"
    }
},
```

### 💡 Custom

Custom component.

<details>
    <summar>See type definition</summary>

```lua
--- Custom section for the winbar.
---@class winbar.component.custom
---
--- What kind of component is this?
---@field kind "custom"
---
--- Condition for this component
---@field condition? fun(buffer: integer, window: integer, winbar: string): boolean | nil
---
--- Text to show for this section.
---@field value string | fun(buffer: integer, window: integer, winbar: string): string
```

</details>

```lua
{
    kind = "custom",

    value = "Hello, Winbar!"
},
```

------

Also in vimdoc, `:h bars-winbar`.

