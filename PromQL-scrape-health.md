## Inspecting scrape health

Let's learn how to inspect the scrape health of our instances over time.

Whenever Prometheus scrapes a target, it stores a synthetic sample with the metric name `up` and the `job` and `instance` labels of the scraped instance. If the scrape was successful, the value of the sample is set to `1`. It is set to `0` if the scrape fails. Thus, we can easily query which instances are currently `up` or `down` by querying for:

```go
up{job=~"demo-app.*"}
```

Currently, this should show a 1 (up) value for each of the three demo service instances.

If you were to stop an instance the same query would now show one instance as down with a value of 0.

```sh
docker stop demo-app-2
```

To only show down instances, you could filter for the value 0 like so:

```go
up{job=~"demo-app.*"} == 0
```
You probably wont be seeing anything returned for that query.

To get the total count of down instances:

```go
count by(job) (up{job=~"demo-app.*"} == 0)
```

These kinds of queries are useful for basic scrape health alerting.

NOTE: When there are no down instances, this query returns an empty result instead of a single output series with a count of 0. This is because `count()` is an aggregation operator that expects a set of dimensional time series as its input and can group the output series according to a by or without clause. Any output groups could only be based on existing input series - if there are no input series at all, no output is produced.

## Exercises

1. Build a query that outputs jobs that have fewer than 50% of healthy instances

<details>
  <summary>Need some help?</summary><br>

To build a Prometheus query that outputs jobs with fewer than 50% of healthy instances, you can use the `up` metric and the `count()` function.

```
count(up == 0) / count(up) < 0.5
```

This query calculates the ratio of instances that are not up (unhealthy) to the total number of instances for each job. If the ratio is less than 0.5 (50%), it means the job has fewer than 50% of healthy instances.

You can customize the query based on your specific Prometheus metrics and labels and replace `up` with the appropriate metric or label in your Prometheus configuration.

```
count (up{job=~"demo-app.*"} == 0) / count (up{job=~"demo-app.*"}) <= 0.5
```

</details><br/>

2. Build a query that outputs jobs having at least 2 healthy instances.

  <details>
    <summary>Need some help?</summary><br>

  To build a Prometheus query that outputs jobs with at least 2 healthy instances, you can use the `up` metric and the `count()` function.

  ```
  count (up{job=~"demo-app.*"} == 1) >= 2
  ```

  This query calculates the count of instances that are up (healthy) for each job and checks if the count is greater than or equal to 2. If a job has at least 2 healthy instances, it will be included in the query result.

  </details><br/>
