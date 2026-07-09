# 三宇管理系统 (sanyu-admin)

> 基于 Vue3 + Ant Design Vue 的后台管理系统，帮助你快速搭建一个完整的后台管理框架，助各位前程似锦。

## 项目地址

- 前端仓库：[https://github.com/wy1264/sanyu-web](https://github.com/wy1264/sanyu-web)
- 后端仓库：[https://github.com/wy1264/sanyu-services](https://github.com/wy1264/sanyu-services)

## 功能介绍

- 角色管理
- 日志管理
- 菜单管理
- 用户管理
- 字典管理
- 暗色主题适配切换
- 现支持2种布局方式，未来会支持更多常用的布局已经在规划中～
- 支持适配主题色、色弱模式、灰色模式
- 支持4种路由过渡动画
- 支持国际化，内涵轻松适配各种语言的方案
- 支持权限控制
- 支持路由缓存
- 支持菜单外链、内嵌自定义
- 支持两种标签栏定制

## 技术栈

### 前端

- Vue3js
- Ant Design Vue
- Axios
- Pinia
- Less

### 后端

- Java Spring Boot
- Mysql
- Lombok
- Mybatis-plus
- JWT

## 组件封装以及三方插件

> 本项目为了简单好用，并没有什么过渡的封装组件，为了更好的适配主题更改，只写了几个布局包装的组件。需要什么组件全凭你自己定义。

- 初衷是为了更好接受框架，并没有因为什么乱七八糟的东西，等后面如果用户需要的时候再封装。

```json
// package.json
 "dependencies": {
    "@vueuse/core": "^14.1.0",
    "ant-design-vue": "^4.2.6",
    "ant-design-x-vue": "^1.6.0",
    "axios": "^1.13.6",
    "dayjs": "^1.11.19",
    "lodash": "^4.17.21",
    "nprogress": "^0.2.0",
    "pinia": "^3.0.4",
    "simplebar-vue": "^2.4.2",
    "vue": "^3.5.25",
    "vue-clipboard3": "^2.0.0",
    "vue-router": "^4.6.3",
    "vue3-colorpicker": "^2.3.0"
  },
```

## 项目运行

```bash
# 安装依赖
npm install

# 开发模式运行
npm run dev

# 打包构建
npm run build

# 预览构建结果
npm run preview
```

## 环境要求

- Node.js ^20.19.0 || >=22.12.0
- npm 或 yarn