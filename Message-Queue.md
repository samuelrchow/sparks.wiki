# MQ概述
在计算机科学中，消息队列（Message queue）是一种进程间通信或同一进程的不同线程间的通信方式，软件的贮列用来处理一系列的输入，通常是来自用户。消息队列提供了异步的通信协议，每一个贮列中的纪录包含详细说明的数据，包含发生的时间，输入设备的种类，以及特定的输入参数，也就是说：消息的发送者和接收者不需要同时与消息队列交互。消息会保存在队列中，直到接收者取回它。（来自维基百科)  
消息队列有很多开源实现，目前重要的参与者包括RabbitMQ,Kafka,来自阿里的RocketMQ在国内市场也占有一席之地。

# RabbitMQ
RabbitMQ是实现AMQP（高级消息队列协议）的消息中间件的一种，最初起源于金融系统，用于在分布式系统中存储转发消息，在易用性、扩展性、高可用性等方面表现不俗。
## 主要特性
* 异步消息  
支持多种消息协议，消息投递确认，灵活的路由规则，多种exchange类型。  
* 分布式部署  
支持分布式部署，cluster部署方式支持CP，federate部署方式支持AP。  
* 企业级  
以插件方式提供认证和鉴权，内部支持TLS和LDAP，轻松部署到云环境。  
* 管理与监控  
提供友好的UI，命令行及Http API来管理和监控RabbitMQ。  
* Tools/Plugins  
灵活的插件机制可实现更多功能扩展。 
   
## 核心概念
* Producer  
消息生产者
* Consumer  
消息消费者
* Exchange  
消息接收和路由组件，分为direct, topic, fanout和headers四种类型
* Queue  
消息队列
* Route  
按规则将消息由Exchange转发到绑定的Queue  

## 场景应用
* 需要处理遗留协议，如 STOMP, MQTT, AMQP, 0-9-1.  
* 单一消息能细粒度控制一致性，或确保生产、消费结果
* 复杂的路由消息到消费者
* 应用需具备pub/sub，p2p请求回复消息能力的复合变形的能力
* 有限的吞吐(10K/s)
  
# Kafka
Apache Kafka（下文简称 Kafka）是目前针对分布式消息传递或流数据的最流行平台。使用任意类型的数据（日志、事件等）且需要传输该数据的所有应用程序，以及可能在其组件之间转换数据的所有应用程序，都可以从 Kafka 中获益。
## 主要特性
* 可以让你发布和订阅流式的记录。
** 以时间复杂度为 O(1) 的方式提供消息持久化能力。
** 高吞吐
** 分区存储
** 水平扩展
** 高可靠性
* 可以储存流式的记录，并且有较好的容错性。
* 可以在流式记录产生时就进行处理。
## 核心概念
* Broker  
Kafka 集群包含一个或多个服务器，这种服务器被称为 broker
* Topic  
每条发布到 Kafka 集群的消息都有一个类别，这个类别被称为 Topic。（物理上不同 Topic 的消息分开存储，逻辑上一个 Topic 的消息虽然保存于一个或多个 broker 上但用户只需指定消息的 Topic 即可生产或消费数据而不必关心数据存于何处）
* Partition  
Partition 是物理上的概念，每个 Topic 包含一个或多个 Partition.
* Producer  
负责发布消息到 Kafka broker
* Consumer  
消息消费者，向 Kafka broker 读取消息的客户端。
* Consumer Group  
每个 Consumer 属于一个特定的 Consumer Group（可为每个 Consumer 指定 group name，若不指定 group name 则属于默认的 group）。
## 场景
* Streams需要复杂的路由, 吞吐量超 100K/sec ,
* 应用关心Stream历史， 至少一次，分区顺序敏感。消费端可以重放事件流。  
* Event sourcing, 模型变化触发一系列的事件
* 多stage的流水线Stream数据处理 ，并且流水线生成实时数据流程图。
* 相同的消息被多个消费者处理
* 高吞吐(>100K/s)
# 对比
Kafka独有的数据存储和实时流处理特性，RabbitMQ并不具备相应的功能，这里仅针对Kafka和RabbitMQ的消息队列的特性做对比。
# Spring Cloud Stream
## Programming Model
### Binder
### Binding
### Message
### Event Routing
### Partition
## RabbitMQ示例
### Message-driven(Asynchronous)
### Poll(Synchronous)
### Direct, Header, Fanout
### Reactive
### Consumer Scaling
### Trigger by external event
### Partition
## Kafka示例

# 参考  
RabbitMQ官方网站：https://www.rabbitmq.com。  
Kafka官方网站：https://kafka.apache.org。  
Spring Cloud Stream官方文档：https://cloud.spring.io/spring-cloud-static/spring-cloud-stream/current/reference/html/index.html。  
Spring Cloud Stream sample code: https://github.com/spring-cloud/spring-cloud-stream-samples。