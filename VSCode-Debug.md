<< _[Back to Home](https://github.com/FGAUTREAULT/cheatsheets-vscode/wiki)_

Reminder for config debug in VSCode

# FileSystem
```json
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