# Week 2: Examples of MapReduce Algorithms

**Finding:** Hadoop counted 355,040 word occurrences in three Apollo 11 transcripts, made up of 8,184 distinct words. Every count matched a separate program that read the same text without Hadoop.

**Read with this limit:** A 2.2 MB correctness demonstration, not a large-data speed or failure-recovery benchmark.

> Historical experiment: results below describe the stated run, not a live
> cluster-health check. See [Home](Home) for the current student workflow.

## Week 2 objectives

- Review Section 2.3 of *Mining of Massive Datasets* ("Algorithms Using MapReduce").
- Get Hadoop onto the virtual machines and test it.
- Find an interesting source of text data to store on the machines.
- Code the word-count example for MapReduce and run it on that data.

The practical work this week connected Week 1's distributed-storage and MapReduce concepts to a working cluster and a real text dataset.

## Environment progress

Hadoop 3.4.3 and Java 11 were installed on the four RHEL 9 virtual machines. The controller runs the HDFS NameNode and YARN ResourceManager. Each of the three workers runs a DataNode and NodeManager.

Two systems are at work here. HDFS stores the files, with the NameNode keeping the catalog and the DataNodes holding the contents. YARN shares out processor time and memory, with the ResourceManager choosing a worker and that worker's NodeManager starting the task.

During setup:

- The assigned data disks were prepared and mounted at `/data`.
- Hadoop services were configured to start automatically.
- Network rules were restricted to the required communication between cluster nodes.
- All three HDFS workers and all three YARN workers registered successfully.
- Hadoop's bundled word-count example passed a small initial test, returning `cat: 6` and `dog: 3`.

That initial test established that the cluster worked before running our own program.

## Text dataset: Apollo 11 transcripts

We selected three transcripts from NASA's [Apollo 11 transcript collection](https://www.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11trans.html):

| Transcript | Content |
| --- | --- |
| [Technical air-to-ground](https://www.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11transcript_tec.html) | Communications between the spacecraft and ground teams |
| [Public Affairs Office commentary](https://www.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11transcript_pao.html) | Public commentary explaining the mission's progress |
| [Command module voice](https://www.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11transscript_cm.html) | Voices recorded aboard the command module |

The September 11, 2026 snapshot contains 2,221,376 bytes of extracted text, about 2.2 MB. These conversations provide recognizable words such as `houston`, `apollo`, and `eagle`, making the results easy to inspect.

The downloader retained the original HTML, extracted UTF-8 text, and a manifest, which is a small file recording sources and checksums. A checksum is a short fingerprint calculated from a file's contents. Two source pages required Windows-1252 decoding before conversion to UTF-8.

The files were stored in HDFS with two replicas, or copies, of each block. Readback checksums matched the local files, and HDFS reported healthy storage. The word-count job used only the extracted text, excluding the original HTML and manifest.

## Defining a word

The counting rules are explicit:

- Convert text to lowercase and count sequences of English letters.
- Keep apostrophes inside words, so `you're` remains one word.
- Treat numbers and other punctuation as separators. `Apollo 11` produces `apollo`; `air-to-ground` produces three words.
- Include speaker labels, document headers, and common words such as `the`.
- Leave transcription errors and OCR errors unchanged. OCR is software that reads text from scanned pages, and it sometimes misreads a letter.

The results therefore describe the extracted documents, including their labels and headers, rather than only spoken dialogue. A high count does not mean that the crew said a word that many times.

## Our MapReduce implementation

We wrote two Python programs and used Hadoop Streaming to run them as mapper and reducer tasks. Streaming feeds lines of text into any program and collects the lines it prints, which is how Python can take part in a Hadoop job.

### Map

`mapper.py` reads each input line, applies the word rules, and emits `(word, 1)` for every occurrence.

### Shuffle and grouping

Hadoop sorts and groups the mapper output so that records for the same word reach the reducer together.

### Reduce

`reducer.py` adds the counts for each word and writes its total. It holds only the current word and its running count in memory.

For example:

```text
Input:    Houston Houston Eagle
Map:      (houston, 1), (houston, 1), (eagle, 1)
Group:    eagle → [1], houston → [1, 1]
Reduce:   (eagle, 1), (houston, 2)
```

Hadoop supplies the distributed execution and grouping. Our Python programs supply the word extraction and addition. This first version uses one reducer and no combiner.

## Running and checking the program

Before submission, we confirmed that all three workers were online and Python was available on every node. The small local example produced the expected counts. You can [repeat that example](https://github.com/batmandoescalc/big_data/blob/main/week-02/docs/apollo11-wordcount.md#try-the-small-example-locally) on your own computer without the cluster.

The Apollo 11 job then completed through YARN with three launched mapper tasks and one reducer. Results were saved to a new HDFS directory, preserving the input and earlier results.

To verify correctness, a separate local program scanned the transcript characters and counted words independently. Every word and count matched the Hadoop output. All 20 repository tests passed, including five tests for the new word-count programs.

## Results

The completed run counted **355,040 word occurrences** and **8,184 distinct words**. In the small example above, `Houston Houston Eagle` has three occurrences and two distinct words.

| Word | Count |
| --- | ---: |
| the | 16,597 |
| houston | 4,487 |
| apollo | 3,808 |
| eagle | 1,655 |
| tranquility | 739 |
| moon | 303 |

These totals depend on the stated word rules. They differ from simply counting whitespace-separated items, which would also include timestamps and numbers.

## Week 2 outcome

The cluster setup, dataset preparation, and custom word-count exercise are complete. HDFS stores the replicated input and results, YARN allocates resources, and MapReduce runs our Python processing across the cluster.

This small dataset demonstrates correctness and distributed execution. It does not establish performance at large scale or verify failure recovery. Larger datasets and controlled performance experiments were left for later. [Week 5](Week-5-Scaling-Join-Design-and-Runtime-Investigation) went on to time Wikipedia samples of up to 2 GiB.

The [Week 2 README](https://github.com/batmandoescalc/big_data/blob/main/week-02/README.md) links the programs, dataset notes and tests.
