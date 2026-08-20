# Example: Compacting a project-planning conversation

## Before (excerpt, ~4,200 words total)

> **Alex:** Hey, so I've been thinking about the quote export feature. I think
> we should probably use PDF, but I'm also wondering if CSV might be simpler
> for the first version.
>
> **Sam:** CSV is definitely simpler. What's driving the PDF idea?
>
> **Alex:** Clients want something they can forward that looks professional.
> But yeah, let's not over-engineer v1.
>
> **Sam:** Agreed. Let's do CSV for now, PDF later if clients ask for it.
>
> ... (long back and forth about column ordering) ...
>
> **Alex:** Okay here's the column list: quote_id, client_name, total_ex_gst,
> total_inc_gst, created_at. Actually wait, we should also include gst_amount
> as its own column, accountants will want that split out.
>
> **Sam:** Good catch. So final columns: quote_id, client_name,
> total_ex_gst, gst_amount, total_inc_gst, created_at.
>
> ... (discussion of where the export button goes in the UI, a tangent about
> unrelated invoice numbering that gets dropped, then:) ...
>
> **Sam:** I tried adding the export button to the quote list toolbar but it
> broke the mobile layout — the toolbar wraps weird under 400px. I reverted
> that and I'll try the row-action menu instead.
>
> **Alex:** Sounds good. Can you have a first pass by Thursday? I want to show
> it to the Perth branch on Friday.
>
> **Sam:** Yep, Thursday works. I'll ping you when it's up on the
> `quote-csv-export` branch.
>
> **Alex:** One more thing — error handling. If the export fails partway
> through, what happens?
>
> **Sam:** Good question, I hadn't thought about that. Let's say: if it fails,
> show a toast with "Export failed, please try again" and don't leave a
> partial file. I'll add a test for that.
>
> ... (conversation continues for several more paragraphs about staging vs.
> production, eventually settling nothing new) ...

## After (Medium compaction, ~180 words)

```markdown
## Overview
Alex and Sam scoped the quote export feature: CSV for v1 (PDF deferred until
clients ask), final column set agreed, and export entry point moved to the
row-action menu after a mobile layout bug. Sam is targeting a Thursday demo
build.

## Decisions & Facts
- Export format for v1 is CSV, not PDF — PDF revisited only if clients request it
- Final column order: `quote_id, client_name, total_ex_gst, gst_amount, total_inc_gst, created_at`
- Export entry point: row-action menu (not the list toolbar — see Technical State)
- Failure behavior: show toast "Export failed, please try again"; never leave a partial file

## Action Items
- [ ] Sam — first-pass CSV export on `quote-csv-export` branch — due Thursday (for Alex's Friday demo to the Perth branch)
- [ ] Sam — add a test covering the partial-export failure case

## Technical State
- Branch: `quote-csv-export`
- Known issue (resolved by design change): toolbar-based export button broke mobile layout below 400px width — reverted, replaced with row-action menu

## Open Questions / Blockers
- None outstanding — staging vs. production discussion at the end of the thread didn't reach a decision and can be revisited separately if needed
```

Note what survived verbatim (branch name, column names, the exact toast
copy, the 400px breakpoint) versus what got compressed (the multi-message
back-and-forth on column ordering became one bullet with the final list; the
unrelated invoice-numbering tangent was dropped entirely since it never
reconnected to a decision).
