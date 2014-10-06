### User settings
/Packages/User/Preferences.sublime-settings

The line  ``"word_separators": "./\\()\"'-:,.;<>~!@#%^&*|+=[]{}`~?",``

is customized to facilitate PHP develoment.

```json
{
	"color_scheme": "Packages/User/Solarized (Light) (SL).tmTheme",
	"font_size": 16,
	"ignored_packages":
	[
		"Vintage"
	],
	"show_full_path": true,
	"translate_tabs_to_spaces": true,
	"trim_trailing_white_space_on_save": true,
	"word_separators": "./\\()\"'-:,.;<>~!@#%^&*|+=[]{}`~?",
	"word_wrap": true,
	"wrap_width": 110,
        "folder_exclude_patterns": [".svn", ".git", ".hg", "CVS", "storage/views", "vendor"]
}
```

### Sublime Linter extension configuration

/Packages/User/SublimeLinter.sublime-settings

```json
{
    "user": {
        "debug": false,
        "delay": 0.25,
        "error_color": "D02000",
        "gutter_theme": "Packages/SublimeLinter/gutter-themes/Default/Default.gutter-theme",
        "gutter_theme_excludes": [],
        "lint_mode": "background",
        "linters": {
            "php": {
                "@disable": false,
                "args": [],
                "excludes": []
            },
            "phplint": {
                "@disable": true,
                "args": [],
                "excludes": []
            },
            "phpmd": {
                "@disable": false,
                "args": [],
                "excludes": [],
                "rulesets": "unusedcode"
            }
        },
        "mark_style": "outline",
        "no_column_highlights_line": false,
        "paths": {
            "linux": [],
            "osx": [],
            "windows": []
        },
        "python_paths": {
            "linux": [],
            "osx": [],
            "windows": []
        },
        "rc_search_limit": 3,
        "shell_timeout": 10,
        "show_errors_on_save": false,
        "show_marks_in_minimap": true,
        "syntax_map": {
            "html (django)": "html",
            "html (rails)": "html",
            "html 5": "html",
            "php": "html",
            "python django": "python"
        },
        "warning_color": "DDB700",
        "wrap_find": true
    }
}
```

### CodeFormatter extension configuration

/Packages/User/CodeFormatter.sublime-settings

```json
{
    "codeformatter_php_options":
    {
        "indent_size": 4, // Indent size
        "indent_with_tabs": false, // Indent with tabs or spaces
        "indent_style": "k&r", // Indent the code in k&r, allman, gnu or whitesmiths style
        "newline_before_comment": false, // add new line before comment block
        // Add new lines after o before specific contents The settings are 'before' and 'after'. As value, use a comma separated list of contents or tokens, e.g. switch,while,for,foreach,try,namespace,T_INTERFACE
        "new_line_before": "",
        "new_line_after": "",
        "format_array_nested": true, // Indent the array structures Ex.
        "pear": true, // Format the code to make it compatible with PEAR Coding Standards
        "pear_add_header": "", // Add one of the standard PEAR comment header (php, bsd, apache, lgpl, pear) or any file as licence header.
        // Two extra options allows to break the spec about newline before braces on function, classes and traits:
        "pear_newline_class": true, // need enabled pear option
        "pear_newline_trait": true, // need enabled pear option
        "pear_newline_function": false, // need enabled pear option
        "pear_switch_without_indent": false, // Disable extra switch identation
        "lowercase": true, // Lowercase all control structures. Such as TRUE, FALSE, SWITCH and more
        "fluent": false, // Create fluent style for multi-level object access.
        "list_class_function": false, // Create a list of functions and classes in the script By default, this Filter puts the list at the beggining of the script.
        "equals_align": false, // Align the equals symbols in contiguous lines.
        "phpbb": false // Format the code to make it compatible with phpBB Coding Standards (if enabled, overrides some another options)
    }
}
```

### Sublime Text 2 - single user license

Registered name - tmcman

**For trial purpose only**
```
----- BEGIN LICENSE -----
tmcman
Single User License
EA7E-836805
9163439A 6772542F 73BD981E 7A77F6F3
80D69F57 6CF5B412 3A44011A 308CC18C
CAD9FEBE 105EA664 2C743E6A 31F68C4A
576443CF 97855A46 3A65F0A4 E9999D6A
703719C2 83FE87A1 9FD655E4 B239E723
E0D48988 FF342DA5 A20B88BC 6737755E
A8BE951E D51B92E2 DFE6D05F C40908C8
A71562C1 7A0A8C49 DCC6255D D7ABCEDB
------ END LICENSE ------
```