前端基础知识：
JS（ES标准）

- ES6-8的特性
箭头函数（与普通函数区别）、class（与function创建对象的区别）、async-await（原理）
模板字符串、解构赋值、let const
内置对象：promise、map、set、iterator、generator、decorator
- JS原理：
  闭包（闭包应用场景） 作用域（对于块级作用域的理解与解释）、 作用域链、执行上下文 
  原型链（继承的实现方式）
  this指向
- 自己实现：
new、call、apply、bind、promise、防抖节流、链式调用、柯里化求和、jsonP、数组的reduce、instanceof、flatten函数、流程控制sleep
- 常见操作：
判断数据类型、判断数组
深拷贝 浅拷贝的多种方式
对数组、对象、字符串的处理，例如数组去重、深拷贝、各种遍历的区别、取交集
循环对比、中断循环
- 其他问题：
浮点数计算精度问题：0.1+0.2不等于0.3，怎么解决
大数精度丢失问题，怎么解决，大数相乘的解决方案
js引擎垃圾回收、内存泄漏，哪些操作会导致内存泄漏
立即执行函数与定义一个函数 然后立马调用 有啥区别
null undefined '' [] {} Object.create(null)区别
setInterval存在的问题及如何解决
CSS
- CSS3新特性
flex、transform、transition、animation
- 选择器
优先级（权重）
- 布局方式：
正常布局：盒子模型 、BFC、inline-block元素之间间隙、外边距合并
float、position、flex、transform、table、grid
- 代码实现
水平垂直居中 三栏均分、左固定右边自适应、圣杯布局、瀑布布局
元素高度是宽度的一半
三角形、圆形
实现一个loading
- 各种单位区别 px rem等（移动端适配方案）
- css模块化原理，优缺点
- 对比js动画与css动画
- 如何获取弹幕宽度

HTML
- HTML5 新特性 
新标签（canvas、video、audio）可拖动元素
- <!Doctype>有什么用
- meta
- link 
- script defer async
- 行内元素、块级元素 都有哪些及区别（与css相关）
- iframe
web api（浏览器提供的接口，可以让开发者使用js语言去让浏览器做事）

ajax
web worker
websocket、websocket线程回收机制
localStorage、sessionStorage、cookie
webGL
web components / shadowDom
canvas
Event 事件顺序 冒泡捕获 阻止冒泡、有很多不能直接使用的接口 例如GlobalEventHandlers，怎么区分
dom
bom
cssom
requestFrameAnimation
判断页面可见性
优雅的做文件上传与下载
浏览器工作
- 为什么js设计成单线程？单线程多线程区别？进程与线程区别
- event loop 宏任务与微任务
- 同步与异步区别？哪些api是异步的 promise async await xhr setTimeout
- 从输入url到页面展示的流程：
  - 浏览器渲染机制、重排与重绘 
  - 浏览器中执行一段JS代码时做了什么，越详细越好 
- session cookie token localStorage sessionStorage的区别
- 跨域、跨域如何携带cookie
- 浏览器两个tab 之间如何通信？
HTTP 及 网络
- http缓存策略，对应头部
- 常见的请求头、响应头、状态码
- 请求方法与区别 get post put delete options （option请求作用）
- https（为什么更安全）、http2（多路复用缺点）、http 3.0
- http与tcp 的关系，tcp与udp区别，tcp 可以建立多个连接吗
- TCP三次握手，四次挥手，为什么要
- DNS 查找过程
- cdn缓存策略

ssl、网络协议优化、SEO搜索引擎优化
---
H5开发
1px问题
屏幕兼容
iphoneX兼容
图片兼容
与pc端的区别
还有什么？？
---
前端工程化
模块化
- 模块化介绍
- ES6 module CommonJs AMD 区别
- 动态加载方式
- css模块化的实现（组件私有）以及优缺点
框架
- 框架对比，四大框架主要思想（AngularJS、Angular、Vue、React）
react
- react hooks与 react class component的区别、为什么设计hooks，有哪些优化点
- hooks原理
- 虚拟dom、dom diff算法（react diff 与 vue diff的区别）
- react hooks 如何避免组件重复渲染
- setState是异步还是同步、如何立即获取改变后的状态
- setState后发生了什么 https://zhuanlan.zhihu.com/p/65627731
- useEffect 和 useLayoutEffect 区别
- key 的作用
- react内部怎么区分多个usestate
- mobx 实现原理、redux 的原理、
- mobx 和 redux 区别？
- redux 做状态管理和发布订阅模式有什么区别
- React是如何在每次重新渲染之后都能返回最新的状态
- react fiber?
- react 生态搭配
- 生命周期
- usestate为什么不能放条件判断中
- react异常处理
- 为什么需要合成事件
- proptypes与ts对比
react函数组件与普通函数区别
React设计思想
全局状态管理
组件间传值
路由实现原理 hash和history的区别
其他框架
AngularJS、Angular、Vue双向绑定原理
MVVM
常用开发工具包
- webpack：
  - 构建过程
  - 常用loader、常用plugin、如何开发
  - 热更新原理
  - 常用配置
  - 优化打包速度、优化包体积大小
  - Webpack-dev-server 原理、配置
  - Tree shaking
  - 动态加载如何打包
