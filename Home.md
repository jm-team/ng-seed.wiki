## 如何开始
> 为了让新人和后端可以快速入手,特别说明一些使用细节

### 特性
- 服务于开发企业前台产品
- angular.js 1.2.29版本
- 基于 npm + webpack的工作流

### 安装

#### 下载
```bash
$ git clone https://github.com/jm-team/ng-seed.git
```

#### 安装依赖模块package.json
```bash
$ npm i
```

### 启动项目
```bash
$ npm run dev
```
## 目录结构

### 目录/文件说明
查看[README.md#目录文件说明](https://github.com/jm-team/ng-seed/#目录文件说明) 

## 注意事项
### svn git 使用细节
1. .idea 文件夹需要设为ignore，避免影响到其他开发人员的WebStorm面板
2. node_modules 文件夹需要设为ignore，该文件夹包含文件过多，应由开发人员本地安装

### webStorm 使用细节
1. webpack热更新需要将自动保存功能取消，setting> system setting > use "safe write"
2. node_modules文件夹包含文件过多时，WS会卡死 需右键将该文件夹Mark Directory As > Excluded

### webpack热更新配置
1. build.config.js - `host`修改后不可随意提交，会导致其他开发人员更新后无法启动
2. build.config.js - `port`多个项目启动时注意设置不同端口

## FAQ

### `npm i` 安装失败或者太慢

使用淘宝镜像[cnpm](https://npm.taobao.org/)安装
```bash
$ npm i --registry=https://registry.npm.taobao.org
```

---
### 第三方插件无法使用

请确保在app模块下引入依赖的插件模块
```js
var app = angular.module('app', ['ui.router', 'ngResource','pasvaz.bindonce', 'ui.bootstrap', 'jmui', 'afkl.lazyImage']);
```
---
### 热更新服务无法启动

1. 端口被占用
2. 本地ip不匹配

---
###