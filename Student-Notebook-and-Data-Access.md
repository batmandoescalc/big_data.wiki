# Week 11. How similar are two articles?

[Start the student exercise](https://github.com/batmandoescalc/big_data/blob/main/docs/student/README.md) · [Use your assigned collection](https://github.com/batmandoescalc/big_data/blob/main/docs/student/02-shared-data.md) · [Prepare a class](https://github.com/batmandoescalc/big_data/blob/main/docs/instructor/README.md)

The instructor chooses a collection and puts a read-only version in the
university library. Students download that version once and analyze it on
their computers. You can learn the whole comparison with four practice
articles before you need an account.

## What works without a VM

Open the [starter notebook](https://github.com/batmandoescalc/big_data/blob/main/week-11/notebooks/student.ipynb)
inside a copy of the repository. Run all cells. Section 2 should show
`synthetic-dogs-v1` and four articles. If you see **INCOMPLETE**, section 4
names the function to finish or fix in section 3. For a wrong answer, it
shows the call, the expected result and your result.

1. **Tokenize** the sentence by splitting it into lowercase words.
2. Make **shingles**, groups of neighboring words. With two words per group,
   `red dogs chase` gives `red dogs` and `dogs chase`.
3. Calculate **Jaccard similarity**. Count the distinct pairs that both texts
   contain, then divide by the number of distinct pairs across both.

![The overlapping hoops hold six shared word pairs. Only “the park” and “the garden” differ, so 6 of 8 match for a score of 0.75.](https://raw.githubusercontent.com/batmandoescalc/big_data/main/docs/student/images/word-pairs.svg)

The [worked example](https://github.com/batmandoescalc/big_data/blob/main/week-11/notebooks/instructor-key.ipynb)
checks all six comparisons. One scores 1, two score 0.75 and three score 0.
Three pairs meet the 0.5 threshold. The key and generator are public.
Use a fresh question with a separate answer for graded work.

## Use a shared dataset for the assignment

1. Get the assigned settings, network instructions, dataset ID, count, byte
   size and full SHA-256 from your instructor through the course channel.
2. Follow the [connection and download steps](https://github.com/batmandoescalc/big_data/blob/main/docs/student/02-shared-data.md).
   Use your own SSH account. Keep passwords, key paths and private connection
   information out of shared notebooks.
3. Check that the source says **VM dataset (verified local copy)**.
   Compare the version and numbers before you interpret the results.

### Save access settings once

Save the instructor's JSON in `.local/notebook-access.json`. The
[example settings](https://github.com/batmandoescalc/big_data/blob/main/week-11/docs/notebook-access.example.json)
select **chess openings only**. Your connection details stay on your
computer. Close the practice server and start Jupyter in a fresh terminal.
Environment variables take priority over the saved file.

### What VM access requires

SSH is the secure connection to the controller. The notebook reads files
using a key or an agent that can sign in without a prompt. Check a new host
fingerprint against the university instructions. For a password-only account
use the [approved download options](https://github.com/batmandoescalc/big_data/blob/main/week-11/README.md#password-only-accounts).

HDFS is the cluster's shared filesystem. A file in a private VM home is a
different source. The helper uses `hdfs` for the library and `file` for a
regular VM folder. It checks the manifest, file size, fingerprint, unique IDs
and record count. It reuses a valid saved copy. No Hadoop job runs.

## Shared storage and the second-account check

Max published three collections on December 10, 2026. On December 13 Noah
used his own account to download chess openings and ran the key and a
completed student notebook. The [verified chess version](https://github.com/batmandoescalc/big_data/blob/main/week-11/README.md#shared-chess-openings-example)
contained 183 articles in 1,481,971 bytes. No private home permissions changed.
The December 7 access check describes the earlier private folders.

Why does the notebook show only **435 comparisons**? It verifies the entire
file, then compares the first 30 articles. Each can pair with 29 others, and
counting both orders would double the answer. So 30 × 29 ÷ 2 gives 435.
These first 30 are a fixed prefix. The [Week 10 pilot](https://github.com/batmandoescalc/big_data/wiki/Week-10%3A-Wikipedia-Datasets-and-Hadoop-Assignment-Pilot)
asked a different question about 3,406 volcano articles and proposed 365
pairs for further checking.

The notebook limits the input to 64 MiB. Class size and topic quality need
separate checks. The cluster trusts client usernames, so read-only permissions
guard against accidental changes. After a reset, instructors can
[recover the three saved collections](https://github.com/batmandoescalc/big_data/blob/main/week-10/README.md#recover-the-three-collections).
Arrange a separate off-VM backup for any new topic.

## Troubleshooting

| Symptom | First check |
| --- | --- |
| SSH times out | Check the approved network and connection name. |
| Host key is unknown | Verify it with the university before accepting. |
| Access denied or file missing | Check the source kind, version, both filenames and read access. |
| Download stops early | Run all cells again. No copy was saved. |
| Cannot read the downloaded manifest or download exceeds its byte limit | Retry once. If it happens again, repeat [Part 2, Step 1](https://github.com/batmandoescalc/big_data/blob/main/docs/student/02-shared-data.md#step-1-test-your-connection-before-class). Check for extra lines around your account name. |
| Saved copy is incomplete or damaged | Wait for other downloads to finish and retry. If the error persists, move only the named folder to a private location and run all cells again. |
| `NO ARTICLES LOADED` | Ignore scores still on screen. Fix the error in section 2, restart the kernel and run all cells again. |
| Fingerprint or count differs | Stop and confirm the assigned version with your instructor. |
| Four practice articles appear | Check the settings path and remove stale practice overrides. |

Find the exact message in the [Part 2 troubleshooting table](https://github.com/batmandoescalc/big_data/blob/main/docs/student/02-shared-data.md#if-something-goes-wrong).

## Choose a topic for a live demo

The optional [topic notebook](https://github.com/batmandoescalc/big_data/blob/main/week-11/notebooks/choose-a-wikipedia-topic.ipynb)
downloads articles directly from Wikipedia and saves a ZIP with revision
links. It needs internet access. The class assignment compares neighboring
word pairs. This demo compares how often individual words appear, so two
articles can score highly even when their words appear in a different order.

On December 14, 2026, a 256 KiB limit gave us five dog-breed articles in
6.6 seconds and 34 sorting articles in 6.9 seconds. On December 16, the new
4 MiB limit gave us five and 48 respectively. Both sorting runs compared
the first 30 articles. If you see `SIZE LIMIT`, the next article did not fit.
See the [setup and measurements](https://github.com/batmandoescalc/big_data/blob/main/week-11/README.md#optional-online-topic-demo).
