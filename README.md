# electron-vite-vue

🥳 Really simple `Electron` + `Vue` + `Vite` boilerplate.

<!-- [![awesome-vite](https://awesome.re/mentioned-badge.svg)](https://github.com/vitejs/awesome-vite) -->
<!-- [![Netlify Status](https://api.netlify.com/api/v1/badges/ae3863e3-1aec-4eb1-8f9f-1890af56929d/deploy-status)](https://app.netlify.com/sites/electron-vite/deploys) -->
<!-- [![GitHub license](https://img.shields.io/github/license/caoxiemeihao/electron-vite-vue)](https://github.com/electron-vite/electron-vite-vue/blob/main/LICENSE) -->
<!-- [![GitHub stars](https://img.shields.io/github/stars/caoxiemeihao/electron-vite-vue?color=fa6470)](https://github.com/electron-vite/electron-vite-vue) -->
<!-- [![GitHub forks](https://img.shields.io/github/forks/caoxiemeihao/electron-vite-vue)](https://github.com/electron-vite/electron-vite-vue) -->
[![GitHub Build](https://github.com/electron-vite/electron-vite-vue/actions/workflows/build.yml/badge.svg)](https://github.com/electron-vite/electron-vite-vue/actions/workflows/build.yml)
[![GitHub Discord](https://img.shields.io/badge/chat-discord-blue?logo=discord)](https://discord.gg/sRqjYpEAUK)

## Features

📦 Out of the box  
🎯 Based on the official [template-vue-ts](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-vue-ts), less invasive  
🌱 Extensible, really simple directory structure  
💪 Support using Node.js API in Electron-Renderer  
🔩 Support C/C++ native addons  
🖥 It's easy to implement multiple windows  

## Quick Setup

```sh
# clone the project
git clone https://github.com/electron-vite/electron-vite-vue.git

# enter the project directory
cd electron-vite-vue

# install dependency
npm install

# develop
npm run dev
```

## Debug

![electron-vite-react-debug.gif](https://github.com/electron-vite/electron-vite-react/blob/main/electron-vite-react-debug.gif?raw=true)

## Directory

```diff
+ ├─┬ electron
+ │ ├─┬ main
+ │ │ └── index.ts    entry of Electron-Main
+ │ └─┬ preload
+ │   └── index.ts    entry of Preload-Scripts
  ├─┬ src
  │ └── main.ts       entry of Electron-Renderer
  ├── index.html
  ├── package.json
  └── vite.config.ts
```

<!--
## Be aware

🚨 By default, this template integrates Node.js in the Renderer process. If you don't need it, you just remove the option below. [Because it will modify the default config of Vite](https://github.com/electron-vite/vite-plugin-electron-renderer#config-presets-opinionated).

```diff
# vite.config.ts

export default {
  plugins: [
-   // Use Node.js API in the Renderer-process
-   renderer({
-     nodeIntegration: true,
-   }),
  ],
}
```
-->

## 打包与图标 🔧

- 我们已在 `electron-builder.json5` 中设置了全局 `"icon": "build/icons"`，并已把 `linux` target 添加为 `deb`（同时保留 `AppImage`）。
- 请把图标放到 `build/icons` 目录，命名为：
  - mac: `icon.icns`  (用于 `.dmg`)
  - windows: `icon.ico` (用于安装程序)
  - linux: `icon.png`  (用于 `.deb` 等)

常用生成方法：

- 从一个 1024×1024 的 PNG 生成 `.ico`（ImageMagick）：

```bash
convert build/icons/icon.png -define icon:auto-resize=256,128,64,48,32,16 build/icons/icon.ico
```

- 生成 `.icns`（macOS，使用 iconutil）：

```bash
# 新建临时 iconset 目录并生成多尺寸 png，然后用 iconutil 生成 icns
mkdir -p build/icons/icon.iconset
sips -z 16 16     build/icons/icon.png --out build/icons/icon.iconset/icon_16x16.png
sips -z 32 32     build/icons/icon.png --out build/icons/icon.iconset/icon_16x16@2x.png
sips -z 32 32     build/icons/icon.png --out build/icons/icon.iconset/icon_32x32.png
sips -z 64 64     build/icons/icon.png --out build/icons/icon.iconset/icon_32x32@2x.png
sips -z 128 128   build/icons/icon.png --out build/icons/icon.iconset/icon_128x128.png
sips -z 256 256   build/icons/icon.png --out build/icons/icon.iconset/icon_128x128@2x.png
sips -z 512 512   build/icons/icon.png --out build/icons/icon.iconset/icon_512x512.png
sips -z 1024 1024 build/icons/icon.png --out build/icons/icon.iconset/icon_512x512@2x.png
iconutil -c icns build/icons/icon.iconset -o build/icons/icon.icns
rm -rf build/icons/icon.iconset
```

打包命令：

```bash
npm run build
```

## FAQ

- [C/C++ addons, Node.js modules - Pre-Bundling](https://github.com/electron-vite/vite-plugin-electron-renderer#dependency-pre-bundling)
- [dependencies vs devDependencies](https://github.com/electron-vite/vite-plugin-electron-renderer#dependencies-vs-devdependencies)
