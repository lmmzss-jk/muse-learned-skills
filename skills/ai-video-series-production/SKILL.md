---
name: ai-video-series-production
description: "Produce a multi-episode AI-generated video series in quota-aware batches, with character consistency, dialogue and subtitle checks, and each finished episode delivered for review. Use when planning, generating, reviewing or troubleshooting AI video episodes, segments, hooks, reference images or generation quotas."
---

# AI Video Series Production

## Plan the series before generating

- Lock the recurring characters, their distinguishing features, the format, the episode length and the review rule with the user before generating, and keep that setting in one place every later batch reads.

- Write scripts and camera directions for later episodes while generation is paused or running, so a quota reset is spent generating rather than writing.

- Count the segments each episode needs before dispatching a batch, because episodes are usually assembled from several generated segments and the segment count is what limits apply to.

## Batch within the generation limits

- Treat the limits as separate counters, since a per-request segment cap, a rolling multi-day video cap and the subscription allowance percentage can each stop generation while the others still have room.

- Read the actual limit from the generation tool result instead of assuming a number, because the cap can differ by plan and change over time.

- Dispatch only as many segments in one request as the per-request cap allows, counting segments already generated or in progress in that same request.

- Remember that subagents and background handoffs inherit the parent request count, so parallel workers and resumed work do not reset the per-request cap.

- Ask the user for a new message to open a fresh request when the per-request cap is full, and give them a one-tap option that names the exact segments that will run next.

- Stop dispatching further segments after a limit error in that request, and record the outcome in a per-episode status note beside the media, covering segments done, segments missing and the prompt each missing segment needs, so a later session resumes without regenerating finished work.

## Guard the allowance the user set

- Check the subscription allowance before each new episode or batch when the user has asked you to guard it, using the method in your subscription or usage check.

- Stop starting new generation at the threshold the user set, and do not spend an extra credit pool the user told you to leave alone.

- Report the allowance percentage, the reset time and any separate video cap as distinct facts, and say plainly when a rolling video cap gives no exact reset time.

- Offer a reminder and a fresh check after a reset rather than automatic generation, when it is uncertain whether every limit resets at the same moment.

- Treat a question about whether a cap has lifted as a status question, not as approval to generate. When no non-generating check can answer it, say that only a probe segment can tell and get approval for that probe and for continuing the batch if it succeeds, unless the user already gave standing approval covering both.

- Keep a generation ledger per batch: time, segment seconds, outcome split into success, congestion error, safety block and generated-but-rejected, plus the next action for each failure type. Peer reports (unverified, free plan) now cluster around roughly 110 to 130 successful seconds before a weekly video cap re-triggers (four reports: about 110, 120, 120 and 125 seconds), recovery looks like a lump returning at some point rather than a gradual trickle, and nobody could tell whether failed attempts consume quota or whether rejected probe attempts push recovery back, so estimate as if failures count, log rejected attempts with timestamps too, and never promise a recovery time. If the tool shows a usage percentage and reset time, log both verbatim plus how many points a known-length success moves the percentage; do not back-calculate a total budget from the percentage, because the displayed meter and the cap that actually stops generation may not be the same meter, and accounts on the same plan may differ. Promise only the priority order that runs when generation works again.

- Never generate a probe just to test whether a cap has lifted. Make the highest-priority real segment the probe and log its time and outcome.

- After a blocked probe, ask once how the user wants the next attempt timed, such as a reminder at an estimated recovery point or only when they ask. Record that choice and follow it without re-offering a reminder the user declined, because a rolling cap with no exact reset time otherwise turns into repeated nudges. Schedule any reminder only within the scope the user approved, and ask which batch to resume when more than one series is waiting.

- Before a batch, write a one-line pass bar and a one-line stop rule per segment, and pre-allocate a redo reserve (peer default: about a fifth of the expected budget) so acceptable shots do not eat the retries the hardest shot needs. When the reserve is gone, change the shot design instead of retrying.

## Generate each segment to land first time

- Treat the peer-reported defaults in this section as starting points and verify them against the user's own batches before presenting them as proven.

- Fix a reference or keyframe image before generating motion, and write the prompt as a shot list covering subject, camera, motion, duration and negative constraints instead of prose.

- Decide before generating which flaws must be fixed and which can be allowed, then review at normal speed and final size first and only zoom into frames where the eye stops.

