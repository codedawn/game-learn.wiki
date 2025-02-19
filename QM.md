1.启动app
  1. 执行pemole start，pomelo.js就会拼接参数，执行node app.js，默认是启动一个master，master的start方法会调用starter.runServers(self.app)，starter会启动其他的服务器。
2.Application.start
  1. loadDefaultComponents加载component配置
  2. appUtil.optComponents执行所有component的start方法
  3. 执行Application.afterStart
3.Application.afterStart

4.消息转发
  1. 监听socket的message事件，将回调函数参数中的msg进行decode
  2. handle方法传给server.js中的globalHandle
  3. globalHandle对msg进行parse获得route信息，dispatch方法根据route信息判断当前服务器能不能处理信息，不能就转发，不然使用doHandle处理方法，然后将dispatch方法包装成一个回调。
  4. 对消息调用beforeFilter方法，beforeFilter链执行完调用dispatch回调
  5. 如果处理消息的不是当前服务器，调用doforward通过rpc转发到远程服务器的msgRemoate的forwardMessage方法。然后调用server.js的handle（不是globalHandle）方法，对msg进行parse获得route信息，server.js中handle和globalHandle的区别是response的方式不同，globalHandle会继续转发或者是response方法回复一个返回体，handle处理的是rpc过来的，返回的是mqtt的返回体，所以传入doHandle的回调会不同。
  6. response方法会被调用两次，第一次是globalHandle传入的回调，第二次是doHandle传入的回调，相当doHandle调用的response方法会调用globalHandle给的回调，然后里面有response方法。response方法会区分isGlobal。globalHandle调用的response方法会发送消息。
  7. 如果触发error直接回调dispatch，dispatch方法判断error不为空，直接执行handleError方法，然后执行response方法。
  8. response方法中会调用一个回调，来自于调用globalHandle时传入的回调参数，会封装一个response，然后调用connector.js的send方法。response方法接着执行，会调用afterFilter，但是消息已经发送，所以afterFilter不会影响消息。
  9. send方法会encode发送的msg，然后调用dosend方法传给pushscheduler。
  10. pushscheduler用于调度消息发送,pushscheduler的实现有两个buffer和direct。
5.QM设计
暂时无法在飞书文档外展示此内容
暂时无法在飞书文档外展示此内容
  1. 具体功能实现component，由Application加载调度。
  2. component有三个生命周期：start，afterStart，stop
  3. connector组件是socket的一个上层封装，处理socket事件（连接，断开，接受、发送消息，调度其他组件维护连接信息）
  4. server组件是调度msg需要经过哪些流程或者是处理，filter、handle等最终得到一个response
  5. filter组件是对request/response进行一些前置(before)、后置(after)处理，before可以拦截消息，after阶段消息已经发送。
  6. 连接封装成Connection，然后传递给Connector处理，Connector维护ConnetionManager，Connector把Message转发给Server进行具体Fiter、Handle逻辑处理，Handler处理完之后。
  7. 有四种消息类型的消息，分别是request，response，notify和push，客户端发起request到服务器端，服务器端处理后会给其返回响应response;notify是客户端发给服务端的通知，也就是不需要服务端给予回复的请求;push是服务端主动给客户端推送消息的类型。
  8. Rpc能够实现执行远程方法像本地方法一样。
  9. 消息到达server后先生成一个routerInfo，用于判断下一步怎么处理
  10. 服务器push时，根据负载均衡提供一个方法获取用户在那台connector
  11. ServerDispatcher解析消息应该分发到什么server，LoadBalance是负责将消息负载到一个server集群中的哪个机子
  12. EventSystem实现事件系统
  13. push消息，直接给所有Connector服务器进行rpc
  14. SessionComp中的Session是Connection的上层包装，Session是Connector服务器持有，其他服务器持有的是一个映射，使用rpc进行对Connector中的真正Session进行操作。
  15. 客户端连接Connector时产生一个ISession，实现类是Session，其他服务器（简称服务器）收到Rpc时，利用Netsession创建一个RemoteSession，RemoteSession相当于Session的映射。
  16. RpcComp转发消息到指定IPEndPoint，因为只有Connector有原始的Session（或者Connection），所以其他server发放消息都是通过RpcComp（服务器消息目前就Response和Push，heartbeat除外）。
  17. DotNettyRPC序列化改成使用MessagePack，远程调用阻塞换成Async/await，RPCClient加入请求超时机制
  18. EventSystem和Filter支持Async/Await
  19. 增加router，实现router实现server服务器负载均衡
  20. 研究await调试方法,增加调试模式，增加simpleDebug模式，调试也可以使用vs条件断点进行多线程调试
  21. Connector服务器拥有Session，Server服务器通过RemoteSession映射到Connector，但是不能持有RemoteSession，因为Session会不断变化。可以重写SessionFactory定制一些session的行为
  22. 实现一个idgenerator

  23.实现不停服更新，启动不同版本的服务器，Connector根据版本进行切换实现无感更新。

  24.实现session在connector之间迁移
  25.server服务器支持直连，一般是战斗服务器有这个需求，demo 同步方式，根据每个人的同步数据，按照时间线一帧一帧执行进行还原，可能需要ecs，比较好进行数据的管理
  26.加入ecs，从et剥离
  27.将connector解析消息做优化，可以不解析消息，直接转发。


