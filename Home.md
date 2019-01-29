欢迎了解rhine

1.rhine是什么？
<br/>它是一个分布式任务调度器，是quartz在分布式环境下的应用。

2.rhine是如何实现的？
<br/>基于zookeeper实现的，zk充当数据库的角色，存储任务的描述和策略；本质上是用zk实现的分布式锁，在集群多机环境下，只有一个节点能够获得job的执行权。

3.怎么使用rhine？
<br/>rhine的job部分是使用quartz实现的，为了实现一些统计的功能，定义了一个抽象类RhineQuartzJob（继承了quartz的job接口），只要实现job的execute方法即可完成任务内容，任务策略使用cron表达式，在策略管理器上注册一下即可，具体可以参考源码中demo。
<br/>
<br/>
整个rhine实现比较简洁，简单易用也是我所追求的。
