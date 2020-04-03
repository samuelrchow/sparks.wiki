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
  * 以时间复杂度为 O(1) 的方式提供消息持久化能力。
  * 高吞吐
  * 分区存储
  * 水平扩展
  * 高可靠性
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
RabbitMQ和Kafka都有自身的优点和缺点，从多个维度对比两者，让我们可以更清晰理解两者的优劣势，易于判断谁更适合你的业务，使用时需要规避的风险。  
Kafka独有的数据存储和实时流处理特性，RabbitMQ并不具备相应的功能，这里仅针对Kafka和RabbitMQ的消息队列的特性做对比。  
* 协议  
RabbitMQ支持多种消息协议，AMQP/MQTT/STOMP，默认实现AMQP 0-9-1，这意味着可以随时被实现相同协议的消息队列组件替换。同时，也可以适用于多种场景。Kafka则使用了自身协议，目前为止不存在可以被替换的情况。  
* 分布式  
Kafka从最初开始就是分布式架构，天然支持数据分区，多副本存储，但是集群状态需要ZK来协调管理。RabbitMQ支持集群，多副本存储，或者单副本存储，多节点访问。另外还有Federation和Shovel等模式，提供更多选项。  
* PUSH or PULL  
默认情况下，RabbitMQ将消息push到消费者，小心设置prefetch limit有时相当重要。RabbitMQ也支持pull模式，不过这不是它的强项，我们推荐不要使用它。Kafka使用的是pull模型，消费者从offset批量读取数据。  
* 伸缩性  
两者都支持以不同方式扩容，比如调整消费者的能力，Broker的能力，更多的节点。在使用RabbitMQ时，如果消息的生产远远超过消费的速率，当达到百万级别的消息无法及时被消费，最终RabbitMQ会溢出并挂掉。这时增加消费者的实例，可以有效缓解RabbitMQ的压力，生产高峰过后，再缩减消费者的实例。对于Kafka来讲，需要开始就设计好topic patition，消费者的的扩缩容并不影响Kafka的吞吐量。  
我们再来看Broker的伸缩能力，更多的节点并不能总是提高RabbitMQ的性能，简单的办法是为单个节点配备更多的CPU和内存。而Kafka在设计之初就强调了水平伸缩的能力，更多的节点和更多的partition都意味着更好的性能，更轻松的在线扩容。
* 路由  
RabbitMQ提供多种路由方式，direct, topic, fanout, and header exchanges。不需要额外的代码，简单的配置就可以实现更复杂的路由规则。本质上是Routing Key来决定路由规则，direct是单值完全匹配，topic是单值复杂匹配，Fanout是忽略Routing Key默认都匹配，Headers是忽略Routing Key，由多个Argument组合匹配。  
Kafka不直接支持路由，topics以固定的顺序被分拆到不同的partition上。可以通过Consumer Group和Topic来实现路由，即consumer group订阅topic的不同的offsets。Kafka streams支持动态路由，可以实现类似的功能。  
* 可靠性  
RabbitMQ设计之初就强调严格的可靠性，消息的接收、发送和消费完成之后的删除都有完整的语义支持，这也在性能上付出了相当大的代价。Kafka则使用更宽松的设计原则，消息的传输保障机制分为三类：at most once(消息有丢失), at least once(消息有重复)和exactly once，中期exactly once支持得并不友好
* 消息确认  
Ack是通信进程发送的确认信号，例如已经发送或处理的收据。在生产环节，RabbitMQ和Kafka都支持生产者的确认，确保消息已经发送到Broker。在消费环节，Broker需要确认消息是否已经被接收或处理，这时，客户端可以在接收后发送ack，或者处理完成后发送。  
RabbitMQ可以在发送完成后自行确认，也可以等待消费者手动发送ack。同时，也支持消费者在处理失败时 nack (negative acknowledgement)，将消息返回到最初的队列。  
Kafka为partition中的每条消息维护offset，committed position就是最后的offset，会被保存。消费者失败并重启后会恢复到这个offset。Kafka的消费者可以周期性提交offset，也可以手动提交。
* 消息存储  
RabbitMQ可配置是否持久化消息，持久化选项会对性能产生负面的影响，尤其是消息堆积严重时，可能会导致RabbitMQ宕机。而Kafka则持久化所有消息，通过分区合理规划存储和消费。同时采用顺序写入磁盘的方式来存储消息，使用Linux的sendfile来提高消息读取的效率，所以，即使存储的消息不断增长，也不影响Kafka的性能。  
RabbitMQ的消息在消费完之后，会从队列中删除（手动或自动）。而Kafka则根据存储的消息体积和时间来判断在什么时机删除消息。  
* 分区  
RabbitMQ不存在分区的概念，这也是RabbitMQ的性能瓶颈之一。RabbitMQ的插件Sharding，通过简单的手段模仿了Partition的概念。

