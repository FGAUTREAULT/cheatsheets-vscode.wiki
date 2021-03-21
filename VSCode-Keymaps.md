<< _[Back to Home](https://github.com/FGAUTREAULT/cheatsheets-vscode/wiki)_

Reminder for my favorite keymaps (including eclipse keymap).

# IDE
* Open terminal: <kbd>CTRL + ù</kbd>
* Open side editor: <kbd>CTRL + 2</kbd>
* Open file: <kbd>CTRL + P</kbd>*
* Close all: <kbd>CTRL + SHIFT + W</kbd>
* Zoom in/out: <kbd>CTRL + +/-</kbd>
* Open type: <kbd>CTRL + T</kbd>
* Open Keybindings: <kbd>CTRL + K CTRL + S</kbd> > ... button will show User or Extension shortcuts
* Open in Windows explorer: <kbd>ALT + SHIFT + R</kbd>
* Save All: <kbd>CTRL + SHIFT + S</kbd>
* Open All Commands: <kbd>CTRL + SHIFT + P</kbd>

# Navigation
* Switch to explorer view: <kbd>CTRL + SHIFT + E</kbd>
* Switch to search view: <kbd>CTRL + H</kbd>
* Navigate in history: <kbd>CTRL + TAB</kbd>
* Navigate back/front: <kbd>ALT + RIGHT</kbd> or <kbd>ALT + LEFT</kbd>

# Edition
* Move a line: <kbd>ALT + UP</kbd> or <kbd>ALT + DOWN</kbd>
* Delete line: <kbd>CTRL + D</kbd>
* Comment line: <kbd>CTRL + /</kbd>
* Duplicate line: <kbd>ALT + SHIFT + DOWN</kbd>
* Rename: <kbd>ALT + SHIFT + R</kbd>
* Reference callers: <kbd>ALT + SHIFT + H</kbd>
* Find references: <kbd>CTRL + SHIFT + G</kbd>
* Go to line: <kbd>CTRL + L</kbd>
* Remove unused imports: <kbd>CTRL + SHIFT + O</kbd>
* Refactor actions: <kbd>ALT + SHIFT + E</kbd> (User keybinding.json)

# Debug
* Toggle Breakpoint: <kbd>CTRL + SHIFT + B</kbd>

# Multi-line edition
* Toggle multi-line: <kbd>CTRL + SHIFT + C</kbd>
* Add multi-line cursor above: <kbd>CTRL + SHIFT + UP</kbd>
* Add multi-line cursor below: <kbd>CTRL + SHIFT + DOWN</kbd>
* Add multi-line cursor for all reference: <kbd>CTRL + SHIFT + L</kbd>
* Add new multi-line cursor: <kbd>ALT + CLIC</kbd>
* Column edition: Clic end of code bloc + hold <kbd>ALT + SHIFT</kbd> + Clic start of code bloc
> _https://code.visualstudio.com/docs/editor/codebasics#_column-box-selection_

# Markdown (Readme)
* Open Preview: <kbd>CTRL + SHIFT + V</kbd>

# Create your own key bindings
> _https://code.visualstudio.com/docs/editor/refactoring_

> _https://go.microsoft.com/fwlink/?linkid=832145_

> _https://code.visualstudio.com/docs/getstarted/keybindings_

# Custom keybindings.json
<pre>// Place your key bindings in this file to override the defaultsauto[]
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
]</pre>