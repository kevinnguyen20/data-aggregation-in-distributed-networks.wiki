# Prerequisites

1. Make sure the config variables are set correctly in _./config.sh_.

2. Change the value of `Docker_DEPLOYMENT` to `true` in _./config.sh_.

3. Create a directory `jobs` in `docker-app`. You only have to do it once.

4. Run `./start.sh`.

# References

- Running Kafka in Docker: https://www.baeldung.com/kafka-docker-connection
  - Further reading: https://www.architect.io/blog/2021-01-26/kafka-docker-tutorial/
  - Detailed Docker setup: https://rmoff.net/2018/08/02/kafka-listeners-explained/
- Testing Kafka in Docker app with consumers and producers: https://medium.com/@clasikas/kafka-in-docker-container-and-command-line-67bb0eb2d

# FAQ

If you see no output in the WebUI when selecting a TaskManager, [this](https://stackoverflow.com/questions/54036010/apache-flink-the-file-stdout-is-not-available-on-the-taskexecutor) may help you.