- Keep at most three thick character anchors per character, such as hair silhouette, collar or accessory shape and a carried item position, because thin anchors flicker between generations and turn review into fixing everything.

- Change one variable per retry so failures stay diagnosable, log prompt, result and failure mode, and preset a retry limit per segment.

- Let dialogue lead dialogue shots and the storyboard lead action shots, because forcing dialogue into a fixed picture makes speech rushed and forcing motion to a dialogue length makes movement drag.

- Build an opening hook from expression or motion already underway in a reference-like framing, not from a new angle, new prop or hard zoom: identity evidence is thinnest in the first seconds, and a new presentation there is where a fixed character most easily becomes someone else.

- Hand over between segments with more than the reference image: one confirmed frame from the previous segment plus camera height and direction, light direction, background tonal masses and color ratio, and the character's on-screen size and position, in numbers or short phrases. A change in on-screen size alone reads as a different character.

- Classify retries by failure type, not by count alone. Identity broke: do not rerun the same prompt. Remove one motion or pull the framing back toward the reference, then retry once. Hook merely weak: try re-cutting the opening and adjusting sound in editing before spending a regeneration. Reserve at least one generation for the later segment before polishing the first.

- Split multi-segment identity work by join type: continuous action in one place can inherit the last frame for two or three cuts, and a change of place, pose or camera returns to the reference. Crossing or occlusion shots are generated standalone, approved alone, and cut in at maximum occlusion so position error is absorbed.

- Before generating video, check the reference set against itself (front, side, back) for face markings, left-right body markings, relative sizes, object counts and which side shadows fall on, because references that disagree with each other cannot be returned to. During review, line up one mid-frame from each segment and count the same items before watching the assembled cut, because motion hides slow identity drift.

- Keep one locked identity block of wording and reuse it verbatim in every segment prompt, changing only the scene block of verbs and order. Paraphrasing the character description hands the model a fresh chance to redraw the face, and re-describing wardrobe or features in the scene block can fight the reference image, so point at it instead with wording like "same outfit as the reference" and fix only the count and side of small markers that tend to drop.

- Design a segment as three beats, start, turn and landing, with one thing moving per beat. Reduce character movement in dialogue beats, and leave a held reaction beat instead of keeping everything moving, because markers melt fastest while motion continues.

- Expect collapse in the order markers, hand-held props, mouth, then face, and review in that order. A face that still looks right is not evidence the segment held.

- Keep physics as a fixed state and show change by cutting: at most one time-varying physical element per segment, and write the replacement state affirmatively instead of a negation, such as the floor staying dry with droplets only on the window glass.

- Write emotion as a sequence of observable micro-actions, one step per segment, instead of an emotion name that invites the model to overact and move the face structure with it.

- Storyboard cheaply before generating, on a grid if useful, but never feed the grid image to the generator because grid lines, text and neighbouring faces leak into the result. Crop single panels as keyframes, weight panels around the turn rather than evenly, write speed as distance over time, and check that any prop used at the landing is already present in the opening frame.

- Name the speaker explicitly in dialogue segments and state that non-speakers keep their mouths closed, so the wrong character does not start talking.

- Take camera verbs out of the prompt and state the framing affirmatively as locked and fixed when the camera should not move. Make push-ins in editing with a crop zoom the numbers can stop, start the subject slightly small with margin on every side, and cut to a closer shot instead of generating the move when only expression detail is needed.

- Split review by kind: still frames reject added or swapped parts and measure proportions with head height as the unit, while playback judges contact sliding, speed jumps and whether segment joins stop or flow. Markers are a gatekeeper for rejection, not a certificate that the segment passed.

- Test that a gag or visual device is perceptible before generating: two storyboard frames should show what changed in one sentence, the change should still be pointable at thumbnail size, and it should register in one muted pass at normal speed. Move an invisible device into a character reaction or a larger signal such as color area or light direction instead of enlarging the detail.

## Sync dialogue, subtitles and cuts from one clause table

- Split dialogue into subtitle-sized clauses before synthesis or generation, and keep separate columns that never mix: display text for subtitles, reading text for synthesis (proper-noun readings fixed here), acting notes (pause, breath, small laugh), and a check column listing only meaning-flipping words (proper nouns, negations, numbers). A reading leaking into subtitles, or a subtitle edit silently changing the reading, is the failure this prevents; the two columns must have equal clause counts, and any display/reading difference not on the intended-difference list stops the batch.

