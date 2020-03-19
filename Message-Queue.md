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
   
## 场景
# Kafka
## 主要特性
## 场景
# 对比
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
