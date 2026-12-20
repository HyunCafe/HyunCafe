# Skills Library

I use the same set of 12 AI guides across several tools. If I fix an instruction in one place, how do I know which copies still need the fix?

**Engineering case study** · Private implementation · PowerShell, Python and Git

![One edited guide changed a local ZIP and five export files. The notes updated while Drive was offline. Only Drive needed a retry.](delivery.png)

*Isolated test with a simulated local update and a stand-in folder for Drive. The six local changes were one ZIP and five export files.*

## Why I changed the publisher

A skill is a Markdown guide that tells an AI assistant when and how to handle a task. My tools expect different formats. One uses a ZIP per skill. Another needs a flat set of at most 25 Markdown files. I also keep a browsable copy in Obsidian and publish grouped references for Gemini through Drive.

The first publisher could produce the right contents and still do too much work. In a test, editing one guide changed the contents of five export files. The publisher replaced all 27 files in that folder. Even its local-only option could update my notes.

I split preparation from delivery. The publisher builds a temporary copy and lists each file’s SHA-256 fingerprint in a manifest. My maintenance app writes only the changes that belong to the selected edit. Building the temporary copy takes extra time, but I can inspect the changes before they reach a destination.

## Simulating a Drive outage

1. **Edit a guide.** Imagine adding “check for manual edits” to a review checklist. In the test, one package changed along with five export files. The other 11 packages remained unchanged.
2. **Disconnect Drive.** The Obsidian copy updated. Drive reported a failure. The local build could be current while delivery was still incomplete.
3. **Reconnect and retry.** The publisher checked that the local manifest still matched the intended revision. Only Drive ran again. Ten of 130 files changed, including the manifest. The other 120 kept their file identities and modification times.

**How does it spot a stale copy?** The updater compares the published manifest with the local one and checks the files themselves against their recorded fingerprints. A missing update can be retried. An unexpected edit needs review. When I deliberately supplied the wrong manifest fingerprint, delivery stopped without changing either destination.

In another test, a manual edit in Obsidian differed from the last copy the publisher owned. The publisher preserved the edit and updated Drive. Once the conflict was resolved in the test folder, only the notes needed a retry.

## A change I chose to hold back

Getting a guide into the right folder is only half the problem. Would an assistant choose it, and would that improve its work?

In SkillLab, I compared the existing library with a candidate that changed the descriptions of two skills. In eight matched trials per version, assistants could request guides from a menu. Reviewers scored anonymized answers against four criteria per task.

| What happened | Existing | Candidate |
| --- | ---: | ---: |
| Required guides read | 6 of 8 | 8 of 8 |
| All four criteria met | 4 of 8 | 4 of 8 |

One example explains the gap. When asked to design a saved shortcut, both versions proposed checking what appeared after expansion. Both missed a separate check of what the editor actually saved.

I kept the original descriptions. The small study gave me a reason to investigate that missed check. It didn’t establish that the candidate improved task outcomes or that a host would load the skill automatically.

## What I verified

The delivery test used disposable files. Separately, I checked the real library with a read-only Windows audit of 64 Obsidian records and a cloud comparison of 129 files against the published manifest. Both matched. Those 129 files plus the manifest account for the 130 items in the delivery example.

Those checks establish what was present at the time. The next real edit still needs an end-to-end delivery check. A file reaching Drive also doesn't prove an AI product has loaded it.

## My role

I defined the workflow, chose what needed protection, ran Windows checks and decided when the evidence justified a change. AI coding assistants wrote most of the implementation, helped design failure tests and analyzed the results. I kept the automation private because it depends on my local setup, permissions and recovery records.

---

[HyunCafe](../../README.md) / [Case studies](../README.md)
