_Article written by Fabien GAUTREAULT on March 2021_

# Welcome to the cheatsheets-vscode wiki!

# Settings
## [Keyboard Reference Sheets](https://github.com/FGAUTREAULT/cheatsheets-vscode/wiki/VSCode-Keymaps)
Download the keyboard shortcut reference sheet for your platform ([macOs](https://go.microsoft.com/fwlink/?linkid=832143), [Windows](https://go.microsoft.com/fwlink/?linkid=832145), [Linux](https://go.microsoft.com/fwlink/?linkid=832144)).

## FiraCode font
Instructions for Windows:
1. Install chocolatey
<pre>Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))</pre>
> _https://chocolatey.org/install_
2. Use chocolatey: `choco install firacode`
> _https://github.com/tonsky/FiraCode/wiki/Installing_
3. Edit settings.json of VSCode:
`"editor.fontFamily": "Fira Code",
"editor.fontLigatures": true,`
4. Restart your editor.
> _https://github.com/tonsky/FiraCode/wiki/VS-Code-Instructions_

## Favorite config
```yaml
{
    "editor.fontFamily": "'Fira Code'",
    "editor.fontLigatures": true,
    "editor.formatOnPaste": true,
    "editor.formatOnSave": true,
    "editor.insertSpaces": true,
    "editor.fontSize": 14,
    "window.zoomLevel": 0,
    "files.autoSave": "off"
}
```
> _https://code.visualstudio.com/docs/getstarted/settings_

You can also add specific settings by language with `"[languageid]": { ... }`

# Extensions
## [Eclipse Keymap](https://github.com/FGAUTREAULT/cheatsheets-vscode/wiki/VSCode-Keymaps)
Are you used to keyboard shortcuts from another editor? You can install a Keymap extension that brings the keyboard shortcuts from your favorite editor to VS Code. Go to Preferences > Keymap Extensions to see the current list on the [MarketPlace](https://marketplace.visualstudio.com/search?target=VSCode&category=Keymaps&sortBy=Downloads).
> _https://marketplace.visualstudio.com/items?itemName=alphabotsec.vscode-eclipse-keybindings_  
## Lint
### ESLint
> _https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint_  

## Snippets
### Emmet
> _https://code.visualstudio.com/docs/languages/html#_emmet-snippets_  
> _https://docs.emmet.io/cheat-sheet/_  

## GIT
### GIT History
> _https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory_  

### GIT Flow
> _https://marketplace.visualstudio.com/items?itemName=buianhthang.gitflow_  

### GIT PR
> _https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github_  

### Git Graph
> _https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph_  

## [Debug](https://github.com/FGAUTREAULT/cheatsheets-vscode/wiki/VSCode-Debug)
> _https://code.visualstudio.com/docs/editor/debugging_  

## [Remote Development](https://github.com/FGAUTREAULT/cheatsheets-vscode/wiki/Remote-Development)
### Remote SSH
To connect to a distant machine from your VSCode
> _https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh_  
### Remote WSL
To code directly on you WSL (Windows Subsystem Linux)
> _https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl_  
### Remote Containers
To develop containers directly on windows. Very useful also for IAC.
> _https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers_  

## Community
> _https://github.com/viatsko/awesome-vscode_  👍

# Resources
> _https://github.com/microsoft/vscode-tips-and-tricks_  👍