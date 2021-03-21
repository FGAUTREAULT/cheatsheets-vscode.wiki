<< _[Back to Home](https://github.com/FGAUTREAULT/cheatsheets-vscode/wiki)_

Reminder for config debug in VSCode

# FileSystem
```yaml
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "type": "chrome",
            "request": "launch",
            "name": "Launch Chrome against localhost - With file system",
            "file": "${workspaceFolder}"
        }
    ]
}
```

# LogPoints
Useful to debug live production server you can't stop.
> _https://code.visualstudio.com/docs/editor/debugging#_logpoints_

# Conditional Breakpoint
> _https://code.visualstudio.com/docs/editor/debugging#_conditional-breakpoints_