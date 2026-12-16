# Week 8: Streaming Sketches on Real Wikipedia Traffic

**Finding:** On one day of Wikipedia traffic, the Flajolet-Martin (FM) sketch estimated how many different pages were read and came out 3.26% high. Its Hadoop job sent about 0.95 MB across the shuffle where exact counting sent 2.71 GB, and took 143 seconds where exact counting took 231.

**Read with this limit:** These files record visits to pages and contain no article text. One day, one random seed and one configuration cannot establish universal speed or accuracy.

> Historical experiment: results below describe the stated run, not a live
> cluster-health check. See [Home](Home) for the current student workflow.

A sketch is a small running summary that gives an approximate answer without keeping every event. Week 7 built four streaming sketches (Bloom, Flajolet-Martin, AMS, DGIM) and tested them on made-up clicks. This week we ran them on a real day of Wikipedia traffic, checked every answer against the exact one, and timed a sketch against an exact count on the real cluster.

Code and full numbers: [`week-08/` README](https://github.com/batmandoescalc/big_data/blob/main/week-08/README.md), pull request [#23](https://github.com/batmandoescalc/big_data/pull/23), issue [#22](https://github.com/batmandoescalc/big_data/issues/22).

## Dataset

Wikimedia's hourly pageview counts (CC0), all 24 hours of **2026-10-27**: 1.19 GB gzipped, **135 million** lines, **49.5 million** different pages. Each line is one page's views in one hour, for example `en.m Golden_Horn 9 0`. That line says the Golden Horn page on mobile English Wikipedia had nine views in that hour. The last field is always 0 and is no longer used.

The results on this page use the original files. We checked all 24 archived files against their original hashes, which are fingerprints of their contents. Wikimedia has since republished part of the day, so a fresh
download on December 16 changed hours 00–11. The hash for hour 12 still
matched despite a newer modification date. The republished day contains
132,845,813 lines and 377,827,295 views. Compare hashes before reusing
the historical answers.

## 1. Every sketch against the exact answer

Each sketch answers one question by remembering much less than the full day.

- **Bloom** is a long row of switches. Each page turns on seven of them. If any of a page's switches is still off, the page is certainly new. If all seven are on, it was probably seen before.
- **FM** turns each page name into a random-looking number and remembers only the rarest pattern it has met. Rare patterns suggest many different pages, just as a long run of heads suggests many coin flips.
- **AMS** samples the stream to estimate the second moment, which squares each page's views and adds the squares. Two pages with 3 and 1 views score 9 + 1 = 10, while 2 and 2 score 8. Lopsided traffic scores higher.
- **DGIM** counts recent hot lines by grouping them into buckets and remembering roughly when each bucket ended. A hot line is a page with at least 100 views in one hour.

| Sketch | Question about the day | Estimate | Exact | Error |
| --- | --- | ---: | ---: | ---: |
| Bloom | Pages read in the last hour that were read earlier | 4,258,683 | 4,254,618 | 0.10% |
| FM | How many different pages were read | 51,087,463 | 49,476,423 | 3.26% |
| AMS | How lopsided the views are (second moment) | 1.16742e13 | 1.16745e13 | 0.002% |
| DGIM | Hot lines in the last million lines | 564 | 461 | 22.3% (bound 50%) |

Error is the gap divided by the exact answer. For FM that is (51,087,463 − 49,476,423) / 49,476,423, or 3.26%. DGIM promises to stay within 50%, so 22.3% is inside its bound.

The chart and table below come from a laptop, not the cluster. Blue bars are sketches and orange bars are exact counts. The dashed line marks the 19 MB that a pass used just to read the files, so only the part of a bar beyond it belongs to the method.

![Peak memory per algorithm, sketch vs exact](Week-8-memory.svg)

| Algorithm | Sketch wall time | Exact wall time | Sketch peak RSS | Exact peak RSS |
| --- | ---: | ---: | ---: | ---: |
| Bloom | 506 s | 221 s | 87 MB | 142 MB |
| FM | 219 s | 237 s | 19 MB | 144 MB |
| AMS | 217 s | 257 s | 21 MB | 174 MB |
| DGIM | 186 s | 188 s | 19 MB | 19 MB |

Each row is one full pass per method in a fresh process on the same laptop;
these are single observations, not repeated timing distributions. Peak RSS is the
most memory the process held at any moment. About 187 seconds of every time is
reading the files. Exact Bloom,
FM and AMS use disk partitioning as well as sets/dictionaries. Their smaller
RSS is not the memory cost of keeping all 49 million keys in one in-memory set.
These exact methods split the day into 64 temporary files on disk and counted one file at a time.

Each bar is one full pass over the day on one machine. **Read it for memory, not speed:** the exact side uses Python's fast built-in sets, so speed is compared on the cluster below. What it says about Wikipedia: 78% of pages read in the last hour were already read that day, and views are as concentrated as if everyone read only about 12,500 pages.

## 2. Sketch vs exact on the real cluster

![FM vs exact count on the class cluster](Week-8-shuffle.svg)

The fair speed test. Two Hadoop jobs read the same day from HDFS on the class cluster. The shuffle is the step where mappers send their results over the network to reducers. A register is one small slot that holds the rarest pattern FM has seen for its share of the pages. The FM mappers send only their 4,096 registers, and the reducer keeps the largest value for each one. The exact mappers send every page. In the left half of the chart the FM bar is barely visible because the exact job moved about 2,850 times as much data. **Shuffle reduction is a major observed difference, not the whole runtime.**
Both jobs also pay input, scheduling and task-startup costs. In this run FM took
143 s versus 231 s, shuffling 949,696 bytes versus 2,708,423,952 bytes. FM sent
98,304 records versus 135,421,176; its estimate was 3.26% high. The 98,304 records
are 24 mappers times 4,096 registers. Exact counting sent one record for every line
of input. Those are measured
results for this day and configuration, not a universal speed guarantee.

The sorted exact Python reducer keeps only its previous key and a counter; its
Python state does not grow with distinct pages. Hadoop's shuffle/sort and JVM
resources are separate from that reducer state. The reference counts use
64-bit hashed page keys, so they retain a small hash-collision risk.

## 3. DGIM 4.6.6: worst error 48% to 10%

The number 4.6.6 is the textbook section. DGIM packs hot lines into buckets of 1, 2, 4, 8 and so on. When we ask about the last million lines, the oldest bucket may be partly outside that range, so DGIM counts half of it. That half is the guess that causes the error. The setting `r` is how many buckets of each size DGIM may keep.

Read the chart from left to right for worst error, average error and memory. Lower is better in all three panels. Blue is Wikipedia traffic and orange is a made-up stream of coin flips. The dashed line is the textbook's worst case.

![DGIM error by r](Week-8-dgim-4.6.6.svg)

Keeping r buckets of each size instead of 2 shrinks the one "unsure" bucket's share. At r = 9 the worst error fell from 48% to 10% for about 1 KB of memory. These are the worst cases over many questions about one hour of traffic. The 22.3% in section 1 is a single question about the full day.

## 4. A bug this found in Week 7

The picture uses eight ones and asks how many are in the last five positions. The exact answer is 5. Our Week 7 code counted the oldest bucket of four in full and said 4 + 2 + 1 + 1 = 8. The book counts half of that bucket, giving 2 + 2 + 1 + 1 = 6.

![Week 7 DGIM bug, before and after](Week-8-dgim-bug.svg)

Fixed in Week 7 to follow the book.

## Limits

- One day and one random seed, the starting number that makes the random choices repeatable. FM's 3.3% is about twice its typical error.
- The files are sorted by site and title, not time, so "the last million lines" stands in for "the most recent events".
- Bloom, AMS and DGIM stay single-machine. DGIM depends on stream order, and the other two need new job designs.

## Next

- The year-of-pageviews experiment was not completed. [Issue #24](https://github.com/batmandoescalc/big_data/issues/24) records it as superseded by the topic/article-text pilot in #30. It is not a current scheduled run.
