# Week 9: Memory Capacity and Shared Hadoop Jobs

Two questions this week. How much data does it take to run a VM out of memory? And what happens when several students submit Hadoop jobs at the same moment? Nothing was crashed on purpose, and no cluster settings were changed.

Code and full numbers: [`week-09/` README](https://github.com/batmandoescalc/big_data/blob/noah/week-09-capacity-concurrency/week-09/README.md), pull requests [#25](https://github.com/batmandoescalc/big_data/pull/25) and [#27](https://github.com/batmandoescalc/big_data/pull/27), issue [#24](https://github.com/batmandoescalc/big_data/issues/24).

## What was asked, and where it is

| Goal ([#24](https://github.com/batmandoescalc/big_data/issues/24)) | Status | Where |
| --- | --- | --- |
| Estimate GBs to crash the VMs | ✅ About 50 million keys, 1.6 GB of key data, per worker | [Memory](#1-how-much-data-fills-a-worker) |
| Simulate about 30 students submitting at once | ✅ 30 submitted; the head node ran out of memory first | [30 at once](#3-30-jobs-at-once-the-head-node-is-the-limit) |
| Work together to simulate multiple users | ✅ Two accounts, same start time, five rounds | [Rounds](#2-two-students-at-the-same-moment) |
| Noah's fix for write access on the VMs | ✅ Both students have their own HDFS folder | Week 8's cluster jobs ran from it |
| Apples-to-apples, estimate vs exact | ✅ All four sketches, plus FM vs exact on the cluster | [Week 8](Week-8:-Streaming-Sketches-on-Real-Wikipedia-Traffic) |
| Run on a year of Wikipedia data | ⏳ Not done yet; planned next | |

## 1. How much data fills a worker

![Memory growth, exact set vs FM sketch](Week-9-memory-growth.svg)

We kept unique keys in a Python set inside a small memory-capped box (a cgroup), so only that one program gets stopped. It was stopped right at each cap, the same way on two repeats. FM, on the same keys, stayed flat. Scaling the measured cost (112 to 119 bytes per key) to a worker's free memory gives the crash estimate. **This is an estimate, not a measured crash.**

## 2. Two students at the same moment

![Five rounds of joint submissions](Week-9-rounds.svg)

Both students started the same small job (10,000 events, checked against a known answer) at an agreed time from their own accounts. Up to 4 each, every output matched. YARN queued the extras and never ran more than 2 at once.

## 3. 30 jobs at once: the head node is the limit

![Head node memory during 15 jobs each](Week-9-head-node-memory.svg)

The workers were fine. The bottleneck is the head node: every submitted job runs a client program there (about 209 MB), and YARN does not count it. At 30 jobs the head node went from 3.4 GB to 0.35 GB free in 45 seconds, and both students' safety guards fired. **For a class of 30, students should not all submit from the head node at once.**

## 4. What we fixed so it is safe to repeat

![Launcher before and after](Week-9-launcher.svg)

The 10-each round never started because 20 sign-ins at once hit the server's limit. In the 15-each round, stopping did not clean up. The launcher now signs in once per student, refuses a round that would not fit in the head node's memory, and cleans up everything it started.

## Limits

- The crash numbers are extrapolated from small runs of one synthetic workload.
- Each round ran once, with one small job type.
- The new cleanup was proven on the head node with harmless stand-in programs, not yet on a real Hadoop round.

## Next

- A year of Wikipedia data on the cluster.
- One small round (4 each) with the new launcher, to prove cleanup on real Hadoop jobs.
