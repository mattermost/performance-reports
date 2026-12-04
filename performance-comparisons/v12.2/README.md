# Performance Comparison `v12.1.1` vs `v12.2.0-rc2`

## Comments

- Results are nominal for user-facing latency, with one result that stands out: the unbounded test supported more users.
  - Unbounded test: the number of supported users went up 20.01% (16448 -> 19739), well outside the \[-5%, +5%] interval of usual variance. The RPS graph shows `v12.2.0-rc2` slightly behind during the first half of the ramp and well ahead (about 14000 vs 8000 RPS) at the end, so the difference comes from where the saturation point is hit. Since a gap this large had not been seen in earlier comparisons, the whole comparison was run a second time on fresh clusters to rule out a one-off: supported users went from 16774 to 19796 (+18.02%), so the result reproduces (see below).
  - Why `v12.2.0-rc2` supports more users: the only monitor alert that fired in either build was app CPU > 85% (memory, 5xx errors, timeouts and latency never breached), so the ramp stops when the app nodes saturate. At the same number of connected users, `v12.2.0-rc2` uses less app CPU: at 16000 users 67.6% vs 80.5% in the second run (66.5% vs 81.9% in the first). Per request, Pyroscope shows 1563 µs vs 1816 µs of CPU in the second run (1633 µs vs 1904 µs in the first run), about 14% less. The largest differences are in `App.ProcessSessionAttributesRequest` (259 µs -> 16 µs per request, in both runs; `getSessionAttributeFieldsByName` alone goes from 152 µs to 4 µs) and in `WebConn.ShouldSendEvent` (126 µs -> 98 µs). The first one matches the session attribute schema cache added in [#38362](https://github.com/mattermost/mattermost/pull/38362) (via #39570, cherry-picked as #40233); the second matches the websocket changes in #38992 (allocation-free `ShouldSendEvent`) and #38993 (compact channel membership). Caveats: each result comes from a single run per build, the Go toolchain also changed (1.26.10 -> 1.27.3), database CPU is not observable from these tests, and `v12.2.0-rc2` ended within about 1% of the 20000 `MaxActiveUsers` cap, so its real limit may be slightly higher.
  - Second run (same configs, new clusters): bounded errors 7667 -> 7511 (\-2.03%), unbounded errors 28912 -> 35776 (+23.74%, again roughly proportional to the extra load). The Grafana snapshots and graphs below are from the first run.
  - Bounded test: no significant difference in the metrics considered. Errors went from 7497 to 7271 (\-3.01%), CPU utilization is slightly lower than the base after the ramp, and average API times are flat or improved (e.g. `getProfileImage` avg 88ms -> 30ms, `addTeamMember` avg 581ms -> 495ms, `createPost` avg 106ms -> 97ms).
- A few outliers are worth noting:
  - Bounded: `patchPost` p99 147ms -> 355ms (+141.26%), with a smaller average change (22ms -> 26ms, +18.07%). `searchPostsInAllTeams` avg 173ms -> 197ms (+13.84%). `PostStore.AnalyticsPostCount` avg 261ms -> 532ms (+103.63%) and p99 498ms -> 995ms (+99.90%); this is a background analytics query rather than a user-facing path, and it also regressed in the previous comparison (avg 569ms -> 752ms), so it may be worth a look. Other p99 store increases are on small absolute values (e.g. `ChannelStore.Save` p99 24ms -> 67ms, `RoleStore.ChannelHigherScopedPermissions` p99 5ms -> 21ms).
  - Unbounded: `searchPostsInAllTeams` avg 785ms -> 1.148s (+46.23%) and `searchPostsInTeam` avg 397ms -> 571ms (+43.80%), `createUser` p99 476ms -> 1.687s, `addTeamMember` p99 994ms -> 2.045s and `ChannelStore.GetMembers` p99 49ms -> 240ms. These tests run until saturation, and `v12.2.0-rc2` sustained about 20% more users, so these numbers are not a like-for-like comparison with the base. Errors went from 27217 to 35096 (+28.95%), which is roughly proportional to the extra load (1.65 vs 1.78 errors per supported user).
- Several operations improved notably in the unbounded test, e.g. `getProfileImage` avg 45ms -> 16ms (\-65.01%), `followThreadByUser` avg 35ms -> 16ms (\-54.61%) and p99 410ms -> 194ms (\-52.68%), and `PropertyFieldStore.GetForGroup` avg 187ms -> 74ms (\-60.40%).

## Action Items

- Release can continue as planned.
- The supported users increase reproduced on a second full run, so it does not need further confirmation beyond the usual check on the next RC. Keep an eye on `PostStore.AnalyticsPostCount` and on `patchPost` tail latency.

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

### Supported users in unbounded test (first run, second run)

| v12.1.1 | v12.2.0-rc2 | Delta   |
| ------- | ----------- | ------- |
| 16448   | 19739       | +20.01% |
| 16774   | 19796       | +18.02% |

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
