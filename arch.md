# 架构文档

## 项目概述

这是一个浏览器扩展项目，基于 Chrome Extension Manifest V3 规范构建。项目使用 Vite 作为构建工具，并通过 `@crxjs/vite-plugin` 插件支持扩展的开发和打包。

## 核心模块

1. **Manifest 配置**
   - 定义在 `src/manifest.ts` 文件中。
   - 包含扩展的基本信息（名称、版本、描述等）。
   - 配置了扩展的图标、权限、内容脚本、后台脚本等核心功能。

2. **页面模块**
   - **Popup**: 弹出窗口页面，入口为 `popup.html`。
   - **Options**: 选项页面，入口为 `options.html`。
   - **DevTools**: 开发者工具页面，入口为 `devtools.html`。
   - **New Tab**: 新标签页页面，入口为 `newtab.html`。
   - **Side Panel**: 侧边栏页面，入口为 `sidepanel.html`。

3. **脚本模块**
   - **Background Script**: 后台脚本，定义在 `src/background/index.ts`。
   - **Content Script**: 内容脚本，定义在 `src/contentScript/index.ts`，用于注入到网页中。

4. **资源管理**
   - 图标资源存放在 `src/assets/img/` 目录下。
   - 其他静态资源通过 `public/` 目录管理。

## 技术栈

- **构建工具**: Vite
- **插件**: `@crxjs/vite-plugin`
- **语言**: TypeScript
- **包管理**: npm

## 目录结构

```
startread-ext/
├── public/                  # 静态资源
├── src/
│   ├── assets/              # 资源文件
│   ├── background/          # 后台脚本
│   ├── contentScript/      # 内容脚本
│   ├── devtools/           # 开发者工具页面
│   ├── newtab/             # 新标签页页面
│   ├── options/            # 选项页面
│   ├── popup/              # 弹出窗口页面
│   ├── sidepanel/          # 侧边栏页面
│   ├── global.d.ts         # 全局类型定义
│   ├── manifest.ts         # Manifest 配置
│   └── zip.js              # 压缩工具
├── .editorconfig           # 编辑器配置
├── .gitignore              # Git 忽略文件
├── .npmignore              # npm 忽略文件
├── .prettierignore         # Prettier 忽略文件
├── .prettierrc             # Prettier 配置
├── CHANGELOG.md            # 变更日志
├── LICENSE                 # 许可证
├── package.json            # 项目配置
├── README.md               # 项目说明
├── tsconfig.json           # TypeScript 配置
└── vite.config.ts          # Vite 配置
```

## 扩展功能

- **权限**: 包括 `sidePanel` 和 `storage`。
- **内容脚本**: 注入到所有 HTTP/HTTPS 页面。
- **资源访问**: 通过 `web_accessible_resources` 配置可访问的资源。

## 开发模式

- 开发模式下，扩展名称会添加 `➡️ Dev` 后缀。
- 使用 `process.env.NODE_ENV` 判断当前环境。