- babel：
  - 常用plugin、常用preset、如何开发
  - babel原理、AST介绍
- Eslint、Prettier
  - 常用插件
- Typescript的介绍
  - Interface type对比
  - any void never unknown 区别？
  - 泛型是什么? 使用场景
  - react中使用interface 和 PropType 区别
- less、sass
- 单元测试
- git-hook husky

日期与金额 Moment dayjs bignumber numeral lodash
node
- 服务器框架 Koa express egg？
- 用node做过什么？
- node调试方法、项目调试方法
- 介绍node的一些模块
node创建服务
node处理文件
node单线程
开发工具
- 代码版本管理工具 git
- node包管理工具 npm、yarn的区别、package.json介绍
- 开发npm包、npm发布
- 开发者工具 浏览器
  - chrome的使用方法，有哪些高端玩法
  - 如何定位内存泄漏
  - 动态效果的debugger（setTimeout）

---
优化
- 性能优化：
  - 如何查看性能指标
  - 避免内存泄漏
  - 大量图片加载
  - 首屏优化、减少白屏时间
  - 动画性能
- 兼容问题：
  - 移动端如何兼容屏幕
  - 兼容不同浏览器（chrome safari ie？）
- 网站安全：
  - 有哪些维护网站安全的方法 
  - 常见的Web安全问题，怎么防御
解释一下：csrf 和 xss，怎么防止 csrf 和 xss
  - 浏览器的同源策略，跨域解决方案，可以用来跨域的标签有哪些
- 开发效率:
  - 为了提高可读性，可用做哪些工作？
  - 团队开发规范
  - tamperMonkey是什么
- 用户体验：
  - 页面不闪，用灰色背景撑起图片位置
- 网站稳定性
  - 项目容错？代码容错？应该做到哪种程度 容错可以有很多种程度
  - try-catch的应用（应该是很有用的东西）
  - 怎么保证后端服务稳定性，怎么做容灾
  - 代码健壮性，防止出bug
https://mp.weixin.qq.com/s/xRGWGeNujk88_9cemYK5-g
https://blog.csdn.net/m0_38072683/article/details/79603180
  所谓“健壮”，即最基本的兼容性处理、边界处理，异常处理、用户输入校验。很多时候，需求方不会明确告诉你这些逻辑怎么处理，但并不意味着你不需要处理
异常情况下，是否要抛出 Error，或 console.error 自己定的错 怎么抛出

---
其他
- 微信
  - 微信小程序
  - 微信授权
  - 微信、支付宝支付
- 跨平台？
  - html嵌入android和ios app
  - html嵌入小程序
- 跨端开发？
  - 屏幕适配解决方案
  - ios 刘海屏问题如何解决
  - 移动端web开发 需要注意哪些问题、移动端适配方案有哪些
- 设计模式
  - mvc和mvvm有什么区别？
  - 如何实现观察者模式
  - 工厂模式
  - 单例模式
  - 策略模式
  - 为了易拓展 需要做哪些、功能单一 互相独立 互不影响？
  - 什么是纯函数、高阶函数、函数式编程，什么是副作用
- 登录
  - 登录流程
  - 多个Tab共享状态、登录后其他自动刷新
- 埋点：
  - 介绍
  - 全局错误拦截 全局点击事件拦截 自动补充数据（修改xhr）
- 部署
  - docker是什么
  - nginx配置
- ssr服务端渲染
  - 为什么需要服务端渲染
  - 如何实现
- 一些独立问题
  - md5加密方式
  - base64
  - 正则
  - nest nuxt next redux zone rxjs weex flutter都是啥
  - 1px？？？
  - graphql https://www.zhihu.com/question/264629587
  - 大文件上传
  - 长列表优化 虚拟列表如何实现
  - 页面有弹窗 页面随弹窗一起滚动问题
  - 安卓文字垂直居中问题
  - 资源预加载方案
  - 安卓键盘弹出遮住输入框问题
  - h5 与 客户端通信方式
  - 如何实现页面多个主题颜色
  
- 生产问题处理
- 微前端

- 算法
  - 算法：时间复杂度、空间复杂度、动态规划算法
  - 版本号比较大小 例如：4.2.1 > 3.2.0 > 2.3.0-rc > 2.3.0-beta > 2.3.0-alpha > 2.3.0
  - 判断一棵二叉树 是否是平衡二叉树？
  - 判断 二叉树是否是对称
  - 二叉树中序遍历
  - 二叉树的公共祖先节点
  - 判断链表是否有环
  - 查找链表的中间节点
  - 反转链表
  - 快速排序
  - 因式分解
  - 两数之和
  - 螺旋数组
  - 括号匹配
  - 数组去重
  - 查找数组中出现两次的元素
  - 数组索引随机
  - 数组中1到100 删除一个数  顺序打乱 如何查找
  - 顺序数组中查找元素  多个相同元素 查找最左最右的索引
  - 实现图片分个下载 1s无效应则为失败
  - 二维数组中查找元素
  - 广度优先遍历 对象嵌套
