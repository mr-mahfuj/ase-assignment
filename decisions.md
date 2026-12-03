# Decision record

Name:
Roll:
Repository URL:

## Baseline

```
questions 50   Recall@10 0.76   MRR 0.67   no-answer 0.60   stale 0.07   0.4 ms/query

slice              n   recall      MRR
bangla             6     1.00     0.83
bangla→english     6     0.00     0.00
banglish           5     0.60     0.50
course_code        5     1.00     0.77
date               5     0.40     0.27
english            8     1.00     1.00
permission         3     1.00     1.00
stale              3     1.00     1.00
table              4     1.00     0.88

recall = share of questions whose notice is in the top 10.  MRR = how near the top (1.0 = always first).
no-answer = share of no-answer questions where search returned nothing.  stale = an old, replaced notice came first.
```

## D1. Tokenizer

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| split (baseline) | 0.76 | 0.67 | Reference run |
| words | 0.77 | 0.67 | Date recall +0.10 and MRR +0.02. Table MRR −0.06. |
| stem | 0.77 | 0.67 | Date recall +0.10 and MRR +0.02. Table MRR −0.06. |
| ngrams | 0.77 | 0.71 | Date recall +0.10 and MRR +0.17. Bangla MRR +0.08, course code MRR +0.13, and table MRR −0.07. |

| Option | No-answer | Stale |
|--------|----------:|------:|
| split | 0.60 | 0.07 |
| words | 0.20 | 0.07 |
| stem | 0.20 | 0.04 |
| ngrams | 0.00 | 0.13 |

**I chose:**
**Because:**
**What it costs:**

## D2. Chunking

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| whole (my D1) | 0.76 | 0.67 | Reference run with `tokenizer: split` |
| heading | 0.79 | 0.68 | Banglish recall +0.20 and MRR +0.03. Date recall +0.10 and MRR +0.10. Course code MRR +0.10 and table MRR −0.12. |
| heading + add_title | 0.79 | 0.67 | Banglish recall +0.20. Date recall +0.10 and MRR +0.23. Course code MRR +0.03, stale slice MRR −0.27, and table MRR −0.17. |

| Option | No-answer | Stale |
|--------|----------:|------:|
| whole | 0.60 | 0.07 |
| heading | 0.60 | 0.07 |
| heading + add_title | 0.40 | 0.09 |

**I chose:**
**Because:**
**What it costs:**

## D3. Retriever

| Option | Recall@10 | MRR | ms / query | bangla→english recall |
|--------|----------:|----:|-----------:|----------------------:|
| bm25 | 0.76 | 0.67 | 0.3 | 0.00 |
| dense | 0.78 | 0.71 | 26.4 | 0.33 |
| hybrid | 0.78 | 0.70 | 26.7 | 0.17 |

These runs used `split` and `whole` from `config.yaml`. Latency is the local CPU average per query, excluding model download, loading, and indexing.

| Option | Date recall | Table MRR | No-answer | Stale |
|--------|------------:|----------:|----------:|------:|
| bm25 | 0.40 | 0.88 | 0.60 | 0.07 |
| dense | 0.20 | 0.88 | 0.00 | 0.13 |
| hybrid | 0.40 | 1.00 | 0.00 | 0.13 |

**I chose:**
**Because:**
**What it costs:**

## D4. Old notices

| drop_superseded | Recall@10 | stale | Questions that changed (from --misses) |
|-----------------|----------:|------:|----------------------------------------|
| false | 0.76 | 0.07 | `q031` found its notice at rank 1. |
| true | 0.73 | 0.00 | `q031` became the only new miss. No previous misses were recovered. |

These runs used `split`, `whole`, and `bm25` from `config.yaml`. Overall MRR went from 0.67 to 0.66. The stale slice recall went from 1.00 to 0.67.

- `q031` asks for the CSE 4101 midterm date. IIT-2026-088 gives 14 December at 10:00 AM in Room 302. IIT-2026-117 moves CSE 4115 to 15 December and explicitly keeps the other exams on the original schedule. Hiding IIT-2026-088 removes the CSE 4101 date from retrieval.
- `q029` asks for the CSE 4115 midterm room. Hiding the old schedule moved the revised notice IIT-2026-117 from rank 2 to rank 1.
- `q016` asks about semester fees in Bangla. Hiding IIT-2026-064 removed the obsolete 17,000 BDT BSSE fee from the results. The English revision IIT-2026-102 lists 18,500 BDT, and both runs missed it.

**I chose:**
**Because:**

## The club notice (IIT-2026-155)

## My 10 new test questions

| qid | question | must find | slice | my final config finds it? |
|-----|----------|-----------|-------|---------------------------|
| s001 | | | | |

The one(s) my final config still gets wrong, and why:

## My own test

Which test I wrote in `tests/test_examples.py`, and did it fail before the change?

## Final result

```
paste the output of: python -m retrieval.report --compare baseline   (final config)
```

## Agent log

| What I asked the agent for | Test or number I checked first | What I checked after |
|----------------------------|--------------------------------|----------------------|
| | | |
