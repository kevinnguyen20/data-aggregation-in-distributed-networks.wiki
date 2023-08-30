# Overview

## Local deployment

![image](https://github.com/kevinnguyen20/data-aggregation-in-distributed-networks/assets/58821481/6ab032bf-c842-4ff8-83b4-a3717a4d8190)


## Docker

![image](https://github.com/kevinnguyen20/data-aggregation-in-distributed-networks/assets/58821481/ffc2e0e5-d5b8-4fa6-8385-27e5fcbb826f)


# Description

![image](https://github.com/kevinnguyen20/data-aggregation-in-distributed-networks/assets/58821481/7a3e745c-9967-4f65-941f-a4c66ec6471c)


Each data generator can generate a certain amount of messages to each cluster. The input data is considered as an unbounded data stream.

The first and the second Flink cluster receive input data from separate data generators. Then, network emulation tool (e.g., Pumba for Docker, netem/ipfw for Linux locally) will be used to tweak specific network parameters and simulate bad network conditions (e.g., latency, packet loss). The second cluster receives the processed data from the first cluster and aggregates it with its own data.

The communication between the two clusters is realized using Kafka topics.