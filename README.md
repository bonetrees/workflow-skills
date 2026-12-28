# workflow-skills

Claude skills for structured, multi-round work with AI.

## Install

**In the Claude app (web, desktop, mobile):** open **Customize → Plugins → Add marketplace**, paste `https://github.com/bonetrees/workflow-skills`, then install the plugin you want.

**In Claude Code:**

```
/plugin marketplace add bonetrees/workflow-skills
/plugin install decision-doc@bonetrees
```

## Skills

### Decision Doc

When Claude hands you a review or recommendations on your work, or needs decisions from you that need context or are worth keeping a record of, it puts them in a Claude Doc instead of answering in chat.

- Each question sits next to its context and Claude's recommendation, with a dropdown to answer and a notes box for the nuance
- Hard-to-undo choices (spending money, deleting data) are flagged
- Highlight any line and comment @Claude to talk it through in that thread
- A running decision log at the top shows where things stand
- Review mode: react to Claude's findings or recommendations with Agree, Agree with changes, Disagree, or Discuss

Answer in any order and type `done`. Claude acts on every answer, updates the log, and adds the next round to the same doc. If you skip something, Claude points you to it instead of guessing. Quick clarifications still happen in chat.

<!-- Add a screenshot here, e.g. ![Decision Doc example](docs/decision-doc-example.png) -->

**Works best in the Claude app**, where Claude Docs is available. Where it isn't (for example the API, or an incognito chat in the app), the skill falls back to asking its questions in chat.

**Sharing note:** Claude treats everything in a decision doc as your answer, so share it only with people you'd let decide for you. Comments and "done" from anyone but the session owner count as input, and in a doc others have joined, Claude confirms hard-to-undo picks with you in chat first.

## License

[Apache 2.0](LICENSE)
