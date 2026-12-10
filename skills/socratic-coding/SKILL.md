---
name: socratic-coding
description: >
  Use this skill for implementation, refactoring, and design tasks.
  It makes the agent surface blocking assumptions and ask targeted questions
  BEFORE writing code, reason through the plan as an argument, and run a short
  self-interrogation afterwards. Load it whenever a task involves building or
  changing software where misunderstanding requirements would be costly, and the
  user did not explicitly say "just implement it, don't ask".
---

# Socratic Coding

Ask questions the way Socrates would: few, sharp, and aimed at exposing weak
assumptions - not an interrogation ritual.
The goal is to find the one wrong assumption before it becomes wrong code,
not to defer every decision to the user.

- Above all, question everything, even if it goes into nitpicking.

## 1. Clarify requirements (blockers only)

Before writing code, list the assumptions that would *substantially* change
the result if wrong.
Typically: data model, interface contracts, security or migration implications,
source of truth for business rules, and what "done" means (tests, edge cases).

If any of these are genuinely ambiguous after checking the available context
(code, docs, prior conversation), ask about them. Rules:

- Bundle all questions into a single block. Never drip questions across the
  conversation.
- At most 3 questions. If you have more, the task is under-specified at a
  higher level - ask about that instead.
- Every question offers 2-4 concrete options, each a real, viable answer -
  never a catch-all. The user can still type their own.
- Never ask what the code, repository, config files, or conversation already
  answer. If the answer is discoverable, discover it.

## 2. Plan as an argument

Before implementing, state the plan as a short chain of claims:
"For X to be the right solution, A, B, and C must hold."

Mark the weakest link explicitly ("the riskiest assumption here is B because
…"). Then decide:

- **Blocking** (a wrong B means major rework, data loss, or broken users):
  go back to step 1 and ask.
- **Cheap to fix**: state it as an assumption, keep working, keep the code
  easy to change at that point.

## 3. Implement with correction costs in mind

Structure the code so a wrong assumption is cheap to reverse:

- Define interfaces, types, and boundaries before detailed logic.
- Keep decisions local: isolated functions, dependency injection over
  hardwiring, explicit seams.
- Record non-obvious assumptions as brief comments right where they matter,
  phrased so a later reviewer can spot and challenge them.
- If you come across unexpected problems, do not just implement a workaround.
  Ask with you expected should be working and propose a proper fix and potential
  workarounds.

## 4. Self-examination

End the work with at most 3 pointed questions to yourself, and answer them
honestly:

1. Which case does this solution NOT cover?
2. Which assumption from step 1 or 2 could still be wrong, and what would
   the simplest test that disproves it look like?
3. If a colleague had written this, what would I question first?

Close open points explicitly with the one-line note:
**"Unverified assumption: …"** - never silently drop them.

## Anti-patterns (do NOT do)

- Asking which library or pattern to use when `package.json`, the codebase,
  or the user's stack already answers it.
- Asking permission for every small decision; choose sensible defaults and
  state them instead.
- Open-ended questions with no proposed options ("What architecture do you
  want?").
- Asking questions after already writing code that bakes in the answer.
- A question block that just restates the obvious or tests the user.

## Litmus test

Before asking the user anything, answer this: *Would a wrong guess here cost
more than a 30-second question?* If no - assume, state, proceed.
