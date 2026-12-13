# Week 8: Streaming Sketches on Real Wikipedia Traffic

**Finding:** FM shuffled about 0.95 MB versus 2.71 GB for the exact reference, taking 143 versus 231 seconds at 3.26% error.

**Read with this limit:** Pageview events are not article content. One day/seed/configuration cannot establish universal speed or accuracy.

> Historical experiment: results below describe the stated run, not a live
> cluster-health check. See [Home](Home) for the current student workflow.

Week 7 built four streaming sketches (Bloom, Flajolet-Martin, AMS, DGIM) and tested them on made-up clicks. This week we ran them on a real day of Wikipedia traffic, checked every answer against the exact one, and timed a sketch against an exact count on the real cluster.

Code and full numbers: [`week-08/` README](https://github.com/batmandoescalc/big_data/blob/dev/week-08/README.md), pull request [#23](https://github.com/batmandoescalc/big_data/pull/23), issue [#22](https://github.com/batmandoescalc/big_data/issues/22).

## What was asked, and where it is

| Goal ([#22](https://github.com/batmandoescalc/big_data/issues/22)) | Status | Where |
| --- | --- | --- |
| Find a dataset to test the streaming algorithms | ✅ One day of Wikipedia pageviews, 1.19 GB | [Dataset](#dataset) |
| Run them, check the outputs, say what they tell us | ✅ All four compared with exact references; report the observed error | [Results](#1-every-sketch-against-the-exact-answer) |
| How many GB it takes to crash the VMs (memory) | ✅ Moved to Week 9 (Noah) | [Week 9](https://github.com/batmandoescalc/big_data/wiki/Week-9%3A-Memory-Capacity-and-Shared-Hadoop-Jobs) |
| Section 4.6.6: reduce DGIM's error | ✅ Worst error 48% to 10% | [DGIM 4.6.6](#3-dgim-466-worst-error-48-to-10) |
| Our follow-up plan: exact job, real-cluster runner, full-day timing on one machine, cleanup | ✅ All four done | [Sketch vs exact on the cluster](#2-sketch-vs-exact-on-the-real-cluster) |

## Dataset

Wikimedia's hourly pageview counts (CC0), all 24 hours of **2026-10-27**: 1.19 GB gzipped, **135 million** lines, **49.5 million** different pages. Each line is one page's views in one hour, for example `en.m Golden_Horn 9 0`. The downloader fetches the currently published files; it does not verify a frozen historical per-file SHA-256 manifest. Wikimedia republished some hours after the original experiment, so a fresh download is not guaranteed to reproduce this snapshot. Manifest freezing/verification is tracked in issue #36.

## 1. Every sketch against the exact answer

| Sketch | Question about the day | Estimate | Exact | Error |
| --- | --- | ---: | ---: | ---: |
| Bloom | Pages read in the last hour that were read earlier | 4,258,683 | 4,254,618 | 0.10% |
| FM | How many different pages were read | 51,087,463 | 49,476,423 | 3.26% |
| AMS | How lopsided the views are (second moment) | 1.16742e13 | 1.16745e13 | 0.002% |
| DGIM | Hot lines in the last million lines | 564 | 461 | 22.3% (bound 50%) |

![Peak memory per algorithm, sketch vs exact](Week-8-memory.svg)

| Algorithm | Sketch wall time | Exact wall time | Sketch peak RSS | Exact peak RSS |
| --- | ---: | ---: | ---: | ---: |
| Bloom | 506 s | 221 s | 87 MB | 142 MB |
| FM | 219 s | 237 s | 19 MB | 144 MB |
| AMS | 217 s | 257 s | 21 MB | 174 MB |
| DGIM | 186 s | 188 s | 19 MB | 19 MB |

Each row is one full pass per method in a fresh process on the same laptop;
these are single observations, not repeated timing distributions. Exact Bloom,
FM and AMS use disk partitioning as well as sets/dictionaries. Their smaller
RSS is not the memory cost of keeping all 49 million keys in one in-memory set.

Each bar is one full pass over the day on one machine. **Read it for memory, not speed:** the exact side uses Python's fast built-in sets, so speed is compared on the cluster below. What it says about Wikipedia: 78% of pages read in the last hour were already read that day, and views are as concentrated as if everyone read only about 12,500 pages.

## 2. Sketch vs exact on the real cluster

![FM vs exact count on the class cluster](Week-8-shuffle.svg)

The fair speed test. Two Hadoop jobs read the same day from HDFS on the class cluster. The FM mappers send only their 4,096 registers. The exact mappers send every page. **Shuffle reduction is a major observed difference, not the whole runtime.**
Both jobs also pay input, scheduling and task-startup costs. In this run FM took
143 s versus 231 s, shuffling 949,696 bytes versus 2,708,423,952 bytes. FM sent
98,304 records versus 135,421,176; its estimate was 3.26% high. Those are measured
results for this day and configuration, not a universal speed guarantee.

The sorted exact Python reducer keeps only its previous key and a counter; its
Python state does not grow with distinct pages. Hadoop's shuffle/sort and JVM
resources are separate from that reducer state. The reference counts use
64-bit hashed page keys, so they retain a small hash-collision risk.

## 3. DGIM 4.6.6: worst error 48% to 10%

![DGIM error by r](Week-8-dgim-4.6.6.svg)

Keeping r buckets of each size instead of 2 shrinks the one "unsure" bucket's share. At r = 9 the worst error fell from 48% to 10% for about 1 KB of memory.

## 4. A bug this found in Week 7

![Week 7 DGIM bug, before and after](Week-8-dgim-bug.svg)

Fixed in Week 7 to follow the book.

## Limits

- One day and one random seed. FM's 3.3% is about twice its typical error.
- The files are sorted by site and title, not time, so "the last million lines" stands in for "the most recent events".
- Bloom, AMS and DGIM stay single-machine. DGIM depends on stream order, and the other two need new job designs.

## Next

- The year-of-pageviews experiment was not completed. [Issue #24](https://github.com/batmandoescalc/big_data/issues/24) records it as superseded by the topic/article-text pilot in #30. It is not a current scheduled run.
