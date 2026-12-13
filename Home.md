# Big data: what we built and what we learned

Noah Steinberg and Maxwell Hawksby's CSE 4099 independent study, supervised by
Matthew Lamoureux. We connected *Mining of Massive Datasets* to reproducible
experiments on one Hadoop controller and three workers.

## Start here

- **Students:** [download VM data and analyze it in a notebook](Student-Notebook-and-Data-Access).
  The draft includes a network-free example, an unfinished student version and
  an instructor key. Shared chess-opening access passed from Noah's account on December 13.
- **Reviewers:** read the findings below, then follow a weekly page for the
  method, numbers, interpretation, limitations and evidence.
- **Code:** [repository on dev](https://github.com/batmandoescalc/big_data/tree/dev),
  [functions and results index](https://github.com/batmandoescalc/big_data/blob/dev/docs/REPOSITORY_GUIDE.md),
  [glossary](https://github.com/batmandoescalc/big_data/blob/dev/docs/GLOSSARY.md).

## Main findings

| Question | What we found | Why it matters / limit |
| --- | --- | --- |
| Does distributed execution produce the same answers? | Apollo word count and relational totals matched independent local references. | Correctness first; a tiny dataset does not prove a speed advantage. [Weeks 2](https://github.com/batmandoescalc/big_data/wiki/Week-2%3A-Examples-of-MapReduce-Algorithms) / [3](https://github.com/batmandoescalc/big_data/wiki/Week-3%3A-Relational-Operations-in-SQL-and-Hadoop). |
| When does Hadoop overhead matter less? | For one query, SQLite/Hadoop medians were 0.109/45.846 s at 2 MiB and 56.298/61.219 s at 2 GiB. | Historical timing scopes differ: SQLite includes load, Hadoop excludes HDFS staging. Do not infer an engine crossover; see issue #36. [Week 5](Week-5-Scaling-Join-Design-and-Runtime-Investigation). |
| Can LSH reduce comparisons? | On Apollo windows, the chosen setting recovered 93% of exact near-duplicate pairs; raw candidate precision was 39.2%. | Verify candidates with exact Jaccard; LSH can miss pairs. [Week 4](https://github.com/batmandoescalc/big_data/wiki/Week-4%3A-Finding-Similar-Items). |
| What does approximation save? | On one day of pageviews, FM took 143 s versus 231 s and shuffled about 0.95 MB versus 2.71 GB, with 3.26% count error. | Measured workload/configuration; approximation has an accuracy cost. [Week 8](https://github.com/batmandoescalc/big_data/wiki/Week-8%3A-Streaming-Sketches-on-Real-Wikipedia-Traffic). |
| What limits a burst of submissions? | At 30 submitted jobs, controller available RAM fell to about 351 MB and safety guards stopped the round. | Client processes outside YARN matter; smaller rounds observed at most two running jobs. No VM crash is claimed. [Week 9](https://github.com/batmandoescalc/big_data/wiki/Week-9%3A-Memory-Capacity-and-Shared-Hadoop-Jobs). |
| Can topic datasets survive a VM reset? | Three article datasets were built; volcanoes rebuilt byte-for-byte and yielded the same 365 LSH candidates locally and in Hadoop. | One topic completed the Hadoop path; volcano candidate precision/recall measured 54%/93%. Shared chess access passed from a second real account. [Week 10](https://github.com/batmandoescalc/big_data/wiki/Week-10%3A-Wikipedia-Datasets-and-Hadoop-Assignment-Pilot). |

## Current work and what is unfinished

[Notebook PR #35, ready for review](https://github.com/batmandoescalc/big_data/pull/35) contains the tested student starter, instructor key and access helper.

Updated **December 13, 2026**. [Issue #34](https://github.com/batmandoescalc/big_data/issues/34) tracks the notebook and
Wiki cleanup (Noah), plus GitHub cleanup, dataset access and Wikipedia-size
clarification (Max). The intended new flow is **VM storage → download → local
analytics**. It complements the historical Hadoop work.

- Week 8 and Week 9 PRs #23/#25 are merged into `dev`.
- Week 10 PRs [#31](https://github.com/batmandoescalc/big_data/pull/31), [#32](https://github.com/batmandoescalc/big_data/pull/32) and [#33](https://github.com/batmandoescalc/big_data/pull/33)
  remain unmerged. #31 and #35 are now ready for review; branch links still refer to unmerged work.
- The year-of-pageviews task was not completed; issue #24 records it as
  superseded. It is not a scheduled requirement for this notebook.
- Shared read-only access and Noah's real-topic notebook check passed.
  Topic quality, final course size/mode decisions and off-VM artifact backup remain open. No 1 GiB topic dataset was demonstrated.
- “Wikipedia is only 20–30 GB” is an incorrect generalization. Current text,
  compressed dumps and full revision history are different products; see the
  [scope correction](https://github.com/batmandoescalc/big_data/wiki/Week-10%3A-Wikipedia-Datasets-and-Hadoop-Assignment-Pilot#wikipedia-size-correct-the-scope).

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

Each experiment separates input preparation, correctness and measured runtime.
An estimate is labeled as an estimate; an untested follow-up is not a result.
Local/Hadoop equality establishes implementation agreement, not automatically
the accuracy of an approximate algorithm. Logical sketch bytes, process RSS,
compressed file size and uncompressed content bytes are different quantities.

## Environment and access

The controller coordinates HDFS/YARN; three workers store blocks and execute
tasks. Historical VMs had four vCPUs and 8 GB RAM each. Their current health and
free capacity must be checked when needed; old metrics are not a live status.
Read-only HDFS access and SSH login are separate permissions. Existing machines
are already provisioned: do not run the fresh-node installer on them.

Public pages contain examples, not private endpoints, NetIDs, keys, credentials
or authentication logs. Keep downloaded data and executed private notebooks
out of Git. Course access details belong in trusted private instructions.
