# Week 9: Memory Capacity and Shared Hadoop Jobs

**Finding:** An exact set used about 112–119 bytes per key in capped tests; shared submissions exposed controller-client pressure.

**Read with this limit:** The worker threshold is extrapolated; the 30-job round stopped at safety guards and did not demonstrate a VM crash.

> Historical experiment: results below describe the stated run, not a live
> cluster-health check. See [Home](Home) for the current student workflow.

Two questions this week. How much data does it take to run a VM out of memory? And what happens when several students submit Hadoop jobs at the same moment? Nothing was crashed on purpose, and no cluster settings were changed.

Code and full numbers: [`week-09/` README](https://github.com/batmandoescalc/big_data/blob/main/week-09/README.md), pull requests [#25](https://github.com/batmandoescalc/big_data/pull/25) and [#27](https://github.com/batmandoescalc/big_data/pull/27), issue [#24](https://github.com/batmandoescalc/big_data/issues/24).

## What was asked, and where it is

| Goal ([#24](https://github.com/batmandoescalc/big_data/issues/24)) | Status | Where |
| --- | --- | --- |
| Estimate GBs to crash the VMs | ✅ About 50 million keys, 1.6 GB of key data, per worker | [Memory](#1-how-much-data-fills-a-worker) |
| Simulate about 30 students submitting at once | ✅ 30 submitted; controller RAM fell and safety guards stopped the round | [30 at once](#3-30-jobs-at-once-the-head-node-is-the-limit) |
| Work together to simulate multiple users | ✅ Two accounts, same start time, five rounds | [Rounds](#2-two-students-at-the-same-moment) |
| Noah's fix for write access on the VMs | ✅ Both students have their own HDFS folder | Week 8's cluster jobs ran from it |
| Apples-to-apples, estimate vs exact | ✅ All four sketches, plus FM vs exact on the cluster | [Week 8](https://github.com/batmandoescalc/big_data/wiki/Week-8%3A-Streaming-Sketches-on-Real-Wikipedia-Traffic) |
| Run on a year of Wikipedia data | Not completed; superseded by the topic/article-text pilot in #30 | |

## 1. How much data fills a worker

![Memory growth, exact set vs FM sketch](Week-9-memory-growth.svg)

We kept unique keys in a Python set inside a small memory-capped box (a cgroup), so only that one program gets stopped. It was stopped right at each cap, the same way on two repeats. FM, on the same keys, stayed flat. Scaling the measured cost (112 to 119 bytes per key) to a worker's free memory gives the crash estimate. **This is an estimate, not a measured crash.**

## 2. Two students at the same moment

![Five rounds of joint submissions](Week-9-rounds.svg)

Both students started the same small job (10,000 events, checked against a known answer) at an agreed time from their own accounts. Up to 4 each, every output matched. YARN queued the extras and never ran more than 2 at once. All six configured
vcores were allocated at the peak, but the queue's roughly 2 GiB
ApplicationMaster allowance also constrained concurrency; this does not isolate
CPU as the only cause. Waiting increased completion time even though each
small job's own execution remained short.

## 3. 30 jobs at once: the head node is the limit

![Head node memory during 15 jobs each](Week-9-head-node-memory.svg)

The workers were fine. The bottleneck is the head node: every submitted job runs a client program there (about 209 MB), and YARN does not count it. Thirty clients would need about 6,270 MB, more than the roughly 5,655 MB the idle head node had available. Both students' safety guards fired.

The [memory log](https://github.com/batmandoescalc/big_data/blob/main/week-09/results/controller-memory-fifteen-each.txt) shows how fast it fell. The agreed start was 15:51:00.

| Time | Available memory | Since the 15:51:01 sample |
| --- | ---: | ---: |
| 15:51:01 | 5,534 MB | 0 s |
| 15:51:18 | 3,454 MB | 17 s |
| 15:52:04 | 351 MB | 63 s |

The drop from 3,454 to 351 MB took 46 seconds, which the graph rounds to about 45. The full drop from 5,534 MB took 63 seconds.

**The safety stop is evidence of controller pressure, not an observed VM
crash or 30 simultaneously executing tasks.** Of the 30 submitted applications,
16 ultimately succeeded and 14 were cancelled. Two user accounts submitting 15
jobs each simulate a burst; they are not 30 distinct authenticated students.
For a class-sized burst, account for clients outside YARN before submission.

## 4. What we fixed so it is safe to repeat

![Launcher before and after](Week-9-launcher.svg)

The 10-each round never started because 20 sign-ins at once hit the server's limit. In the 15-each round, stopping did not clean up. The launcher now signs in once per student, applies a conservative per-launcher client-memory budget and is designed to
clean up its own jobs, including late application IDs. The budget counts only
that launcher's clients: two students still need to coordinate the combined
load. Cleanup tests used stand-ins; successful real-Hadoop abort recovery is
not claimed.

## Limits

- The crash numbers are extrapolated from small runs of one synthetic workload.
- Each round ran once, with one small job type.
- The new cleanup was proven on the head node with harmless stand-in programs, not yet on a real Hadoop round.

## Next

- Historical follow-ups were a year-scale dataset and live abort-cleanup validation. The year-scale task was superseded, and neither is required to use the local notebook.
- The current classroom path downloads VM data and performs analytics on the student's computer; see the [access guide](Student-Notebook-and-Data-Access).
