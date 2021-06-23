欢迎查看Code View Wiki，这里记录了软工课程实践的文档以及开发过程中的一些文档。以下是对项目架构的简单介绍。
## 软件架构
分为前后端，前端使用vue，后端使用nodejs。

参考文档：

[Vue 3](https://v3.cn.vuejs.org/guide/introduction.html)
[Node.js](https://nodejs.org/zh-cn/)

### 前端

使用vue-cli初始化工程，基于vue3，组件库采用[element-plus](https://element-plus.gitee.io/#/zh-CN)。

代码编辑器使用[Monaco Editor](https://microsoft.github.io/monaco-editor/index.html)

网络请求使用[axios](https://github.com/axios/axios)

### 后端

使用框架[expressjs](https://expressjs.com/zh-cn/starter/installing.html)搭建后台。

后台接口单元测试使用
- http测试[SuperTest](https://github.com/visionmedia/supertest)
- 单元测试框架[Mocha](https://mochajs.org/)
- 断言库[Should](https://shouldjs.github.io/)
