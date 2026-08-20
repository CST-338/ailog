# AILOG.md — AI-Collaboration Log

*Grounding and rubric for this instrument: `AILOG_design.md` in the instructor research notes.
This is the student-facing template — ship it as `AILOG.md` at the root of the GitHub Classroom
starter repo for each major assignment (labs, homeworks, projects).*

## Why this exists

Software developers work with AI tools now, and CST 338 wants you to practice doing that
*well* — deciding when to ask, how to ask, what to trust, and how to check. This log is not a
confession booth: you are **not** graded on whether you used AI or how much. You're graded on
how specifically and honestly you describe what you did. A log that says **"No AI used"** on a
task where that's true is a complete, full-credit entry — write one line and move on. Fill this
out **right after each AI interaction**, not all at once at the end; a log reconstructed from
memory the night it's due is much less useful (to you and to the grade) than one written while
the interaction is fresh.

**What you submit:** paste this file's full content into the Canvas text-entry box for the
assignment (not just a link), or paste the single line `No AI used this assignment.` if that's
accurate.

---

## Entry template

Copy this block for each distinct AI interaction worth logging (a new conversation, or a
meaningfully new task within one). Keep each entry to roughly **75–150 words** — specificity, not
length, is what's graded.

```
### Entry N

**Task & Tool:** [What were you trying to do? Name the specific tool AND version
(e.g., "ChatGPT-4o," "GitHub Copilot in IntelliJ," not just "AI").]

**Prompt Approach:** [Tag: Whole-problem / Decomposed subtask / Conceptual question /
Debugging aid / Other] — [1-2 sentences: what did you actually ask? Paste the real
prompt or a close paraphrase.]

**Verdict:** [Tag: Accepted / Rejected / Modified] — [1 sentence: what specifically did
you keep, throw out, or change, and why?]

**Verification:** [How did you check it? Name the specific method — ran which test,
checked which doc section, traced through which input, asked a peer to review which
part. "It worked" or "it looked right" is not a verification method.]
```

---

## Filled example (realistic — debugging task)

```
### Entry 1

**Task & Tool:** Debugging a NullPointerException thrown when SceneManager notified
listeners after a scene switch, in the todo_refactor Observer implementation.
Used ChatGPT-4o.

**Prompt Approach:** Decomposed subtask — I did not paste the whole SceneManager class.
I asked: "In a Java Observer pattern, what are the common reasons notifyObservers()
throws a NullPointerException right after a listener is registered?" and included just
the 8-line registerListener() method, not the full file.

**Verdict:** Modified — accepted its suggestion to null-check the listener list before
iterating, but rejected its follow-up suggestion to switch my List<Observer> to a
CopyOnWriteArrayList, since that changes behavior I hadn't verified I needed and wasn't
part of what I asked.

**Verification:** Added a new JUnit test (testNotifyBeforeAnyListenerRegistered) that
reproduces the exact null case, since the existing test suite didn't cover registration
order — ran it locally, confirmed it failed before the fix and passed after.

### Entry 2

**Task & Tool:** N/A — did not use AI for the Singleton refactor portion of this
assignment; did it by hand using the Head First Design Patterns walkthrough from lecture.

**Prompt Approach:** N/A

**Verdict:** N/A

**Verification:** Ran the existing SingletonTest suite after the refactor; all passed.
```

*(Note in Entry 2: it's fine, and often clearer, to log a "no AI for this part" entry
explicitly rather than omitting it — especially on an assignment where you did use AI for
something else. This shows the grader exactly where AI was and wasn't part of your process.)*

---

## Filled example (assignment where no AI was used at all)

```
No AI used this assignment. I worked through the P1 Solitaire deck-shuffling bug by
tracing through Card.compareTo() by hand with a pen-and-paper example deck, per the
week-1 code-reading habit from lab00.
```

This is a **complete, valid, full-credit entry.** You do not need four fields to say you
didn't use AI — but if you want the top rubric band, say briefly *why* not (as above), the
same way an Entry does for AI use: a stated judgment, not just an absence.
