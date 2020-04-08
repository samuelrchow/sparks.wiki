通过Spring Cloud Stream访问Kafka的代码样例。

## Multiple Functions
```yaml
spring:
  cloud:
    stream:
      bindings:
        source1-out-0:
          destination: test1
        source2-out-0:
          destination: test2
        sink1-in-0:
          destination: test1
        sink2-in-0:
          destination: test2
      function:
        definition: source1;source2;sink1;sink2
```
```java
@SpringBootApplication
public class MultipleFunctionsApplication {

	public static void main(String[] args) {
		SpringApplication.run(MultipleFunctionsApplication.class, args);
	}

	@Bean
	public Consumer<String> sink1() {
		return message -> {
			System.out.println("******************");
			System.out.println("At Sink1");
			System.out.println("******************");
			System.out.println("Received message " + message);
		};
	}

	@Bean
	public Consumer<String> sink2() {
		return message -> {
			System.out.println("******************");
			System.out.println("At Sink2");
			System.out.println("******************");
			System.out.println("Received message " + message);
		};
	}

	@Bean
	public Supplier<String> source1() {
		return () -> {
			String message = "From Source 1";
			System.out.println("******************");
			System.out.println("From Source1");
			System.out.println("******************");
			System.out.println("Sending value: " + message);
			return message;

		};
	}

	@Bean
	public Supplier<String> source2() {
		return () -> {
			String message = "From Source 2";
			System.out.println("******************");
			System.out.println("From Source2");
			System.out.println("******************");
			System.out.println("Sending value: " + message);
			return message;

		};
	}

}
```
## Partition
### Producer
```yaml
spring:
  cloud:
    stream:
      bindings:
        generate-out-0:
          destination: partitioned.destination
          producer:
            #payload string length - 1 is the partition where it will get stored
            partition-key-expression: headers['partitionKey'] - 1
            partition-count: 4
```
```java
@SpringBootApplication
public class PartitioningProducerApplication {

	private static final Random RANDOM = new Random(System.currentTimeMillis());

	private static final Logger logger = LoggerFactory.getLogger(PartitioningProducerApplication.class);


	public static void main(String[] args) {
		SpringApplication.run(PartitioningProducerApplication.class, args);
	}


	// We use a strategy so that this data will end up in a partition,
	// P = L(x) - 1 where L is a length function on the payload.
	private static final String[] data = new String[]{
			"f", "g", "h", //making them go to partition-0 by making a single char string
			"fo", "go", "ho",
			"foo", "goo", "hoo",
			"fooz", "gooz", "hooz"
	};

	@Bean
	public Supplier<Message<?>> generate() {
		return () -> {
			String value = data[RANDOM.nextInt(data.length)];
			String payload = value + LocalDateTime.now();
			logger.info("Sending: " + payload);
			return MessageBuilder.withPayload(payload)
					.setHeader("partitionKey", value.length())
					.build();
		};
	}
}
```
### Consumer Group
```yaml
spring:
  cloud:
    stream:
      kafka:
        binder:
          autoAddPartitions: true
          minPartitionCount: 4
        default:
          consumer:
            autoRebalanceEnabled: true
      bindings:
        listen-in-0:
          destination: partitioned.destination
          group: myGroup
```
```java
@SpringBootApplication
public class PartitioningKafkaDemoApplication {

	private static final Logger logger = LoggerFactory.getLogger(PartitioningKafkaDemoApplication.class);

	public static void main(String[] args) {
		SpringApplication.run(PartitioningKafkaDemoApplication.class, args);
	}

	@Bean
	public Consumer<Message<String>> listen() {
		return message -> logger.info(message.getPayload() + " received from partition "
						+ message.getHeaders().get(KafkaHeaders.RECEIVED_PARTITION_ID)
		                + " offset: "
		                + message.getHeaders().get(KafkaHeaders.OFFSET));
	}
}
```
## Dead-Letter Topic
```yaml
spring:
    cloud:
        stream:
            bindings:
                input:
                    destination: error.so8400out.so8400
                    group: so8400replay
                output:
```
```java
@SpringBootApplication
@EnableBinding(TwoOutputProcessor.class)
public class ReRouteDlqKApplication implements CommandLineRunner {

    private static final String X_RETRIES_HEADER = "x-retries";

    public static void main(String[] args) {
        SpringApplication.run(ReRouteDlqKApplication.class, args).close();
    }

    private final AtomicInteger processed = new AtomicInteger();

    @Autowired
    private MessageChannel parkingLot;

    @StreamListener(Processor.INPUT)
    @SendTo(Processor.OUTPUT)
    public Message<?> reRoute(Message<?> failed) {
        processed.incrementAndGet();
        Integer retries = failed.getHeaders().get(X_RETRIES_HEADER, Integer.class);
        if (retries == null) {
            System.out.println("First retry for " + failed);
            return MessageBuilder.fromMessage(failed)
                    .setHeader(X_RETRIES_HEADER, new Integer(1))
                    .setHeader(BinderHeaders.PARTITION_OVERRIDE,
                            failed.getHeaders().get(KafkaHeaders.RECEIVED_PARTITION_ID))
                    .build();
        }
        else if (retries.intValue() < 3) {
            System.out.println("Another retry for " + failed);
            return MessageBuilder.fromMessage(failed)
                    .setHeader(X_RETRIES_HEADER, new Integer(retries.intValue() + 1))
                    .setHeader(BinderHeaders.PARTITION_OVERRIDE,
                            failed.getHeaders().get(KafkaHeaders.RECEIVED_PARTITION_ID))
                    .build();
        }
        else {
            System.out.println("Retries exhausted for " + failed);
            parkingLot.send(MessageBuilder.fromMessage(failed)
                    .setHeader(BinderHeaders.PARTITION_OVERRIDE,
                            failed.getHeaders().get(KafkaHeaders.RECEIVED_PARTITION_ID))
                    .build());
        }
        return null;
    }

    @Override
    public void run(String... args) throws Exception {
        while (true) {
            int count = this.processed.get();
            Thread.sleep(5000);
            if (count == this.processed.get()) {
                System.out.println("Idle, terminating");
                return;
            }
        }
    }

    public interface TwoOutputProcessor extends Processor {
        @Output("parkingLot")
        MessageChannel parkingLot();
    }
}
```