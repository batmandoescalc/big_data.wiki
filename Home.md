# Big data: what we built and what we learned

Noah Steinberg and Maxwell Hawksby's CSE 4099 independent study, supervised by
Matthew Lamoureux. We connected *Mining of Massive Datasets* to reproducible
experiments on one Hadoop controller and three workers.

## Start here

- [Teach a class](https://github.com/batmandoescalc/big_data/blob/main/docs/instructor/README.md). Choose a collection, verify student access and send one assigned version.
- [Do the exercise](Student-Notebook-and-Data-Access). Start offline, then use the instructor’s articles.
- [Review the eleven weeks](#explore-the-study). Follow a question to the result, its limits and the evidence.
- [Find the code](https://github.com/batmandoescalc/big_data/tree/main) · [Functions and results](https://github.com/batmandoescalc/big_data/blob/main/docs/REPOSITORY_GUIDE.md) · [Glossary](https://github.com/batmandoescalc/big_data/blob/main/docs/GLOSSARY.md)

## Main findings

| Question | What happened | How to read the result |
| --- | --- | --- |
| Did the machines agree? | Hadoop and our local checks counted the same 355,040 words and produced the same 8,420 joined rows. | These checks establish correctness on the Apollo transcripts. [Weeks 2](https://github.com/batmandoescalc/big_data/wiki/Week-2%3A-Examples-of-MapReduce-Algorithms) · [3](https://github.com/batmandoescalc/big_data/wiki/Week-3%3A-Relational-Operations-in-SQL-and-Hadoop) |
| When does Hadoop catch up? | At 2 MiB, median times were 0.109 s for SQLite and 45.846 s for Hadoop. At 2 GiB they were 56.298 s and 61.219 s. | SQLite timed loading. Hadoop started with its input already in place. We cannot tell where one would overtake the other. [Week 5](Week-5-Scaling-Join-Design-and-Runtime-Investigation) |
| Can we skip comparisons? | Locality-sensitive hashing (LSH) suggested 3,346 Apollo pairs across files. Exact comparison confirmed 1,311 of them (39.2%). | The shortcut found 93% of true pairs. It missed 99. [Week 4](https://github.com/batmandoescalc/big_data/wiki/Week-4%3A-Finding-Similar-Items) |
| What does an estimate save? | For one day of pageviews, Flajolet–Martin sent 0.95 MB between machines in 143 s. Exact counting sent 2.71 GB in 231 s. | The smaller transfer came with an estimate 3.26% above the exact count. [Week 8](https://github.com/batmandoescalc/big_data/wiki/Week-8%3A-Streaming-Sketches-on-Real-Wikipedia-Traffic) |
| Can two users submit 30 jobs? | Available controller memory fell to 351 MB. The safety checks stopped the run. Sixteen jobs finished and fourteen were cancelled. | Each submission uses controller memory even when the job is waiting. Smaller rounds saw at most two jobs running at once. [Week 9](https://github.com/batmandoescalc/big_data/wiki/Week-9%3A-Memory-Capacity-and-Shared-Hadoop-Jobs) |
| Can another person repeat the article search? | We saved three collections. Only volcanoes went through the Hadoop pilot. They rebuilt byte for byte and both runs suggested the same 365 pairs. A second account verified chess openings. | At 0.5, 54% of proposed pairs qualified and the search found 93% of all qualifying pairs. Most matches came from short list introductions. [Week 10](https://github.com/batmandoescalc/big_data/wiki/Week-10%3A-Wikipedia-Datasets-and-Hadoop-Assignment-Pilot#what-the-pilot-establishes) |

## Limits of the study

- We tested one day of pageviews. [Issue #24](https://github.com/batmandoescalc/big_data/issues/24) records why the year-long task was superseded.
- Shared read-only access and Noah's real-topic notebook check passed.
  Check topic relevance, class size and off-VM backups before each course. No 1 GiB topic dataset was demonstrated.
- “Wikipedia is only 20–30 GB” is an incorrect generalization. The
  [scope correction](https://github.com/batmandoescalc/big_data/wiki/Week-10%3A-Wikipedia-Datasets-and-Hadoop-Assignment-Pilot#wikipedia-size-correct-the-scope) distinguishes current text, compressed dumps and full revision history.

## Explore the study

| Week | What the page explains |
| --- | --- |
| [1: Foundations](https://github.com/batmandoescalc/big_data/wiki/Week-1%3A-Distributed-File-Systems-and-MapReduce-Foundations) | Replication, tasks, shuffle, failure recovery and the original SSH setup. |
| [2: Word count](https://github.com/batmandoescalc/big_data/wiki/Week-2%3A-Examples-of-MapReduce-Algorithms) | Token rules, Python mapper/reducer and 355,040 occurrences / 8,184 distinct words. |
| [3: Relational operations](https://github.com/batmandoescalc/big_data/wiki/Week-3%3A-Relational-Operations-in-SQL-and-Hadoop) | Join/group/aggregate, 8,420 matched utterances and why reducer value order mattered. |
| [4: Similarity search](https://github.com/batmandoescalc/big_data/wiki/Week-4%3A-Finding-Similar-Items) | Shingles, MinHash, LSH, exact reference, accuracy tradeoffs and the Hadoop comparison. |
| [5: Scaling](Week-5-Scaling-Join-Design-and-Runtime-Investigation) | Map-side join redesign, controlled input sizes and repeated runtime measurements. |
| [6: Repository checkpoint](Midsemester-Checkpoint-Repository-Guide) | Organization, reproducibility and reviewed Git workflow at the midsemester checkpoint. |
| [7: Streaming summaries](https://github.com/batmandoescalc/big_data/wiki/Week-7%3A-Mining-Data-Streams) | Bloom, FM, AMS, corrected DGIM and the live FM merge check. |
| [8: Real pageview traffic](https://github.com/batmandoescalc/big_data/wiki/Week-8%3A-Streaming-Sketches-on-Real-Wikipedia-Traffic) | Four sketch/exact comparisons, runtime/memory, shuffle reduction and DGIM correction. |
| [9: Memory and shared jobs](https://github.com/batmandoescalc/big_data/wiki/Week-9%3A-Memory-Capacity-and-Shared-Hadoop-Jobs) | Capped exact-set growth, queueing and controller pressure during shared submissions. |
| [10: Topic dataset pilot](https://github.com/batmandoescalc/big_data/wiki/Week-10%3A-Wikipedia-Datasets-and-Hadoop-Assignment-Pilot) | Article acquisition, manifests, reset recovery and measured pilot limitations. |
| [11: Student access](Student-Notebook-and-Data-Access) | Notebook setup, verified download, local analytics and expected fixture results. |

## How to read the evidence

Ask what went in, what was timed and how the answer was checked. For example,
the laptop and Hadoop suggested the same 365 volcano pairs. That agreement
tells us the two programs did the same work. Checking every pair tells us how
many they missed.

A small summary, the memory used by the whole program, a compressed download
and the text it expands into all have different sizes. Check which one a chart
measures before comparing two numbers.

## Environment and access

The controller coordinates storage (HDFS) and job scheduling (YARN). Three
workers store blocks and run tasks. Each virtual machine had four virtual
CPUs and 8 GB of memory during the study. Check current health and capacity
before a run. The machines are already configured. Never run the fresh-node
installer on them.

SSH lets you log in. HDFS permissions determine which files you can read.
Share access details privately through the course channel. Keep hostnames,
NetIDs, keys, authentication logs, downloaded data and executed private
notebooks out of Git.