# Spring Cloud Stream
## Programming Model
Spring Cloud Stream已经为典型的消息交换契约提供了绑定接口，其中包括：
* Sink：通过提供消费消息的目的地来标识消息消费者的契约。
* Source：通过提供将生成的消息发送到的destination，来标识消息生产者的契约。
* Processor：通过暴露两个使用和产生消息的destination，封装了Sink和Source契约。
### Binder  
Binder是负责与外部消息传递系统集成的组件，提供必要的配置和实现以促进与外部消息传递系统的集成。这种集成负责连接，委派和与生产者和消费者之间的消息路由，数据类型转换，用户代码调用等等。
### Binding  
Binding是外部消息系统和应用程序之间的桥梁，应用程序就是消息的生产者和消费者。
### Message  
生产者和消费者使用的规范数据结构。  
### 消息生产与消费
Spring Cloud Stream 2.1开始提供Function定义的消息处理和发送功能，3.0开始强烈推荐使用，目前依然支持注解标记生产者和消费者。通过引入Spring Cloud Function，利用java.util.function.Supplier(Source)，Consumer(Sink)，Function(Processor)，分别实现相应的功能。  
### Event Routing
在Spring Cloud Stream中，Event Routing描述的是两种能力，一种是将event路由到某个特定的订阅者，一种是将某个订阅者产生的事件路由到特定的destination。
#### Route TO  
* header  
通过设置spring.cloud.stream.function.routing.enabled=true，或者设置了spring.cloud.function.routing-expression，就可以通过在消息头中定义spring.cloud.function.definitionz或spring.cloud.function.routing-expression来路由消息到不同的consumer function。
```java
@SpringBootApplication
public class SampleApplication {

	public static void main(String[] args) {
		SpringApplication.run(SampleApplication.class,
                       "--spring.cloud.stream.function.routing.enabled=true");
	}

	@Bean
	public Consumer<String> even() {
		return value -> {
			System.out.println("EVEN: " + value);
		};
	}

	@Bean
	public Consumer<String> odd() {
		return value -> {
			System.out.println("ODD: " + value);
		};
    }
}
```
* application.properties  
在application.properties中设置spring.cloud.function.routing-expression 和/或 spring.cloud.function.definition来确定路由到哪个consumer function。
```java
@SpringBootApplication
public class RoutingStreamApplication {

  public static void main(String[] args) {
      SpringApplication.run(RoutingStreamApplication.class,
	  "--spring.cloud.function.routing-expression="
	  + "T(java.lang.System).nanoTime() % 2 == 0 ? 'even' : 'odd'");
  }
  @Bean
  public Consumer<Integer> even() {
    return value -> System.out.println("EVEN: " + value);
  }

  @Bean
  public Consumer<Integer> odd() {
    return value -> System.out.println("ODD: " + value);
  }
}
```
#### Routing FROM Consumer
Spring Cloud Stream允许应用将消息发送到动态绑定的destination，有两种方法可以实现。  
* BinderAwareChannelResolver  
BinderAwareChannelResolver是一个特殊的Bean，由Framework自动注册。你可以autoware这个Bean到你的程序里，在运行时态解析destination，路由消息到指定的输出destination。spring.cloud.stream.dynamicDestinations可以定义白名单，限制路由的destination。
```java
@SpringBootApplication
@Controller
public class SourceWithDynamicDestination {

    @Autowired
    private BinderAwareChannelResolver resolver;

    @RequestMapping(value="/{target}")
	@ResponseStatus(HttpStatus.ACCEPTED)
	public void send(@RequestBody String body, @PathVariable("target") String target){
		resolver.resolveDestination(target).send(new GenericMessage<String>(body));
	}
}
```
* spring.cloud.stream.sendto.destination  
我们也可以通过消息header设置spring.cloud.stream.sendto.destination，路由消息到指定的destination。
```java
@SpringBootApplication
@Controller
public class SourceWithDynamicDestination {

    @Bean
	public Function<String, Message<String>> destinationAsPayload() {
		return value -> {
			return MessageBuilder.withPayload(value)
				.setHeader("spring.cloud.stream.sendto.destination", value).build();};
	}
}
```

### 错误处理
针对错误发生，Spring Cloud Stream提供了几种灵活的机制来处理它们。需要注意的是，这依赖于binder的实现，及底层消息中间件的能力。当有错误出现时，Spring Cloud Stream首先会重试（默认3次），依赖于Spring Retry库和reactive API的RetryBackOff能力。如果最终有异常抛出，会一路传播到消息中间件，由其确定如何处理：或者丢弃，或者重新入队，或者发送到DLQ


# 参考  
RabbitMQ官方网站：https://www.rabbitmq.com。  
Kafka官方网站：https://kafka.apache.org。  
Spring Cloud Stream官方文档：https://cloud.spring.io/spring-cloud-static/spring-cloud-stream/current/reference/html/index.html。  
Spring Cloud Stream sample code: https://github.com/spring-cloud/spring-cloud-stream-samples。  
CloudAMQP blog: https://www.cloudamqp.com/blog/index.html。  
Confluent blog: https://www.confluent.io/blog。  
Stackoverflow: https://stackoverflow.com/questions/38024514/understanding-kafka-topics-and-partitions。  
Kafka listener explained: https://rmoff.net/2018/08/02/kafka-listeners-explained。