# Week 10: Wikipedia Datasets and a Hadoop Assignment Pilot

This week answered two practical questions:

1. Can we build topic-based Wikipedia datasets that can be recreated after
   the university resets the VMs?
2. What should students actually do with those datasets in a Hadoop
   assignment?

The short answer is **yes at a small pilot size**. Noah designed the assignment
and the reproducibility rules. Max built the dataset tools and ran one complete
dataset through the real Hadoop cluster.

Two separate activities appear on this page. In our **research pilot**, one
student account rebuilt the volcano articles and ran a Hadoop job to find similar ones.
In the **class exercise**, an instructor prepares a dataset once and students
read that shared copy and compare articles on their own computers. Students do not
collect articles or run the Hadoop job. Start with the
[student exercise](Student-Notebook-and-Data-Access) or the
[instructor guide](https://github.com/batmandoescalc/big_data/blob/main/docs/instructor/README.md).

## What was asked and what we found

| Question | Answer | Status |
| --- | --- | --- |
| Can article text be selected by topic? | Yes. A topic starts with a Wikipedia category and follows subcategories to a fixed depth. | Tested with machine learning and volcanoes. |
| Can the dataset be rebuilt after a VM reset? | Yes. A saved manifest records exact Wikipedia revision IDs and hashes. | Volcanoes rebuilt byte-for-byte on the Hadoop controller. |
| Could every student receive a different 1 GiB topic? | Not established. The two bounded samples measured 14.6 and 18.5 MB. Availability depends on topic selection, source representation, and permitted overlap. | No 1 GiB topic build was tested. |
| What did the original Hadoop assignment propose? | Use word shingles, MinHash and LSH to find possible duplicates. | Assignment workflow designed; cluster pilot completed with instructor reference code. |
| Do local and Hadoop results agree? | Yes for the same LSH pipeline. | Both produced 365 candidate pairs for volcanoes. |

## The terms in one example

The pilot looks for articles that share a lot of wording. Comparing all 3,406
volcano articles with each other would take 5,798,715 comparisons, so it uses
shortcuts.

- A **shingle** is a short run of neighboring words. “The volcano erupted again”
  has two three-word shingles, “the volcano erupted” and “volcano erupted again”.
- **Jaccard similarity** is the number of shingles two articles share divided by
  the number of different shingles in either one. Six shared out of eight gives 0.75.
- **MinHash** shrinks an article's shingles to a short list of numbers, its
  signature. Similar articles tend to have matching numbers.
- **LSH** (locality-sensitive hashing) cuts each signature into bands and pairs up
  articles that match on a whole band. Each pair is a **candidate**, a likely
  match that still needs an exact check.
- A **manifest** is the dataset's recipe, and its **SHA-256** is a fingerprint of
  the article file. A rebuilt file with the same fingerprint has the same contents.

## How the pieces fit together

This is the pilot's path, with the algorithm steps as Noah first proposed them for students.

```text
Wikipedia category
        |
        v
Dataset builder ----> articles.jsonl + manifest.json
        |                       |
        |                       v
        |              reproducible fingerprint
        v
shared/read-only HDFS input
        |
        v
student shingling -> MinHash -> LSH -> candidate pairs
        |
        v
local and Hadoop checks, exact verification, and a short analysis
```

For the current class exercise the instructor prepares the files. Students
compare the assigned articles locally using exact Jaccard similarity.

## Noah's work: designing the assignment

Noah's work is in [PR #31](https://github.com/batmandoescalc/big_data/pull/31)
and its [`week-10/README.md`](https://github.com/batmandoescalc/big_data/blob/main/week-10/README.md).

### A clear student task

The assignment as first proposed asks students to find related or near-duplicate
Wikipedia articles without comparing every possible pair. Students:

1. turn article text into overlapping groups of words called shingles;
2. build compact MinHash signatures;
3. use LSH bands to produce likely matching pairs;
4. verify candidate pairs with exact Jaccard similarity; and
5. explain the accuracy, memory, shuffle, and parameter tradeoffs.

This reuses the verified Week 4 similarity work but applies it to one JSON
record per Wikipedia article.

### A reproducible data contract

Each line of `articles.jsonl` is one article with six required fields:

- `article_id`: stable Wikipedia page ID;
- `revision_id`: exact article revision used;
- `title`: article title;
- `topic`: approved dataset topic;
- `source_url`: revision link for attribution; and
- `text`: normalized text used by the algorithms.

The companion `manifest.json` is the recipe and fingerprint. It records how
the topic was selected, the exact revisions, article and byte counts, the
generator version, and the SHA-256 of `articles.jsonl`. This makes a rebuild
auditable instead of relying on whatever Wikipedia contains later.

### Instructor work versus student work

The instructor provides the immutable dataset, manifest, safe JSON parsing,
stable hashing, Hadoop launch helpers, a small fixture, tests, and exact
checking tools. Students implement and explain the shingling, MinHash, LSH,
candidate generation, and candidate verification functions.

This split keeps authentication, downloads, HDFS safety, and reset recovery
out of the graded algorithm while still requiring students to understand every
processing step.

The current notebook is smaller. Students write `tokenize`, `shingles` and
`jaccard`, and compare every pair in a small sample exactly. It leaves out MinHash
and LSH.

### Workflow, correctness, and submission evidence

This was the plan for an assignment run on the cluster. The current exercise has
no Hadoop job to submit. The design covers the full path from signing in to
completing the assignment:

1. check cluster health and verify the selected dataset manifest;
2. pass a small hand-checkable fixture locally;
3. implement the assigned functions;
4. create a local reference result;
5. submit one Hadoop job using a new private HDFS output path;
6. compare canonical local and Hadoop outputs; and
7. report runtime, counters, parameters, accuracy, and limitations.

A correct submission must be deterministic, reject malformed input, refuse to
overwrite an existing Hadoop output, and produce identical local and Hadoop
candidates for the same LSH settings. Students also submit code, tests,
commands, small result files, a data-flow explanation, sanitized Hadoop
evidence, limitations, and an AI-use statement.

### Safety and readiness checks

Before the pilot, Noah confirmed three YARN workers, no active applications,
about 2.90 TiB free, and no missing or corrupt HDFS blocks. HDFS reported 80
existing under-replicated blocks, which are pieces of files with fewer copies than
requested. The warning was recorded and later rechecked;
it was unchanged. No replication settings were changed.

Noah also restored the successful Week 7 live-Hadoop evidence, added support
for a private YARN staging directory, and fixed Windows UTF-8 test reporting so
the documented workflow and checks match the environment.

## Max's work: building and testing the data pipeline

Max's dataset work is in
[PR #32](https://github.com/batmandoescalc/big_data/pull/32), and the Hadoop
pilot is in [PR #33](https://github.com/batmandoescalc/big_data/pull/33).

### Building topic-controlled datasets

The standard-library Python builder walks a Wikipedia category tree breadth
first to a fixed depth. Breadth first means it finishes one level of categories
before opening the next. Depth 0 is the starting category, and depth 1 adds its
subcategories. It pins each page's current revision, downloads that
specific revision, normalizes the text, and writes the record format proposed
in PR #31. It caches requests, retries temporary failures, respects API limits,
and never exceeds the requested byte ceiling.

Machine learning and volcanoes were built on December 2. Chess openings, a
smaller set for trying the notebook, followed on December 9.

| Topic | Articles | `articles.jsonl` size | Result |
| --- | ---: | ---: | --- |
| Machine learning | 2,059 | 14.6 MB | Stopped at category-depth limit. |
| Chess openings | 183 | 1.48 MB | Complete bounded category sample; second-account notebook test passed. |
| Volcanoes | 3,406 | 18.5 MB | Stopped at category-depth limit. |

Neither of the two larger topics reached its 25 MiB ceiling. Chess openings had a
lower ceiling of 5 MB and did not reach that either. Category depth, not only the API
rate, controls practical size. Going deeper also increases the chance of
including articles that are only loosely connected to the original topic.

### Proving reset recovery

Start with the [spare copy of all three collections](https://github.com/batmandoescalc/big_data/releases/tag/week-10-collections-v1).
[Check its SHA-256 before extracting](https://github.com/batmandoescalc/big_data/blob/main/week-10/README.md#recover-the-three-collections).
If the download or check fails, the recovery command uses the manifests in
Git to rebuild the files from Wikipedia. It skips verified copies and leaves
changed files untouched.

The volcano and machine-learning files were deleted and rebuilt successfully on a laptop.
Volcanoes was also rebuilt on the Hadoop controller in about seven minutes and
matched the original file byte-for-byte.

On December 16, 2026, a fresh download reproduced all 5,648 articles across
the three collections. In a separate offline test, we hid one chess revision
in a saved Wikipedia response. The command listed chess under `NOT RESTORED`
and recovered machine learning and volcanoes. With the missing text available
again, a retry rebuilt only chess. A permanent loss still requires a backup
of both `articles.jsonl` and `manifest.json`.

### Running the real cluster pilot

One student account ran the volcano dataset through the complete pilot on
December 3, 2026:

| Step | Measured result |
| --- | --- |
| Cluster preflight | Three workers, no competing job, 2.90 TiB free, no missing or corrupt blocks. |
| Dataset rebuild | Same SHA-256 as the laptop; 69 requests in about 416 seconds. |
| HDFS copy | Read back byte-for-byte identical. |
| Hadoop article count | 3,406, matching the manifest. |
| Hadoop MinHash/LSH | 365 candidate pairs, identical to the laptop. |

One controller-side script runs the steps in order, prints every command,
stops at the first error, resumes safely, and never overwrites or deletes an
existing result.

## What the results mean

The pilot demonstrates that:

- a focused Wikipedia dataset can be selected, rebuilt, and verified;
- Noah's six-field record contract works with the acquisition and Hadoop code;
- one dataset can travel from a saved manifest to HDFS and through Hadoop;
- local and distributed implementations of the same LSH pipeline agree; and
- small shared datasets are more practical than asking every student to crawl
  Wikipedia independently.

It does **not** demonstrate that:

- a 100 MB or 1 GiB topic dataset was built;
- all 365 candidates are true near-duplicates;
- performance or accuracy generalizes to every topic;
- every selected article is clearly on topic;
- two topics have completed the full Hadoop path; or
- many students can run this assignment simultaneously.

## December 10-13 follow-up

Max published volcanoes, machine learning and chess openings to shared HDFS.
Noah downloaded chess openings from his ordinary account on December 13 and
executed the instructor and completed-student notebooks locally. Both verified
183 records, 1,481,971 bytes and the expected SHA-256. The notebook compares a
30-record prefix, while Max's volcano accuracy study covers all article pairs.
The six-field schema is accepted for the pilot; titles are captured at build
time while revision IDs pin the article text. Volcanoes/machine learning are
the main pilot topics; final classroom policy remains Matt's decision. For a first
class, the instructor guide suggests chess openings.

## What the pilot establishes

At Jaccard 0.5, 213 of 5,798,715 volcano article pairs met the threshold.
The search found 198 of them among 365 candidates, giving 54.2% precision
and 93.0% recall. Other topics need separate measurements.

Precision asks how many proposed pairs were real matches, which is 198 / 365. The
other 167 were false alarms. Recall asks how many real matches were found, which is
198 / 213. The search missed 15. We could count the misses because a separate check
covered every pair, skipping only those whose sizes ruled out a match. The
[threshold table](https://github.com/batmandoescalc/big_data/blob/main/week-10/docs/cluster-pilot.md#how-accurate-are-the-365-pairs)
shows how both numbers change when a match is defined more or less strictly.

**What did the search recognize?** In 172 of the 198 confirmed pairs, both
titles start with “List of”. In 163 pairs, both lists had 20 words or fewer
after cleaning. A handful of pages can produce many pairs.

For example, the lists for Cambodia and South Africa both introduce a list
of active, dormant and extinct volcanoes. The cleaner removes the tables.
The remaining texts share 9 of 13 distinct three-word groups. A score of
0.69 reflects that similar introduction. It tells us little about the
volcanoes in the two countries. [See the counts and method](https://github.com/batmandoescalc/big_data/blob/main/week-10/docs/cluster-pilot.md#what-did-the-search-match).

The shared files supported the chess exercise from a second account.
Before assigning a class, choose a size and topic based on a trial build.
For new topics, back up both files outside the VMs. A pinned Wikipedia
revision can become unavailable after a reset.

## Wikipedia size: correct the scope

The earlier “all Wikipedia is about 20–30 GB” conclusion was too broad: it
mixed a cleaned English-text snapshot or compressed download with all revision
history. Wikimedia documents about **31 TB uncompressed for English Wikipedia
revision history in June 2025**. Current-only exports and history exports are
different products; compressed XML and normalized text also have different sizes.
See [Wikimedia's size explanation](https://meta.wikimedia.org/wiki/Data_dumps/Dumps_sizes_and_growth)
and [current versus history exports](https://wikitech.wikimedia.org/wiki/MediaWiki_Content_File_Exports).

Also, different topic datasets can overlap. Their combined bytes can exceed one
unique source corpus without fabricating data. The measured small samples do
not prove that 100 one-GiB topics are impossible; they also do not prove such a
collection is practical. A scale claim needs an explicit snapshot, representation,
overlap rule and measurement. The
[size table](https://github.com/batmandoescalc/big_data/blob/main/week-10/docs/sample-results.md#which-wikipedia-size-is-which)
sets the different Wikipedia sizes side by side with their sources.

## Where to read more

- [Week 10 README](https://github.com/batmandoescalc/big_data/blob/main/week-10/README.md), with a check you can run offline
- [Issue #30: assignment goals and measured findings](https://github.com/batmandoescalc/big_data/issues/30)
- [PR #31: Noah's assignment design](https://github.com/batmandoescalc/big_data/pull/31)
- [PR #32: Max's topic-dataset builder](https://github.com/batmandoescalc/big_data/pull/32)
- [PR #33: Max's cluster pilot](https://github.com/batmandoescalc/big_data/pull/33)
- [Plain answer about dataset feasibility](https://github.com/batmandoescalc/big_data/blob/main/week-10/docs/question-1-answer.md)
- [Measured sample sizes and estimates](https://github.com/batmandoescalc/big_data/blob/main/week-10/docs/sample-results.md)
- [Cluster pilot instructions and results](https://github.com/batmandoescalc/big_data/blob/main/week-10/docs/cluster-pilot.md)
