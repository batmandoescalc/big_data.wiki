# Student notebook: VM storage, local analysis

## Choose a topic for a live demo

Open the [student-selected topic notebook](https://github.com/batmandoescalc/big_data/blob/b35ff393d250fa6e1106c280017809f2963d770d/week-11/notebooks/choose-a-wikipedia-topic.ipynb), enter an English Wikipedia category, and run all cells. Max's builder collects articles directly from Wikipedia. The notebook compares vocabulary, shows revision links, and saves the data as a ZIP. Students need internet access for this option. The December 14 local runs collected five dog-breed articles in 6.6 seconds and 34 sorting-algorithm articles in 6.9 seconds. See [the setup and measured results](https://github.com/batmandoescalc/big_data/blob/b35ff393d250fa6e1106c280017809f2963d770d/week-11/README.md#pick-your-own-wikipedia-topic-meeting-demo).

## Use a shared dataset for the assignment

1. An instructor prepares a versioned topic dataset on the university VMs.
2. The student connects using their own authorized account and downloads it.
3. The notebook verifies the manifest, byte size, SHA-256, article count and IDs.
4. Analytics run on the student's computer using that verified local copy.

The VM is the source of the files; downloading them is not running a Hadoop
job. HDFS and a VM's Linux filesystem are different: use the configured source
kind so the notebook reads the intended location.

## Start here

- [Setup and access instructions](https://github.com/batmandoescalc/big_data/blob/noah/week-11-student-notebook/week-11/README.md)
- [Student starter notebook](https://github.com/batmandoescalc/big_data/blob/noah/week-11-student-notebook/week-11/notebooks/student.ipynb)
- [Instructor answer key](https://github.com/batmandoescalc/big_data/blob/noah/week-11-student-notebook/week-11/notebooks/instructor-key.ipynb)
- [Work and integration checklist](https://github.com/batmandoescalc/big_data/issues/34)

These links are to [review PR #35](https://github.com/batmandoescalc/big_data/pull/35), not a merged release. The key is
for instructors: omit it from the student distribution until solutions are
released. A public repository cannot hide an answer key from students.

## What works without a VM

The starter includes four original synthetic records with duplicate,
near-duplicate and unrelated sentences. Its access cell works without any
network connection. Students fill in tokenization, word shingling and exact
Jaccard functions. An unfinished notebook says **INCOMPLETE**, not PASS.

The completed key gives six article pairs: one scores 1.0, two score 0.75,
and three score 0.0. Three meet a 0.5 threshold. This teaches a hand-checkable
baseline before adding approximate MinHash/LSH. It is not Wikipedia accuracy
evidence and does not reuse the Week 10 total of 365 LSH candidates as an answer.

## Save access settings once

Copy the [example settings file](https://github.com/batmandoescalc/big_data/blob/noah/week-11-student-notebook/week-11/docs/notebook-access.example.json)
to `.local/notebook-access.json` in your cloned repository and fill in your
own private SSH alias/key path. Keep the provided trusted dataset hash. The
private file is ignored by Git; never put passwords in it.

Then restart the notebook kernel and click Run All. With saved settings the
data cell selects the VM dataset automatically; without them it uses the
synthetic fixture. Explicit environment variables override saved settings.
A valid local cache is reused, so rerunning the analysis need not download
again. Noah's local copy has been configured and tested this way.

## What VM access requires

The instructor supplies the approved network instructions, account/SSH alias,
dataset source kind, readable versioned path and trusted expected dataset ID/hash.
Connection details stay in private SSH configuration or local environment
variables; never in a committed notebook. Test SSH in a terminal first and
verify a new host fingerprint through trusted university instructions.

Key/agent authentication supports a notebook's noninteractive download cell.
Password-only users enter their password in their own interactive terminal,
download approved VM files there, and load the verified local directory. A
password is never requested or stored by the notebook.

The helper caps data at 64 MiB and analysis at 30 records for the all-pairs
baseline. For four records there are six pairs; for n records there are
n(n-1)/2. Do not apply this exact baseline indiscriminately to a full dump.

## Shared storage and the second-account check

Max published three read-only HDFS datasets on December 10. Noah's account
successfully downloaded shared chess openings and ran both the instructor key
and completed-student notebook on December 13. No Hadoop job or permission
change was needed. The file matched 183 records, 1,481,971 bytes and SHA-256
`9f1e378bd7dbf5be2f7e981567479a672b249e6e13337d9259aa227453d71141`.

Use source kind `hdfs` and path
`/datasets/wikipedia-topics/enwiki-chess-openings-9f1e378bd7db`.
Use your own private SSH alias/key; set the instructor-provided expected hash
in the notebook data cell or `CSE4099_EXPECTED_SHA256`. VM mode requires it,
and cached copies are checked against it as well.

The notebook verifies all 183 records but compares only the first 30, producing
435 pairs. The helper and notebook now share that same default limit. The
prefix analysis is not a random sample or the full volcano accuracy study.
The earlier December 7 check of private homes remains historical; no private
home permissions were broadened. Simple-auth HDFS permissions prevent
accidental edits, not determined identity spoofing. Off-VM artifact backup and
final classroom mode/size policy still need decisions.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| SSH timeout | Approved network, hostname and university access instructions; it does not prove a server crash. |
| Unknown host key | Verify the fingerprint in a terminal using trusted instructions; do not disable host checking. |
| Permission denied | Correct account/key and read/traverse rights on the supplied path. A private owner's home is not shared. |
| File missing | VM file versus HDFS path, source kind, version and the two expected filenames. |
| SHA-256/count mismatch | Stop and ask the instructor; do not silently teach from altered bytes. |
| INCOMPLETE | Finish the marked student functions and rerun their checks. |

For the complete manifest contract and restore evidence, see [Week 10](https://github.com/batmandoescalc/big_data/wiki/Week-10%3A-Wikipedia-Datasets-and-Hadoop-Assignment-Pilot).
