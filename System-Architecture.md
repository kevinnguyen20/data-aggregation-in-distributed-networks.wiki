# Overview

![image](https://github.com/kevinnguyen20/data-aggregation-in-distributed-networks/assets/79105432/47c2c361-84de-42f4-8cab-57f942a03ff5)


# Description

Each data generator can generate a certain amount of messages to each cluster. The input data is considered as an unbounded data stream.

The first and the second Flink cluster receive input data from separate data generators. Then, network emulation tool (e.g., Pumba for Docker, netem/ipfw for Linux locally) will be used to tweak specific network parameters and simulate bad network conditions (e.g., latency, packet loss). The second cluster receives the processed data from the first cluster and aggregates it with its own data.

The communication between the two clusters is realized using the [Java ServerSocket Class](https://www.geeksforgeeks.org/java-net-serversocket-class-in-java/).