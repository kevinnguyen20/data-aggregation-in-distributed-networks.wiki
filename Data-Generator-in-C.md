# Prerequisites

1. Install the Kafka C Client.

```
sudo apt update
```
```
sudo apt-get install librdkafka-dev
```

2. Download the files from https://github.com/DaveGamble/cJSON/blob/master/cJSON.c and https://github.com/DaveGamble/cJSON/blob/master/cJSON.h and move them in the `\data-generators` directory. 

# References

- Install Kafka for C: https://docs.confluent.io/kafka-clients/librdkafka/current/overview.html
- Example for Kafka Producer in C: https://developer.confluent.io/get-started/c/#build-producer
- Connect to Kafka: https://github.com/confluentinc/librdkafka/blob/master/INTRODUCTION.md#documentation
- JSON format for Kafka C client: https://github.com/DaveGamble/cJSON