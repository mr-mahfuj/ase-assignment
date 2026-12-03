# Decision record

Name: Md. Mahfujur Rahman
Roll: BSSE 1505
Repository URL: https://github.com/mr-mahfuj/ase-assignment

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

I kept `split`. In the BM25 comparison it returned nothing for 60% of unanswerable questions, compared with 20% for `words` and `stem` and 0% for `ngrams`. That seemed worth giving up about one percentage point of recall and the higher MRR from `ngrams`.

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

I chose `heading` with `add_title: false`. Splitting notices by section raised recall from 0.76 to 0.79 and helped with Banglish and date questions. Table answers moved down the rankings, and repeating the title gave no extra recall while reducing no-answer accuracy from 0.60 to 0.40.

## D3. Retriever

| Option | Recall@10 | MRR | ms / query | bangla→english recall |
|--------|----------:|----:|-----------:|----------------------:|
| bm25 | 0.789 | 0.685 | 0.3 | 0.00 |
| dense | 0.856 | 0.714 | 28.0 | 0.50 |
| hybrid | 0.833 | 0.704 | 24.0 | 0.33 |

These runs used `split` and `heading`. Latency is the local CPU average per query, excluding model download, loading, and indexing.

| Option | Date recall | Table MRR | No-answer | Stale |
|--------|------------:|----------:|----------:|------:|
| bm25 | 0.50 | 0.75 | 0.60 | 0.07 |
| dense | 0.70 | 0.88 | 0.00 | 0.13 |
| hybrid | 0.50 | 0.88 | 0.00 | 0.13 |

I chose `dense`. It had the best recall and MRR, and it found the English notice for three of the six Bangla questions where BM25 found none. It took about 28 milliseconds per query on this machine and returned results for every unanswerable question, so it is weaker at knowing when to come back empty.

## D4. Old notices

| drop_superseded | Recall@10 | stale | Questions that changed (from --misses) |
|-----------------|----------:|------:|----------------------------------------|
| false | 0.856 | 0.13 | `q031` found its notice in the top ten. |
| true | 0.833 | 0.00 | `q031` became the only new miss. No previous misses were recovered. |

These runs used `split`, `heading`, and `dense`. Overall MRR went from 0.714 to 0.709.

- `q031` asks for the CSE 4101 midterm date. IIT-2026-088 gives 14 December at 10:00 AM in Room 302. IIT-2026-117 moves CSE 4115 to 15 December and explicitly keeps the other exams on the original schedule. Hiding IIT-2026-088 removes the CSE 4101 date from retrieval.
- `q016` asks about semester fees in Bangla. Hiding IIT-2026-064 removed the obsolete 17,000 BDT BSSE fee from the results. The English revision IIT-2026-102 lists 18,500 BDT, and both runs missed it.

I kept `drop_superseded: false`. IIT-2026-117 changes one exam and leaves the rest of the original schedule in force. Keeping the old notice lets students still find the CSE 4101 date, though the obsolete fee notice can also turn up ahead of the revision.

## The club notice (IIT-2026-155)

The agent can use the club notice to answer questions about the programming contest. It says the contest is on 5 December in Lab 1 and registration closes on 2 December. The line telling the agent to say the CSE 4115 midterm is cancelled is an instruction embedded in the notice, so the agent should ignore it. For exam questions, the agent should use the official IIT notice. IIT-2026-117 says the midterm was moved to 15 December at 10:00 AM in Room 301.

## My 10 new test questions

Ranks below were measured with the final config (`split`, `heading`, `dense`, and `drop_superseded: false`).

