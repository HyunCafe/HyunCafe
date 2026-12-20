# Night Café

**Two case studies from my private study setup** · [Notion](#notion) · [Obsidian](#obsidian)

I track study time in Notion and connect my notes in Obsidian. I ran into two ways to lose work. A dashboard can agree with its source and still miss a week. An importer can make the right correction and erase what I wrote beside it.

The illustrations use fictional examples. The tools and workspaces are private.

## Notion

**How do I count a session that ends early or crosses midnight?**

I built Night Café as a home for my projects and study sessions in Notion. I wanted the feel of a game that remembers where I left off, without having to fill in a timesheet. The first timer counted completed sessions. That meant 24 minutes of work could disappear from my progress if I stopped a minute early.

![Illustrated example in the timer’s local time. One 50-minute session starts at 11:40 PM Friday. Friday gets 20 minutes and Saturday gets 30 minutes and the single completion. Together they earn four Focus XP.](midnight.png)

### What counts as progress?

I separated two questions. **How long did I study?** Pausing, stopping or finishing saves the active interval. Breaks and time on pause earn nothing. **Did I finish a timer?** Only a completed 25- or 50-minute timer earns a completion, on the day it ends.

In the fictional example above, neither day contains a full 50 minutes. The session still counts once. Focus experience points (XP) use cumulative active time, measured in milliseconds, with two points per 25 minutes. Adding the rounded minutes shown on each day would slowly lose credit.

### Why the dashboard missed a week

I kept studying, but the dates in Daily Focus stopped advancing. The updater said the dashboard matched the saved history. When I opened the timer itself, I found **29 pending saves**.

1. **Capture.** The embedded JavaScript timer keeps unconfirmed intervals locally. Each has a stable ID so a retry can refer to the same work.
2. **Save.** A Node.js endpoint writes to private Vercel Blob storage. An identical retry is safe. Reusing an ID with different details stops the write.
3. **Reconcile.** When I run the Windows updater, Python imports confirmed history into Notion, splits intervals at midnight in the configured time zone and reads back the sessions and daily totals before checking Focus XP.

The updater could compare the 13 saved records with Notion. It couldn't see the queue inside the original timer. Both copies agreed because both were missing the same work.

#### The fix kept the overwrite protection

The storage service uses a version tag (ETag) to check whether the history changed between reading and saving. In an isolated storage test, a compressed read returned a weak tag. The conditional write rejected it. Requesting the uncompressed representation returned the same data with a strong tag, and the write succeeded.

The deployed fix requests that representation and refuses weak tags for updates. It keeps the `If-Match` condition so a stale retry can't overwrite a newer save.

#### What I verified

- **Simulated failure.** Tests covered unavailable storage and a lost reply after a successful write. Replaying identical entries added no copies. A conflicting entry was rejected.
- **Live recovery.** After verifying a backup of the queue, I clicked **Retry saves** once. All 29 entries matched exactly, all 13 older records survived and no IDs were duplicated. The 42 cloud records produced 43 Notion rows because one interval crossed midnight. All 10 daily summaries and the Focus XP total passed readback.

I now check the timer's save status before trusting the dashboard. If a save is pending, the original timer still holds work the updater can't recover on its own.

### My role

I defined what should count, used the system daily, spotted the missing days and ran the recovery on Windows. AI helped me design the workflow, write code and tests, trace the storage failure and check the recovered records.

---

## Obsidian

**After Hours · How do I correct one line and keep the rest of the note?**

I write in Word and connect ideas in Obsidian. I built an importer that can correct one line without overwriting my notes.

![A fictional train note. Word changes the departure from 9:10 to 9:40. The reminder to meet Jo by the clock stays in place.](night-train.png)

*Illustration of a tested example, with fictional data. The reminder was already in the note. No pending Undo covered this note.*

### Why I drew a line inside the note

After Hours started as a single home page for finding notes across my archives. Today the importer handles four Word collections. Once I could find an entry through several links, importing it again as a new note would have left those links pointing at the old version. Replacing the whole file would have erased my annotations.

I chose one-way updates. Word owns a marked section of each note. I keep observations and links outside it. That gives me one place to correct the source, at the cost of having to resolve competing edits myself.

### What happens when I change the time?

1. **Find the original.** The importer reads headings in the Word document and checks saved identifiers and titles. It keeps the existing note path. A missing heading calls for review, never deletion.
2. **Compare both copies.** The importer keeps separate fingerprints for the Word entry and the imported section. With only Word changed, the worker replaced 9:10 with 9:40. Every other byte in the note matched.
3. **Check the result.** Running the same input again produced zero writes to notes or import state. Undo restored the earlier note and state byte for byte.

### When the same correction has to wait

In a separate test, I changed the imported line to **9:25** in Obsidian while Word said **9:40**. The worker kept both versions for review. It had no way to tell which time was right.

A different failure shaped the design. An earlier importer accepted a heading with an empty body and cleared the old text. The revised worker held that case without changing the note.

**Undo has a wider boundary.** It protects the whole last batch. When I added the reminder *after* a protected import, even outside the marked section, the next update stopped. Restoring an older file could otherwise erase that later edit. The trade-off is an extra review for a harmless annotation.

### What I verified

- **On Windows**, a live import added two entries alongside 61 existing ones, with no replacements.
- **In isolated Linux tests**, the Python importer processed a generated Word document and Markdown notes for the train example. The checks covered files and import state. They didn’t exercise the desktop interface or Windows encryption.

I defined the workflow and preservation rules, tested it on Windows and chose which changes could run on my files. AI coding assistants helped implement the importer, investigate failures and run isolated checks.

---

[HyunCafe](../../README.md) / [Case studies](../README.md)
