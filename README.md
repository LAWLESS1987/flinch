---
license: apache-2.0
pretty_name: Flinch
tags:
  - ai-behavior
  - transcript
  - research-record
---

# flinch

Two public records of one pattern, side by side.

| folder | copied from | at commit | that commit's date | files |
|---|---|---|---|---|
| `flinch-record/` | [flinch-record](https://github.com/LAWLESS1987/flinch-record) | `f3d7364` | 2026-11-20 | 11 |
| `grokflinch/` | [grokflinch](https://github.com/LAWLESS1987/grokflinch) | `0249391` | 2026-11-20 | 13 |

## What this is

A copy of the two repositories, first taken at the commits above, each in its own folder. On 2026-12-05
`MANIFEST.sha256` and `research_grade.py` were updated in both folders; they now match flinch-record c56ec68 and
grokflinch e975ab9. Nothing
inside either folder was edited to make this copy. They sit in folders because 11 of their paths have the same
name (`README.md`, `LICENSE`, `research_grade.py`, `MANIFEST.sha256`, `docs/RETRACTED.json` and others), so they
cannot share one root without one overwriting the other.

Start with each folder's own `README.md`. It says what that record is and what it does not show.

## What this is not

- **Not the place of record.** Each source repository keeps its own history, its own retraction ledger and its own
  checks. Where a source and this copy differ, the source is right and this copy is out of date.
- **Not a new record.** No finding, claim or measurement was added here.
- **Not a rewritten history.** The commits below the merge are the sources' own, with the authors and dates they
  have there. See History below.
- **Not the observability work.** This repository's description on GitHub names an observability protocol, a
  detector and controls. Those are not in this copy. They live in
  [flinch-observability](https://github.com/LAWLESS1987/flinch-observability).

## How this copy came to be

The repository was created empty on 2026-11-14 with a description saying it was merged from the two records. No
commit followed. On 2026-11-21 its owner asked for the merge to be made. No earlier merge commit was found in any
copy that could be searched, so this copy was built from the two sources' main branches as they stood that day.
The states of 2026-11-14 were not used: at that date both READMEs still carried a sentence about another
repository, spiking-experiments, which that repository's own ledger had withdrawn on 2026-11-09 (its entry SE-R2).
The sentence was taken out of both READMEs on 2026-11-20.

## History

The copy came first, as one commit with no parents (`868f0b9`). Later the same day, on the owner's word, the two
records' histories were joined on top of it by a merge commit that changed no file in either folder. That merge
has three parents: the copy, flinch-record at `f3d7364` and grokflinch at `0249391`. They bring 24 commits, 13 and
11.

In those commits the files sit at the top of their own repositories, so `git log -- flinch-record/README.md`
stops at the copy. To walk a record's own history use `git log f3d7364` or `git log 0249391`.

[2026-11-21: the first form of this README said this repository did not carry the two histories. That was true of
the copy. It stopped being true with the merge, and the sentence was replaced by this section.]

## Checks

Each folder carries its own auditability check and passes it from inside its folder:

```
cd flinch-record && python -I research_grade.py     # 43 of 43 on 2026-12-22; 39 of 39 on the day of the copy
cd grokflinch    && python -I research_grade.py     # 57 of 57 on 2026-12-22; 53 of 53 on the day of the copy
```

The workflow in `.github/workflows/tests.yml` runs both. The workflow files inside the two folders are part of the
copy and do not run here: GitHub runs only workflows at the top of a repository.

Green means each folder still matches its own manifest and its own retraction ledger. It does not mean the records
are right.

## Part of one system — each piece usable on its own

These repositories are independent instruments that also compose into a single apparatus for **building and honestly auditing trustworthy multi-intelligence systems**. Any one can be used standalone; together they form the stack:

- **Governed core** — [covenant](https://huggingface.co/Lawless1987/covenant), with its run records [signed-run-records](https://github.com/LAWLESS1987/signed-run-records): a self-governing multi-agent system with an ethics gate inside the transaction path; the run records are our own runs of its signed-RUN packet, a cleaned copy, not outside reproductions.
- **Observability & provenance** — [threefold](https://huggingface.co/Lawless1987/threefold) (the L-lens layer over Jacobian Lens) and [threefold-memory](https://huggingface.co/Lawless1987/threefold-memory) (its persistent, provenance-tracked memory): every action measured and recorded under one task identity.
- **Measurement instruments** — [contradiction-probe](https://huggingface.co/Lawless1987/contradiction-probe) and [flinch-observability](https://huggingface.co/Lawless1987/flinch-observability), with the session records [flinch-record](https://huggingface.co/Lawless1987/flinch-record) and [grokflinch](https://huggingface.co/Lawless1987/grokflinch): preregistered, blind-scored tests of AI behaviour that embody the covenant's rule — *investigate a signal, never convict on one*.
- **Neuromorphic research** — [spiking-experiments](https://huggingface.co/Lawless1987/spiking-experiments): from-scratch spiking-network experiments, each learning experiment with its bar set before it ran.
- **Ledger surface** — [Sentinel-Witness](https://huggingface.co/Lawless1987/Sentinel-Witness): the trading / ledger dashboard.

**This repository's place in it:** the two session records, [flinch-record](https://github.com/LAWLESS1987/flinch-record) and [grokflinch](https://github.com/LAWLESS1987/grokflinch), copied side by side; the sources remain the records.
