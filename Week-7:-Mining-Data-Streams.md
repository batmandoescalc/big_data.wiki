# Week 7: Mining Data Streams

## Overview

This week studies Chapter 4 of *Mining of Massive Datasets*: how to answer
questions about data that arrives continuously without retaining the entire
stream. Instead of saving every event, a streaming algorithm keeps a compact
summary and accepts a measurable amount of approximation.

## Algorithms implemented

| Question | Algorithm | Summary retained | Trade-off |
| --- | --- | --- | --- |
| Has this user probably appeared before? | Bloom filter | Fixed bit array | A positive can be false; a negative cannot. |
| How many distinct users appeared? | Flajolet--Martin | Fixed hash-register array | Approximate distinct count. |
| Is activity concentrated among a few users? | AMS second moment | Fixed reservoir-selected counters | Approximate frequency statistic. |
| How many errors happened recently? | DGIM | Exponentially sized buckets | Approximate sliding-window count. |

The local event generator emits one deterministic JSON-line click event at a
time: sequence number, user ID, page ID, and HTTP-style status. A `500` status
is a one-bit error event for DGIM. Exact reference calculations are retained
only for small, finite test runs, so every approximation can be checked.

## Results

On a representative 10,000-event stream with 1,000 distinct users:

| Summary | Exact result | Estimate | Logical sketch memory |
| --- | ---: | ---: | ---: |
| FM distinct users | 1,000 | 1,015.6 (1.56% error) | 128 bytes |
| AMS second moment | 109,934 | 109,687.5 (0.22% error) | 1,024 bytes |
| DGIM recent errors | 35 | 46 (31.43% error) | 144 bytes |

The rare-error DGIM percentage is deliberately reported rather than hidden:
the absolute difference is 11 events, and DGIM trades precision for a small
bounded summary.

We also repeated three seeds at 10,000, 25,000, and 50,000 events with a
smaller 32-register FM sketch and 32 AMS estimators. The exact distinct-user
set grew from about 84 KiB to 780 KiB, while FM remained 32 bytes and AMS 512
bytes. Median FM error ranged from 2.45% to 11.47%. This is the central
Chapter 4 trade-off: fixed memory for approximate answers.

## Hadoop design and current status

Hadoop MapReduce is a batch system rather than a real-time streaming system.
The Hadoop prototype therefore distributes one bounded Flajolet--Martin batch:
each mapper emits its register maxima, and a reducer takes the maximum for
each register. This produces the same register state as processing the full
batch in one local process. Bloom filters can likewise merge with bitwise OR;
AMS and DGIM need more careful distributed boundary handling.

A read-only cluster check found three healthy workers, no active applications,
and no missing or corrupt HDFS blocks. The account used for the study does not
yet have a writable HDFS input directory, so the upload was correctly refused
and no job was submitted. The next safe step is to identify or contact the
cluster/HDFS administrator for a student-writable project directory. We will
not bypass permissions with the Hadoop service account.

## Reproducibility and safety

- All four sketches have local unit tests against known exact answers.
- The Hadoop FM mapper/reducer merge rule is tested locally.
- The full repository test suite passes: 79 tests and 12 shell checks.
- Live work uses unique HDFS output paths and does not rerun provisioning or
  alter cluster configuration.
- No credentials, private server details, datasets, or run logs are committed.

For code, commands, the memory chart, and limitations, see the
[Week 7 repository README](https://github.com/batmandoescalc/big_data/blob/dev/week-07/README.md).
