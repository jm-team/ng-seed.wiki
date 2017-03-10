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

#### config/
1. address.config.js - 配置项目依赖服务器地址
2. build.config.js - `assetsPublicPath` - 配置引用资源的位置，用于配置CDN地址，读取address.config.js配置项 `CDN_ADDRESS`
3. build.config.js - dev `devServer` - webpack热更新服务器配置，用于配置host访问地址，端口，服务接口反向代理(解决跨域问题)
4. build.config.js - build `debug` - 用于配置调试压缩后的代码，true为开启调试模式，浏览器开发工具可查看到未压缩代码
5. build.config.js - echarts enabled - 是否啓用echarts模塊

#### dist/
1. dist文件夹将放于CND服务器，所有引用dist目录下资源的地方，都需要可以动态配置域名：  
1.1. webpack设置publicPath打包时添加  
1.2. angular自定义filter 给资源地址加`CDN_ADDRESS`前缀：cdn  
2. dist/entry/index.html - 为SPA唯一入口文件，也是服务器上唯一的一个文件，因为其他文件都放于CND服务器上
3. dist/img/sprite - 该文件夹为雪碧图合成临时文件夹，可以忽略。webpack在生产环境下会重新生成添加hash的图片
4. dist/dep/ie8supports.js - 目前为卖塑郎项目打包后的文件，用于兼容ie8、9，比较固定一般不会更改。

#### doc/
1. api.md - RESTful API设计规范的demo
2. nginx.conf - nginx配置，用于在本地测试生产环境下代码
3. server.js - Prerender.io的服务器配置，用于解决前台页面SEO的问题。注意单线程
4. specification.md - 为angular项目规范

#### src/
1. css - 推荐使用sass来模块化css文件，css用到了postcss来实现雪碧图、autoprefixer兼容css3
2. dep - 建议根据文件功能及来源分目录
3. entry - index.html SPA入口文件，百度统计脚本放于页面底部
4. img - sprite 雪碧图目录，在此文件夹下的图片将合并，子目录会单独合并为一张图片
5. js - js目前根据功能进行目录划分，后期将考虑根据组件划分    
5.1. app.js - 配置项目使用常量、页面路由    
5.2. entry.js - 页面入口js文件，用于引入页面使用的样式，脚本   
5.3. 文件夹按angular功能划分为 `controller/ directive/ filter/ router/ service/`  
5.4. component - 提取公用ng组件，方便后续代码维护与复用

6. mock - json文件  
6.1. 用于开发阶段模拟接口数据  
6.2. 在前端固定将来会开发成接口的数据  
7. page - 页面目录结构需与js/router目录相互统一，common为公用指令模板目录。
8. 注意一级子目录结构不可随意修改，二级子目录可根据项目复杂度设置多级目录

#### webpack
1. webpack.config.js - webpack通用配置项，根据开发、生产环境配置`./config/build.config.js`添加文件hash
2. webpack-dev.js - 提供开发环境热更新服务，指定vendor模文件名为vendor.js，将不包含hash
3. webpack-production.js - 生产环境打包，打包前删除dist目录，启用文件压缩混淆，未指定vendor模块文件名，将包含hash  

## 注意事项（坑）
### svn git 使用细节
1. .idea 文件夹需要设为ignore，避免影响到其他开发人员的WebStorm面板
2. node_modules 文件夹需要设为ignore，该文件夹包含文件过多，应由开发人员本地安装

### webStorm 使用细节
1. webpack热更新需要将自动保存功能取消，setting> system setting > use "safe write"
2. node_modules文件夹包含文件过多时，WS会卡死 需右键将该文件夹Mark Directory As > Excluded

### webpack热更新配置
1. build.config.js - `host`修改后不可随意提交，会导致其他开发人员更新后无法启动
2. build.config.js - `port`多个项目启动时注意设置不同端口
3. build.config.js - `debug`dev模式下，开启调试后热更新会异常的慢

### 技术架构要求
1. 前台网站**整站**必须做图片懒加载
2. 项目所有依赖的静态资源**必须**从cdn服务器获取
3. 网站页面加载顺序，**公共底部**等不应在内容显示之前提前显示
4. 搜索页面url**必须**保存搜索条件  
5. 所有的网站在pc和手机浏览器能**正常访问**
6. ~~项目代码自动打包上线-合并请求~~ 工具实现

## FAQ

### `npm i` 安装失败或者太慢

使用淘宝镜像[cnpm](https://npm.taobao.org/)安装
```bash
$ npm i --registry=https://registry.npm.taobao.org
```

---
### ~~webpack热更新太慢 大于10s~~

build.config.js debug参数是否为false。开启sourceMap将会生成大量map文件导致代码热更新过慢。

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