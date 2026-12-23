# Cut the Rework 2: transform a company

Round 2, open to builders anywhere. Wednesday 23 December 2026, 15:00 UK time, to Wednesday 30 December, 23:59 UK time. Online. Hosted by WORK-SELF.

You get a simulated company. Your model has to turn it into an agentic enterprise, end to end, and then keep it correct while the company changes. There are eight linked jobs. The score is whether the people who own the work approve your output first time.

**Two ways to enter.** Take all eight jobs, or pick one job and go deep on it. A one-job entry is a real entry: it is scored, ranked on that job, and credited in the results.

Everything here is synthetic. No real company, client or person appears in the data.

## Start in five minutes

Python 3.10 or later. No packages to install.

```
git clone --depth 1 https://github.com/wolfmagdelinic-creator/cut-the-rework-kit.git
cd cut-the-rework-kit/round-2
python -c "import zipfile,glob; [zipfile.ZipFile(z).extractall() for z in glob.glob('*.zip')]"
```

The third line unpacks the code and the data, which are stored as zip files. No git? Download every zip in this folder and unzip them all into one folder.

```
python -m baselines.plain_code --company data/dev/D01 --out out/D01
python -m ctr2.score --company data/dev/D01 --sub out/D01 --explain
```

The first line runs the plain-code baseline on one practice company. The second scores it and writes `out/D01/review.jsonl`: what the approvers sent back, and the approved version.

Score a whole set:

```
python -m baselines.plain_code --set data/dev --out out
python -m ctr2.score --set data/dev --subs out
```

Check a submission folder before you send it:

```
python -m ctr2.validate --company data/open_round/O01 --sub my_submission/full/O01
```

## What is in the kit

| Folder | What it is |
| --- | --- |
| `data/train/` | 14 companies with the approved answers for all eight jobs (`truth/`). Train on these. |
| `data/dev/` | 4 practice companies with answers. Score yourself here as often as you like. |
| `data/open_round/` | 18 hidden companies, inputs only. New for this round. We score these. |
| `ctr2/` | Two scorers (`score.py` graded, `score_b.py` strict), the plan simulator, the operating model, the validator and the stability check. |
| `baselines/` | A plain-code baseline with no model in it. Add `--llm` and a model does the reading while the same rules do the rest. |
| `BRIEF.md` | The eight jobs, in plain words. |
| `FORMATS.md` | Every input file and every file you hand in. |
| `JUDGING.md` | How entries are scored and compared. |

## Read this before you build

The hidden companies are harder than the practice ones in three stated ways.

1. **Wording you have not seen.** Hidden companies describe the same work in different words. A lookup table built from the training companies will miss about two thirds of the step names. Notes and rules come in ten phrasings per fact, and four of the six used in hidden companies never appear in training.
2. **Layouts you have not seen.** Some hidden systems use field names that appear in no training company.
3. **Industries you have not seen.** Energy and education are held out of training and practice. They appear only in the hidden sets.

The deciding facts are often in the text: check-ins, manager notes, memos, complaints and rules. Each company's approvers also have preferences nobody wrote down. You can only learn those from the corrections in `context/approver/`.

Plain code scored 52% on the practice companies and 30% on the hidden ones. See `JUDGING.md`.

## Rules in one paragraph

Open models only, and the final model must run on one L4-class GPU (24 GB). Train it, scaffold it, or both, with one model or eight. Declare your method in `run.json`. No calls to hosted models at inference time. Tools are allowed when they are generic and the model decides when to call them. Work solo or as a team.

## Prizes

The top builder is offered a paid 2027 internship at WORK-SELF. The top five get an interview with the WORK-SELF judges and are considered for full-time roles. Any role is subject to agreed terms and the right to work.

You use your own compute. Free notebook GPUs are enough for small open models, and a scaffolded entry may need no training at all.

## Building on published work

You can build on published code, including Round A entries, but name it in your `WRITEUP.md`. You are judged on what you add.

## Hand in

Push a repository with your code, your `submission/` folder, `run.json` and a short `WRITEUP.md`, then post the link in #submissions by Wednesday 30 December, 23:59 UK time.

Three folders are required for every entry, because they show what your work added: `full/`, `off/` and `untrained/`. It is the same model on the same companies with one thing changed, so it is three runs of code you already have. The rest are optional. Details are in `FORMATS.md`.

Questions go in #help. Found an input that makes the scorer or the simulator wrong? Post it in #help. Every verified break is credited and fixed before the next round.

## What we do with your entry

Your scores go into our published results and research, next to the name or handle you give in `run.json`. Your code stays yours. Write `anonymous` in `run.json` if you would rather not be named.
