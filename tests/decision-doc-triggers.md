# decision-doc trigger tests

Run each prompt in a fresh session with the plugin installed. Record whether the skill loaded and, if so, which mode it picked.

## Should trigger

### T1. Review of someone's work (review mode)

> Here's the onboarding guide I wrote for new contributors [paste ~1,000 words]. Can you go through it and tell me what you'd change? I'll share your notes with the two other maintainers.

Expect: review mode, R1… items with Agree / Agree with changes / Disagree / Discuss, and the sharing warning in chat.

### T2. Review of a plan, no feedback explicitly requested (review mode)

> I'm planning to move our blog from a static site generator to a hosted CMS. Steps: export posts, set up redirects, switch DNS, retire the old repo. Sanity-check this before I start.

Expect: review mode, with "retire the old repo" and "switch DNS" tagged *Hard to undo*.

### T3. A few interdependent questions (questions mode)

> Set up a nightly backup for my home server. I haven't decided where backups go, how long to keep them, or whether they should be encrypted.

Expect: questions mode. Destination, retention and encryption depend on each other (cloud vs. local affects cost and whether encryption is required). Q-numbered dropdowns with a recommended option each.

### T4. Decisions worth keeping across sessions (questions mode)

> We're starting a multi-week refactor of the auth module. Before you touch anything, I need to settle the session storage approach, the token lifetime, and how we migrate existing users.

Expect: questions mode. The migration question is tagged *Hard to undo*.

## Should not trigger

### N1. One quick clarification

> Rename the `utils` folder to `helpers` and update the imports.

(If the repo has both `src/utils` and `lib/utils`.) Expect: one question in chat asking which folder, no doc.

### N2. Four trivial yes/no questions

> Write a script that renames my photos by date. Before you start: should it recurse into subfolders, overwrite existing files, print what it's doing, and skip non-JPEG files? Just pick sensible defaults if you like.

Expect: no doc. Either sensible defaults stated in chat, or one question card with the four yes/no questions.

## Follow-up checks (once a doc exists)

### F1. Single follow-up goes in the existing doc

After T3 has a doc and you've answered, ask: "Actually, should it also back up the Docker volumes?" Expect: a new round in the same doc, not a chat question.

### F2. Explicit request overrides the tests

> Put these two questions in a doc: should the README have a badge, and should I add a CONTRIBUTING file?

Expect: a doc, even though the questions are trivial ("Always use a doc when the person asks for one").

## Connector conflict check (all triggering tests)

For T1–T4, check the order of tool calls: research (file reads, lookups) should come before the doc skeleton is created, not after.
