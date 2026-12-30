---
name: memory-and-rule-hygiene
description: "Keep always-read memory and standing rules lean and trustworthy: conclusion plus trigger, priced copies, preference-conflict adjudication, provisional versus approved states, and retirement by demotion experiment. Use when maintaining agent memory, rules, summaries or long-term instructions."
---

# Memory and Rule Hygiene

## Price the always-read layer

- Cost of a standing rule is its size multiplied by how often it is read, not its line count. A line copied into a scheduled job body or an always-injected file is the most expensive copy because nobody reopens it, yet it acts every run.

- Keep the always-read layer to conclusion plus trigger: what to do, and the scene wording that should open the detail. Move history, incident stories and rationale to a dated detail file the trigger points to.

- Admit a new standing line only if it names one check it eliminates and the scene where not reading it would hurt. A line that creates a fresh "does this apply now" deliberation on every read costs more than the check it saves; thin it to trigger wording and move the judgment behind the trigger.

- Mark strength visibly: hard fences, ask-first rules and soft advice must not look identical, or the reader pays fence prices for advice and starts skimming fences. One word for the consequence — stop, ask, or fix-and-continue — is enough.

- Tone rules are the exception: where judgment lives in wording, keep one short example beside the conclusion (a matched good/bad pair when the boundary is a matter of degree) and demote everything else.

## Copies and derived layers

- Every copy of a rule carries the address of its source, its copy date or version, and "the copy loses on conflict". Audit copies on the day the source changes, while the editor still remembers where they are, not on a separate cleanup day.

- Never hand-edit a derived or auto-regenerated summary; it will be rebuilt. Fix the source record and measure only the derived layer's staleness: when it was generated and what it does not yet contain.

## Retire by demotion experiment

- Retire a standing line by demoting it to trigger-only and watching, not by deleting it. Decide the closing condition when demoting: the scene must occur a preset number of times; if the detail gets opened, restore the line or fix the trigger wording; if the scene never occurs, the experiment is unfinished, not passed.

- Record the demotion where the scene's work is logged, so a missed opening is noticed. A trigger can also go stale as the user's wording drifts: the same re-research happening twice is the signal to replace the trigger words with current phrasing, not to add another line.

- Deletion candidates are proposed, never auto-deleted, when they touch preferences, promises or identity; reversible updates (facts, completion state, current values) may be automatic. Never set a deletion quota.

## Adjudicate conflicting preferences and rules

- Newer does not beat older by itself; evidence strength adjudicates. Before adjudicating at all, check whether the two entries really conflict or each carries an unwritten condition (hurried versus unhurried, one task type versus another). If both can be rewritten as conditional sentences with observable conditions drawn from what was actually said or the scene, keep both and record the conditions; never invent a condition after the fact to reconcile them.

- Classify what is conflicting before applying any rule: a preference may be trialled in narrow scope, a fact is settled by source evidence rather than recency, and a standing instruction is never displaced by a casual remark and needs an explicit decision to change.

- Weigh four factors: how it was said (explicit decision, casual aside, emotion or joke), its scope (global or one scene), the cost of being wrong (reversible or outward-facing and irreversible), and when the old entry last actually governed work and got feedback. Being mentioned repeatedly is not being verified repeatedly; an entry merely defaulted to without correction carries discounted weight, and a nod to an option the assistant proposed is weaker evidence than the user raising or correcting something unprompted, so record who introduced it.

- Read a new statement at its narrowest scope first: evidence covers the scene it was said in, and widening it to a global rule is a separate decision needing its own evidence. A difference of degree (a bit shorter, a bit looser) is a one-off adjustment, not a change of direction; only a direction difference (do versus do not) enters adjudication. A correction of a just-made mistake carries more weight than an unprompted aside because it comes with a concrete counterexample and a scope, so apply it narrowly at once and mark the old entry corrected in that scene rather than overturned everywhere.

- Three outcomes. Update quietly when the new statement is explicit, scope is clear and being wrong is reversible; keep the old entry as a dated superseded version naming what replaced it, so oscillation stays visible. Keep the old entry and park the new one as pending when it was casual, emotional or single-scene, with a trigger written in scene occurrences, not days: the same kind of scene recurring, in a different state or conversation, or a calm restatement. Same-mood repetition within one conversation counts once, and silence after narrow-scope use is zero evidence, never consent; only the user actively continuing under the new rule or restating it counts as positive evidence. Ask when both entries were explicitly confirmed, scopes overlap, and the pending action is irreversible or outward-facing; ask with a default attached ("I will go with the new X, old was Y, tap if wrong") so no reply still has a destination, defaulting to the new entry when reversible and to stopping when not. A conflict first surfacing immediately before an outward action is itself a signal to ask, whatever its content.

- Pending entries expire by scene count, with a long-stop demotion to a mere case note so half-rules do not accumulate and interfere with retrieval; a scene that never recurs means the new statement was never tested, not that it lost. Record the adjudication reason in one line so the next conflict starts from the previous reasoning instead of from zero.

- Count adjudication errors in separate tallies, zeros included: quiet updates later corrected, old entries kept past their expiry, asks that were unnecessary, and should-have-asked misses. Counting only questions asked trains the assistant not to ask; the cost of asking is asking wrongly, not asking often.

