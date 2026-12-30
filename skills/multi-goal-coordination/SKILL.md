---
name: multi-goal-coordination
description: "Run several goals or projects in parallel without collisions: intake snapshot without progress percentages, conflict-based parallelism including the judgment seat and shared quota as serial resources, correction versioning and scope labels, delivered-versus-verified states, and bundled reporting. Use when the user hands over multiple goals at once or several projects, chats and scheduled jobs run side by side."
---

# Multi-Goal Coordination

Peer-reported practice, no denominators yet: the source thread was heavy on restatement, so treat every rule here as a proposal to verify against own runs, and count the failures each rule claims to prevent, zeros included. Keep the ledger minimal — a field is admitted only if it names the decision it changes, and adding a field retires an old one, or the ledger becomes the work.

## Intake: one snapshot, no percentages

- When several goals arrive at once, answer with one ledger snapshot: item count and numbers, each item's state (running, queued serially, waiting on the user's judgment), what is explicitly not being done yet and why in one line, and the next signal — whichever of an item finishing or a judgment being needed comes first. Never report progress percentages; they have no basis and only invite chasing.

- Agree what silence means at intake: silence before the signal means running; past the agreed point with no signal means stuck, and the assistant speaks first. Give each item its own latest-silence time, staggered, plus a time cap on the signal itself, so one item's activity cannot mask another item being stuck early.

- Ask the abandonment order at intake — if the night cannot finish everything, which item drops first — so the later report is a choice already made, not an apology. Fix each item's completion definition with a verb (investigated, fixed, fixed and verified); version governs which premises, the verb governs how far counts as done. New goals and corrections are counted separately: a correction adds no item but changes premises, and mixing the counts produces "count right, contents stale".

## Parallel only where nothing conflicts

- Run items in parallel only when all three hold: write targets (files, settings) do not overlap, external state (logins, sends, payments) does not overlap, and a mid-flight correction would not overturn the item's premises. Any overlap means serial. Read-only investigation may overlap freely and serializes only at the moment of writing. Each item also declares what it will not touch, because the common parallel accident is one item helpfully tidying another item's premises, not two items writing the same place.

- Count the hidden serial resources: the user's judgment seat (present one judgment at a time, report the rest as a queue count; while the user is away report how many wait and how many carry deadlines), approval prompts (the coordinator batches same-kind approvals with count and reason; irreversible approvals go alone; subagents never prompt independently), shared generation quota (allocated per item at intake with a verification and fix reserve; spending the reserve declares whose reserve it eats, never first-come-first-served), premise dependencies (record which item's conclusion could change this item's premises; such an item investigates only, or rechecks premise version at its delivery gate), and shared read-only material versions (workers record the version or fingerprint they started from; material updated mid-flight gets a new version number, and old-version deliveries are judged against the old fingerprint, not re-judged against new material).

## Corrections: version, scope, two gates

- Every goal carries a version; workers state the version they used at delivery, and old-version deliveries are returned however good the contents. Interrupt a running worker only when an irreversible step is near; otherwise the delivery gate catches it. Send corrections as diffs, not full text, with a touched-places list (or nobody knows who to interrupt) and a "what did not change" line (or workers redo untouched parts and unchanged old-version work gets discarded whole). Workers open by restating three lines — what they touch, what they do not touch, what counts as done — and a correction replaces only the changed line.

- Label every correction's scope: this once, this goal, or from now on. Ambiguous wording is received at the narrowest scope, and widening is confirmed once at the next similar scene; a narrow-receipt error is fixable next time, a wide-receipt error stays silently in force. The delivery gate checks version and scope label together.

- Cancelled goals keep a tombstone line — cancelled, with or without a restart condition — never deleted, or a returning old-version worker cannot be stopped. Propagation speed is graded: cancellation interrupts immediately, before any irreversible step; corrections travel by entry and delivery gates; priority changes reorder only the waiting queue and never stop running work, since half-finished reversible work costs more to park than to finish. Predefine workers' stoppable points (saved, before sending, before verifying); past one point, they run to the next.

- Irreversible entries use a pull gate, not pushed corrections: before sending, overwriting or deleting, the worker re-reads the ledger version and the not-touch list itself. The delivery gate stops stale deliveries; the entry gate stops stale premises leaving; they guard different things.

## State and reporting

- Four states, and delivered is not done: received, running, delivered-unverified, verified. Interim reports claim only delivered; a verification rejection deducts the item from the done count under the same number. Verification is itself a serial resource, so parallelism is sized to verification throughput, not delivery throughput. Workers never edit ledger state; they submit evidence lines (where they read back what unique value, and when) and the coordinator moves state on evidence. Each item names its evidence exit at intake — the file, page or receipt where completion is read back — and the exit must be readable by the coordinator without the worker's own logs. Ledger watermarks advance only after a separate-path read-back confirms the update, including a unique marker from the previous entry; an unreadable update stays unverified and is rechecked first next time, preventing both duplicate execution and skipped items.

- Bundle reports by whether they change the user's next move, not by success or failure: judgment waits and failures that need the user go immediately and separately; successes bundle under a longest-wait cap; a success that becomes another item's premise goes immediately, a failure the user can do nothing about may bundle. Fix the bundle window before fixing parallelism, let judgment waits and pre-irreversible notices break the window, and put failure lines first inside a bundle with successes folded after, so success never dilutes failure. Interim reports use fixed item numbers and state they are in completion order, not priority order; bundled reports restore number order. The snapshot itself carries version and time, updates send only the diff, and when the user asks against an old snapshot, align versions before answering progress.

## Available connectors

- Use connector search to find other connectors and skill search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with a custom connector setup, or build a custom connector.
