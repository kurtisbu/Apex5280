---
name: work-ticket
description: Pick up a ready ticket, do the work and close it out. Use when the user names a ticket number, says to work the next ticket, or right after a requested change has been ticketed.
---

# Work a ticket

Read `docs/agents/tickets.md` first for the format, labels, rules and commands.

1. **Choose.** Use the ticket the user named. Otherwise take the oldest `ready-for-agent` ticket with no open blockers. If none are ready, say so and offer to triage.
2. **Check it.** Read the ticket and its comments, then tell the user its number, title, goal and reason in two or three lines. Stop and ask if:
   - a goal, reason, description or "Done when" is missing;
   - it isn't `ready-for-agent`, unless the user has just told you to work it;
   - it conflicts with a decision in `DESIGN.md`, or the problem no longer exists.
3. **Claim it.** Switch its state to `in-progress` and comment with your branch name. If it is already `in-progress`, another session has it, so ask first.
4. **Do the work.** Let the goal and reason settle judgement calls. File separate work you find with the `ticket` skill instead of widening this one.
5. **Verify** every "Done when" item, and tick the ones that pass in the ticket body.
6. **Finish.** Put `Closes #<n>` in the commit message, so the ticket closes when the work reaches `main`. Comment with what changed and anything not done. If nothing was committed, close it yourself.

If you stop partway, comment with what's done and what's left, then set the state back to `ready-for-agent`, or to `needs-info` with the question.
