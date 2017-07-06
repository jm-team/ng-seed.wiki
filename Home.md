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

#### 安装yarn [常见问题](https://github.com/jm-team/ng-seed/wiki/FAQ#yarn%E5%AE%89%E8%A3%85%E5%A4%B1%E8%B4%A5)
```bash
$ npm i -g yarn
```

#### 安装依赖模块 
> 需要在package.json目录下
```bash
$ yarn
# or
$ yarn install
# or
$ npm i
# or
$ npm install
# or
$ cnpm i
# or
$ cnpm install
```

#### 启动项目
```bash
$ yarn run dev
# pr
$ npm run dev
```

### 发布ng-seed
ng-seed一键发布    
```bash
$ yarn run seed
```

生成发布日志  
```bash
$ yarn run seed:changelog
```

生成jsdoc  
```bash
$ yarn run seed:jsdoc
```

生成authors  
```bash
$ yarn run seed:authors
```

更新gh-pages  
```bash
$ yarn run seed:site
```
