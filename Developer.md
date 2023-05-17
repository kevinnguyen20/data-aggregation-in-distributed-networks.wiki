# Useful Commands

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