```java
@RetryableTopic(
    attempts = "3",
    backoff = @Backoff(delay = 1000, multiplier = 2.0),
    dltTopicSuffix = "-dlt"
)
@KafkaListener(topics = "outbox.event.order")
public void consume(String payload, Acknowledgment ack) {
    // ...
}
```
