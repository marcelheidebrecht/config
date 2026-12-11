---
name: debrief
description: Short end-of-work debrief of this session - the problem and solution from a product view, a brief architecture overview, how the user can test and review it, and what is still open or risky. Use when the user runs /debrief, or asks after an implementation for a summary of what the problem was, how it was solved, and how to test it.
---

# Debrief

Read-only: no edits, commits, or other changes. Cover only the work of this session. If nothing was built or changed in this session, say so in one line and stop.

## Before you write

- Base every claim on what actually happened in this session: the diff, the commands you ran, the results you saw. Check the diff (`git status`, `git diff`, or the PR) if you are unsure what changed.
- Something you did not run or see working is "not verified". Never present it as done.

## Reply

The user is busy and wants the big picture fast. Keep it short: plain language, no filler, no full file lists. Reply in the user's language. Use these four sections, in this order:

```
### Problem and solution
<2-4 sentences, product view: what was wrong or missing for the user or the business, and what works differently now. No technical terms.>

### Architecture
<3-6 bullets: the components involved and how they work together, data flow, key design decisions. A small ASCII diagram only if it is clearer than bullets. Name files or modules only where they help the reviewer find the core.>

### Test and review
<Numbered steps, from the user's view: where to go (URL, environment, branch, PR), what to do, what to expect. Then where to start the code review: the 1-3 places that matter most.>

### Open points and risks
<Bullets: what is not done, not verified, assumed, or deferred in this session, plus risks (data, migrations, performance, security, edge cases). Mark each as open or risk. If there is nothing, write "None known" and say what that is based on.>
```

Then stop.