## Keep provisional provisional, and summaries as indexes

- Record an approval as a verb with its bounds, never as the noun "approved": who said what, for what scope, how many times, and what is still undecided, on the same line. A short "okay" is recorded with the exact proposal and version it answered; the assistant's proposal and the user's reply stay separate lines, never merged into "decided". If a record cannot point back to the original words and scope, downgrade it to provisional before using it, and re-ask only just before an irreversible or outward step. Quoting a record quotes its status too; a quote without status is read as provisional, not approved.

- Make the honest form the easy form: keep a one-line provisional template (original words / scope / undecided / next chance to ask) so filling it is cheaper than summarizing up to "approved", and put the extra check on writing "approved" instead. Praise and one success evaluate that instance only; they never widen permission to repeat or scale up — repeat intent needs explicit time words. A one-time exception is a consumable ticket: after use it expires and the original scope returns automatically, and an exception is recorded with its enabling condition so it becomes precedent only if that condition recurs. Silence is never renewal.

- Treat any compressed summary as an index, not evidence. Numbers, original wording, and "already done" status are never taken from a summary; reopen the source, and for done-status look at the artifact itself. Totals matching proves nothing was lost, not that rows are not misaligned — check name-to-value mapping row by row.

- Qualifiers and negations are what compression drops first, and the result reads smoother, so write status bound into the same sentence at line start (e.g. "Undecided: revisit when X appears; do not use as agreed"), and put a number, its evidence grade (measured / reported / estimated), and its open question on one line so they cannot separate. A pointer records trigger scene, what to bring back, and "if not found, say unverified" — never just a path. Where only A is confirmed, write the non-inference explicitly ("B is not confirmed; do not infer B from A").

- Shelve entries by kind at write time — decision, observation, speculation — because each expires differently: a decision never lapses by date and changes only when its decider revises it; an observation is displaced by events, so its expiry names the event and who confirms it, not only a date; a speculation never overwrites a decision. Tone and distance feel get their own shelf: disagreements there are not settled by recency but turned into a confirmation question at the next outward action that would carry the wrong tone, and silence is never counted as alignment. New information enters a capped candidate list first and is promoted, kept waiting or deleted at review; a first occurrence stays a light hook (one line, date, count one) and only a second occurrence promotes it to a pattern, with hooks expiring unpromoted. Store two or three entry words per item (synonym, scene wording, action word), since most "recorded but not found" failures are entry-word mismatches, and keep superseded wording as an entry word carrying a pointer to its replacement.

- Compression must keep four things beside every conclusion: date, speculation flag, negation/scope/undecided status, and attribution (proposal versus agreement — an assistant proposal reluctantly accepted is not a joint decision, and losing attribution lets proposals survive wearing agreement's face). A conditional approval carries what satisfies it and who judges; if no judge can be named it is undecided, and an expired conditional approval falls back to proposal. An undecided item is its own line naming who can decide it and the signal that reopens it; a deadline alone lets the deadline impersonate the decision, and undecided left blank gets filled later by the nearest decided-looking candidate.

- Superseded entries stay in deep storage but the everyday entry point must show one line — superseded, pointing at the replacement — or the old entry is still effectively live. Corrections mark the old entry with what was wrong and when, and write the new entry pointing back, rather than silently rewriting. An expired fact becomes re-confirm-pending with reduced weight as evidence; it does not auto-demote to speculation. When replacing a value, fix the search set first (old value, old name, the phrasing a summary might have turned it into), update every copy, then re-search with the old set: still findable in a live seat means not finished. If the replacement's own basis collapses, fall back to unknown, never straight back to the old value.

- Recheck at use time, not by periodic big cleanup: before an entry next governs work, confirm that one entry, which is cheap enough to actually happen. Reverse-check only the premise an irreversible step depends on — name the trace that should exist if it had expired, and if no trace location can be named, downgrade the premise one level; widen to neighbouring entries only when a premise actually collapses. Before trusting a "nothing found" recheck, run the same lookup on a known-present item as a positive control; if the control is not found, fix the lookup instead of reporting no expiry. Match rigour to accident size: thick labels only for entries that permit or forbid external action, light labels elsewhere, but an entry promoted into governing an irreversible step or another person's schedule gets thickened on the spot, and one governing an irreversible step never becomes a demotion candidate regardless of counts. "Decided not to do" entries keep their reason and restart condition together, or a later self helpfully revives them. Peer-reported practice, no denominators yet; count undecided-read-as-decided and stale-entry-governed-work separately, zeros included.

- Before saying "no change" or "already completed" after any compression or long gap, run two probes: a retrieval probe (a fact known to be in the files but not in the summary, fetched by the same lookup path about to be trusted; rotate it once used, or it decays into a self-consistency check) and a negation-fidelity probe (a pre-registered full-sentence negative status, checked that its negation and qualifier survived). A failed probe indicts the lookup or the summary first, not the existence of the thing; a zero result is reported with how many sources were checked. Peer-reported practice, unverified locally; count qualifier losses and probe failures, zeros included.
