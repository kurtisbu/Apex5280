---
name: ticket
description: Capture a request, bug or idea as a GitHub ticket with a goal, reason and description. Use whenever the user asks for a change that has no ticket yet, reports something wrong, or floats an idea, and when you find separate work while doing something else.
---

# Capture a ticket

Read `docs/agents/tickets.md` first for the format, labels, rules and commands.

1. **Check for a duplicate**, open or closed, and check the idea register and decision log in `DESIGN.md`. If one exists, add to it instead. If it was already decided against, say so and why.
2. **Draft the ticket** from what the user said. Fill gaps from the repository where you can.
3. **Get the reason from the user.** If the goal or reason isn't stated or obvious from the conversation, ask: one question at a time, each with your suggested answer. Never make one up. If they'd rather just note it down, file it as `needs-triage` and write "Not stated yet" under the missing section.
4. **Split it** if it won't fit in one session. Show the user the split before filing.
5. **File it** with one type and one state:
   - The user wants it done and all four sections are complete: `ready-for-agent`, or `ready-for-human` if only a person can do it.
   - Anything else, including ideas and work you found yourself: `needs-triage`.
6. **Reply with the number, title and link.** If the user asked for the work now, continue with the `work-ticket` skill.

For several items at once, list the drafts together and file them after one confirmation.
