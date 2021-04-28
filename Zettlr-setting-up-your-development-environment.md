# Windows

1. Install [Node.js](https://nodejs.org/en/)
1. Install [git](https://git-scm.com/)
1. Install [yarn](https://yarnpkg.com/)
1. Install [Visual Studio Code](https://code.visualstudio.com/)
1. Using git, clone Zettlr. `git clone https://github.com/UofA-SPI21-team7/Zettlr.git`
1. Ensure `bash.exe` is in the `PATH`. git includes `bash.exe`.
1. [Setting Up Your Development Environment](https://docs.zettlr.com/en/get-involved/#setting-up-your-development-environment)
1. Using Visual Studio Code, File ➔ Open Folder...
1. Select Zettlr folder
1. Select **Run and Debug** from left pane
1. Select **Debug Main Process**<BR />
   ![Visual Studio Code Debug](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/main/images/vscode-debug-01.png)
1. Zettlr is displayed. If not check [Errors](#Errors) below

# Fedora 33 Linux

1. Install [Node.js](https://nodejs.org/en/)
1. Install [Visual Studio Code](https://code.visualstudio.com/)
1. Install package `yarnpkg`
1. Using git, clone Zettlr. `git clone https://github.com/UofA-SPI21-team7/Zettlr.git`
1. [Setting Up Your Development Environment](https://docs.zettlr.com/en/get-involved/#setting-up-your-development-environment)
1. Using Visual Studio Code, File ➔ Open Folder...
1. Select Zettlr folder
1. Select **Run and Debug** from left pane
1. Select **Debug Main Process**<BR />
   ![Visual Studio Code Debug](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/main/images/vscode-debug-01.png)
1. Zettlr is displayed. If not check [Errors](#Errors) below

# MacOS

1. Install [Node.js](https://nodejs.org/en/). If using [homebrew](https://brew.sh/): `brew install node`
1. Install git `xcode-select --install`
1. Use MacOS line endings `git config --global core.autocrlf input`
1. Install [yarn](https://yarnpkg.com/). If using [homebrew](https://brew.sh/): `brew install yarn`
1. Install [Visual Studio Code](https://code.visualstudio.com/). If using [homebrew](https://brew.sh/): `brew install --cask visual-studio-code`
1. Using git, clone Zettlr. `git clone https://github.com/UofA-SPI21-team7/Zettlr.git`
1. [Setting Up Your Development Environment](https://docs.zettlr.com/en/get-involved/#setting-up-your-development-environment)
1. Using Visual Studio Code, File ➔ Open Folder...
1. Select Zettlr folder
1. Select **Run and Debug** from left pane
1. Select **Debug Main Process**<BR />
   ![Visual Studio Code Debug](https://raw.githubusercontent.com/UofA-SPI21-team7/zettlr-assignment/main/images/vscode-debug-01.png)
1. Zettlr is displayed. If not check [Errors](#Errors) below

# Errors
## Uncaught Error: Cannot find module '/Users/craig/@electron-forge/cli/dist/electron-forge-start'

If following error is displayed:
```
Users/craig/Zettlr/node_modules/.bin/electron-forge-vscode-nix . --remote-debugging-port=9223
Process exited with code 1
Uncaught Error: Cannot find module '/Users/craig/@electron-forge/cli/dist/electron-forge-start'
No debugger available, can not send 'variables'
```
Edit the file `node_modules/.bin/electron-forge-vscode-nix` and replace:
```
node $DIR/../../../@electron-forge/cli/dist/electron-forge-start --vscode -- \~$ARGS\~
```
With this:
```
node $DIR/../@electron-forge/cli/dist/electron-forge-start --vscode -- \~$ARGS\~
```