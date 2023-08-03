# Data Generation via Python Script

The data generation rate was ~ 33,000 records/s. 10,000,000 records were generated in approx. 5 min.

Method | Processing time for 10,000,000 records | Throughput
|---|---|---|
No delays, records sent via Apache Kafka to Apache Flink | ~ 5 min | ~ 33,000 records/s
With delays (first server: 17.957ms, 18.385ms, 19.062ms, 0.484ms min/avg/max/mdev, second server: 17.732ms, 18.192ms, 18.699ms, 0.353ms min/avg/max/mdev), records sent via Apache Kafka to Apache Flink | ~ 25 h | ~ 100 records/s

# Integrated Data Generator in a Flink job

The data generation rate was ~ 650,000 records/s. 10,000,000 records were generated in approx. 15 s.

Method | Processing time for 10,000,000 records | Throughput
|---|---|---|
No delays, records sent via Apache Kafka to Apache Flink | ~ 1 min 50 s | ~ 91,000 records/s

# Pre-Generated File of Records

10,000,000 records were processed in approx. 100s. The data generation rate was ~ 100,000 records/s. 10,000,000 records have been processed in approx. 1 min 40 s, leading to a processing rate of 100,000 records/s

Method | Data generation time for 10,000,000 records | Data generation rate
|---|---|---|
Python | ~ 50s | ~ 200,000 records/s
Java | ~ 24s | ~ 400,000 records/s
C | ~ 18s | ~ 550,000 records/s