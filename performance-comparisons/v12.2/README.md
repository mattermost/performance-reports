# Performance Comparison `v12.1.1` vs `v12.2.0-rc2`

## Comments

- Results are nominal for user-facing latency, with one result that stands out: the unbounded test supported more users:
  - Unbounded test: the number of supported users went up between 15.80% and 20.81%, well outside the \[-5%, +5%] interval of usual variance. To verify this increase was not caused by a flaky test, the comparison was run four times in total, and the increase showed up in every run (see the table in the Results section). The graphs and Grafana snapshots below are from run 1, where the RPS graph shows `v12.2.0-rc2` slightly behind during the first half of the ramp and well ahead (about 14000 vs 8000 RPS) at the end.
  - Bounded test: no significant difference in the metrics considered.
- Analysis of the increase of supported users:
  - The only coordinator metric whose threshold was passed was the CPU at 85% one. At the same number of connected users, `v12.2.0-rc2` uses about 15% to 17% less app CPU, so it can fit about 20% more users before it hits 85%. For example, at 16000 users the app servers were at 67.6% CPU with `v12.2.0-rc2` and 80.5% with `v12.1.1` (run 2).
  - Most of the saving seems to come from one function: `App.ProcessSessionAttributesRequest`. This function runs on every authenticated request in `v12.1.1` and takes about 17% of the app CPU at 16000 users. In `v12.2.0-rc2` it takes about 1.3%. In one 10-minute window of run 3 that is 18.4 minutes of CPU time against 1.11 minutes (see the Pyroscope screenshots below). This matches the session attribute cache from [#39570](https://github.com/mattermost/mattermost/pull/39570), backported as [#40233](https://github.com/mattermost/mattermost/pull/40233) (commit `254cc47ddc`). Although this seems to be the most important cause of the increase, it cannot be ruled out that other improvements helped reach these numbers.

    The following table shows how much time went into `App.ProcessSessionAttributesRequest` during a 10-minute window at around 16k connected users:

    | Run | v12.1.1                      | v12.2.0-rc2      | Total app CPU in the window |
    |-----|------------------------------|------------------|-----------------------------|
    | 3   | 18.4 min (17.64% of samples) | 1.11 min (1.31%) | 1.74 h -> 1.41 h            |
    | 4   | 16.8 min (16.73% of samples) | 1.07 min (1.26%) | 1.67 h -> 1.41 h            |

    The same function in run 3, with the numbers from the Pyroscope tooltip. In 10 minutes of load at about 16000 users it used 18.4 minutes of CPU time with `v12.1.1` and 1.11 minutes with `v12.2.0-rc2`:

    ![Run 3, 18.4 min vs 1.11 min](pyroscope/run3_ProcessSessionAttributesRequest_18min_vs_1min.png)

    The full flame graphs for both builds:

    ![Run 3 flame graphs](pyroscope/run3_ProcessSessionAttributesRequest.png)

    ![Run 4 flame graphs](pyroscope/run4_ProcessSessionAttributesRequest.png)

## Action Items

- Release can continue as planned.
- The higher number of supported users showed up in four full runs, so no further confirmation is needed beyond the usual check on the next RC.

## Setup

| Setting                              | Value                                                                                              |
| ------------------------------------ | -------------------------------------------------------------------------------------------------- |
| Load-test version                    | [`v1.33.0`](https://github.com/mattermost/mattermost-load-test-ng/releases/tag/v1.33.0)            |
| Dataset                              | [Dump from `v11.10.1`, 12M posts](https://lt-public-data.s3.amazonaws.com/12M_11.10.1_psql.sql.gz) |
| Users file                           | [`12M_11.10.1_users.txt`](https://lt-public-data.s3.amazonaws.com/12M_11.10.1_users.txt)           |
| Bounded - number of users            | 6500                                                                                               |
| Bounded - duration                   | 90 minutes                                                                                         |
| Unbounded - MaxActiveUsers           | 20000                                                                                              |
| Unbounded - num of users per agent   | 2000                                                                                               |
| App instances                        | 2 x c7i.2xlarge                                                                                    |
| Agent instances                      | 11 x c7i.xlarge                                                                                    |
| Proxy Instance                       | 1 x c7i.xlarge                                                                                     |
| DB instances                         | 2 x db.r7g.2xlarge                                                                                 |

## Results

### Grafana

These are snapshots of the original Grafana dashboards.

- [Bounded test](https://snapshots.raintank.io/dashboard/snapshot/2oEHAHTCpqOokg2QQ5cgo2ClZPCrF7nw)
- [Unbounded test](https://snapshots.raintank.io/dashboard/snapshot/xvcanrSw2IeruMHRRO66eq5xLBW5VIo4)

### Supported users in unbounded test (runs 1 to 4)

| Run | v12.1.1 | v12.2.0-rc2 | Delta   |
| --- | ------- | ----------- | ------- |
| 1   | 16448   | 19739       | +20.01% |
| 2   | 16774   | 19796       | +18.02% |
| 3   | 16297   | 19689       | +20.81% |
| 4   | 17173   | 19887       | +15.80% |

### Errors (runs 1 to 4)

| Run | Bounded v12.1.1 | Bounded v12.2.0-rc2 | Delta   | Unbounded v12.1.1 | Unbounded v12.2.0-rc2 | Delta   |
| --- | --------------- | ------------------- | ------- | ----------------- | --------------------- | ------- |
| 1   | 7497            | 7271                | -3.01%  | 27217             | 35096                 | +28.95% |
| 2   | 7667            | 7511                | -2.03%  | 28912             | 35776                 | +23.74% |
| 3   | 7549            | 7807                | +3.42%  | 28807             | 40687                 | +41.24% |
| 4   | 7684            | 7363                | -4.18%  | 30606             | 31445                 | +2.74%  |

### Graphs - Bounded

| ![postgresql_bounded_0_avg-api-times](graphs/postgresql_bounded_0_avg-api-times.png) | ![postgresql_bounded_0_p99-api-times](graphs/postgresql_bounded_0_p99-api-times.png) |
| --- | ---|
| ![postgresql_bounded_0_avg-store-times](graphs/postgresql_bounded_0_avg-store-times.png) | ![postgresql_bounded_0_p99-store-times](graphs/postgresql_bounded_0_p99-store-times.png) |
| ![postgresql_bounded_0_cpu-utilization](graphs/postgresql_bounded_0_cpu-utilization.png) | ![postgresql_bounded_0_goroutines-in-use](graphs/postgresql_bounded_0_goroutines-in-use.png) |
| ![postgresql_bounded_0_heap-in-use](graphs/postgresql_bounded_0_heap-in-use.png) | ![postgresql_bounded_0_number-of-connected-devices](graphs/postgresql_bounded_0_number-of-connected-devices.png) |
| ![postgresql_bounded_0_rps](graphs/postgresql_bounded_0_rps.png) | ![postgresql_bounded_0_stack-in-use](graphs/postgresql_bounded_0_stack-in-use.png) |

### Graphs - Unbounded

| ![postgresql_unbounded_0_avg-api-times](graphs/postgresql_unbounded_0_avg-api-times.png)     | ![postgresql_unbounded_0_p99-api-times](graphs/postgresql_unbounded_0_p99-api-times.png)                             |
| --- | ---|
| ![postgresql_unbounded_0_avg-store-times](graphs/postgresql_unbounded_0_avg-store-times.png) | ![postgresql_unbounded_0_p99-store-times](graphs/postgresql_unbounded_0_p99-store-times.png)                         |
| ![postgresql_unbounded_0_cpu-utilization](graphs/postgresql_unbounded_0_cpu-utilization.png) | ![postgresql_unbounded_0_goroutines-in-use](graphs/postgresql_unbounded_0_goroutines-in-use.png)                     |
| ![postgresql_unbounded_0_heap-in-use](graphs/postgresql_unbounded_0_heap-in-use.png)         | ![postgresql_unbounded_0_number-of-connected-devices](graphs/postgresql_unbounded_0_number-of-connected-devices.png) |
| ![postgresql_unbounded_0_rps](graphs/postgresql_unbounded_0_rps.png)                         | ![postgresql_unbounded_0_stack-in-use](graphs/postgresql_unbounded_0_stack-in-use.png)                               |
