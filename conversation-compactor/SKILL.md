---
name: conversation-compactor
description: Compact a long conversation, chat thread, meeting transcript, or agent session log into a dense, information-preserving summary that keeps decisions, facts, action items, and technical state (files touched, commands run, errors seen, identifiers) while dropping filler and dead ends. Use this whenever a user asks to "compact", "condense", "shrink", "summarize but keep the details", or "give me the gist" of a long conversation, or pastes a lengthy transcript and wants a shorter version they (or another agent) can resume work from without re-reading everything.
metadata:
  author: Digga Group internal skill for compacting long conversations and session logs.
---

# Conversation Compactor

Turn a long conversation into a short one that still contains everything a
reader would need to pick up the thread — a person resuming later, or another
agent that has never seen the original.

The failure mode to avoid is not "the summary was too long." It's "the summary
looked complete but silently dropped a decision, a number, or a task someone
was assigned." Compacting is a precision problem, not a compression problem:
optimize for zero silent loss of anything load-bearing, and only after that for
brevity.

## Before you start: pick a compaction level

Ask (or infer from context) how aggressive to be if it isn't obvious:

| Level | Target size | What survives |
|-------|-------------|----------------|
| **Light** | ~50% of original | Everything load-bearing, plus most supporting reasoning and context |
| **Medium** (default) | ~15-25% of original | Decisions, facts, action items, technical state — reasoning compressed to conclusions |
| **Aggressive** | ~5-10% of original | Only decisions, action items, and blockers — a scan-in-10-seconds digest |

Default to **Medium** when the user just says "compact this" without qualifiers.

## What counts as load-bearing (never paraphrase away)

- Decisions made, and who made them
- Facts, numbers, dates, deadlines, prices, quantities
- Action items and who owns them
- Identifiers verbatim: file paths, line numbers, function/variable names,
  error messages, stack traces, commit hashes, ticket/PR numbers, URLs,
  branch names, config keys
- The **current** state of anything that changed mid-conversation — if a
  number or plan was revised twice, keep only the final value, not the
  history of revisions (unless the user asked for the history itself)
- Open questions and blockers that were never resolved

## What to compress or drop

- Back-and-forth exploration that ended in a decision — keep the decision,
  drop the deliberation, unless the reasoning itself is something the reader
  will need to defend or extend later
- Dead ends that were tried and abandoned — mention that one was tried and
  why it was dropped in one line; don't reproduce it
- Pleasantries, acknowledgments, restatements, retries of the same request
- Code diffs and long code blocks that are superseded by a later version —
  keep only the current state, or better, a `file:line` pointer plus a
  one-line description of what's there, unless the code itself is what the
  reader needs to evaluate a decision

## Output structure

Use this shape (skip a section only if it's genuinely empty — don't pad it):

```markdown
## Overview
1-3 sentences: what this conversation was about and where it ended up.

## Decisions & Facts
- Bulleted, one decision or fact per line. Include who decided, if relevant.

## Action Items
- [ ] Owner — task — due date/context, if any

## Technical State
- Files touched: `path/to/file.ts:42`, ...
- Commands run / environment: ...
- Errors seen and their resolution (or "unresolved"): ...
- Branch/PR/commit references: ...

## Open Questions / Blockers
- Anything left unresolved that the next reader needs to pick up.
```

For a non-technical conversation (e.g. a meeting transcript), drop "Technical
State" and keep the rest — the shape generalizes to any transcript with
decisions and follow-ups.

## Process

1. **Read the whole thing first.** Don't compact in a single streaming pass —
   later messages often supersede earlier ones (a number gets corrected, a
   plan gets reversed). You need the final state before you can report it.
2. **Extract the load-bearing items** listed above into the structure, using
   exact wording for identifiers and numbers — never re-type a file path,
   error message, or figure from memory once you've seen it verbatim.
3. **Write the Overview last**, once you know how the conversation actually
   resolved — it's the one part that requires synthesis rather than
   extraction.
4. **Verify before finalizing.** Re-scan the original for anything the
   structure might have missed: names mentioned once, a date buried in a
   paragraph, an action item assigned in passing rather than in a clear list.
   A compacted summary that reads cleanly but is missing one assigned task is
   worse than a slightly longer one that has all of them.
5. **State what level you used** and the rough size reduction (e.g. "compacted
   ~4,200 words to ~450, medium level") so the reader knows what was cut and
   can ask for more detail if needed.

See `examples/before-after.md` for a worked example showing a rambling
project-planning conversation compacted at the Medium level.
