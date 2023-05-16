# Overview

![image](https://github.com/kevinnguyen20/data-aggregation-in-distributed-networks/assets/58821481/1af8eb91-a818-4813-97d1-5bc597f5eb7e)

# Description

The first and the second network receive input data from separate data generators. A chaos testing tool, e.g., Pumba will be used to tweak specific network parameters and simulate bad network conditions. The third network receives the processed data from both aforementioned networks and aggregates them. The input data is considered as an unbounded data stream.

Each Flink cluster runs in a docker network and a connection between network 1 and network 2 does not exist. Apache Kafka will be used to handle the data generation and the data aggregation.
