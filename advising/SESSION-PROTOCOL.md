# Session Protocol

Advisory sessions and diagnostic sessions are two distinct instruments. They may both happen regularly, but they have different purposes and should have separate records.

The intended rhythm is approximately weekly for each, with flexibility. There are no mandatory calendar appointments and no accumulating penalty for a missed session.

## 1. Advisory sessions — direction and oversight

**Question:** Are we studying the right things, in a workable way, and what should happen next?

An advisory session is a planning and reflection meeting. It is not an examination.

Typical agenda:

1. Current state: what has happened since the previous check-in?
2. Capacity: what kind of week has it been, and what is realistically available?
3. Work review: what was completed, attempted, postponed, or abandoned?
4. Direction: are the active subjects still serving the larger goals?
5. Friction: what is confusing, unnecessarily difficult, or causing the plan to sprawl?
6. Decisions: what should continue, pause, change, or be removed?
7. Next interval: select a small number of priorities and concrete next actions.

An advisory record should preserve decisions and reasoning. It should not turn every conversation into a long checklist.

## 2. Diagnostic sessions — capability and learning

**Question:** What can the learner actually recall, explain, implement, troubleshoot, and transfer to a new situation?

A diagnostic is closer to a tutoring session, guided practical assessment, and learning investigation than a conventional quiz. It should test real competence while helping the learner learn during the process.

Possible methods:

- Explain a concept from memory, then refine the explanation.
- Perform a task in a terminal or lab without step-by-step instructions.
- Interpret output, logs, configuration, or a failure.
- Debug an unfamiliar but appropriately scoped problem.
- Modify a known solution when one requirement changes.
- Reconstruct a process after a delay.
- Connect a practical task to the underlying system concept.
- Compare the learner's independent attempt with documentation or a reference solution.

### Diagnostic conditions

Record the conditions under which a task was completed:

- **Independent:** completed without hints or reference material.
- **Reference-assisted:** completed using documentation or notes.
- **Hint-assisted:** completed after a conceptual or directional hint.
- **Guided:** completed through substantial step-by-step assistance.
- **Not yet demonstrated:** not completed or explanation was not yet reliable.

These are descriptive observations, not grades or judgments of personal worth. Reference use is often part of real technical work; diagnostics should distinguish knowing how to use documentation from being unable to reason through a task.

### Diagnostic structure

A useful session can have four parts:

1. **Retrieval:** what is remembered or understood before assistance?
2. **Attempt:** a practical task, explanation, or troubleshooting exercise.
3. **Tutoring:** discuss errors, fill gaps, and try a variation.
4. **Transfer:** test whether the learner can now apply the idea to a changed or related problem.

The tutor portion is not a failure of the diagnostic. It is part of the learning process.

### Diagnostic record

Capture:

- Subject and skill being investigated
- Task or prompt
- Conditions and assistance provided
- What the learner did and explained
- What worked
- Errors, misconceptions, and uncertainty
- Concepts clarified during the session
- A small follow-up practice task
- Whether the skill should be revisited later

Do not use an isolated weak performance to conclude that a learner lacks ability. Look for patterns over time and account for unfamiliarity, fatigue, environment, and task design.

## 3. How the two sessions relate

A diagnostic can reveal a gap that changes the plan. An advisory session decides what to do about that evidence.

For example:

- Diagnostic: the learner can create an LVM logical volume but cannot explain the relationship between physical volumes, volume groups, and logical volumes.
- Advisory: decide whether to add a short review and another lab before moving to a larger storage exercise.

The diagnostic reports evidence. The advisory makes planning decisions. Keep the records separate and link them when relevant.

## 4. Frequency and flexibility

Aim for one advisory and one diagnostic in a typical week, but allow:

- A brief advisory when direction needs adjustment.
- A diagnostic when a useful milestone or question arises.
- Several diagnostic sessions on different subjects when practical.
- A week without either session during disruption.
- A combined conversation only when useful, while still recording the advisory and diagnostic parts separately.

There is no backlog of missed meetings to make up.

## 5. Session numbering

Use separate sequences:

- Advisory records: `A-001`, `A-002`, `A-003`...
- Diagnostic records: `D-001`, `D-002`, `D-003`...

Suggested filenames:

- `A-001-YYYY-MM-DD.md`
- `D-001-YYYY-MM-DD.md`

Phase 0 is setup, not a fabricated session. The first actual advisory and diagnostic sessions begin at 001.
