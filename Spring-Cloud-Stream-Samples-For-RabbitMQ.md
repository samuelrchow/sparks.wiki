## RabbitMQ示例
String Cloud Stream基于场景的代码示例，展示其在不同场景下如何完成消息的生产和消费。所有的示例都很简单，没有复杂的逻辑，架构，仅做展示。
### Message-driven(Asynchronous)
```java
@SpringBootApplication
public static class SourceFromSupplier {

	@Bean
	public Supplier<Date> date() {
		return () -> new Date(12345L);
	}
}

@SpringBootApplication
public static class SinkFromConsumer {

	@Bean
	public Consumer<String> sink() {
		return System.out::println;
	}
}
```
### Poll(Synchronous)
```java
@SpringBootTest
//@RunWith(SpringRunner.class)
public class PollingTest {

    private static Logger logger = LoggerFactory.getLogger(PollingTest.class);
    @Test
    public void samplePollingTest() {
        ApplicationContext context = new SpringApplicationBuilder(SamplePolledConfiguration.class)
                .web(WebApplicationType.NONE)
                .run("--spring.jmx.enabled=false");
        OutputDestination destination = context.getBean(OutputDestination.class);
        System.out.println("Message 1: " + new String(destination.receive().getPayload()));
        System.out.println("Message 2: " + new String(destination.receive().getPayload()));
        System.out.println("Message 3: " + new String(destination.receive().getPayload()));
    }

    //@SpringBootApplication
    @EnableBinding(SamplePolledConfiguration.PolledConsumer.class)
    @Import(TestChannelBinderConfiguration.class)
    @EnableAutoConfiguration
    public static class SamplePolledConfiguration {

        @Bean
        public ApplicationRunner poller(PollableMessageSource polledMessageSource, MessageChannel output, TaskExecutor taskScheduler) {
            return args -> {
                taskScheduler.execute(() -> {
                    for (int i = 0; i < 3; i++) {
                        try {
                            if (!polledMessageSource.poll(m -> {
                                String newPayload = ((String) m.getPayload()).toUpperCase();
                                logger.info(newPayload);
                                //System.out.println(newPayload);
                                output.send(new GenericMessage<>(newPayload));
                            })) {
                                Thread.sleep(2000);
                            }
                        }
                        catch (Exception e) {
                            // handle failure
                        }
                    }
                });
            };
        }

        public static interface PolledConsumer extends Source {
            @Input
            PollableMessageSource pollableSource();
        }

        @Bean
        public MessageSource<?> source() {
            return () -> new GenericMessage<>("My Own Data " + UUID.randomUUID());
        }
    }
}
```
### Direct, Header, Fanout
```java

```
### Reactive
```yml
spring:
  cloud:
    stream:
      function.definition: aggregate;testSource;testSink
      bindings:
        aggregate-out-0:
          destination: transformed
        testSink-in-0:
          destination: transformed
        aggregate-in-0:
          destination: testtock
        testSource-out-0:
          destination: testtock
```
```java
@SpringBootApplication
public class ReactiveProcessorApplication {

	private final Log logger = LogFactory.getLog(getClass());

	private AtomicBoolean semaphore = new AtomicBoolean(true);

	public static void main(String[] args) {
		SpringApplication.run(ReactiveProcessorApplication.class, args);
	}

	@Bean
	public Function<Flux<String>, Flux<String>> aggregate() {
		return inbound -> inbound.
				log()
				.window(Duration.ofSeconds(30), Duration.ofSeconds(5))
				.flatMap(w -> w.reduce("", (s1,s2)->s1+s2))
				.log();
	}

	//Following source and sinks are used for testing only.
	//Test source will send data to the same destination where the processor receives data
	//Test sink will consume data from the same destination where the processor produces data

	@Bean
	public Supplier<String> testSource() {
		return () -> this.semaphore.getAndSet(!this.semaphore.get()) ? "foo" : "bar";

	}

	@Bean
	public Consumer<String>  testSink() {
		return payload -> logger.info("Data received: " + payload);

	}
}
```
### Consumer Scaling
```yml
spring.cloud.stream:
  default:
    consumer:
      declareExchange: false
  bindings:
    receive1-in-0:
      destination: customerId-1
      group: customerId-1-group
    receive2-in-0.destination: customerId-2
```
```java
//可启动多个实例，发送到consumerId-1的消息仅被其中一个实例消费
@SpringBootApplication
@RestController
public class DynamicDestinationSourceApplication {

	@Autowired
	private ObjectMapper jsonMapper;

	private final EmitterProcessor<Message<?>> processor = EmitterProcessor.create();

	public static void main(String[] args) {
		SpringApplication.run(DynamicDestinationSourceApplication.class, args);
	}

	@SuppressWarnings("unchecked")
	@RequestMapping(path = "/", method = POST, consumes = "*/*")
	@ResponseStatus(HttpStatus.ACCEPTED)
	public void handleRequest(@RequestBody String body, @RequestHeader(HttpHeaders.CONTENT_TYPE) Object contentType) throws Exception {
		Map<String, String> payload = jsonMapper.readValue(body, Map.class);
		String destinationName = payload.get("id");
		Message<?> message = MessageBuilder.withPayload(payload)
				.setHeader("spring.cloud.stream.sendto.destination", destinationName).build();
		processor.doOnNext(System.out::println);
		processor.onNext(message);
	}

	@Bean
	public Supplier<Flux<Message<?>>> supplier() {
		return () -> processor;
	}

	//Following sink is used as test consumer. It logs the data received through the consumer.
	static class TestSink {

		private final Log logger = LogFactory.getLog(getClass());

		@Bean
		public Consumer<String> receive1() {
			return data -> logger.info("Data received from customer-1..." + data);
		}

		@Bean
		public Consumer<String> receive2() {
			return data -> logger.info("Data received from customer-2..." + data);
		}

	}
}
```
### Trigger by external event
```java
//将收到的请求做为消息源发送到队列
@SpringBootApplication
@RestController
public class DynamicDestinationSourceApplication {

	@Autowired
	private ObjectMapper jsonMapper;

	private final EmitterProcessor<Message<?>> processor = EmitterProcessor.create();

	public static void main(String[] args) {
		SpringApplication.run(DynamicDestinationSourceApplication.class, args);
	}

	@SuppressWarnings("unchecked")
	@RequestMapping(path = "/", method = POST, consumes = "*/*")
	@ResponseStatus(HttpStatus.ACCEPTED)
	public void handleRequest(@RequestBody String body, @RequestHeader(HttpHeaders.CONTENT_TYPE) Object contentType) throws Exception {
		Map<String, String> payload = jsonMapper.readValue(body, Map.class);
		String destinationName = payload.get("id");
		Message<?> message = MessageBuilder.withPayload(payload)
				.setHeader("spring.cloud.stream.sendto.destination", destinationName).build();
		processor.doOnNext(System.out::println);
		processor.onNext(message);
	}

	@Bean
	public Supplier<Flux<Message<?>>> supplier() {
		return () -> processor;
	}
}
```
### Partition
```yml
spring:
  cloud:
    stream:
      bindings:
        listen-in-0:
          destination: partitioned.destination
          group: myGroup
          consumer:
            partitioned: true
            instance-index: 1
        swallow-in-0:
          destination: partitioned.destination
          group: myGroup
          consumer:
            partitioned: true
            instance-index: 0
    function:
      definition: listen;swallow
```
```java
@SpringBootApplication
public class PartitioningRabbitDemoApplication {

	private static final Logger logger = LoggerFactory.getLogger(PartitioningRabbitDemoApplication.class);

	public static void main(String[] args) {
		SpringApplication.run(PartitioningRabbitDemoApplication.class, args);
	}

	@Bean
	public Consumer<Message<String>> listen() {
		return message -> logger.info(message.getPayload() + " received from partition "
				+ message.getHeaders().get(AmqpHeaders.CONSUMER_QUEUE) + " and listen");
	}

	@Bean
	public Consumer<Message<String>> swallow() {
		return message -> logger.info(message.getPayload() + " received from partition "
				+ message.getHeaders().get(AmqpHeaders.CONSUMER_QUEUE) + " and swallow");
	}

}
```
## 参考
Spring Cloud Stream官方文档：https://cloud.spring.io/spring-cloud-static/spring-cloud-stream/current/reference/html/index.html。  
Spring Cloud Stream sample code: https://github.com/spring-cloud/spring-cloud-stream-samples。