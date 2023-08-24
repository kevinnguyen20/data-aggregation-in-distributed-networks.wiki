# Preparation

## Prerequisites

- Command-line tool: `ping`
- Website: https://www.meter.net/tools/world-ping-test/

The round-trip time (RTT) of selected servers has been measured using the command-line tool ping. For each server, 10 ICMP packets have been sent to calculate the minimum, maximum, average, and mean deviation. The distances between the servers to Berlin, Germany, were extracted from https://www.meter.net/tools/world-ping-test/ and were rounded to 100 km. 

[Kaune et al.](#additional-references) present selected delays for all continents. But as the paper was published in 2009, the delays could have been reduced due to technological advancements making the values obsolete.

## Network delays

Region | Country | Approx. distance to Berlin, Germany (km) | Domain name | IP address | ttl (64) | min/avg/max/mdev (ms)
|---------|---------|-----------------------------------------------|-------------|------------|-----|---------------------|
Europe | Germany | 100 | de-dofr.metercdn.net | 46.101.167.146 | 56 | 17.957/18.385/19.062/0.484
Europe | Netherlands | 300 | nl-hostzealot.metercdn.net | 79.141.164.226 | 56 | 17.732/18.192/18.699/0.353
Europe | United Kingdom | 600 | gb-ln.metercdn.net | 88.80.190.238 | 55 | 37.225/37.503/37.808/0.188
Europe | Italy | 1000 | it-ed.metercdn.net | 149.154.157.167 | 56 | 24.554/25.215/25.675/0.318
Europe | Russia | 2000 | ru-ed2.metercdn.net | 213.183.56.89 | 57 | 54.207/54.507/54.899/0.187
Asia | Israel | 3000 | il-ta.metercdn.net | 193.182.144.97 | 55 | 75.311/76.147/78.024/0.692
Asia | Saudi Arabia | 4300 | sa-edgeuno.metercdn.com | 89.35.237.168 | 53 | 101.493/102.217/104.890/0.930
South America | Chile | 5400 | cl-edgeuno.metercdn.com | 200.25.22.74 | 58 | 219.902/220.441/222.455/0.732
South America | Brazil | 6000 | br-euforta.metercdn.com | 200.25.36.72 | 58 | 196.576/197.011/197.660/0.268
Asia | India | 6100 | inde-vltr.metercdn.net | 139.84.167.59 | 51 | 168.598/169.519/171.158/0.781
North America | USA (Seattle) | 8100 | ussea-dedipath.metercdn.net | 45.83.25.105 | 50 | 162.898/164.057/170.114/2.031
Asia | Japan | 9200 | jp-tk2.metercdn.net | 139.162.127.196 | 51 | 244.635/245.143/245.589/0.256
Asia | Singapore | 10200 | sg-ed.metercdn.net | 194.68.26.89 | 55 | 243.232/243.611/244.373/0.303
North America | USA (Honolulu) | 11900 | hw-vltr.metercdn.net | 208.83.234.32 | 53 | 197.939/198.423/199.050/0.366
Australia | Australia | 16300 | au-ml-vltr.metercdn.net | 67.219.102.28 | 55 | 279.887/280.197/280.551/0.235

# Conduction

## Local deployment

The following table shows the length of time in order to process 10,000,000 records and the data processing rate.

Method | Length of time for processing 10,000,000 records | Data processing rate
|---|---|---|
Delays of incoming records for the first cluster: 17.957ms, 18.385ms, 19.062ms, 0.484ms min/avg/max/mdev, second cluster: 17.732ms, 18.192ms, 18.699ms, 0.353ms min/avg/max/mdev | ~ 25 h | ~ 100 records/s
|||
Python, sending records via Kafka to Flink (no network delays) | ~ 5 min | ~ 33,000 records/s
Java, sending records via Kafka to Flink (no network delays) | ~ 1 min 50 s | ~ 91,000 records/s
Records saved in a file (no network delays) | ~ 1 min 40 s | ~ 100,000 records/s

## Experiment with the following values for experiments
* In `delays.txt` you can find different values for the delays according to the position of the server. Choose which server and the respective delay you want to use and set it in the `standalone.sh` script by adjusting the following line `python3 continuosData.py <number_of_cluster> <line_index>` or whatever generator you want to use.
* You could change the filter function in the `DataStreamJob` files and the duration of windows in seconds.

# Throughput

Delay | Records per second
|---|---|
0 | 25260
1 | 24914

# References

- Measuring latency:
  - https://docs.immerok.cloud/docs/explainers/flink/understanding-measuring-and-reducing-latency-in-your-apache-flink-application/
  - https://docs.immerok.cloud/docs/how-to-guides/development/measuring-latency/
  - https://github.com/immerok/recipes/blob/main/measuring-latency/src/main/java/com/immerok/cookbook/MeasuringLatency.java
  - https://flink.apache.org/2022/05/18/getting-into-low-latency-gears-with-apache-flink-part-one/
  - https://flink.apache.org/2022/05/23/getting-into-low-latency-gears-with-apache-flink-part-two/
  - https://www.youtube.com/watch?v=4dwwokhQHwo

# Additional References

- S. Kaune, K. Pussep, C. Leng, A. Kovacevic, G. Tyson, and R. Steinmetz, "Modelling the internet delay space based on geographical locations," in 2009 17th Euromicro International Conference on Parallel, Distributed and Network-based Processing, pp. 301-310, 2009.