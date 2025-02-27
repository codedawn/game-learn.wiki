项目描述：共斗服务器使用Java ，Netty实现高性能网络通信。Web服务器使用PHP，数据库Mysql，进行了分表分库。缓存使用Memcache和Redis。

1.为减轻写日志对数据库的压力，实现事务级别本地写日志，有效分流了日志写入。
修改事务底层的实现，让其支持数据库事务回滚的同时支持日志回归和提交，日志先加入一个队列，提交事务时才批量刷入日志提高性能。然后本地日志上传到阿里云日志。

2.为什么游戏配置使用memcache，用户数据使用redis
因为memcache在简单kv缓存的性能比redis好，游戏配置每次更新都要清楚，redis中的用户数据不用，并且redis支持持久化Rdb和Aof，和更丰富的数据结构

3.试炼排名实现
redis实现排名，是隔一段时间定时生成新排行榜，进行了分页，对第一页进行了缓存。因为玩家有可能作弊，所以在公布排名之前要进行玩家作弊筛查，拉入黑名单的玩家不会计入排名，防止作弊玩家进入榜单。是通过一个脚本定时筛选新记录插入到redis更新排行，然后生成一条排行汇总插入到mysql。

4.内容指南
实现新的任务，每次触发相关操作会携带对应的参数，匹配监控了相关参数的任务，根据参数推进任务的进度。直到完成任务触发发放任务奖励。

5.共斗机器人推荐。
通过评估玩家阵容的完整性、配置表对应的阵容搭配、属性和战斗评分。评选出一定评级的机器人阵容，加入到Redis中，随机推荐给玩家。从头插入，Trim定期清除，只保留前n个机器人。

6.在研项目通过设计单Reactor多线程模型实现高效请求处理，并负责阵容编队开发。
用户请求到达后，往一个并发队列插入一个请求事件，然后一个线程会不断循环消费并发队列的请求事件，将请求派发给线程池进行处理请求。因为Reactor线程全程是无阻塞的，所以十分高效。
阵容编队，一行一个英雄，自动上阵英雄。

7.Boss技能
百分比减伤技能，对boss完成试炼增加连击数，没完成boss就加一个某个属性抗性buff，小怪的伤害会共享到Boss

8.DotNetty性能测试截图
![image](https://github.com/user-attachments/assets/014b4950-325b-4ef4-b389-d8f337042bbf)
![image](https://github.com/user-attachments/assets/7159daa4-089e-4be8-bf9e-e3ad3317b612)

9.QMDotNetty性能测试截图
![image](https://github.com/user-attachments/assets/b55969dd-9b2d-4e6f-aea5-6ea7f4b0cdd3)
![image](https://github.com/user-attachments/assets/c019d5e5-908d-4bda-be0b-69ef476fae4d)


10.改造雪花算法
根据消息Id时效性比较短的特性，改造雪花算法，可以缩短时间戳，扩充WorkerId，实现消息Id携带UUId等唯一性信息。

11.并发集合
c# ConcurrentQueue
https://cloud.tencent.com/developer/article/1614504
采用数组加链表分段设计，一个链表节点是一个数组。使用while循环不断尝试插入，也就是乐观锁。取数据时自旋加CAS不断尝试取数据，如果尝试到所有段都没有数据就return false
获取count，先获取head和tail在遍历中间frozen的，然后所有段加起来就是count。跨段时会加锁，其它都是无锁

c# ConcurrentDictionary
https://www.cnblogs.com/brookshi/p/5583892.html
获取值时，可以同时删除，删除的节点不会马上断开下一个节点的，避免获取值时链表中段
tryAdd时，while重复去尝试在table引用不变的情况下获取分段锁，因为在获取锁的过程中，可能会resize，resize过程中需要先获取第一个锁，这时候还可以插入旧的表，然后获取其他所有锁，进行重新hash。

java的ConcurrentHashmap是每个桶都会锁，但是会有锁升级，最开始是偏向锁，然后轻量级锁，重量级锁

Concurrentqueue但是cas无锁

12.上线项目的积累
分表分库，请求限流、接口幂等性实现，user_lock确保数据一致性，mq削峰填谷。
通过apicount实现幂等性。



