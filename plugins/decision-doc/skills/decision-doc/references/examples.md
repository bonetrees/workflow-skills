# Examples

Part of the decision-doc skill. Read this when SKILL.md points here.

A round from a planning task, after the person asked Claude to choose for them while they were away:

```
## Round 2

Two follow-ups from your round 1 answers, and the assumption I took while you were away.

### Q8. How long a window should the daily report cover?

Seven days keeps the run under a minute; thirty days takes about ten and
catches monthly patterns. You said speed matters more than completeness,
so I lean to seven; a need to spot monthly cycles would change that.

**Answer:** <dropdown: "7 days (recommended)" / "14 days" / "30 days" / "Other (see notes)">

> _Notes (optional)_

### Q9. Should the old reports be deleted once the new one runs?

Deleting frees 40 GB but the old reports can't be rebuilt.

*Hard to undo*

**Answer:** <dropdown: "Keep them, archive after 90 days (recommended)" / "Delete them" / "Other (see notes)">

> _Notes (optional)_

### Assumptions

- Q3 had no pick, so I took the recommended option: CSV export only.

> _Corrections (optional)_
```

A review-mode item:

```
#### R3. The trigger should test for context, not count questions.

Three quick questions cost more as a doc than as a chat card, but three that
need context are cheaper in a doc. The count stands in for the real test.

**Response:** <dropdown: "Agree" / "Agree with changes (see notes)" / "Disagree (see notes)" / "Discuss">

> _Notes (optional)_
```
