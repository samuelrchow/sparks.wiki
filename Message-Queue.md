# MQ概述
在计算机科学中，消息队列（Message queue）是一种进程间通信或同一进程的不同线程间的通信方式，软件的贮列用来处理一系列的输入，通常是来自用户。消息队列提供了异步的通信协议，每一个贮列中的纪录包含详细说明的数据，包含发生的时间，输入设备的种类，以及特定的输入参数，也就是说：消息的发送者和接收者不需要同时与消息队列交互。消息会保存在队列中，直到接收者取回它。（来自维基百科)
消息队列有很多开源实现，目前重要的参与者包括RabbitMQ,Kafka,来自阿里的RocketMQ在国内市场也占有一席之地。

# RabbitMQ
## 主要特性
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
