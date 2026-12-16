# Week 7: Mining Data Streams

**Finding:** FM registers matched exactly between a bounded local run and Hadoop; corrected DGIM reports 38 versus 35 exact.

**Read with this limit:** Fixed logical sketch state does not equal total Python-process memory; these runs are correctness demonstrations.

> Historical experiment: results below describe the stated run, not a live
> cluster-health check. See [Home](Home) for the current student workflow.

## What we studied

Chapter 4 asks how to answer useful questions when data arrives continuously
and cannot all be kept in memory.  Instead of retaining every event, a
streaming algorithm keeps a compact summary and accepts a controlled amount of
approximation.

## Implemented locally

- **Bloom filter:** membership checks with no false negatives and possible
  false positives.
- **Flajolet--Martin:** approximate distinct-user count using hash registers.
- **AMS:** approximate second frequency moment, which reveals whether traffic
  is evenly spread or concentrated among a few users.
- **DGIM:** approximate count of recent error events using exponentially sized
  buckets.

All four operate one event at a time.  Each is tested against an exact answer
on a deterministic JSON-line click stream.

An additional eight-event example lists every user/status record and checks
all four outputs by hand: four distinct users, second moment 22, and four error
bits. FM estimates 4.298, AMS estimates 22.75, and DGIM returns 4.

## Main result

On a 10,000-event, 1,000-user stream, FM estimated 1,015.6 distinct users
(1.56% error) with a 128-byte logical register array.  AMS estimated the
second moment within 0.22% using a fixed 1,024-byte logical summary.  After the Week 8 boundary-bucket fix, DGIM estimated **38 recent error events**
where the exact count was **35** (8.57% error). The historical implementation
reported 46 (31.43% error); that was corrected rather than treated as the current
answer. The [Week 8 bug analysis](https://github.com/batmandoescalc/big_data/wiki/Week-8%3A-Streaming-Sketches-on-Real-Wikipedia-Traffic#4-a-bug-this-found-in-week-7) explains why.

The Bloom filter matched 0 of 1,000 names that were never inserted. That is a
measured false-positive rate for this run, and a fuller filter would make some
mistakes. "No false negatives" is a separate fact about the design. Inserting a
user turns on bits that are never turned off, so a later lookup always finds
that user.

## Repeated size check

Three deterministic seeds were run at 10,000, 25,000, and 50,000 events.
With a deliberately small 32-register FM sketch and 32 AMS estimators, the
exact distinct-user set grew from 83,984 to 779,504 bytes (about 82 to 761 KiB)
while FM remained at 32 bytes and AMS at 512 bytes. Median FM error ranged
from 2.45% to 11.47%; it is the visible trade-off for retaining a tiny, fixed summary. The accompanying
chart is in `week-07/docs/memory-growth.svg`.

## Hadoop finding

Hadoop MapReduce is a batch system, not a real-time streaming system. The
Hadoop prototype therefore distributes a bounded FM batch: mappers hash users,
count trailing zeros, and emit partition-local register maxima; the reducer
only takes the maximum for each register across mappers. This
merge rule exactly reproduces the register state from a single-process run.
Bloom filters are also easy to merge with bitwise OR; AMS and DGIM need more
care at distributed batch boundaries.

FM was selected because its fixed register arrays merge exactly with an
associative `max`, producing a useful numeric distinct-count estimate with
very little shuffle data. AMS needs coordinated global sampling, and DGIM
needs event ordering/window boundaries that ordinary MapReduce partitions do
not preserve.

## Cluster safety

Before any live job, check YARN nodes, active applications, and HDFS health;
use unique HDFS paths and small resource requests.  We will not intentionally
crash a VM.  The real risks are unbounded direct processes, exhausted disks,
and too many containers.  A bounded YARN job is the safe way to observe
resource isolation.

Concretely, a VM can become unavailable if an unbounded process exhausts its
8 GB of RAM and triggers Linux's out-of-memory killer, if logs/temporary files
fill the root filesystem, if HDFS fills worker data disks, or if too many
processes/file descriptors prevent Hadoop daemons from operating. CPU
saturation usually causes slowness/timeouts rather than a crash. Loss of the
controller's NameNode or ResourceManager has cluster-wide impact. YARN limits
help inside containers but do not protect against direct processes or full
filesystems, so the safe experiment monitors memory, disk, containers, and
daemon health around a bounded job rather than intentionally crashing a VM.

On October 28, the read-only health check found three running workers, no
active applications, and no missing or corrupt HDFS blocks. The student
account did not have a writable HDFS input directory, so the upload was
correctly refused and no job was submitted.

A November 4 follow-up showed that VM administration and HDFS authorization
are separate. The NetID already had passwordless `sudo` on the VMs, but the
NameNode runs as `hadoop` and the original setup did not create student HDFS
homes. The bounded correction was to create a private `/user/<student>` once,
owned by that student with mode `700`, then run later uploads and jobs as the
ordinary student account.

The live FM validation then ran three data-local mappers and one reducer over
10,000 events. The mappers emitted 384 register summaries and the reducer
emitted 128 final registers. The Hadoop register array matched the local array
exactly: both estimated 1,015.6266 distinct users versus 1,000 exact. The job
succeeded in 27 seconds, and its output had no missing replicas or corrupt
blocks.

Agreement between the registers proves the merge worked. Across 20 additional trials with 1,000 distinct IDs per trial,
mean signed error was −5.33%. A negative value means the estimate tended
to fall below the true count. The original 1.56% error describes one seed. See the repository [Week 7 README](https://github.com/batmandoescalc/big_data/blob/main/week-07/README.md) for commands, test
coverage, limitations, and reproduction details.