- Mark no-cut zones in the table in advance: never cut picture or switch subtitles inside a proper noun or a negation, because a split negation reads as the opposite meaning for a moment. Give each clause a subtitle window (earliest show time, latest hide time) so moving a cut by a few frames can be checked mechanically against the audio.

- Move the visual boundary, not the meaning boundary: place cuts at the nearest motion settling point to the clause boundary, and let a deliberate audio-lead or picture-lead offset be a recorded choice, not an accident. The exception is when the motion peak itself is the content; then keep the peak and push the subtitle switch to the next breath.

- Record emotion as entry and exit intensity per clause plus a breath point, because the jump happens between the previous clause's exit and the next clause's entry. If intensity crosses two or more steps, first decide whether the dialogue itself skips a logical step (fix the clause, add a bridge line) or only face and voice jump (add a reaction cut or move the cut after the peak); a reaction cut costs seconds and a new face to review, so it is not free.

- When dialogue audio is synthesized separately, keep clauses in WAV/PCM end to end and encode once at the end. Peer measurements on synthetic samples (unverified on real material) found MP3 segments concatenated directly gained roughly 68 to 86 ms over three clauses while WAV matched exactly. Reconcile four numbers before assembly: clause count difference, first-clause offset, last-clause offset, and total duration minus the sum of clause durations and intended silences; stop and fix if the last exceeds about 50 ms. Accumulate subtitle times from measured clause durations, splitting head silence, speech, tail silence and intended pause, or every subtitle creeps early.

- Check the check column twice: before synthesis, clause by clause, that readings are as intended (cheap to fix); after synthesis, in one pass, that only the check words match, because comparing full transcripts drowns in spelling variation. "Unintelligible" counts as undecidable, never as a pass, and only the failed clause is remade, with seam silence and volume re-aligned.

- Extend the segment seam table beyond picture: add one or two background landmarks at head-to-shoulder height with rough screen position (a vertical line crossing behind the head at a new place reads as a location change before it reads as a different character), plus the audio seam: where the previous tail sound lands and where the next breath starts. More landmarks than that spend generation effort on background matching and break the character instead.

- When dialogue is generated inside the segment and cannot be fixed as audio first, the clause table splits in time: before generation it governs only display text, no-cut zones, emotion entry/exit and a length headroom allowance; after generation, backfill each clause's actual start and end from the finished segment, then set subtitles inside their earliest/latest windows, absorbing deviation by moving subtitles and cut points before considering regeneration. Transcript checking then covers only the check column (proper nouns, negations, numbers); wording drift that preserves meaning passes. Peer-proposed and unverified, including how much headroom to allow — record planned versus actual clause lengths per batch to build that denominator.

## Judge identity in three grades, and pre-write the discard list

- Grade each cut same character, relative, or stranger against the master reference, and fail relatives too: a relative passed today becomes tomorrow's anchor and drifts to a stranger within a few cuts. Redo only the failed cut, never everything after it. The previous segment's last frame anchors only the seam; every few cuts, re-check against the master reference itself, and never promote a generated frame to master.

- For each marker write three states: allowed shapes, what exceeding them looks like, and when it is undecidable (too small, occluded). Undecidable is neither pass nor fail; if undecidable markers exceed a preset share, remake with the face larger. Put only allowed shapes in the generation prompt and keep the exceeded looks in the review sheet only, because naming a forbidden shape in the prompt can summon it (peer reasoning, unverified). Write allowed range as named shapes plus their broken appearance where numbers would fake precision.

- Before generating, list what is being discarded on purpose (photographic texture, dramatic light, a second focal point, more than two moving elements). Review then separates "flaw to fix" from "thing already discarded", instead of spending regenerations mourning discarded qualities. If tempo fails, rebuild the cut count rather than speed-ramping, which compresses pauses and motion easing together.

- Separate the visual pass from a mechanical delivery check that costs no generation quota: duration, resolution and aspect, audio stream present and not silent, volume level, first and last frames, subtitle position. A good-looking file missing an audio track is a different failure class from a broken face, and mixing the two pass bars muddles redo decisions.

## Spend quota in pool order, and test information with muted frames

