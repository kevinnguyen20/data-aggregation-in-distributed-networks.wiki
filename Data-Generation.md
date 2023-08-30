# Local deployment

Both Apache Flink clusters run on the same machine (i.e., localhost). A message, which is sent from the first cluster to the second cluster, has almost no network delay (< 1ms). Therefore, we implemented a routine to simulate network delays for messages sent between the clusters. Selected delays have been manually measured in order to ensure authenticity (see [Measurements](https://github.com/kevinnguyen20/data-aggregation-in-distributed-networks/wiki/Measurements)). The Gaussian distribution has been used ranging from _min_ to _max_ with _mean_ and _mean deviation_ given by the command-line tool `ping`.

Method | Time for generating 10,000,000 records | Data generation rate
|---|---|---|
Python, sending records via Kafka to Flink | ~ 5 min | ~ 33,000 records/s
C, sending records via Kafka to Flink | ~ 26 s | ~ 385,000 records/s
Java, sending records via Kafka to Flink | ~ 15 s | ~ 650,000 records/s
|||
Python, records saved in a file | ~ 50 s | ~ 200,000 records/s
Java, records saved in a file | ~ 25 s | ~ 400,000 records/s
C, records saved in a file | ~ 18 s | ~ 550,000 records/s

**Note**: The first three measurements were collected with Flink clusters running, the last three without them running.

# Docker Deployment

Method | Time for generating 10,000,000 records | Data generation rate
|---|---|---|
C, sending records via Kafka to Flink | ~ 30 s | ~ 335,000 records/s
Java, sending records via Kafka to Flink | ~ 17 s | ~ 580,000 records/s

# Remarks

It is advised to avoid using the Java-based data generator due to its dependency on the Flink job.

In a geo-distributed scenario involving servers dispersed across various global locations, it is essential to decouple the data generator from the Flink clusters. As such, we recommend deploying the C-based data generator, which has demonstrated both robustness and speed.