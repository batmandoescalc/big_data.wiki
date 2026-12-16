# Week 5: Scaling, Join Design, and Runtime Investigation

**Finding:** SQLite and Hadoop gave identical totals for four sizes of Wikipedia text. Their clocks covered different work. SQLite's time included loading the data, while Hadoop's left out copying it into HDFS, which we call staging.

**Read with this limit:** These times cannot show the size at which Hadoop becomes faster. The largest sample was 2 GiB, well short of the several hundred GB we had hoped to test.

> Historical experiment: results below describe the stated run, not a live
> cluster-health check. See [Home](Home) for the current student workflow.

## Goal

Week 5 investigated why SQLite completed the small Apollo relational query almost instantly while the original two-job Hadoop version took about 95 seconds. The work improved the join design, introduced shared timing evidence, and measured the same query on larger authentic Wikipedia samples.

## Join redesign

The corrected Week 3 reduce-side join produced all 8,420 expected joined rows and matched SQLite. Its initial repair buffered fact records because Hadoop guarantees key grouping but not value order within a key group. That is unsafe at scale when a popular key has many records.

The new pipeline uses a **map-side replicated join** for a small lookup table. The small table is called the dimension, here the Apollo speaker list. The long table holds the facts, here the utterances. Hadoop distributes the dimension table to every mapper; each mapper loads it once and joins facts immediately. It is like giving every clerk a copy of a short phone list so that nobody has to wait for a name to be looked up. A combiner and reducer aggregate count, words, and text bytes in one job. The combiner adds up rows on the mapper's side before they cross the network. In the Apollo run it turned 8,420 rows into seven. This removes the unbounded reducer buffer, one YARN submission, and intermediate HDFS join output. It is appropriate only when the dimension is small; large-to-large joins still need a partitioned reduce-side strategy.

Apollo validation reproduced the four existing category totals exactly. The optimized one-job Hadoop run took **46.586 seconds**, versus **95.341 seconds** for the historical two-job run.

## Apollo interpretation

| Category | Utterance share | Word share | Average words per utterance |
| --- | ---: | ---: | ---: |
| Crew | 53.33% | 46.41% | 11.87 |
| Mission control | 46.13% | 53.33% | 15.77 |

Crew members spoke slightly more often, but mission control supplied more words overall. A cautious transcript-level interpretation is that crew replies were generally shorter while mission-control turns more often carried instructions or explanations. This is descriptive, not a psychological conclusion.

## Wikipedia scaling experiment

The source was the completed September 2026 English Wikipedia `pages-articles-multistream` dump: 71 checksum-verified files totaling **24.96 GiB compressed**. The parser streamed bzip2/XML and created complete-record, nested samples without duplicating data. Nested means that each larger sample begins with every page in the smaller ones.

A namespace is Wikipedia's label for a kind of page, such as an article or a category. SQLite and Hadoop ran the same operation: join pages to namespaces, group by namespace, and calculate page count, total words, and total UTF-8 text bytes. Each engine ran three times at every size. The 24 engine runs form 12 paired comparisons (four sizes, three repetitions); those normalized outputs matched.

| Target | Page records | SQLite median | Hadoop median | Hadoop / SQLite |
| --- | ---: | ---: | ---: | ---: |
| 2 MiB | 95 | 0.109 s | 45.846 s | 419.7x |
| 128 MiB | 3,235 | 3.335 s | 48.885 s | 14.7x |
| 1 GiB | 27,016 | 24.368 s | 47.122 s | 1.93x |
| 2 GiB | 73,557 | 56.298 s | 61.219 s | 1.09x |

Each median is the middle of three runs, and the last column divides the Hadoop median by the SQLite median. At 2 GiB that is 61.219 / 56.298, or 1.09. Hadoop's median stayed between about 46 and 61 seconds because much of it is startup work that happens at any size. SQLite's grew from 0.1 to 56 seconds as it loaded more text.

The Hadoop command includes scheduling, process startup, HDFS reads and
shuffle. SQLite loads the input before executing SQL. To compare engines
fairly, measure staging and loading separately from execution on both systems.

## Timing-scope correction (December 13)

The table above compares different scopes: SQLite includes loading
its input, while Hadoop excludes HDFS staging. The reported elapsed values are
preserved observations; the 1.09 ratio is not a query-only engine comparison.
It is like timing one cook from the grocery store and another from a stocked
kitchen.
Noah recovered all 24 timing records and reproduced the eight summary medians.
A fair end-to-end/query-only split is proposed in
[issue #36](https://github.com/batmandoescalc/big_data/issues/36); it has not
been rerun or retroactively claimed. Keep this limitation with the table.

## Local check with known input

A separate December 16 check used 20,000 synthetic rows with quotes and
Unicode text. SQLite and the local streaming pipeline agreed in three of
three runs. Both ran on one computer. The local pipeline uses the same mapper
and reducer programs, with an ordinary sort standing in for Hadoop. The median time to create, load and index the SQLite database
was 0.056 seconds. The median SELECT, the query itself, took 0.0073 seconds.
Loading took nearly eight times as long as the question we wanted answered.
The [saved measurements](https://github.com/batmandoescalc/big_data/blob/main/week-05/results/local-fixture.json) hold all
three runs. These measurements explain why timing boundaries matter. They do not measure Hadoop.

## Shared runtime evidence

A shared versioned JSON timing utility under `common/benchmark/` is used by Weeks 3-5. Records include engine, dataset ID, input size, UTC start, elapsed time, exit status, output row count, and available YARN/Hadoop counters. The historical command times exclude download, verification, HDFS staging and XML normalization. SQLite loading was included.

## Limitation and next-scale proposal

The desired several-hundred-GB experiment is not claimed as complete. Raw Wikipedia XML normalization, which turns Wikipedia's export format into plain rows, was CPU-bound in this interactive run, so the live benchmark stopped at 2 GiB rather than publishing an unreliable partial larger result. The original raw timings and manifests are outside the repository.

At the time we saw two practical next steps, either an overnight/parallel Wikipedia transformation or a small ingestion pilot using Common Crawl WET files, which already contain extracted web text. Later weeks turned to data streams and topic datasets instead. A future pilot should measure conversion and HDFS-staging throughput before committing to hundreds of GB.

## Spark estimate

Spark was not installed. It may help a future multi-stage pipeline by reusing executors (worker processes that stay running between steps), broadcasting the tiny lookup table to all of them, and avoiding HDFS intermediates. However, a cold Spark-on-YARN job still has startup cost and is unlikely to beat SQLite at 2 MiB. A future Spark comparison should reuse the same query and input; no Spark result is claimed here. These historical suggestions are separate from the current notebook work.

## Verification

The complete Linux-controller regression suite passed: 20 Week 2 tests, 10 Week 3 tests, 22 Week 4 tests, and 15 Week 5 tests (**67 total**).

The [Week 5 README](https://github.com/batmandoescalc/big_data/blob/main/week-05/README.md) lists exact input sizes, first-run times and the commands for a fresh run.