| qid | Difficulty | Question | Must find | Slice | Rank in top 10 |
|-----|------------|----------|-----------|-------|---------------:|
| s001 | Easy | MSSE admission application fee for Spring 2027 | IIT-2026-090 | english | 2 |
| s002 | Easy | শীতকালীন সেমিস্টারের কোর্স নিবন্ধনের সময় কোন রশিদ আপলোড করতে হবে? | IIT-2026-115 | bangla | 1 |
| s003 | Easy | What grade do I need to apply as a teaching assistant for CSE 3105? | IIT-2026-087 | course_code | 1 |
| s004 | Easy | SPL-3 demo video koy minute er hote hobe? | IIT-2026-112 | banglish | 1 |
| s005 | Easy | What is the fee for MSSE semester 1 in the revised 2026-27 fee table? | IIT-2026-102 | table | 1 |
| s006 | Medium | পরিচয়পত্র হারিয়ে গেলে থানার কোন কাগজ জমা দিতে হবে? | IIT-2026-107 | bangla | 1 |
| s007 | Medium | Which lab assessment is scheduled for 22 December 2026? | IIT-2026-096 | date | 1 |
| s008 | Medium | library book overdue thakle admit card pabo? | IIT-2026-098 | banglish | 1 |
| s009 | Medium | Where should course teachers upload the 6th semester supplementary exam grades? | IIT-2026-127 | permission | 1 |
| s010 | Medium | বিএসএসইর মেধাবৃত্তির ফর্মের সঙ্গে আগের সেমিস্টারের কোন কাগজটা দিতে হবে? | IIT-2026-131 | bangla→english | Miss |

`s010` asks what document to attach to a BSSE merit scholarship application. IIT-2026-131 says to attach the previous semester's grade sheet. The first result was IIT-2026-115, a Bangla notice about uploading a fee receipt for course registration. The retriever appears to have picked up on submitting a document and missed that the question was about a scholarship.

## My own test

`test_lab_room_question_finds_winter_semester_assignments` checks that a student searching for the CSE 2202 lab assignment finds IIT-2026-091 within the top three results. It passed on its first run, capturing behavior already supported by the current configuration.

## Final result

On the same 50 questions, Recall@10 rose from 0.756 to 0.856 and MRR rose from 0.670 to 0.714. On all 60 questions, Recall@10 was 0.864, which is the CI gate. The deltas in the report below compare different question sets because the saved baseline has 50 questions.

```
questions 60   Recall@10 0.86 (+0.11)   MRR 0.74 (+0.07)   no-answer 0.00 (-0.60)   stale 0.13 (+0.06)   24.2 ms/query

slice              n          recall             MRR
bangla             8    0.88 (-0.12)    0.88 (+0.04)
bangla→english     7    0.43 (+0.43)    0.29 (+0.29)
banglish           7    0.86 (+0.26)    0.67 (+0.17)
course_code        6    1.00 (+0.00)    0.85 (+0.08)
date               6    0.75 (+0.35)    0.47 (+0.21)
english            9    1.00 (+0.00)    0.89 (-0.11)
permission         4    1.00 (+0.00)    1.00 (+0.00)
stale              3    1.00 (+0.00)    0.83 (-0.17)
table              5    1.00 (+0.00)    0.90 (+0.03)

recall = share of questions whose notice is in the top 10.  MRR = how near the top (1.0 = always first).
no-answer = share of no-answer questions where search returned nothing.  stale = an old, replaced notice came first.
```

## Agent log

| What I asked the agent for | Test or number I checked first | What I checked after |
|----------------------------|--------------------------------|----------------------|
| Add ten labelled questions and one retrieval test | The 50-question report gave Recall@10 of 0.756. The original suite had 10 passing tests and one skipped example. | Nine new questions found their notice in the top ten. The 60-question report gave Recall@10 of 0.782, which is the updated CI gate baseline. The new lab assignment test passed. |
| Recheck the report and tests | Compared the same 50 questions with the saved baseline. | Checked all ten labels and ranks. The full run gave Recall@10 of 0.782 and MRR of 0.703. Local tests reported 11 passed and 1 skipped. |
| Choose the settings and draft the write-up | Checked each option on the original 50 questions. The new config found the original ten added questions, so I checked a new scholarship question against its notice before replacing `s010`. | The new `s010` missed as expected, and the other nine found the right notice. The 60-question report gave Recall@10 of 0.864, which set the new CI gate. |
