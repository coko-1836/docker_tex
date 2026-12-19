# docket_tex
## Prerequisites
- [Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack) ローカルのVSCodeにインストールしてください
- LaTeX Workshop is installed automatically in the dev container. It builds with LuaLaTeX and SyncTeX when you save a `.tex` file.
- [Docker Desktop](https://www.docker.com/)
- ディスクの空き容量が十分にあることを確認してください。このimageとcontainerは、初回起動時に約10GBのディスク容量を使用します。
## How to install Docker Desktop on your PC
### Windows
```bash
winget install --id Docker.DockerDesktop -e
```
### Mac
```bash
brew install --cask docker
```
### ALL OS
Follow the instructions on the [Docker website](https://docs.docker.com/get-docker/) for your operating system.
## How to use
1. このrepositoryをFolkかCloneする
2. VSCodeでこのrepositoryを開く
3. 左下の`><`アイコンをクリックして、"Reopen in Container"を選択する(初回起動時は10分くらいかかります)
4. `.tex`ファイルを開いて編集する。
5. 変更を保存すると、自動的にLaTeXがコンパイルされます。
## Known Issues