# Week 8: Streaming Sketches on Real Wikipedia Traffic

Week 7 built four streaming sketches (Bloom, Flajolet-Martin, AMS, DGIM) and tested them on made-up clicks. This week we ran them on a real day of Wikipedia traffic, checked every answer against the exact one, and timed a sketch against an exact count on the real cluster.

Code and full numbers: [`week-08/` README](https://github.com/batmandoescalc/big_data/blob/max/week-08-wikipedia-streams/week-08/README.md), pull request [#23](https://github.com/batmandoescalc/big_data/pull/23), issue [#22](https://github.com/batmandoescalc/big_data/issues/22).

## What was asked, and where it is

| Goal ([#22](https://github.com/batmandoescalc/big_data/issues/22)) | Status | Where |
| --- | --- | --- |
| Find a dataset to test the streaming algorithms | ✅ One day of Wikipedia pageviews, 1.19 GB | [Dataset](#dataset) |
| Run them, check the outputs, say what they tell us | ✅ All four within their error bounds | [Results](#1-every-sketch-against-the-exact-answer) |
| How many GB it takes to crash the VMs (memory) | ✅ Moved to Week 9 (Noah) | [Week 9](Week-9:-Memory-Capacity-and-Shared-Hadoop-Jobs) |
| Section 4.6.6: reduce DGIM's error | ✅ Worst error 48% to 10% | [DGIM 4.6.6](#3-dgim-466-worst-error-48-to-10) |
| Our follow-up plan: exact job, real-cluster runner, full-day timing on one machine, cleanup | ✅ All four done | [Sketch vs exact on the cluster](#2-sketch-vs-exact-on-the-real-cluster) |

## Dataset

Wikimedia's hourly pageview counts (CC0), all 24 hours of **2026-10-27**: 1.19 GB gzipped, **135 million** lines, **49.5 million** different pages. Each line is one page's views in one hour, for example `en.m Golden_Horn 9 0`. One command downloads it again and checks every file's SHA-256.

## 1. Every sketch against the exact answer

| Sketch | Question about the day | Estimate | Exact | Error |
| --- | --- | ---: | ---: | ---: |
| Bloom | Pages read in the last hour that were read earlier | 4,258,683 | 4,254,618 | 0.10% |
| FM | How many different pages were read | 51,087,463 | 49,476,423 | 3.26% |
| AMS | How lopsided the views are (second moment) | 1.16742e13 | 1.16745e13 | 0.002% |
| DGIM | Hot lines in the last million lines | 564 | 461 | 22.3% (bound 50%) |

![Peak memory per algorithm, sketch vs exact](Week-8-memory.svg)

Each bar is one full pass over the day on one machine. **Read it for memory, not speed:** the exact side uses Python's fast built-in sets, so speed is compared on the cluster below. What it says about Wikipedia: 78% of pages read in the last hour were already read that day, and views are as concentrated as if everyone read only about 12,500 pages.

## 2. Sketch vs exact on the real cluster

![FM vs exact count on the class cluster](Week-8-shuffle.svg)

The fair speed test. Two Hadoop jobs read the same day from HDFS on the class cluster. The FM mappers send only their 4,096 registers. The exact mappers send every page. **The shuffle is the whole cost**, and it grows with the data for the exact job but not for FM.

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

- A year of Wikipedia data, on the real cluster (planned).
