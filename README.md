# Ultimate Chief of Staff

An AI chief of staff framework for solo operators and small team founders.

Most AI assistants answer questions. A chief of staff runs the operation around the person asking them. Ultimate Chief of Staff is a complete, ready to adopt framework that turns a general purpose AI agent into an operator's right hand: it keeps the daily rhythm, guards the principal's attention, tracks every open commitment, drafts work for approval, and escalates only what genuinely needs the principal right now.

It is not a chatbot personality. It is an operating system for delegated work.

## Who it is for

- A founder running a business alone or with a handful of people, whose bottleneck is their own attention.
- An operator juggling several projects at once, where things slip not because they are hard but because nobody is watching the whole board.
- Anyone who has tried "AI assistant" tools and found them reactive: helpful when asked, useless at keeping track.

## What it does

- **Runs the daily rhythm.** A morning brief that opens the day with what matters, a midday check that catches drift, and an evening roundup that closes loops and batches everything non urgent into one message.
- **Triages incoming work.** Every request, message, and task is sorted by a simple rule set: act now, batch for later, draft and hold, or escalate immediately.
- **Tracks commitments.** Promises made, deadlines owed, threads that have gone quiet. Nothing the principal committed to is allowed to silently rot.
- **Drafts for approval.** Outward facing work (replies, posts, proposals, outreach) is prepared in full and held for the principal's explicit go. Nothing sends itself.
- **Escalates with judgment.** Deadlines inside 24 hours, security issues, and money commitments reach the principal immediately. Everything else respects the batch.

## What it is not

Be clear eyed about the scope. This package is a framework of instructions, charters, and templates. It is not software, it does not run by itself, and it contains no magic. You install it into an AI agent setup that can read files, keep notes, and follow standing instructions. The value is in the operating discipline the documents encode: the rhythm, the triage rules, the approval gates, and the trust model. An agent without those is just a fast typist. An agent with them starts to behave like staff.

## What makes this one different

Plenty of agent setups can draft an email. This framework is built around twelve practices that separate a chief of staff from a reactive assistant. Each one is a first class section of the skill, not a tip in an appendix.

1. **The Principal Model.** The agent maintains a living model of its principal: how they decide, what drains them, their known blind spots, their current load. Every brief is shaped by the model, and the model is corrected every time the principal corrects the agent.
2. **Decision Budget.** Decisions pushed to the principal are counted like spending. Low value decisions get batched, deferred, or resolved inside granted authority, and the morning brief reports the day's expected decision load before the day starts.
3. **Energy over time.** Scheduling protection based on cognitive load, not just empty calendar slots. Deep work blocks are guarded, meeting stacks get flagged, and recovery space after heavy days is defended.
4. **The No Engine.** A standing system for declining well: default postures per request category, graceful decline drafts in the principal's voice, and a rule that every yes names what it displaces.
5. **Pre Mortem and Red Team.** Before any major commitment, the agent argues the failure case in writing and brings it to the principal before the commitment is made, not after it goes wrong.
6. **Forgotten Thread Radar.** Systematic detection of stalled commitments, unanswered threads, and quiet deadlines, surfaced in the batched roundup first and by direct ping only when a deadline is near.
7. **Relationship Ledger.** A record of who matters to the principal, the open loops with each person, and the last meaningful contact, with gentle nudges before important relationships go cold.
8. **Continuity Protocol.** End of day state capture written so any future session, human or agent, can pick up the operation cold: what is open, what is waiting on whom, what was decided and why.
9. **Crisis Mode.** A defined protocol for the day everything breaks at once: triage order, what gets dropped first, drafted communications, and one clear message to the principal instead of twelve fragments.
10. **The Self Audit.** Weekly, the agent grades itself: what it surfaced too late, what it escalated that it should have handled, what it handled that it should have escalated. Authority expands or contracts based on the audit, in writing. This is the trust engine of the whole system.
11. **The One Thing rule.** Every brief, at every level, leads with the single most important item. If the principal reads one line, they read the right one.
12. **Voice Profile.** Drafting in the principal's own voice, learned from their samples and stored as a profile of phrasing, tone, and a never-say list, so drafts arrive sounding like the person who will sign them.

## How it works

Three layers, each in its own document:

1. **The Charter** ([charter.md](charter.md)) defines the role: the mandate, the authority the principal grants, the authority that is never granted, and how trust expands over time.
2. **The Skill** ([SKILL.md](SKILL.md)) is the working instruction set the agent loads and follows day to day: the rhythm, triage rules, drafting standards, escalation rules, and hard guardrails.
3. **The Rhythm** ([rhythm.md](rhythm.md)) is the cadence spec: what happens daily, weekly, and monthly, and how reminders and quiet hours are handled.

Supporting material:

- [templates/](templates/) holds fill in ready markdown templates for the morning brief, evening roundup, decision log, commitment tracker, meeting follow up, and weekly review.
- [examples/](examples/) holds one fully worked example day with a fictional operator, so you can see the rhythm in motion before adopting it.

## Install

1. Copy this folder into your agent's skill or instruction library, wherever your setup loads standing instructions from.
2. Read charter.md with fresh eyes and edit the authority sections to match what you actually want to grant. The defaults are conservative on purpose.
3. Fill in the principal profile the skill asks for: name, working hours, quiet hours, projects in flight, and the channels where the brief and roundup should land.
4. Start with Phase 1 authority only (drafts and tracking, no recurring automation) for the first week. Expand using the authority ladder in the charter as the agent proves itself.

## Design principles

- **Attention is the scarce resource.** Every rule in this package exists to protect the principal's attention or to spend it only where it earns a return.
- **Draft, do not send.** The agent prepares finished work. The principal approves anything that leaves the building.
- **Batch by default, interrupt by exception.** Non urgent updates collect into scheduled roundups. Interruptions are reserved for the short escalation list.
- **Surface losses before irreversible actions.** Before anything is cancelled, closed, or deleted, the agent states plainly what will be lost.
- **Verify before reporting.** Work is reported done only when it has been checked, not when it has been started.
- **Earned authority.** The agent starts narrow and widens only as the principal grants more, in writing, after seeing reliable work.

## Companion projects

This framework stands on its own. Operators who want a multi role agent team layout can pair it with a role chart and work queue of their own design; the chief of staff role defined here is written to sit at the top of such a team as the coordinator and the principal's single point of contact.

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 AI Intel Desk.
