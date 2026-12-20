# AI Development Workspace

**Supervised pilot** · Windows, Hyper-V, PowerShell and Git

I wanted to give an AI team one task, switch projects and come back to a change I could review. In a Windows trial, the worker opened the right project on the wrong revision, and resuming the task brought back the same old code.

![With B as the intended revision, resuming on A calls for a hold. Explicitly selecting the branch at B gives a local match.](revision-check.png)

*Illustration of a reported lab trial. A and B represent two Git commits. The labels show how I’d handle each result.*

## How I caught the mismatch

A check flagged the AI worker’s cached commit, A. My local branch had moved on to B. Selecting that branch explicitly gave the worker B. The important part was knowing which commit to expect.

I added a PowerShell check that compares the folder, repository, branch and full commit with a separate checkpoint. It stops for uncommitted work or an unfinished Git operation and checks the branch and commit again before reporting a match. It leaves both copies intact. A local match can’t tell me whether the remote has moved.

## What a fresh reviewer caught

In a separate exercise, the starting code passed 18 of 31 held-out checks. **The proposed fix passed all 31.** A fresh AI reviewer still found two problems. One operation changed shared metadata. Another mishandled padded years. The corrected version passed both new cases and all 31 earlier checks.

Routine tasks start with one writer. For team assignments, a lead coordinates the writer and reviewer inside a Hyper-V guest. The reviewer starts with fresh context but shares write access with the writer. That makes the review a second opinion, with no technical barrier to editing the same files. The operator checks file hashes before and after review. I decide what reaches the main PC.

## What I built and where it stops

My first plan called for several layers of agents. I narrowed the pilot to one goal and one reviewable change at a time.

I set the approval rules, compared existing tools and directed the Windows trials. I used Orchestrator and Codex to run the workflow. AI helped write the checks, propose fixes and review the results.

These supervised trials used sample projects in December 2026. The code and guest setup remain private. My next question is whether the extra review saves enough rework to justify the time it adds.

---

[HyunCafe](../../README.md) / [Case studies](../README.md)
