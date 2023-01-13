打包部署流程
package.json脚本
Npm run dev-start：run-p server:test dev:test type-check
run-p：并行运行多个npm脚本
nodemon：随时监听文件的变更，自动重启node服务
server命令
"server": "NODE_ENV=test  nodemon --inspect=9239 --ignore server/build -e tsx,ts,js,json,yaml -w config -w server -x node server/server.js"
--inspect 调试端口？
 --ignore server/build：nodemon忽略server/build文件的变动
-e 注册一个需要监测变化的文件类型
-w 注册一个需要监测变化的文件/文件夹，可以进行多次注册
-x 执行命令，并在文件变动后重新执行
node执行server/server.js文件
执行该文件，做了什么？
- 启动一个web服务器：通过const app = new Koa(); app.listen(3000)
Koa 是一个基于nodeJs封装的HTTP服务器框架，可以在服务启动后处理http请求
使用原生的http.createServer()来创建一个http服务是难以维护的，所以出现了Koa框架
- 判断什么请求路径，返回什么，是返回文件？还是返回数据？
返回数据格式由响应头中的content-type决定
由koa-router处理
router.all(请求路径，处理方法） 可以给不同的请求路径指定处理方法
使用glob找到server/controller下所有文件路径，并遍历，设置【请求路径】由【对应的文件路径的文件】处理
请求json数据的路径由api开头，在处理方法中使用ctx.body = 设置返回数据
请求页面的路径，在处理方法中使用 ctx.render('replay-room', 数据) 设置返回数据
- 为什么ctx.render返回的是html文件
由koa-Nunjunks-2处理
nunjunks是模板引擎，将变量值替换文件中的{{变量}}，并返回字符串
koa-nunjunks-2是对nunjunks的简单封装，主要是为ctx赋值render方法
render方法中设置ctx.type = 'html'; ctx.body = 渲染后的字符串;
ctx.type 是设置响应的 Content-Type，所以ctx.render返回的文件为html
如何通过render的第一个参数（replay-room）找到对应的模版文件
我们给nunjunks配置了path: path.join(__dirname, '../build/app'),所以是在build/app文件夹下找
build/app中是我们打包好的模版文件，怎么处理的，后看
nunjucks.configure('views', { autoescape: true });
let result = nunjucks.renderString(
    "hello {{name}}", {name:'<span>士</span>大夫'}
)
nunjucks.configure('views', { autoescape: true });
let result = nunjucks.render('index.html', { foo: 'bar' });
result为字符串

- serverRender
ctx.render又被我们包装了一层，用来处理服务端渲染
如果我们想要使用ssr，那么传递isSsr为true，否则false
数据中加入commonData
如果isSSR为false，直接使用koa-nunjunks-2的ctx.render
如果isSSR为true，那么
找到build/server中的loadable-stats.json，在用请求的path来获取
找到build/app中的loadable-stats.json，在用请求的path和common来获取
其他的中间件：
Logger 负责控制台的请求相应打印？
Bodyparser 这个中间件可以将post请求的参数转为json格式返回
multer 用于处理文件上传请求
setQueryToCookie  将每次请求的platform存储在cookie中，下次请求cookie会被覆盖？
commonData 将每次请求的常用信息存储在ctx.commonData中，供之后使用
checkLogin 判断当前用户是否已经登录（用户中心），并将userInfo绑定到ctx对象，之后可以通过ctx.userInfo.uid来判断用户有没有登录
Fetch 给ctx赋值fetch方法 用于之后可以通过ctx发送请求
bindMobile 判断是否需要进入业务的绑定手机号页面: 用户中心的uid下没有mobile，则需要请求ab接口（该接口内后端会做是否已经留存过的逻辑处理）判断是否使用业务的绑定手机号页面
checkInternalUser  请求接口来查询是否为内部人员
wechatAuth 获取微信授权用户的用户信息，并赋值给wechatInfo
wechatBindWacai 用户微信授权后将其信息与挖财uid绑定， 若接了用户中心的微信自动授权登录，该中间件依然可以保留
wechatInfoUpload 微信授权后信息上报给后端，用于虎鲸碰撞
nunjucks 为 koa 应用提供页面渲染功能 通过创建 koa-nunjucks-2 实例会返回一个中间件，使用这个中间件会让上下文获得一个渲染方法 render，然后后续可以通过ctx.render来进行页面渲染
serverRender  获取用于渲染的页面文件
error 捕获页面错误，如果错误就 ctx.render('error‘）页面




用node 将一部分初始数据请求放在node端，所以props初始会有值
不用node 数据请求全部在浏览器端
这与ssr没有关系，只是架构方式不同
当引入了ssr的概念
后端直接返回渲染后的页面，不需要js的执行，html中就是有初始数据的
但是还是要执行js，为这些html元素添加方法
不管是react、angular、vue 都是执行完js后再修改html的，如果不执行js，那么得不到html


ReactDOMServer在服务端将 React 组件渲染成静态的（HTML）标签
dev命令
"dev": "NODE_ENV=test nodemon -w config -w scripts -x node script/server.js"
node执行script/server.js文件
执行该文件，做了什么


webpack及相关配置


node端的部署



