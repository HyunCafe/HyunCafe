# Personal AI Lab

**Retrieval experiment** · Fictional data · Python and SQLite

When a long AI chat closed mid-project, I had to reconstruct which suggestions I’d approved and which ones we’d only discussed.

I want to keep my records locally and carry decisions across AI models. I tested a practical question on fictional data. **Can search recover both a decision and the steps that led to it?**

![Of the four records needed to trace the choice, search returned Mira’s January 20 decision to test Cedar. It missed her initial interest in Amber, the assistant’s Birch suggestion and her later clarification about Amber.](cedar-trace.svg)

*Illustrated result from the offline test. Search found the decision first, but only one of the four required records made the top five.*

## Two questions about the same decision

In a fictional project, Mira is choosing a model to try. I compared the evidence returned for two questions using the same search method, which groups words by stem.

- **Which model did Mira want to evaluate first?** Search ranked her choice of Cedar first. That passage also made clear she hadn’t committed to using it permanently.
- **How did Cedar become the candidate?** The same search method ranked that decision first again. The other four results included a later mention of Cedar, but none supplied the three missing steps. Without the February clarification, a reader could mistake a reference to Amber for a change of mind.

## Four ways to fill five slots

The offline test used 33 fictional records and 36 questions. Each search used the records available to that person on the question’s date. A separate answer key listed the sources needed. Only 27 questions could be answered by finding passages. Seven needed proof of an action and two had no supporting passage. For each of the 27, a result counted as complete only if the first five hits contained every required record.

| Search method | Complete evidence |
| :--- | ---: |
| Keyword search | 21 of 27 |
| Keywords with nearby turns | 18 of 27 |
| Word stems | **23 of 27** |
| Word stems with nearby turns | 21 of 27 |

Stemming groups related word forms, such as *model* and *models*. It recovered three cases that keyword search missed, but lost one. For a question about backups, the original search found both required policy records. Stemming dropped one. The higher total hid that regression.

Adding nearby messages also cost space. When the top hit was a conversation turn, its chronological neighbors got priority. The records lacked thread IDs, so a message from another topic could displace a useful result. All four methods missed part of Cedar’s history.

<details>
<summary>How the comparison worked</summary>

The Python replay used an in-memory SQLite 3.55.0 FTS5 index and BM25 ranking. It searched record text with distinct question words joined by OR, using the standard Unicode tokenizer or Porter stemming. Ties went to the lower record ID. The neighbor variants kept the first hit, inserted the previous and next eligible conversation turns when available, then filled the remaining places from the original ranking without duplicates.

The two Cedar questions used their own dates and evidence requirements.

These are descriptive results on known English examples. The test measured retrieval only. It didn’t evaluate generated answers, model speed, real conversations or live privacy controls.

</details>

## What I’d change next

I’d keep simple search as the baseline. Before building a knowledge graph, I’d test one explicit link from a decision to an earlier proposal or correction. The link would have to respect the same access and time limits as the original search. I’d keep the five-result limit, use unseen questions and check which useful records get pushed out.

**My role.** I defined the problem, set the privacy and approval rules, and reviewed the results. ChatGPT helped design the fictional cases, wrote and ran the Python comparison, and helped analyze the misses. I checked the research update on Windows.

**Project status.** The offline experiment is complete. The local assistant and linked retrieval are still proposals. The source and test suite remain private.

---

[HyunCafe](../../README.md) / [Case studies](../README.md)
