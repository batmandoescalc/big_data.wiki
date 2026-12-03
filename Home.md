# CSE 4099 Independent Study

**Deploying Hadoop Clusters and Building Algorithms for Big Data**

This three-credit independent study connects *Mining of Massive Datasets* to a
four-node Hadoop environment. Noah Steinberg and Maxwell Hawksby collaborate on
the shared cluster under Professor Matthew Lamoureux while maintaining their
own areas of emphasis.

## Getting started

New readers can understand and test the repository without cluster access:

1. Read the [repository README](https://github.com/batmandoescalc/big_data#readme)
   for the architecture, safety boundaries, and local test commands.
2. Use the [repository guide](https://github.com/batmandoescalc/big_data/blob/dev/docs/REPOSITORY_GUIDE.md)
   to find the important scripts, functions, and results.
3. Choose a weekly Wiki page below for the full concepts and evidence.
4. Use authorized university access only for live cluster commands. Never
   commit credentials, keys, private host details, datasets, or run logs.

## Topic outline

| Week | Topic | Main result |
| --- | --- | --- |
| [Week 1](https://github.com/batmandoescalc/big_data/wiki/Week-1:-Distributed-File-Systems-and-MapReduce-Foundations) | Distributed file systems, MapReduce, and SSH | Established the conceptual and access foundation for one controller and three workers. |
| [Week 2](https://github.com/batmandoescalc/big_data/wiki/Week-2:-Examples-of-MapReduce-Algorithms) | Hadoop setup and word count | Counted 355,040 Apollo word occurrences and 8,184 distinct words, matching an independent local scan. |
| [Week 3](https://github.com/batmandoescalc/big_data/wiki/Week-3:-Relational-Operations-in-SQL-and-Hadoop) | SQL-equivalent join, grouping, and aggregation | SQLite and Hadoop agreed on 8,420 joined utterances and four category totals. |
| [Week 4](https://github.com/batmandoescalc/big_data/wiki/Week-4:-Finding-Similar-Items) | Shingling, minhash, and LSH | The selected setting recovered 93% of true cross-file near-duplicates; Hadoop/local candidates matched. |
| [Week 5](Week-5-Scaling-Join-Design-and-Runtime-Investigation) | Join redesign and scaling | A map-side join removed the reducer buffer; the Hadoop/SQLite median gap narrowed to about 9% at 2 GiB. |
| [Week 6](Midsemester-Checkpoint-Repository-Guide) | Repository organization and Git review | Consolidated onboarding, key functions, results, and previously unmerged contributions. |
| [Week 7](https://github.com/batmandoescalc/big_data/wiki/Week-7:-Mining-Data-Streams) | Streaming sketches and bounded Hadoop design | Four streaming summaries were verified locally, and the bounded FM registers matched exactly through live HDFS/YARN. |
| [Week 8](https://github.com/batmandoescalc/big_data/wiki/Week-8:-Streaming-Sketches-on-Real-Wikipedia-Traffic) | Streaming sketches on a real day of Wikipedia traffic | All four sketches within their bounds on 135M real lines; on the cluster the exact count shuffled 2,850x more data than FM; DGIM 4.6.6 cut worst error from 48% to 10%. |
| [Week 9](https://github.com/batmandoescalc/big_data/wiki/Week-9:-Memory-Capacity-and-Shared-Hadoop-Jobs) | Memory capacity and shared Hadoop jobs | A worker fills at about 50M exact keys (estimate); two students submitting together work up to 4 each; at 30 jobs the head node runs out of memory first. |
| [Week 10](https://github.com/batmandoescalc/big_data/wiki/Week-10:-Wikipedia-Datasets-and-Hadoop-Assignment-Pilot) | Reproducible topic-based Wikipedia datasets and assignment design | Two focused datasets were built; volcanoes rebuilt byte-for-byte and produced the same 365 LSH candidates locally and through Hadoop. |

## Technical environment

The cluster uses one controller and three workers. The controller runs the
HDFS NameNode and YARN ResourceManager; workers run HDFS DataNodes and YARN
NodeManagers. Each VM has four virtual CPUs, 8 GB of RAM, and separate system
and Hadoop data storage. HDFS stores and replicates data, YARN schedules work,
and Hadoop Streaming runs the Python mappers and reducers.

## Study objectives

- Explain distributed storage, replication, parallel execution, and recovery.
- Implement and verify MapReduce algorithms.
- Compare local and distributed processing for correctness and runtime.
- Apply relational operations, similarity-search, and streaming methods.
- Document reproducible evidence, limitations, and responsible AI use.

## Deliverables

- Working, reviewed code in the GitHub repository.
- A Wiki explaining concepts, implementations, and results.
- Regular Git and Wiki contributions.
- A final written report summarizing experiments and lessons learned.

## Documentation policy

This public repository and Wiki must not contain passwords, Duo codes, SSH
keys, NetIDs, internal addresses, server fingerprints, authentication
transcripts, large datasets, or sensitive administrative information.
