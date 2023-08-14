# Prerequisites

```
docker pull zookeeper:3.7.1-temurin
```
```
docker pull confluentinc/cp-kafka:7.2.6
```

# Useful Commands

## Launching the JobManager

In order to let containers communicate with each other, you have to create a docker network

1. Network configurations:
```
FLINK_PROPERTIES="jobmanager.rpc.address: jobmanager"
```
```
docker network create <NAME_OF_NETWORK>
```

2. Launch the JobManager:
```
docker run \
    --rm \
    --name=jobmanager \
    --network flink-network \
    --publish 8081:8081 \
    --env FLINK_PROPERTIES="${FLINK_PROPERTIES}" \
    flink:<TAG_OF_IMAGE> jobmanager
```

3. Launch a TaskManager:
```
docker run \
    --rm \
    --name=taskmanager \
    --network flink-network \
    --env FLINK_PROPERTIES="${FLINK_PROPERTIES}" \
    flink:<TAG_OF_IMAGE> taskmanager
```

## Using docker compose
* Here we make use of the `docker-compose.yml`
* In order to create and start the network containers which contain a job- and a taskmanager, you should execute `docker compose up` in the root directory, afterwards `docker compose start` can be used when no new changes are available
* If you want to only stop the container and then use them again then use the `docker compose stop` command
* With `docker compose down` one will stop and remove the running containers

## pumba

### Running pumba

Download the chaos tool from [pumba_releases](https://github.com/alexei-led/pumba/releases) page.

An example command for emulating delay with some jitter:
```
path/to/pumba/executable netem --duration 60s delay --time 400 --jitter 30 --distribution normal jobmanager
```
![pumba-netem (2)](https://github.com/kevinnguyen20/data-aggregation-in-distributed-networks/assets/79105432/edb6e151-55d0-4c96-8b5d-a0c480f93fe1)

### Installing `iproute2` to use the `tc` command in pumba

As the package `iproute2` is not preinstalled in the Flink images available on Dockerhub you have to install it manually every time you want to restart the container. Therefore, when we want to build an image for our containers, we use a Dockerfile. Go to the root directory of our repository on your machine and type in the terminal the following command:
```
docker build -t <REPOSITORY_NAME>:<IMAGE_TAG>
```

Otherwise you are able to do it manually:

1. Find out the container ID
```
docker ps
```

2. Access the interactive command line inside the container
```
docker exec -it <container-id> bash
```

3. Execute the following commands inside the container:
```
apt-get update
```
```
apt-get install iproute2
```

**Note**: if required, make sure that you have admin rights.

## Submitting a job

1. Create a .jar file out of the job one wishes to run (e.g., `mvn package`).

2. There are two ways to submit a job to a Flink cluster. In the first approach the .jar file will be submitted via the command line.
```
./bin/flink run <job-name>.jar
```

In the second approach you can open the Flink dashboard in a browser of your choice via
```
localhost:8081
```
Click on the respective button on the left bar.

# References

- Running Kafka in Docker: https://www.baeldung.com/kafka-docker-connection
  - Further reading: https://www.architect.io/blog/2021-01-26/kafka-docker-tutorial/
  - Detailed Docker setup: https://rmoff.net/2018/08/02/kafka-listeners-explained/
- Testing Kafka in Docker app with consumers and producers: https://medium.com/@clasikas/kafka-in-docker-container-and-command-line-67bb0eb2d