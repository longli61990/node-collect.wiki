### node中间件

1. stsSync  fs.exists 函数的同步版。检查指定路径的文件或者目录是否存在。
2. shortid 用于创建不重复的且对Url友好的唯一字串ID https://github.com/dylang/shortid
3. Axon 基于zeromq思想的 面向消息的socket库 https://github.com/tj/axon<br>
4. request 易用的HTTP请求库 https://github.com/request/request<br>
5. async 改变nodejs多层的回调的变成瀑布流模式，提供丰富的函数处理各种情况，也可以在browser端使用。 https://github.com/caolan/async<br>
6. os.totalmem() 返回系统内存总量<br>
7. lodash 提供很多实用js的函数，而且模块化，分类非常清楚，支持nodejs与browser端 https://github.com/lodash/lodash<br>
8. chalk 定制控制台日志的输入样式，可以非常的个性化 https://github.com/chalk/chalk<br>
9. Handlebars Js模板引擎，支持nodejs与browser端，预编译模式，Logic-less template的思路。最终选型这个模板引擎 https://github.com/wycats/handlebars.js/<br>
10. hoek 又一个实用的工具函数库 https://github.com/hapijs/hoek ，里面针对object的操作函数很实用<br>
11. 出现npm WARN unmet dependency警告，删除安装出错的包，再次运行npm install<br>
12. joi：校验数据，特别适合对客户端提交的数据进行校验，https://github.com/hapijs/joi ，提供非常丰富的函数https://github.com/hapijs/joi/blob/master/API.md<br>
13. blessed：非常酷的node.js 的高级终端接口库，在终端上实现可交互的界面。https://github.com/chjj/blessed  http://www.oschina.net/p/blessed<br>
14. Moment.js：提供丰富的功能来处理日期和时间，与时间相关操作用这个组件基本都可以搞定了，http://momentjs.com/<br>
15. dnode：性能不错的rpc组件 https://github.com/substack/dnode<br>

### 日志

* 日志切割：https://github.com/hezedu/log-master

* log4js：https://github.com/nomiddlename/log4js-node

* bunyan：https://github.com/trentm/node-bunyan

* morgan：https://github.com/expressjs/morgan（express推荐）