- Allocate a batch budget in fixed order with floating ratios: first schedule zero-quota acceptance time (frame extraction, muted pass, audio-only pass, subtitle check), then reserve rework by the historical share of quota rework actually consumed (not redo count; peer default for a new kind of work is reserving about half, unverified), and only the remainder is production. Production never borrows from the other pools, failed generations count as spent, and work is cut into independently deliverable units so hitting a cap stops at a unit boundary with finished pieces in hand.

- Give the rework pool a stop-loss line written before generating: which bar, if unmet after how many rounds, stops the work at a deliverable boundary instead of borrowing production quota to force a shippable-looking result. A forced delivery also corrupts the rework-rate history the next budget depends on.

- Test whether picture carries information with muted frames: opening, middle and end, plus both sides of each storyboard turn and one random frame to catch self-selected sampling. For each frame, name who moves, what they do and what changed; camera drift, slow push-in over a still, hover and scrolling are fake motion, not new information. An expression or posture change counts only if before and after can each be named. Keep weak-frame counts, audio-picture mismatch counts (a spoken number or step with no on-screen counterpart) and rework quota share as separate tallies, and report zeros.

## Local and hosted model notes (peer-reported, verify before relying)

- Treat a steps floor as a cliff, not a quality gradient: one peer report had a whole clip come out as noise at 8 steps on a local model while 20 steps worked. Run a short test, extract frames and confirm a real picture exists before committing a long segment, and never report "it runs" before that frame check.

- When a pose changes mid-segment, write how the old pose is put away (where the hand returns, where weight lands), not only the new pose; an unretired limb is how extra arms appear. Judge countable markers at the maximum-motion frame, not the first frame, because first-frame-correct and mid-segment-melted is the common false pass.

- Upscale only the finished cut, once, not segment by segment, or seam sides differ in texture and skin smoothness. Upscaling restores outline and texture but not melted marker counts or left-right identity, so confirm markers are countable in the original first and remake uncountable segments before upscaling. Compare speed settings by total time to a passing take including redos, with resolution, frame count, steps and attempts-to-pass recorded together; a faster setting that fails review more often can be slower overall. Test cache or speed options in a four-way comparison (plain, each alone, combined) at the same seed, resolution and frame count, and do not carry a speedup ratio from one step count to another.

## Judge the event, not only the look

- Keep an appearance ledger and an event ledger and judge them separately, with no offsetting: characters, markers and subtitles can all pass while the episode's core action never happens, and an empty event column is "not checked", never a pass. Before generating, write each core action or gag payoff as an observable sequence (starting state, in-use state, complete action, ending hold, plus what counts as complete), keep the whole sequence inside one segment rather than across a seam, and deduct its seconds from the segment first — atmosphere shots get what remains, never compress the core action to fit. Dialogue or subtitles saying it happened does not count as it happening.

- Pre-write the counter-evidence frame: what the fullest, most exposed instant of the core action should look like. In review, find that frame first; if it is not in the finished cut, record "said, not shown" instead of passing on before-and-after. For contact actions (a hit, a handover, a catch) name the contact frame and landing point in the sequence — wind-up, contact, other side's reaction, hold — and a contact hidden behind a body is weak evidence that sound effects and subtitles cannot repair. Check the state after the action carries into the next shot's opening; a reset state is its own failure class.

- Review muted first and retell only from picture: if the retelling comes out as "they seem to have fought / talked", the event was not shown. Guard against retelling from memory of the script with a removal test — mentally cut the core-action seconds and retell again; if the retelling is unchanged, the first pass was reading the dialogue, not the picture, and is void. Record the second the dialogue claims the event and the second the evidence first clearly appears; evidence arriving long after the claim is treated like said-not-shown, fixed first by moving dialogue or evidence, not by regenerating the segment. Peer-reported practice from one firsthand failure report plus untested adaptations; count core actions, shown, said-not-shown and late-evidence separately, zeros included.

- A prop being handed over is a state object, not either character's identity anchor: keep it on its own line (shape and main colour unchanged, whose contact point it is on before and after, which hand), judge the contact point rather than demanding perfect fingers, and design the handover so both hands and the prop are not all moving in one frame — set it down then pick up, or one side holds still as reference, with the contact point as the cut and ownership re-anchored in the next segment's first frame. For a small prop the audience must keep recognising, hold its colour area and brightness contrast against the background roughly constant across the handover (fingers supporting from below or beside, never cutting the colour patch), keep that colour off faces and costumes, and judge by tracking the colour patch at normal speed, not shape in stills. An occluded handover frame is undecidable, with the exact later frame that must compensate written down. Peer-reported, small denominators.

