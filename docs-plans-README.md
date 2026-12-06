# Plans

Implementation plans with tasks, batches, and gates.

## What belongs here
- Implementation plans for features and fixes (task breakdowns, options, pros/cons)
- Sprint plans and batch execution guides
- Migration plans with step-by-step instructions
- Must follow template: options, pros/cons, recommendations

## Archive
Only move to `archive/` if the plan is **superseded by a newer plan**, the **feature was removed from the codebase**, or the work was **explicitly abandoned**. Plans for completed features that are still in the codebase stay in this directory. Use `git mv`; set `status: archived` in frontmatter.

## What does NOT belong here
- High-level architecture or design rationale -> use `designs/` instead
- Prioritized task lists and epics -> use `roadmap/` instead
- External research informing the plan -> use `research/` instead
- Rough unstructured ideas -> use `brainstorming/` instead

## Windows plans
- [Windows out-of-box support](docs-plans-windows-support-plan): paths, locking, process checks and CI on Windows (complete)
- [Windows toasts with deep links, a local event bus in place of NATS, and Windows-safe session state](docs-plans-windows-notifications-and-local-event-bus-plan): complete; research in [windows-notifications-and-event-bus.md](docs-research-windows-notifications-and-event-bus)

---

Source: [`docs/plans/README.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/docs/plans/README.md). Generated from the repository; edits made here are overwritten.
