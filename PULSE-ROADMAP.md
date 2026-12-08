# Suggested GitHub Issues for Pulse

---

### [Trivial] Add CONTRIBUTING.md (copy pattern from Guardrail)
**Acceptance**
- CONTRIBUTING.md exists and explains how to run tests and what a good PR looks like.

---

### [Trivial] Document the agreement lifecycle in README with a diagram or numbered list
**Acceptance**
- README clearly shows Open → Funded → PartiallyReleased → Completed / Cancelled.

---

### [Medium] Unit tests for create + fund + release one milestone
**Acceptance**
- Happy path test passes with a two-milestone agreement.

---

### [Medium] Unit test: cannot release the same milestone twice
**Acceptance**
- Second release of the same milestone_id reverts with AlreadyReleased.

---

### [Medium] Allow creator to set a different resolver after creation (before funding)
**Acceptance**
- New method `set_resolver` callable only by creator while status is Open.

---

### [High] Support partial funding or multiple funders (optional design discussion first)
**Acceptance**
- Either implement a clear partial-funding model or close the issue with a documented decision that funding is all-or-nothing.

---

### [Medium] Add `get_milestones` view helper
**Acceptance**
- Returns the current list of milestones for an agreement_id.

---

### [Trivial] Add error code table to README
**Acceptance**
- Table mapping Error enum variants to meaning.
