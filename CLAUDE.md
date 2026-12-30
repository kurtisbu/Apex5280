# Apex 5280

`DESIGN.md` is the single source of truth for this project.

- Read it before starting work. If another document disagrees with it, `DESIGN.md` wins.
- Record every decision there in the same change, following its section 1. Add one only when the user has agreed to it.
- Decisions go in the numbered decision log (section 4). The highest-numbered decision wins. Never edit an old decision's text; add a new one and mark the old one overridden.

## Tickets

Every request, bug and idea is a GitHub issue with a **goal**, a **description** and a **reason**. The format, labels, rules and commands are in `docs/agents/tickets.md`.

- **No change without a ticket.** At the start of a session, find the ticket the user means, or create one with the `ticket` skill, then follow the `work-ticket` skill. If the user hasn't said what to do, show the tickets that are ready.
- **Never invent a reason.** If the user hasn't given one, ask.
- **Capture what comes up.** New bugs, ideas and side requests get their own ticket; don't widen the current one.
- Questions and discussion that change nothing don't need a ticket.
- This repository is public. Never put customer details or private pricing in a ticket.
