# Week 1: Distributed File Systems and MapReduce Foundations

**Finding:** Established SSH and the conceptual model for one controller and three workers.

**Read with this limit:** This page describes the pre-installation week; the cluster was installed in Week 2.

> Historical experiment: results below describe the stated run, not a live
> cluster-health check. See [Home](Home) for the current student workflow.

## Week 1 objectives

The first week focused on:

- Reviewing Sections 2.1 and 2.2 of *Mining of Massive Datasets*.
- Understanding the motivation for distributed file systems.
- Understanding the MapReduce execution model.
- Establishing SSH access to the four UConn virtual machines.
- Reviewing the supplied Hadoop proof-of-concept script without executing it.

The assigned reading stopped before Section 2.3, where specific MapReduce algorithms begin.

## Environment progress

During Week 1:

- Interactive SSH access was verified on the controller.
- Interactive SSH access was verified on all three workers.
- A dedicated local SSH key was created.
- The public key was authorized separately on each VM.
- Key-based authentication was tested successfully across all four machines.
- No Hadoop provisioning or system configuration was performed.

Each VM maintains its own `authorized_keys` file. Therefore, installing a public key on the controller did not automatically authorize access to the workers.

## Why use a computing cluster?

A computing cluster combines multiple independent machines to provide more aggregate computation and storage than a single machine.

Using more machines also increases the probability of a failure. A disk, compute node, or network connection may fail while a long-running job is executing. Distributed systems must therefore treat individual component failures as expected events.

The reading introduces two complementary responses:

1. Store redundant copies of data so that one component failure does not destroy the only copy.
2. Divide computations into tasks that can be rescheduled when a worker fails.

## Distributed file systems

A distributed file system is intended for very large files that are normally read or appended rather than frequently modified in place.

The general process is:

1. Divide a file into large chunks.
2. Store the chunks across multiple machines.
3. Replicate the chunks to protect against failures.
4. Maintain metadata describing the filesystem and chunk locations.

In Hadoop terminology:

- The **NameNode** manages HDFS metadata.
- **DataNodes** store the actual data blocks.
- Replication allows data to remain available when a DataNode fails.

Replication across different failure domains is important. Multiple copies on the same failing machine or network segment would not provide sufficient protection.

## MapReduce workflow

MapReduce separates application logic from the mechanics of parallel execution.

### Map

Multiple map tasks process different input elements or chunks in parallel. Each mapper emits zero or more intermediate key-value pairs.

### Shuffle and grouping

The framework partitions, transfers, sorts, and groups the mapper output. All values associated with the same key are delivered to the same reducer.

### Reduce

A reducer receives a key and its associated collection of values. It processes those values and emits the final output records.

The general flow is:

```text
Input chunks
    ↓
Map tasks
    ↓
Intermediate key-value pairs
    ↓
Shuffle, sort, and group by key
    ↓
Reduce tasks
    ↓
Final output
```

## Word-count example

The textbook uses word count to demonstrate the model.

For every observed word, a mapper emits:

```text
(word, 1)
```

The framework groups all pairs containing the same word. The reducer adds the associated values to produce that word's total count.

This example is simple, but it demonstrates how computation can be divided across many machines without every mapper needing to communicate directly with every other mapper.

## Combiners

A combiner performs local aggregation before mapper output travels across the network.

For word count, a mapper can combine several local `(word, 1)` records into a smaller result such as `(word, 25)`. This reduces the amount of intermediate data transferred to reducers.

A combiner is only valid when regrouping and reordering the operation cannot change the result. The relevant operation must have associative and commutative properties.

## Parallelism and reducer skew

Increasing the number of tasks can improve parallelism, but each task also introduces scheduling, startup, and intermediate-file overhead.

Reducer workloads can become uneven when certain keys have substantially more values than others. This imbalance is called **skew**. A small number of overloaded reducers may continue running after the remaining reducers have finished.

Selecting the number of reducers therefore involves a tradeoff among:

- Available compute nodes.
- Task overhead.
- Intermediate-file count.
- Expected key distribution.
- Desired parallelism.

## Failure recovery

The controller tracks task progress and can reschedule failed work.

If a map worker fails, completed map tasks on that node may need to run again because their intermediate output was stored locally.

If a reduce worker fails, its reduce tasks can be assigned to another worker, which retrieves the necessary mapper output again.

This behavior demonstrates the relationship between the chapter's two major ideas:

- HDFS protects stored input and output through replication.
- MapReduce protects computation through task rescheduling.

## Connection to the project

The planned environment maps the textbook concepts to Hadoop components:

- HDFS provides distributed and replicated storage.
- The NameNode maintains filesystem metadata.
- DataNodes store replicated data blocks.
- YARN manages cluster resources.
- The ResourceManager coordinates resource allocation.
- NodeManagers manage resources on individual machines.
- MapReduce executes distributed map and reduce tasks through this infrastructure.

## Provisioning-script observations

The supplied script is a proof-of-concept installer rather than a finished production deployment process. Before it is run, the team needs to confirm:

- The actual hostnames used among the nodes.
- Student administrative privileges.
- The filesystem and mount point for each separate data disk.
- Whether Hadoop or HDFS data already exists.
- Whether the controller should also run worker services.
- Whether firewall or SELinux changes are authorized.

Formatting the HDFS NameNode is potentially destructive and should only occur after confirming that no existing HDFS metadata must be preserved.

## Week 1 outcome

Week 1 established the conceptual and access foundation for the project. At the end of Week 1, SSH had been verified on all four VMs and installation had not begun. Hadoop was installed and validated in Week 2; these preparation notes are historical, not instructions to reprovision the current cluster.

The next phase at that time was a read-only inventory before installation. Today, use the [student data-access guide](Student-Notebook-and-Data-Access) for the notebook workflow; do not rerun the fresh-node installer.
