# Midsemester Checkpoint: Repository Guide

> Historical experiment: results below describe the stated run, not a live
> cluster-health check. See [Home](Home) for the current student workflow.

This was Week 6. The checkpoint paused new experiments and organized the independent study so
a new reader can answer three questions: What was studied? Which code performs
each task? What did each experiment show?

The tables below stop at Week 5. For all eleven weeks, use the current
[study guide](https://github.com/batmandoescalc/big_data/blob/main/docs/REPOSITORY_GUIDE.md). The [glossary](https://github.com/batmandoescalc/big_data/blob/main/docs/GLOSSARY.md)
explains unfamiliar terms, and the [Week 6 README](https://github.com/batmandoescalc/big_data/blob/main/week-06/README.md)
links the original review.

## What changed

- Added a root **Getting Started** path with prerequisites, local tests,
  cluster boundaries, and navigation.
- Added `docs/REPOSITORY_GUIDE.md`, which indexes the major topics, scripts,
  functions, and verified results across Weeks 1-5.
- Added contribution guidance covering branches, review, reproducibility, and
  privacy.
- Preserved Max's read-only VM preflight script and Matt's explanatory comments
  for the shared timing utility, retaining their original Git authorship.
- Audited the remaining branches before preparing the `dev`-to-`main` review.

## Key reusable entry points

An entry point is the file or folder to open first for a task.

| Area | Entry point | Purpose |
| --- | --- | --- |
| Cluster inspection | `scripts/preflight.sh` | Read-only inspection before installation work. |
| Word count | `week-02/scripts/wordcount/` | Distributed token counting and aggregation. |
| Relational pipeline | `week-03/scripts/` | Relation preparation, SQL reference, Hadoop join/aggregation, and verification. |
| Similarity search | `week-04/scripts/` | Finds similar transcript passages without comparing every pair. Covers shingling, minhash, LSH, plotting, and Hadoop candidate generation. |
| Shared timing | `common/benchmark/run_timed.py` | Versioned JSON timing, status, IDs, and selected Hadoop counters. |
| Scaling benchmark | `week-05/scripts/` | Generic map-side join, Wikipedia preparation, repeated runs, and summaries. |

## Results at a glance

| Capability | Verified result |
| --- | --- |
| Hadoop cluster | One controller and three workers passed HDFS/YARN and MapReduce acceptance checks. |
| Word count | 355,040 word occurrences and 8,184 distinct words; exact local agreement. |
| Relational operations | 8,420 joined Apollo utterances and four aggregates; exact SQLite agreement. |
| Similarity search | 8,842 deduplicated Hadoop candidates identical to local LSH output. A candidate is a pair of passages worth checking, not a confirmed match. |
| Map-side join | Same Apollo totals with one Hadoop job; observed time fell from about 95 to 47 seconds. |
| Wikipedia scaling | Exact outputs at every tested size; SQLite timing includes loading and Hadoop excludes staging, the copy into HDFS. See [Week 5](Week-5-Scaling-Join-Design-and-Runtime-Investigation). |

## Validation

All 67 Week 2-5 unit tests at the checkpoint passed in Linux/WSL. The checkpoint also
checks Markdown links, shell syntax, whitespace, and tracked content for
obvious private access material. Native Windows Python is not the supported
environment for the installer-guard tests because they use Unix account and
filesystem behavior.

The number of tests has grown since. To check the current code on Linux or WSL, run
`bash scripts/run-tests.sh` from the repository root. It does not contact the cluster.

## Scope

This week did not provision machines, modify Hadoop configuration, download
new data, or add a new algorithm. It made the existing work easier to find,
understand, reproduce, and review.
