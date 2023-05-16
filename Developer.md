# Useful Commands

## Submit a job

1. Create a .jar file out of the job one wishes to run (e.g., `mvn package`).

2. Execute:
```
./bin/flink run <job-name>.jar
```

3. Open the Flink dashboard to inspect the results.

## Open the Flink dashboard

1. Open your browser.

2. Type in the URL search field:
```
localhost:8081
```