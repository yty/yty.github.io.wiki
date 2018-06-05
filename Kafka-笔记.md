快速搭建：

https://www.cnblogs.com/flower1990/p/7466882.html

librdkafka的安装和使用

http://www.voidcn.com/article/p-vfnitgbs-bmq.html

如何在.net中使用Apache Kafka

http://baijiahao.baidu.com/s?id=1585923852407168643&wfr=spider&for=pc

kafka-net 和rdkafka
https://blog.csdn.net/bluetom520/article/details/54892959

***

**kafka关键点总结：**

Kafka cluster 一个或多个服务器的集合，每一台服务器称为broker(经纪人)。

producer 生产者——用于发布消息的组件。

consumer 消费者—用于检索或消费消息的组件。

ZooKeeper 一个用于在分布式环境中维护跨集群节点配置信息的集中协调服务。

相互之间通信使用tcp.

每秒可以处理100K消息

