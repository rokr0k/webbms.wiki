# 🔑 Install Node.js

## Windows

### Using Installer
https://nodejs.org/en/download/

### Chocolatey

```bash
cinst nodejs.install
```

### Scoop

```bash
scoop install nodejs
```

## macOS

### bash

```bash
curl "https://nodejs.org/dist/latest/node-${VERSION:-$(wget -qO- https://nodejs.org/dist/latest/ | sed -nE 's|.*>node-(.*)\.pkg</a>.*|\1|p')}.pkg" > "$HOME/Downloads/node-latest.pkg" && sudo installer -store -pkg "$HOME/Downloads/node-latest.pkg" -target "/"
```

### Homebrew

```bash
brew install node
```

### Macports
```bash
port install nodejs<major version>

# Example
port install nodejs7
```

More information: https://nodejs.dev/download/package-manager/

# Download Webbms

## Download Source Code

![img](https://cdn.discordapp.com/attachments/794556029555703832/918871347243917402/unknown.png)

## git clone

```bash
git clone https://github.com/Rokr0k/webbms
cd webbms
npm install
npm start
```

## Docker

```bash
docker pull d3vle0/webbms:<version>
docker run -p <PORT>:80 d3vle0/webbms:<version>
```