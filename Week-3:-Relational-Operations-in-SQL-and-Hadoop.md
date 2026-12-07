# Week 3: Relational Operations in SQL and Hadoop

**Finding:** SQLite and Hadoop agreed on 8,420 joined rows and all four category totals.

**Read with this limit:** Two-job Hadoop startup dominated this small input; a reducer-order bug led to the later Week 5 join redesign.

> Historical experiment: results below describe the stated run, not a live
> cluster-health check. See [Home](Home) for the current student workflow.

## Objectives

- Apply the natural-join and grouping/aggregation ideas from MMDS Section 2.3.
- Run the same calculation in SQLite and Hadoop Streaming.
- Record runtime without treating a small exercise as a scalability benchmark.
- Investigate how Spark and TensorFlow relate to the project.

## Apollo relational data

The Week 2 air-to-ground transcript was converted into two relations:

| Relation | Contents |
| --- | --- |
| `utterances` | utterance ID, mission time, speaker code, word count, and text |
| `speakers` | speaker code, category, and description |

The parser produced 8,430 utterances and 12 speaker records. Ten utterances used four speaker labels outside the selected NASA lookup. A natural join correctly omitted those unmatched rows instead of inventing metadata. Ten timestamp-like headers containing apparent transcription errors were also reported rather than silently corrected.

## SQL implementation

SQLite loaded both TSV relations into memory. It joined them on `speaker_code`, grouped the joined rows by speaker category, and calculated `COUNT(*)` and `SUM(word_count)`.

```sql
SELECT s.category, COUNT(*), SUM(u.word_count)
FROM utterances AS u
JOIN speakers AS s
  ON s.speaker_code = u.speaker_code
GROUP BY s.category
ORDER BY s.category;
```

## Hadoop implementation

Two Hadoop Streaming jobs performed the equivalent work:

1. Both input relations were keyed by speaker code. A reducer joined speaker metadata to every utterance with that code.
2. Joined rows were keyed by category. A second reducer counted utterances and summed word counts.

The first live attempt exposed an important distributed-systems issue: Hadoop groups by key but does not guarantee the order of values inside a group. The original reducer assumed metadata would arrive first and emitted only 4,705 rows. It was fixed to buffer values inside each speaker group, and a reversed-order regression test was added. The corrected job emitted 8,420 rows.

## Results

| Speaker category | Utterances | Total words |
| --- | ---: | ---: |
| crew | 4,490 | 53,303 |
| mission-control | 3,884 | 61,246 |
| recovery | 11 | 66 |
| remote-site | 35 | 233 |

SQLite and Hadoop produced exactly the same 8,420 joined rows and four aggregate rows after canonical sorting. Both joined-output hashes were `005dd1a568a42cd191c060df7907cbbc20b33709828021012b44d4e0fb9929ad`; both aggregate hashes were `aa60fb72284e97b1a893282abaec961925abe28c6ad7a637db048963cfdc6d3e`.

## Interpreting the results

The join and aggregation produced four speaker categories. Crew members made 53.33% of the matched utterances but only 46.41% of the words, averaging 11.87 words per utterance. Mission control made 46.13% of the utterances but 53.33% of the words, averaging 15.77 words per utterance.

A cautious interpretation is that crew communication was somewhat more frequent but usually shorter, while mission-control turns more often contained longer instructions or explanations. This is a description of the transcript data, not a psychological conclusion about individual speakers; transcript conventions and missing context limit what can be inferred.

## Join correctness and buffering

The initial reduce-side join assumed that speaker metadata would arrive before utterance records in each reducer key group. Hadoop guarantees grouping by key, but it does not guarantee value order within that group. The initial live output therefore contained only 4,705 joined rows.

The corrected reducer buffered utterances until the speaker metadata was available. It then produced all 8,420 expected joined rows, and the joined output and aggregate totals matched SQLite exactly.

However, buffering is not ideal for a scalable join: a popular key could force one reducer to hold too many fact records in memory. Week 5 therefore replaces this pattern for new work with a map-side replicated join, where the small speaker lookup table is sent to each mapper and each utterance is joined immediately.

## Runtime interpretation

SQLite completed the full Apollo command in approximately 0.20 seconds, while the original two-job Hadoop pipeline took approximately 95.34 seconds. This does not mean Hadoop is incorrect or universally slower. The Apollo input was only about 2.2 MB, so it was too small to offset Hadoop's fixed costs: two YARN submissions, container/JVM/Python startup, shuffle and sort phases, an intermediate HDFS write/read, and reducers.

The Week 5 one-job map-side version removed a YARN submission and the intermediate HDFS output. It matched SQLite exactly and took approximately 46.59 seconds. This supports the conclusion that much of the original time was fixed distributed-system overhead rather than computation on the transcript itself.

## Runtime

| Operation | Wall-clock time |
| --- | ---: |
| SQLite database load and queries | 0.042678 seconds |
| SQLite full command | 0.197213 seconds |
| Hadoop natural join | 40.968471 seconds |
| Hadoop grouping and aggregation | 46.369373 seconds |
| Hadoop full two-job pipeline | 95.340955 seconds |

This is a small Apollo relational input derived from the transcript, not a large-data benchmark. Hadoop's process startup, YARN scheduling, container allocation, and shuffle overhead dominate this run. SQLite uses one local process. These measurements demonstrate behavior and overhead; they do not establish how either system scales.

## Section 2.4 research

Spark supports transformations such as maps, filters, joins, and grouping, and actions trigger lazy evaluation. RDD lineage allows lost partitions to be rebuilt without writing every intermediate result to storage. A useful first Spark application would repeat this Week 3 pipeline, followed later by distributed clustering.

Spark is separate software but can use the existing HDFS and YARN cluster, so another VM is not necessary. The Spark 3.5 line supports the cluster's Java 11 runtime. Spark 4 requires Java 17 and would complicate the current Hadoop 3.4.3 environment. No Spark package or cluster configuration was changed this week.

TensorFlow is designed for tensor and machine-learning workflows, not this relational comparison. A possible later application is classifying transcript segments by speaker role or mission phase, provided a labeled dataset and evaluation measure are developed first.

## Avoiding AI slop

- Connect every feature to an assignment requirement or textbook concept.
- Preserve raw data and make transformations reproducible.
- Report malformed and unmatched records instead of guessing.
- Check Hadoop with an independent SQLite implementation.
- Preserve and explain failed experiments.
- Limit performance claims to what was actually measured.
- Review, test, and understand AI-assisted code before presenting it.

The repository contains the [complete Week 3 code, tests, commands, and discussion](https://github.com/batmandoescalc/big_data/tree/noah/week-03-relational-operations/week-03).
