<< _[Back to Home](https://github.com/FGAUTREAULT/cheatsheets-vscode/wiki)_

Reminder for remote development with VSCode

# Remote SSH
Develop on the same operating system you deploy to or use larger, faster, or more specialized hardware than your local machine.
Steps: 
1. Configure SSH host config
2. Open extension and connect (need target openSSH compatible)

# Remote WSL
## Install WSL for Windows
> _https://docs.microsoft.com/en-us/windows/wsl/install-win10_

## Install Linux
1. Go to Windows store
2. Choose your distribution (Ubuntu 20.04)
3. Launch it and create user root

## Commands
* List distribution: `wsl --list`
* Start distribution: `wsl -d Ubuntu-20.04` or just `wsl` if you have only one
* Stop distribution: `wsl --terminate Ubuntu-20.04`
* Stop WSL: `wsl --shutdown`

## Dev
* Type `bash` in terminal and you will be prompted Linux Distribution.
* Mode to the required folder and type `code .` to open a new window of VSCode in WSL for this folder.
* **OR** select _**Open Folder in WSL**_ to develop from this folder directly on ubuntu.
* Once finished, you now see a `><WSL` indicator in the bottom left corner, and you'll be able to use VS Code as you would normally!
> _https://code.visualstudio.com/docs/remote/wsl_

## Troubleshooting
### All files to commit
Problem with the difference between Windows and Linux ending file character & file permissions.
<pre>
git config --global core.autocrlf true
git config --global core.filemode false
</pre>


# Remote Container
## Installation
1. Install docker desktop
> _https://www.docker.com/products/docker-desktop_
2. Restart
3. Reopen folder in container

## Dev
It will create a devcontainer.json giving you the base, DockerFile & extensions you are using.
Add more extensions based on what you are developping in this container (Angular, Java, Docker, etc.)
Modify DockerFile if you would like to have more precise environnement (python packages, tool, etc.)
You're all set!