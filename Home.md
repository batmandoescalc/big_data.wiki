# CSE 4099 Independent Study Overview

## Project title

**Deploying Hadoop Clusters and Building Clustering Algorithms for Big Data**

This three-credit CSE 4099 independent study explores how distributed systems can store and process datasets that are too large for a single computer. The project combines theoretical study with hands-on deployment, testing, and algorithm development using a four-node Hadoop environment provided by UConn.

The study is supervised by Professor Matthew Lamoureux. Noah Steinberg and Maxwell Hawksby are completing related independent studies and will collaborate on the shared Hadoop environment while maintaining individual areas of responsibility.

## Current phase

The Hadoop cluster is operating with one controller and three workers. Week 2 loaded Apollo 11 transcripts and completed a distributed word-count job. [Week 3](Week-3-Relational-Operations-in-SQL-and-Hadoop) converts the transcript into relations, performs a natural join and grouped aggregation in Hadoop, and checks the results against SQLite. All 8,420 joined rows and all four aggregate rows match exactly.

[Week 4](Week-4:-Finding-Similar-Items) applies shingling, minhash, and locality-sensitive hashing (MMDS Chapter 3) to find air-to-ground passages replayed in the public-affairs commentary. The chosen LSH setting finds 93% of cross-file near-duplicates, and the Hadoop version produces exactly the same 8,842 candidate pairs as the local code.

## Primary objectives

The project is intended to develop the ability to:

- Explain the core principles and challenges of large-scale data mining.
- Describe and apply the MapReduce programming model.
- Understand distributed storage, replication, parallel execution, and failure recovery.
- Deploy and evaluate Hadoop on multiple virtual machines.
- Load and process large datasets using HDFS and MapReduce.
- Evaluate the scalability and performance of distributed computations.
- Apply and compare machine-learning techniques designed for large datasets.

## Areas of responsibility

The planned areas of emphasis are:

- Hadoop deployment and large-scale clustering.
- Cluster stress testing and performance measurement.
- MapReduce job development.
- Boosting and other scalable machine-learning approaches.
- Shared documentation, experiments, and troubleshooting.

Although individual students may emphasize different areas, both students are expected to understand and contribute to the complete project.

## Technical environment

The project uses four UConn-hosted RHEL 9 virtual machines:

- One controller node.
- Three worker nodes.
- Four virtual CPUs and 8 GB of memory per VM.
- A system drive and a separate 1 TB data drive on each VM.

The Hadoop architecture includes:

- HDFS NameNode and DataNodes for distributed storage.
- YARN ResourceManager and NodeManagers for resource allocation.
- MapReduce for distributed batch processing.

Hadoop is installed on all four machines. The separate data filesystems are mounted, all three storage and compute workers are registered, and the initial distributed acceptance test passed.

## Course resources

The primary textbook is:

- Leskovec, Rajaraman, and Ullman, [Mining of Massive Datasets](http://www.mmds.org/)

Additional resources include:

- The authors' recorded Stanford lectures.
- Apache Hadoop documentation.
- UConn SSH and computing documentation.
- Supplementary Hadoop tutorials and technical references.

## Planned schedule

### Initial phase

- Read Chapters 1 and 2 of *Mining of Massive Datasets*.
- Establish access to the four VMs.
- Inspect the supplied Hadoop provisioning script.
- Verify the current state of each machine.
- Document the planned architecture and setup process.

### Hadoop and MapReduce phase

- Configure the Hadoop cluster.
- Load large datasets into HDFS.
- Implement MapReduce jobs.
- Measure correctness, performance, scaling, and resource utilization.
- Perform controlled stress tests.

### Advanced-topic phase

Later work may include:

- Large-scale clustering.
- Similarity search.
- Streaming algorithms.
- XGBoost, Extra Trees, or other scalable machine-learning techniques.

The final topics will be selected based on the initial results and project interests.

## Deliverables

The independent study will produce:

- A developed GitHub repository containing working code.
- Code that runs MapReduce and selected machine-learning algorithms on the VMs.
- A Wiki documenting concepts, setup procedures, experiments, and results.
- Regular GitHub and Wiki contributions throughout the semester.
- A final written report summarizing the experiments and lessons learned.
- Weekly meetings with the faculty supervisor.

## Documentation policy

This public repository and Wiki must not contain:

- Passwords or Duo codes.
- Private or public SSH keys tied to individual users.
- NetIDs or other personal identifiers.
- Internal IP addresses or server fingerprints.
- Authentication transcripts.
- Sensitive administrative information.
