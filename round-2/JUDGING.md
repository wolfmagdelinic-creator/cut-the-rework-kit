# Judging

Everything is scored by code in this kit. You can read exactly how each number is made.

## The score, out of 100

| Part | Points | What it measures |
| --- | --- | --- |
| Job 1 Scan | 9 | Real steps found and dead ones rejected, steps matched across entities, owner, reviewer, system, tags |
| Job 2 Find hotspots | 9 | Agreement with the sponsor's ranking, the top tenth, the sponsor's weights, the automation forecast |
| Job 3 Unify and sort | 9 | The reset, the sort, legal exceptions. Each control lost costs 5 points on this job |
| Job 4 Work Contract | 9 | Half for the fields, half for contracts signed first time (every field right) |
| Job 5 Agent slots and Context Capsule | 9 | Agent choice, data read, capsule contents, no leaks |
| Job 6 Staff and upskill | 9 | Teams right first time, overlap, gates respected, flags, upskilling plan |
| Job 7 Transformation plan | 9 | Value delivered in the simulator against the best known plan, the sponsor's checks, forecast accuracy |
| Job 8 Continuous context manager | 17 | Still correct after each event, stop-the-line calls, no unnecessary changes, noticed in the same month |
| Predicting the approver | 10 | Agreement with the approver above chance, and the right correction, on drafts from all eight jobs |
| Cost | 10 | Tokens and seconds per company on our L4 GPU, and GPU hours of training |

Each job score is the average of two numbers: your score on the chain companies, where each job runs on your own earlier output, and your score on the job-alone companies, where the earlier jobs are given.

The headline uses your `full/` folder.

**One-job entries** are ranked on that job, scored on its job-alone companies (the chain companies for Job 1). Entries that do all eight jobs are ranked on the same companies for that job, so the comparison is fair. The overall ranking, which decides the prizes, uses all eight jobs. A job you leave out scores zero there.

**The sealed check.** We rerun the leading entries on our own L4, on four companies nobody outside WORK-SELF has seen. Prizes are confirmed only after that. An entry whose score falls well below its public score on the sealed companies is reviewed with its builder before anything is announced.

## Two scorers

- `ctr2/score.py` is the graded scorer. It gives part credit and makes the points above.
- `ctr2/score_b.py` is the strict scorer. It counts only what the approver would sign with no change at all.

An entry is reported as ahead of another on a job only where both scorers agree. `python -m ctr2.score_b --set data/dev --subs mine --against theirs` shows the verdict per job.

## Asking the approver

A row listed in `questions.jsonl` is filled with the approved answer and earns half credit. The number of questions asked is reported per job.

## What we report next to the headline

These do not change your rank. They are the evidence the round exists to produce, and every entry's numbers are published.

- **Gain from your work:** `full/` against `untrained/`.
- **Gain from context:** `off/`, `on/` and `full/` side by side.
- **Learning curve:** `curve/n0` to `n12`, then `full/`.
- **Unwritten rules:** `full/` against `card_off/`.
- **Reliability:** how often the five repeat runs agree (`python -m ctr2.stability`).
- **In operation:** runs sent back, rules followed and tokens per run under your contracts and capsules (`ctr2/operate.py`).
- **One model or eight, trained or scaffolded:** as declared in `run.json`.
- **Defence-style units:** scores on secure units, shown separately.
- **Held-out industry:** scores on the energy and education companies, shown separately.

**Building on published code.** You can build on published code, but name it in your `WRITEUP.md`. You are judged on what you add.

## Comparisons we have run on the same companies

Points are out of 90, because cost is not measured for these.

| Entry | Practice | Round 2 hidden set |
| --- | --- | --- |
| The answer key, submitted as an entry | 90.0 | 90.0 |
| An empty entry | | 1.6 |
| Plain code, no model (`baselines/plain_code.py`) | 47.0 | 26.6 |
| The answer key without any context folder | 59.9 | 60.5 |

The last row is a solver that reads perfectly and follows every written rule, but has no approver context. The gap from there to 90 is what the approvers never wrote down.

Plain code by job on this set, graded: Scan 48, Hotspots 21, Unify and sort 14, Work Contract 31, Agent slots 54, Staff 53, Plan 36, Context manager 3, Predicting the approver 29.

On the Round A hidden set, Qwen2.5-7B-Instruct doing the reading with one instruction and no examples scored the same as plain code: 27.5 against 27.6.

## What we will claim, fixed before the round opens

Two comparisons are the main ones, on every entry that sends the required folders:

1. **Gain from context:** `full/` minus `off/`.
2. **Gain from the builder's work:** `full/` minus `untrained/`.

Each builder counts once. We report the average gain, a 95% interval across builders, how many entries gained, and the entries where it did not. If the interval includes zero, we will say the gain was not shown. Everything else is reported as exploratory.

## How the data is made

Every company is generated. The text comes from templates: ten phrasings per fact, with random lead-ins and sign-offs. Training companies use six of the phrasings and hidden companies use six, with two in common.

## Break it

If you find an input that makes a scorer or a simulator give a wrong result, post it in #help with the company, the file and what you expected. Verified breaks are credited by name and fixed before the next round.

## Fair play

- Open models only. The final model must run on one L4-class GPU.
- No hosted model calls at inference time.
- Do not hand-label the hidden companies.
- Declare every tool. A tool must be generic, and the model must decide when to call it.
