<< _[Back to Home](https://github.com/FGAUTREAULT/cheatsheets-vscode/wiki)_

Reminder for my favorite keymaps (including eclipse keymap).

# IDE
* Open terminal: `CTRL + ù`
* Open side editor: `CTRL + 2`
* Open file: `CTRL + P`*
* Close all: `CTRL + SHIFT + W`
* Zoom in/out: `CTRL + +/-`
* Open type: `` CTRL + T
* Open Keybindings: `CTRL + K CTRL + S` > ... button will show User or Extension shortcuts
* Open in Windows explorer: `ALT + SHIFT + R`
* Save All: `CTRL + SHIFT + S`

# Navigation
* Switch to explorer view: `CTRL + SHIFT + E`
* Switch to search view: `CTRL + H`
* Navigate in history: `CTRL + TAB`
* Navigate back/front: `ALT + RIGHT` or `ALT + LEFT`

# Edition
* Move a line: `ALT + UP` or `ALT + DOWN`
* Delete line: `CTRL + D`
* Comment line: `CTRL + /`
* Duplicate line: `ALT + SHIFT + DOWN`
* Rename: `ALT + SHIFT + R`
* Reference callers: `ALT + SHIFT + H`
* Find references: `CTRL + SHIFT + G`
* Go to line: `CTRL + L`
* Remove unused imports: `CTRL + SHIFT + O`
* Refactor actions: `ALT + SHIFT + E` (User keybinding.json)

# Debug
* Toggle Breakpoint: `CTRL + SHIFT + B`

# Multi-line edition
* Toggle multi-line: `CTRL + SHIFT + C`
* Add multi-line cursor above: `CTRL + SHIFT + UP`
* Add multi-line cursor below: `CTRL + SHIFT + DOWN`
* Add multi-line cursor for all reference: `CTRL + SHIFT + L`
* Add new multi-line cursor: `ALT + CLIC`
* Column edition: Clic end of code bloc + hold `ALT + SHIFT` + Clic start of code bloc
> _https://code.visualstudio.com/docs/editor/codebasics#_column-box-selection_

# Markdown (Readme)
* Open Preview: `CTRL + SHIFT + V`

# Create your own key bindings
> _https://code.visualstudio.com/docs/editor/refactoring_

> _https://go.microsoft.com/fwlink/?linkid=832145_

> _https://code.visualstudio.com/docs/getstarted/keybindings_

# Custom keybindings.json
`// Place your key bindings in this file to override the defaultsauto[]
[
    {
        "key": "shift+alt+e",
        "command": "editor.action.refactor",
        "when": "editorHasCodeActionsProvider && editorTextFocus && !editorReadonly"
    },
    {
        "key": "ctrl+shift+r",
        "command": "-editor.action.refactor",
        "when": "editorHasCodeActionsProvider && editorTextFocus && !editorReadonly"
    },
    {
        "key": "ctrl+shift+c",
        "command": "workbench.action.toggleMultiCursorModifier"
    },
    {
        "key": "ctrl+shift+up",
        "command": "editor.action.insertCursorAbove",
        "when": "editorTextFocus"
    },
    {
        "key": "ctrl+alt+up",
        "command": "-editor.action.insertCursorAbove",
        "when": "editorTextFocus"
    },
    {
        "key": "ctrl+shift+down",
        "command": "editor.action.insertCursorBelow",
        "when": "editorTextFocus"
    },
    {
        "key": "ctrl+alt+down",
        "command": "-editor.action.insertCursorBelow",
        "when": "editorTextFocus"
    }
]`