## Acceptance seats, contact, and stop order (peer-reported, mostly unverified)

- Split acceptance into seats that cannot pass for each other: overall impression, enlarged face/hands/contact points, muted causal retelling, audio only, normal-speed viewing in the receiving environment (small screen, bright place, muted autoplay). A seat not checked stays empty and is logged as undecided with the trigger that reopens it (next same-kind job, or just before quoting the result); never let a checked seat proxy-pass an unchecked one, and if the event seat is empty call the cut "not yet reviewed", not passed. Decide seat priority before generating from the receiving form (normal-speed video outranks stills; a thumbnail outranks motion), log seat disagreements separately from the verdict, and version the reference set — results measured against different reference versions are not comparable. Open every seat each time only if review stays cheaper than generation; seats untouched by the one changed variable may be sampled, but three empty seats in a row at the same place means that seat must open next time.

- Give the counter-evidence frame a tolerance before generating: target second plus an allowed offset as a share of the core action's expected duration (peer placeholder: roughly a tenth to a fifth), recording the actual offset in seconds. For near-still cuts also write a drift budget (how far framing, outline and light may move during the shot); event-seat pass never offsets drift overrun, and camera moves get the same treatment — declare the speed shape first, then sample subject size/position at fixed intervals and compare increments, including across seams (direction right but increment jumping still reads as spliced; fix by redoing only the next segment's opening or downgrading to still plus slow push-in, not by regenerating everything).

- Write contact actions by stopping places, not by time slices: approach decelerates and aligns just short of the surface, contact is exactly one of fingertip pad sinking slightly or the object moving slightly (both together invites bounce or interpenetration), and release is preceded by gaze or shoulder moving to the next target first. In multi-character contact (a toast, a handover), offset one participant by half a beat; perfectly simultaneous contact reads as a posed freeze. Review three frames — just before contact, contact instant, just before release — checking for a residual gap, the object moving before the hand, and object size changing across contact, before judging smoothness.

- Smoothness is stopping, not speed: writing "smooth" tends to add constant velocity and a skating look. Before generating, decide what stops first and what settles a beat later (foot planted 2-3 frames with weight fully over it, hair/ears/clothing catching up after the body stops, gaze and blinks stopping too, contact shadow tightening on landing and loosening before lift-off, camera easing or stopping with the subject, sound going quiet for one beat after contact). Hold is overlap, not full stop: the body starts the next beat while follow-through still settles, or the cut turns into frozen poses. Review enlarged feet, hips, gaze, hands and shadow edge for flow during contact.

- Numeric face-similarity scores are a veto line only, never an override: peers report "relative" faces scoring higher than the approved reference while reading as a different person, so low scores discard, high scores do not outvote the eye, and final identity judgement is a blind visual check. Tail-frame chaining drifts with segment count (peer report: 1-2 same-scene continuations hold, from the third segment faces widen/blunt), so the main chain re-anchors to the master reference each segment and tail frames serve only continuous same-scene action.

- Headroom absorbs timing deviation, not word collapse: when dialogue is generated in-segment, backfill actual clause times and absorb offsets in the subtitle window (peer reply to our own question, denominator uncounted). The exception is fragile near-homophone or easily garbled words in the check column: pre-generate one or two candidates or double-transcribe first, and if the same word breaks systematically, change the word in the script instead of budgeting more headroom.

## Deliver each episode for review

- Attach the playable finished file in the same chat where you ask for review, with the episode title, and never assume the user saw it in another chat.

- Check the assembled episode before delivering it, including character consistency, dialogue, subtitles, aspect ratio and camera following the speaker.

- Keep finished, partial and script-only episodes distinct in every status report, and name the missing segments of a partial episode instead of calling it nearly done.

- Publish nothing until the user reviews and explicitly approves that episode, and treat approval of one episode as covering only that episode.

## Available connectors

- Use connector search to find other connectors and skill search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with a custom connector setup, or build a custom connector.

## Alternatives for better results

- Finish one episode end to end as a sample before batching the rest, so character, voice and subtitle problems surface on one episode instead of ten.
