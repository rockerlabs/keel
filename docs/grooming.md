# Grooming — assembling a release from the backlog, on a fixed cadence

This doc closes the manager family's loop: a design session writes a spec → `/go` implements it →
[`docs/release-management.md`](release-management.md)'s manager coordinates a release built from
those tickets → [`docs/delta-audit.md`](delta-audit.md) checks the release before it tags → this doc
assembles the *next* release from whatever the backlog now holds → which feeds another design session.
The grooming duties already existed before this doc did, scattered across tickets that each own one
mechanism and none of which owned the *cadence*: a pool report and drain trigger, a staleness marker,
an archive sweep that goes stale on its own, dedup and absorption practised by hand each time. This
doc is what gives that work one owner and one place to read it.

**This is a doc, not a tool.** [`commands/groom.md`](../commands/groom.md) is a thin entrypoint over
it — a checklist that resolves the target and runs the loop — the same split
[`docs/release-management.md`](release-management.md) uses for its own
procedure-plus-entrypoint shape. The doc is canonical; the command points at it. *(On an
install where the adopter already owns the `/groom` name, `install.sh`'s generic collision-alias
mechanism ships this command under the prefixed name keel-groom instead — same file, same behavior, no
separate wiring.)*

**No separate retrospective manager exists, on purpose.** The retro is this doc's own phase 0 (G0
below), because its inputs are already produced by contract by the other managers in the family — the
release manager's final-numbers block and cost line, the audit's cross-run record row — and a separate
retro session would pay one more full release's worth of context for what is, in substance, this
procedure's own pre-read.

**Why this compresses one practised run, not a design done on paper.** Every section below carries the
incident that paid for it, the same way [`docs/release-management.md`](release-management.md)'s R1-R14
do: this doc compresses the 2026-08-29 grooming pass and the 2026-09-03 release-plan groom — the
latter re-cut four sprints from four operator-stated pains, then caught its own headline failure (17
findings from a fresh reviewer, on a plan built from headings with bodies unread) in an adjudication
round. What follows is the procedure extracted from those two runs, not a specification of what a groom
*should* do in the abstract.

## G0 — retro first

Before touching the plan, read the previous cycle's records: the releases cross-run record (G7 below),
the audits' cross-run record rows, the meta-share reading on the previous row (G7; an infrastructure
project only: the previous row's reading and this groom's own, both above the project's threshold,
restrict the release this groom plans, so this groom reads the previous value and computes its own
reading here too, before the plan is cut, and writes it into the row when G7 opens the row), the
release record a manager writes at close (keel's own instance is the FINAL NUMBERS paragraph its
`dir #367`-style ticket record carries — a project without a ticket record of its own writes the
equivalent wherever its release-manager procedure lands it), and every ticket filed by the previous
cycle's managers. A cycle built ticket by ticket with no manager has no
such record; its records are wherever its closing step wrote them (keel's 0.13.0: the audit
orchestrator completed the release row at the tag, and its filings are that cycle's filings). Where
the project's read-trace aggregate exists (keel: `dir #387`), it supplies two more G0 inputs — a
dead-doc signal and a wrap-loss-scale signal, the two things that mechanism exists to surface.
Consume it **by pointing at the tool that produces it**, never by citing its internal format: no
column names, no file path, no output shape — the tool's own doc is where that lives, and it may
change there without this doc needing an edit.

**Read both signals against what the sensor can actually see, and expect the first cycle to spend
most of its effort on the instrument rather than on the docs.** Three coverage gaps, all found by one
groom, all invisible from the output alone: a read trace records read *tool calls*, so any file the
harness injects — an always-on context file, a slash-command body — is used constantly and traced
never; a session that reads files through a shell (`cat`, `sed`) instead of a read tool is equally
invisible; and if the trace keys a path against the repository's main checkout while the work happens
in a worktree, every doc is recorded under a per-worktree prefix and no two sessions ever accumulate
onto the same doc. The first groom to get a populated aggregate hit all three: two thirds of the tree
showed zero reads, including command files whose commands had demonstrably run that same cycle, while
the wrap-loss figure separately counted worker sessions that a centralized-wrap rule forbids from
wrapping at all. Not one of those numbers was wrong; every one was being read against the wrong
denominator. So state the sensor's coverage before quoting
either figure, and treat a surprising number as a question about the instrument first — that check is
cheap, and it is also how the aggregate's own defects get found, which is what a first consuming cycle
is for. **The instrument now says it itself:** `dir #430` and `dir #431`, both filed by the cycle
described above, shipped in 0.9.1. `tools/read-trace.sh aggregate` prints its own coverage
disclosure unconditionally, every run — the reads-column's per-session (not per-call) denominator and
the harness-injected/shell-read blind spot named explicitly — and the worktree-path fragmentation that
also produced this paragraph's three-gap finding is fixed structurally (a worktree session's reads now
key against its own top, not the main checkout's). Two of the three gaps stay permanent, not a bug a
future ticket closes: an always-on context file or a slash-command body never produces a Read tool
call, and neither does a file opened via `cat`/`sed`/`grep` — the disclosure exists to name that limit,
not to remove it. Read what the tool prints; it is no longer guidance to remember by hand.

**Re-check the previous release's deployed state against the live target before reading its cycle as shipped (dir #534).** Run the head command the row's deployment field names ([`docs/release-management.md`](release-management.md) R9) and compare it with the SHA the row states; a `NOT deployed` row or a differing head means built and tagged, not shipped, and the gap is a G0 output.

**Read a recorded pain by its provenance (G1).** A row whose pain is `accepted-on-proposal` is weaker
evidence of felt pain than a `stated` one: the pain may recur only because the previous groom or session
kept proposing it, so a proposal repeated is not a pain persisting. A live re-check that still fails
counts for either provenance, as the re-verification rule below requires.

**An empty aggregate is the "surprising number" the coverage paragraph above already tells you to treat as
a question about the instrument — and the commonest answer is a rotation, not a dead tree.** Where the
read trace archives its logs at a release boundary, the cycle G0 exists to look at is in the archive by
the time the next groom runs, and what the tool reports is the handful of hours since. **This is not a
degraded sensor and must not be read as one: the data is intact.** The first groom to hit it recovered
the whole previous release's reads from beside the live log and got its real signal — a release-long
cycle in which **eleven** distinct docs were opened through a read tool, on a tree carrying several
times that. Doing that by hand means reaching under the tool's own interface, which this section
otherwise forbids, so it is a **compensation with a named end**: `dir #459` owns the fix and has two
candidate shapes, deliberately not chosen here. Until it lands, check whether a rotation has happened
since the previous release and say which cycle your figures are from.

**An empty aggregate can also be a DESTROYED store, and that one is data loss, not a rotation — the
tool now says so itself (the 0.12.0 groom, 2026-09-23, found it; `dir #630` made it self-reporting).**
The store used to live inside the harness home (and an install that has not been re-run still does:
`dir #637` moves keel's state to `$HOME/.keel` once `install.sh` is re-run), so whatever removes that
home removes every cycle kept in it: a test run without its sandbox deleted the operator's whole
harness home (`dir #627`), and the previous release's reads went with it — the archive the previous
groom's own rotation recorded exists nowhere.
`aggregate` now tells the cases apart on its own: when the entry it recorded for this project is gone,
it prints `read-trace: store entry lost — recorded at <entry>, absent now (destroyed or moved away; not
a rotation): reads before the loss are gone` before its table, so a destroyed store no longer looks like
an ordinary empty aggregate — and then the cycle is recorded as lost, never as a quiet one. Read what
the tool prints; it is no longer guidance to remember by hand.

**Rotation is this phase's own closing step: once the aggregate is read and both figures recorded,
run the tool's `rotate` subcommand and record the archive suffix and the new cycle boundary in this
groom's run record (dir #543, applied 2026-09-20).** The order it obeys is
[`docs/release-management.md`](release-management.md) R9's; what that paragraph lacked was an owner on the
right side of the order — the tool's own header assigned the step to the release manager, the one role
the order forbids — so on one adopter the live cycle spanned four releases and on keel three before any
groom ran it. `dir #459` (a tool that reads a rotated cycle) stays the alternative — one or the other,
never both.

**The wrap-loss figure measures STEP COMPLIANCE, not persistence — check it against persistence
evidence before reading it as a habit (measured 2026-09-15 on an adopter project, and on keel the same
week).** The fuse's `wrapped` outcome hangs on a model-remembered stamp at the very end of the wrap
procedure, after the push-verify — the position a step gets dropped from. On one adopter every flagged
session had demonstrably persisted (dated archive rows, merged PRs) and the fuse read 5 of 5 no-wrap;
keel's own aggregate read 6 of 7 across a cycle of routine wraps that all landed their records. So,
until the stamp is part of the tool rather than the doc, quote the fuse figure together with what the
archive and the PR list say for the same sessions, and let the disagreement — not the fuse alone — be
the finding. This is a compensation, and its remover is `dir #523`; the reused-worktree double-count
that inflates the denominator is named on the same ticket.

**Confirm the previous run's cross-run row EXISTS before reading it.** It is owed at that run's own GO
verdict ([`docs/delta-audit.md`](delta-audit.md) §8), but a groom reads it one cycle later, which makes
G0 the first moment its absence is visible to anyone — and the first groom to check for it found it
simply missing, on a run whose own records asserted the duty in their own words. Check rather than
assume; where it is missing, reconstructing what is still reconstructable is a G0 output, and the rest
is recorded as lost rather than invented. (A missing row has two causes: the append never happened, or the project's record had no
destination to append to; [`delta-audit.md`](delta-audit.md) §8(a) now names a default location and a create-if-absent duty, which
removes the second — `dir #556`.) The same applies to that run's harvest, which G0's harvest
paragraph below already owns — check it there, not twice. **The releases record's row is checked
too (the 0.17.0 groom):** where its run cells are still empty after the close
([`docs/release-management.md`](release-management.md) R7 names the case), re-sum the run by branch as R7
describes, and record the figure as reconstructed by the groom, never as the manager's own.

**Check the previous release's opened row is complete, and in the right row (dir #541).** Find it by its version
token (G7), not by position, and confirm it carries no `_` placeholder (the marker G7's "explicitly empty" run cells are written with): a row that still carries one was either
never completed or completed in a neighbour's slot ([`docs/release-management.md`](release-management.md) R7's
lookup rule). The felt case (hermes 0.5.0): the final numbers sat in the previous release's row while the new
row kept five `_`, and a single-line record hid both until this check. Where the numbers sit in the wrong row, move
them and record the move as a G0 output; where the cells are simply empty, the re-sum above applies instead. The same check applies to the previous audit run's harvest: it
sits under its OWN dated header, found by the run number, not appended to the end of an earlier run's
block; a harvest without its header is a G0 output (add the header, move the lines), not an acceptable shape.

**Say which sessions a transcript-reading sensor can see (the 0.19.0 groom, 2026-11-10).** The read trace, the wrap
fuse, `tools/self/bypass-scan.sh` and `tools/self/session-cost.sh` read this machine's transcripts, and a Claude Code
cloud session ([`docs/cloud.md`](cloud.md)) leaves none here: on 0.19.0 no local transcript was on a cloud worker's
branch (`claude/cloud-dir-*`, `claude/cloud-batch-*`). On a cycle built partly elsewhere, quote each such figure as
local-only and never read an empty corner as a quiet cycle. For the first three sensors this is a limit while no cloud
transcript can reach the machine (TO VERIFY whether one can); for the cost line it is a gap whose remover is `dir #944`.

**Degrade cleanly when the read-trace aggregate does not exist yet**, or on a project that never installed the read trace:
skip its inputs, proceed on the rest, and say so in one line rather than blocking the retro on a mechanism that
may not exist on this adopter at all. **"Shipped" and "installed" are different states: an opt-in
mechanism nobody turned on reports nothing** — and that emptiness is not a dead-doc signal, it is a
missing sensor. The first `/groom` run met exactly that: the fuses had
shipped the day before and no hook was wired on the maintainer's own machine. Check the install state
before reading the aggregate, say which of the two states you are in, and hand the operator the install
step as a G0 output so the NEXT groom has data.

**Name the case where the previous cycle produced NOTHING.** G0's inputs are written assuming the
previous cycle shipped something and left records. The degrade-cleanly clause above covers a missing
*mechanism*, not a missing *cycle*. On one adopter project the previous cycle was ten weeks of
dormancy: no release, no records, and — the part that bites — a backlog still frozen in the posture of
the deadline it was written under. When G0 finds no delivery since the previous groom or release, the
dormancy IS the retro's subject, and the first hygiene pass is to reconcile the backlog's own stated
urgency against the calendar. A backlog written under a deadline does not merely go stale when the
deadline passes unmet — it goes actively misleading, and it misleads hardest at the top of the file,
where the next session reads first. On that project both instances were exactly there: a maximum-
priority flag on a ticket that was verifiably complete, and a "target of opportunity" date ten weeks
gone still framing the priority order.

**The second flavour of that case: the previous cycle produced nothing AND it had a fresh plan (the
same adopter's second groom, 2026-09-18).** The first-flavour paragraph reads "no delivery" as a
backlog left to rot under a dead deadline. A plan ten days old can do the same thing: that run's
previous groom had cut six whole themes, with no size band (the operator declined one) and no order
inside a theme, and in the ten days that followed **not one of the 59 plan rows changed** — the
backlog's diff since the previous groom's commit was pure insertion (three new tickets), while the
operator's sessions in the same window went to five other projects. The check is cheap and should be
the first thing G0 runs on a project whose delivery unit is the session rather than the release:
`git diff <previous-groom-commit>..HEAD -- <backlog>` restricted to the slate rows — insertions only
means nothing started — plus where the sessions actually went (a knowledge-base repo's own commit
log records every project's wraps; a project without that reads its changelog). When that is what G0
finds, **name both candidate causes and say which the material supports, rather than picking the one
the groom can fix**: (1) allocation — the sessions went elsewhere and nothing puts one on the
calendar — is the simpler explanation and, on that run's evidence, the likelier primary cause (both
of its fresh-reviewer rounds said so unprompted); (2) plan shape — a theme entire gives a session
nothing to *start*, and, the sharper half, most rows carried an operator decision somewhere in the
body, so even an allocated session would have found nothing it could finish alone. A groom can act
on (2) only, and re-cutting the same themes is the one response that changes nothing. The remedy
that run took, and the one this doc now recommends for the case, has two parts: a numbered, bounded,
ordered first batch whose first ticket is the next `/go`; and **one list of every operator decision
the batches need, in batch order, asked in the groom itself where it can be** — that run put six on
the list and got two decided in-session, which turned two "blocked on a human" rows into whole
tickets before the plan was even committed. The next groom's first G0 question is "did that batch
start, and how many of the listed decisions were made"; a batch untouched with its decisions still
open was blocked on a human, not on the plan, and the retro's subject moves to session allocation,
which a groom can name but cannot fix. Two consequences for other sections: G5's "take the no-band
answer" rule is per cycle, not permanent — the operator who declined a band at run 1 chose one at
run 2 on exactly this evidence, so the groom re-asks when the evidence says the last answer produced
nothing; and G1's pains are re-verified live at every groom rather than carried, because a pain ten
days old is still a pain only if the check that felt it still fails (that run re-ran the doctor and
the blockers' tags before ranking anything).

**A cut that never started is offered smaller, and a launcher that waits for a date names who offers it again (an
adopter's twenty-eighth groom, 2026-12-22; keel's fifteenth, 2026-12-25).** Both plans said "after the weekly reset",
and neither started: no commit in a month on the adopter, no audit leg in 45 days on keel's 0.19.0. Nobody is present
when such a condition comes true. So the groom offers an unstarted cut at a smaller size (the bounded, ordered first
batch above), beside "as cut" and "leave it", instead of listing it again; and a launcher (G5) whose condition lies in
the future names the date and who offers it again. A rule of the procedure, not a compensation.

**The third flavour — applies only when the previous cycle's delivery was a SPEC, not a release; a
groom after a shipped release skips this paragraph (adopter run 3, 2026-09-19; dir #560, applied
2026-09-20).** A design session that closes the slate's one
design-gated item changes the slate's *shape* without moving a single tag: it absorbs another ticket's
remainder (that ticket still reads as a build item), it ends with a list of follow-ups "to file at close"
(none of which is a ticket yet), and it reserves one or two decisions to the operator that nobody has
asked. The groom that follows is **narrow by construction and says so** — it absorbs the spec's outcome
into the release row (PR cut, model line, the spec's own acceptance numbers as the value claim),
re-examines the absorbed ticket's tag with evidence (closes-with-X or re-tag, never a silent carry), files
or drops-with-reason every item on the spec's follow-up list (G4(d) below), and asks the spec's operator
decisions in the groom itself. It re-orders nothing by taste: G1's answer on such a groom is almost always
"no new pain", and the doc's rule for that case applies unchanged. The G0 question for the groom after
*that* one is "did the batch's first item start" — a spec that sits a second cycle unstarted is the second
flavour again, with the plan-shape cause ruled out. **The same duty applies when a release cycle ALSO
produced specs** (keel's 0.10.2 cycle ran a six-session design fleet beside the release): every spec
folded since the previous groom gets its follow-up list triaged under G4(d), whether or not the cycle
shipped code.

**The guards' bypass registers are swept here too, where the project keeps them on the accumulator
(keel's own: `dir #842`; a project with no guard registers, or no session transcripts, skips this in one line).**
A register entry counts as a sighting only when a real session wrote the shape, and nothing else reads the sessions,
so G0 runs, in order: **(1) the scan** — `tools/self/bypass-scan.sh scan --since <the date the previous G0 scan ran>`
over the harness's transcripts, into a scratch file outside every
repository: it holds commands from real sessions, so it is deleted after the adjudication and nothing from it enters a
tracked file or a ticket. `scan` keeps no cursor: without `--since` it reads the default 90-day window again and the
groom re-adjudicates pairs it already judged (a re-scan is harmless to the accumulator, which ignores a duplicate, but
not to the groom's time), so the groom writes the scan date down with its G0 result for the next one to read. With
no `classes.tsv` in the data dir yet, run `accumulate.sh --dir "$(bypass-scan.sh data-dir)" init` once first
(`bypass-scan.sh classes` prints that line when `classes.tsv` is absent). **(2) The adjudication**, by the session
that ran the scan: a pattern cannot tell a
construction from real work, so a probe, an audit, a fixture, a sandbox setup or a scratch target is dropped, and a real
session that wrote the guarded action against its real target, by the right actor, becomes ONE `accumulate.sh add`
(one per parent session — a subagent's command counts under its parent's session uuid) between `accumulate.sh lock`
and `unlock` on the guards' data dir (`tools/self/bypass-scan.sh data-dir`; `KEEL_GUARDS_ACCUM_DIR` points it
elsewhere, e.g. at a backed-up directory): `danger yes` when the guard's miss sends
data off the machine or destroys it (a near-miss, due at once), `no` for a workflow miss (counted to two). FELT is
`yes` for a real session: the guards' classes count only `felt yes` sightings, so a `no` entry is never `due`. **(3) The
closures:** for every `promoted` class, `accumulate.sh closed <class> --backlog <path> --drafts <dir>` and, when its
ticket is closed, `accumulate.sh fixed <class> <ref> --date <closure date>` — without it a class stays `promoted` and a
recurrence is never due. **(4) `accumulate.sh due --owner guards`:** this groom files each class listed as a ticket
tagged `[model-decay]` (`accumulate.sh promote` records it); the tool never files. A shape row added to the table
is registered once with `tools/self/bypass-scan.sh classes` (it prints the `accumulate.sh new-class` lines and runs
nothing). Run the scan more often than the harness keeps transcripts
(Claude Code's `cleanupPeriodDays`, 30 days by default, checked 2026-10-15), or a sighting is lost before anyone reads it.

**Every amendment that compensates for a defect names the ticket that will remove it.** A retro's
natural output is a rule telling every future cycle to work around something — and a rule is the most
expensive fix there is, because it is paid forever, by everyone, silently. That is sometimes right; it
is never right *unnamed*. The precedent is above, in this section: an instrument's own coverage gaps
were carried as guidance until two tickets shipped, and the paragraph now says which ones closed and
which two are permanent limits. So state the compensation, name the ticket, and say which of the two
it is — a gap with an owner, or a limit that is not going away.

**Output: 2-3 process amendments, applied, not reported.** Each amendment lands directly in the
procedure doc it corrects — `docs/release-audit.md`, `docs/delta-audit.md`, and `docs/drydock.md` each
carry a self-revision clause naming exactly this: a process doc that only one run ever shaped stops
being reusable the moment a second run's lessons don't fit it. A retro that writes its findings only
into a chat message or a ticket body has produced nothing a later cycle can find; the amendment is the
deliverable, not a description of one.

**On an adopter, the procedure doc an amendment corrects has two readings, and a groom that does both
has applied its amendment (dir #555).** The procedure docs live in the engine, a checkout of a foreign
repository with its own PR gate, tests and release cadence, so editing one in place from the adopter's
session is a cross-repository change the groom is not scoped to open. One practice settled across ten
grooms on two adopters, and it is the rule: the PROJECT half of an amendment goes into the adopter's own
convention, the procedure doc that adopter actually reads; the GENERIC half is filed at the engine as a
ticket citing the project incident. A groom that does both has applied its amendment, and records the
split as the practice rather than as a deviation to apologise for. A generic half left only in the
adopter's convention has produced nothing a second adopter can find. Where the engine is the project
itself, the amendment lands directly, as above.

**The just-closed audit run's harvest confirmation happens here too.** This is G4(c) below, restated in
this phase because a doc author compressing G0 from a shorter read of this section alone must not drop
it: confirm that the just-closed delta-audit run's `no-action` leads and findings were harvested onto
the standing list (G4(a)) and that its own staged-tickets file is empty or filed (a `no-action(1b — …)`
finding goes to its guard's known-bypass register instead —
[`verification-economics.md`](verification-economics.md) §4). Older, already-closed
audit-run directories get one catch-up harvest the first time this procedure runs on a project, then
are archive, not backlog — no groom re-opens them a second time. **Check it; do not assume a closed run
did it.** A groom found two of the previous run's `no-action` findings unharvested a full cycle after
that run's verdict — both still reproducible, both explicitly written up in the run's own verdict as
belonging to the standing list. Nothing inside that run could have noticed: its coverage bar was
satisfied throughout, and an unharvested finding leaves no trace anywhere a later session looks.
This check is a compensation, and its remover is `dir #462` — [`docs/delta-audit.md`](delta-audit.md)
§8's own compensation clause carries the mechanism; when it ships, this paragraph's duty shrinks to
reading that tool's output. (`dir #493` found the ticket unnamed here, in the same diff that wrote
the rule; the G3 rules below had the same gap.)

## G1 — pains are the input, and only the operator supplies them

A release row answers a named, currently-felt operator pain. The 2026-09-03 re-cut is the precedent:
four operator-stated pains became four sprints, each row citing the pain in the operator's own words
before naming what the backlog already had toward it. This procedure may propose a cut of the backlog
against a stated pain; it never invents a theme without one, and any genuine product fork stays the
operator's to resolve, never this procedure's to infer. A release row with no operator pain behind it
says so plainly on the row — "carried-over theme, not a sprint" is the wording a plan already uses for
exactly this case, and it stays visible rather than being dressed up as a sprint it is not.

**A carried-over lane with no pain behind it is a separate, priced opt-in, confirmed after the
operator sees its price (the 0.13.0 groom, reading the 0.12.0 row).** The 0.12.0 groom asked about
the lane up front, got "the whole lane", and planned all 42 tickets: every body read, two G6 legs.
The same day the operator cut the slate to its 11 pain tickets. The answer had come before anyone
could see what the lane would cost. So the pain rows are planned and reviewed first. The lane follows
as its own row, priced by G5's per-ticket rule from its ticket count alone. Its body reads and its
own G6 pass happen only after a "yes" given against that price; a ticket offered by name instead gets
G2's premise check before the offer. A rule of the procedure, not a compensation. It holds for any set
the operator opts into wholesale, a parked file included (keel's 0.14.0 groom took "full groom" before
the parked file had a price, then priced it and asked again).

**Every row's pain carries a provenance: `stated`, `accepted-on-proposal` or `carried` (an adopter's sixth
groom, 2026-09-23).** The session before that groom had surfaced five pooled defects and the agent
recommended a patch release for three of them. Asked "should we fix the tails first?", the operator
accepted; the day before, the same case had been put to them and declined. The decision was real and the
operator's, but the wording and the argument were the agent's, which fits neither of the two states above
(an operator-stated pain in the operator's words, and "carried-over theme, not a sprint").
Recording it as operator-stated overstates what the next G0 reads, since a pain that recurs because the
agent keeps proposing it looks felt; refusing it discards a genuine decision. One field settles it:

- `stated`: the operator's words, unprompted. Quote them.
- `accepted-on-proposal`: the agent proposed, the operator accepted. Quote the operator's acceptance and
  the proposal's argument, so a reader can tell whose reasoning the row carries.
- `carried`: no pain behind the row; the "carried-over theme, not a sprint" wording above.

G0 of the next groom reads `candidate` rows as no evidence of felt pain until their verification number
exists, and `accepted-on-proposal` rows as weaker evidence of felt pain. A pain picked from
offered labels is `accepted-on-proposal` too, with the label as the proposal: record it as a picked label
(below) and give it that provenance, except a pick the operator disclaims as unobserved, which is a
`candidate` (below), a fourth state outside the three values. The field applies to every row, including a plan whose only pain is
the META-pain. A rule of the procedure, not a compensation.

**A pain picked from labels the groom offered is recorded as a picked label (the 0.14.0 and 0.15.0
grooms).** At 0.14.0 two of three pains were labels the groom wrote and the operator chose; at 0.15.0
all three were. Offering labels is fair, since an operator recognizes a pain faster than they phrase
one, but it gives the groom the pen this section reserves for the operator. Three constraints follow.
Every offered label names the tickets behind it, so the operator chooses a set they can check, not a
theme. A "no new pain" option sits beside the labels, so declining costs the same click as accepting.
And the plan records each as a picked label, never as the operator's words. A rule of the procedure,
not a compensation.

**A pick the operator says they cannot confirm is a candidate, not a pain (an adopter's tenth groom,
2026-09-17).** The groom offered four output-quality symptoms; the operator picked all four and answered
"I can't confirm or refute these, we can do live testing in design sessions". A menu manufactures
agreement, and a pick the chooser disclaims as unobserved is not evidence of a felt pain, even as an
`accepted-on-proposal` one. Four consequences, applied together:

- The row is labelled `candidate` where its pain provenance goes, with the disclaimer quoted. It is not
  `stated`, `accepted-on-proposal` or `carried`, and no later section reads it as a pain.
- Its first ticket is a live verification on production data, producing **a number per symptom**: how
  often it occurs, over what sample. A symptom with no number is not confirmed.
- The slate behind the row is provisional. The next groom re-cuts it from those numbers: a confirmed
  symptom is recorded as `accepted-on-proposal` with the measured number as its evidence (or `stated` once
  the operator says it in their own words), a refuted one leaves the slate, and a symptom still unmeasured stays a
  candidate. Tickets past the verification are not planned against the candidate until then.
- A ticket's own unpark condition of the shape "the operator has actually seen X" is **not** satisfied by a
  selection from a list the groom offered, however the selection is worded. It is satisfied by the
  operator's own observation, or by the verification's number. The groom checks every parked ticket in the
  slate for such a condition before it un-parks anything on the strength of a pick (there, H.64's
  "unpark when the operator really sees duplicates in the output" would have been unparked by the pick
  alone).

A rule of the procedure, not a compensation.

**The case where the operator's only stated pain is the META-pain.** This procedure assumes stated
pains map onto themes, and covers the odd row that has none with "carried-over theme, not a sprint"
wording. It has nothing for a *whole plan* with no per-row pains — which is what you get when the
operator's single stated pain is about the plan's own legibility, a pain the groom itself is the answer
to. Left unaddressed, every row then gets ordered by the groom's own taste while *looking*
pain-driven, which is the exact dishonesty this section exists to prevent. Where the only stated pain
is the meta-pain, the plan must name an explicit, falsifiable ordering principle drawn from the
project's own recorded doctrine, state that it is ordering by that and not by pains, and mark each row
that has no pain behind it.

**An operator day-0 step the plan has carried undone twice is a question, not a list line (dir #535).**
Only the operator's answer settles it, so it is asked at the groom and not copied forward; G5 carries
the rule and its three answers.

## G2 — read ticket bodies, not headings

The 2026-09-03 groom's headline failure was assignment from headings and R-levels with bodies unread,
caught only by a 17-finding adjudication round (G6). A heading understates or overstates a ticket's
real size and scope often enough that a heading-only read mis-sizes the plan it produces — read the
body of every ticket entering the slate before it is assigned anywhere.

**In a project with a `KEEL-CLOUD` line, the groom also fills the cloud-verdict gaps in its slate.** It writes
the `**Cloud:**` line ([`docs/cloud.md`](cloud.md)) for every slate ticket that lacks one, in the same pass that
reads its body — a slate ticket graded without a verdict is a gap, and `cloud-brief.sh <repo> --sweep` lists
the open R3/R4 tickets that still lack one.

**When the previous groom read every body and the file's diff since then is enumerable, the duty
concentrates rather than lapses — and it says which rule it applied (adopter run 2, 2026-09-18).** A
3 000-line backlog re-read whole ten days after a body-read groom, on a diff that is insertions
only, spends the budget G8 bounds on nothing. The compression this doc accepts is exact: read IN
FULL every ticket the diff touched, every ticket this groom closes, moves, re-scopes or re-sizes,
and every ticket in the re-examine-on-merit set (G4); for the rest, the body read of the previous
groom stands — **but the PREMISE check does not carry**, because the world moves while bodies stay
still. That run found two of those on unchanged bodies: a ticket whose blocking event had happened
and was recorded only in ANOTHER ticket's body (an operator login noted in a launcher ticket's log
closed a "CLI not authenticated" ticket untouched since August), and a chore whose project list had
drifted a third time against a live doctor run. So the compressed pass still owes each unchanged
ticket its live check — the cited file and line, the doctor line, the blocker's tag, the measured
figure — and, where the premise is about an artifact (a build, a certificate, a binary's version
string, a deployed config), the artifact itself, read with a tool, before any record about it. A
ticket's body, the operator's instance or registry file and the previous groom's own body-read can
all carry the same misreading of one string and agree with each other perfectly: in a downstream
project (2026-09-19) a ticket about which signing team a device build used sat open for 54 days, and
its body, the operator's registry file, its own diagnostic and the groom's body-read all agreed,
until reading the last build's code signature and certificate subject showed they had misread one
identifier. Four sources, one artifact, the artifact won. Records tell you where to look; they are
not the check. The plan states the diff's numbers and the rule applied, so a reader can tell a
compression from a skip.
Where the diff is NOT enumerable (a rewrite, a bulk re-tag, a file the groom cannot diff against a
known body-read commit), G2 applies whole, as written above.

G0's list of operator decisions (second flavour) is also where a premise only the operator can confirm
is asked, in the same sitting. A fresh reviewer told to read bodies reads archived bodies too, which is
an argument for keeping archived bodies verbatim rather than summarised.

**The premise check runs before a ticket is offered by name, not after the "yes" (the 0.17.0
re-cut).** A ticket named in a priced option gets the live check above before the offer goes out; a
lane priced by its count alone names none, so G1's lane rule still defers its per-ticket work. That
re-cut offered eight parked tickets by name and checked five of them only after the "yes"; one had
already been fixed by a later ticket, so the operator had priced a set the slate could not hold. A check
run before the offer is G2's check for that ticket unless the tree has moved since. A rule of the
procedure, not a compensation.

## G3 — derive, don't assert

Every list and count in the plan is regenerated from live heading tags at groom time, never
hand-written and never carried forward from a previous cycle's numbers. The 2026-09-03 pass's own
hand-written re-tag list was wrong for 11 of 16 tickets the moment it was checked against the live
file — the exact failure this rule exists to close. This includes any prose reference to a specific
ticket's release tag: cite the ticket by number and let the reader (or the next groom) resolve its
current tag live. Never assert a specific release tag in prose — a later re-tag leaves an asserted one
stale and silently wrong.

The same rule covers a release row's **value claim** (G5), which is prose and so reads as authored
rather than derived (dir #467). When a groom edits a row's ticket or stage list, it re-derives the
claim from the new list in the same edit, and strikes the old claim (~~struck through~~) instead of
replacing it silently, so a later reader sees the correction happened. An understated claim fails silently: a
release can satisfy it while a promised stage was never built.

The rule is general: **every field of a release row that states a fact about the tree or the slate is
derived at groom time from the commit being planned from**, and the pain stays the operator's (G1) —
none is copied forward as a fact wearing the date it was true. The value claim above and the row's
**size measurement** (lines of code and prose, test count) are the two instances already paid for.
A measurement is retaken at that commit at every groom; the old figure is struck and kept with its date,
not replaced silently. A size estimate that a release has invalidated does not look stale, it looks
measured (dir #471: one release grew a row's measured universe by 48% of code and 26% of prose). When a
new prose field that states a fact is found, it falls under this rule and needs no rule of its own.

A heading's release tag is the **last** `→` token on the heading that names a release or the pool —
headings carry prose arrows too ("→ ask", "→ contest with dir #N", "→ a release of its own"), and an
any-match extractor reports phantom releases: the first run's first census showed six release names
that do not exist, caught only by recounting under the last-arrow rule. Exclude closed headings BEFORE
extracting — a closure note can end in an arrow of its own ("→ 10,884 lines"), which is the one shape
where the last arrow is not the tag. And a ticket that still carries the **just-shipped** release's tag
while staying open on an acceptance leg (a run that must happen during the next release before the
ticket can close) is an **acceptance obligation of the new slate**, listed on the plan as such — never
re-tagged, never counted as a build item, never read as a stale heading.

**A third extraction rule, earned the same way — a re-scope status word read as a closure — plus the
two rules above, are shipped, not hand-guidance to re-derive.** Where the project's census mechanism
exists, run it instead of hand-deriving the list and count: keel's instance is
`tools/self/backlog-census.sh` (dir #496), whose own header carries the full rationale for these three
rules, one paragraph apiece, so it is not restated here. **Run it twice — once before the hygiene
sweep and once after the last heading edit (G4) — and reconcile any disagreement before writing a
count**; the second run is nearly free and is the only step that catches a predicate that is wrong, as
opposed to a file that has moved. Where the mechanism or its equivalent has not shipped on a project,
this rule names the gap rather than asserting an unshipped tool's own rules as settled fact — derive these
three by hand, and persist the predicate you used beside the backlog (an unrecorded one leaves a count
unrecoverable), and re-derive on every cycle, not once and carry forward. **A backlog whose
tickets use another uniform heading token (`### B.N`, `### KB.N`) is not that gap:** keel's census takes
it as `--ticket-token 'B\.[0-9]+'` (dir #605) and prints the captured token under `--list`. A pool kept
as a `## Pool` section rather than a `→ pool` tag is still not read; derive it from the section. Its
foreign-citation strip also still knows only `dir #N` citations, so a heading that cites a sibling in the
adopter's own form after its own arrow (`→ pool, supersedes B.3 → 0.9.0`) is counted under the cited arrow —
check such a heading by hand.

**List the live sessions before the first census (an adopter's grooms of 2026-11-19 and 2026-12-05; keel's 0.19.0
groom).** On each, another session wrote tickets or drafts while the groom was reading, and a look at the pull
requests shows nothing of a session that has not opened one. So the groom first lists the sessions working on this
project (where the harness shows no such list, it asks the operator), leaves a working session's ticket alone, and
re-reads an entry right before it edits it. A rule of the procedure, not a compensation.

**A fourth extraction rule has TWO parts, and the tool ships only one of them.** Matching the closure
marker at a fixed position (the heading's own tag, not any `✅`/`❌` absorbed from body text) is
mechanized the same way as the third rule above. Checking whether the project's status vocabulary is
**overloaded** — the same glyph meaning two different things in one column (one adopter's `✅` meant
"Fixed" on six rows and "Low priority" on another) — is NOT: it is a data-authoring ambiguity invisible
from any count, and no scanner can resolve it. A groom still checks this one by hand, on every cycle,
regardless of whether the census tool has shipped.

**A count over a file the groom is itself editing is stale the moment the groom writes about it (dir #823).**
Re-measure every self-referential figure after the groom's last edit, and state the counting rule beside the figure
(markers or raw grep lines, over which file, at which moment). One adopter's groom measured a marker count of 33,
then filed a ticket and run notes that themselves named the marker four times, and the live count read 37 when the
G6 round checked; a module's line count moved the same way. For three grooms running, the review round's top
finding there was the groom's own number. Running the census twice (above) is this same discipline for tag counts;
this extends it to any figure the groom's own text changes.

**A cycle that landed before its groom has no tag to derive from (the 0.19.0 groom, 2026-11-10).** On keel's 0.19.0
range no heading carried `→ 0.19.0`, and the census excludes closed headings (above), so `--list <version>` prints
nothing for a slate that has already closed. Derive the slate from the range instead: the union of the tickets the
range's `changelog.d/` fragments name (by filename prefix) and the headings whose closure note (the date after the
heading's last closure marker) is on or after the previous tag's day, in both the backlog and its parked file. Persist
that predicate as the hand-derivation rule above asks, on the release row, with the three counts (fragment-only,
closure-only, both). Count the decay-exposed share (below) by the `[model-decay]` marker in those headings. Re-tag
nothing: a closed heading carries its tag only as history. This is a compensation; its remover is `dir #943` (a
census mode over a landed range).

## G4 — the hygiene sweep

Everything below executes a mechanism another ticket owns; this procedure is the cadence that calls
each of them, not a reimplementation of any of them. Each mechanism's own shape (its exact fields, its
exact traps) lives in the ticket or tool that owns it — where that mechanism has not shipped yet, this
sweep names the gap and moves on rather than asserting an unshipped ticket's own proposed shape as
settled fact.

- **Pool report and drain trigger.** Where the project's pool-measurement mechanism exists, run it as
  part of this sweep: it reports the background pool's size and health, and names the signal for
  scheduling a drain release rather than letting filing continue unchecked. Keel's instance is `dir
  #360`; where it or its equivalent has not shipped, this sweep says so rather than reporting a number.
  **Record the reading, not just read it.** Where the mechanism keeps a history, invoke it **once**,
  in its recording mode, naming this cycle's release — one call that both reports and records, never a
  read pass followed by a second recording pass over the same file. What a drain trigger needs from
  that history, and how many readings it needs, is the tool's own to define and state (keel's says so
  in its header); what this step owes it is simply that the readings exist. Two consecutive grooms ran
  the tool and neither recorded, so the second one's own report still answered that it had nothing to
  compare — a trend mechanism that shipped, ran twice, and was never given the one thing it needed.
  Reading without recording is the one way to run this step and still get nothing from it.
  **Record any time this cycle — the reading no longer has to be right the first time.** The release
  key is a correctable record, not an idempotent-once one (`dir #461`): a stale reading is fixed with
  `--record --amend` instead of being avoided by ordering the whole sweep around this one step.
  **Growth by origin and coverage are the tool's to report (`dir #655`).** The recording stores the
  pool's id set and the files a reading covered; the next run prints the growth split into new filings
  and tickets returned from a slate, and reads no growth across a change of coverage (a sort moving
  tickets to another file). The plan quotes those figures; it does not split the growth by hand. A row
  recorded before that shipped carries neither, and reads by size alone.
- **Staleness.** Where the project's `⚠ ERODING`-style staleness marker and its cap/staleness check
  exist (they may not — this is a per-project mechanism this procedure only calls), run it as part of
  this sweep.
- **Archive re-sweep.** Where the project's archive-sweep mechanism exists, re-run it when the
  closed-ticket share of the backlog file crosses its threshold again, carrying whatever traps that
  mechanism has already recorded against itself. Keel's instance is `dir #359`, which already records
  two: a cooldown/datability rule, and a wrapped-heading terminal-marker rule the sweep itself once
  violated and had to recover from. This procedure calls the sweep and points at its own record of its
  traps; it does not maintain a second copy of them here.
- **Dedup and absorption, never a silent close.** A ticket found to duplicate another is closed with
  reproduced evidence in the closing note — a re-run test, a live grep, a reproduction — never a bare
  "duplicate" marker with nothing to check it against.
- **Re-examine on merit.** A ticket carried by two or more consecutive mechanical re-tags (its release
  tag moved without anyone reading its body) gets one read-the-body pass rather than a third silent
  carry-forward.
- **Fold the leftover ticket drafts.** An unnumbered draft beside the backlog (keel: `BACKLOG.drafts/`,
  the convention in `FRAMEWORK.md`'s backlog section) is invisible to every census, pool reading and
  slate, and one written from another project's session or by a release worker has no wrap of its own to
  fold it; the 0.17.0 groom found 23, one a spec-ready design. The sweep folds each by the project's own
  fold procedure (keel: `/backlog` step 2b), tagged `→ pool`; it joins a slate only through G1's lane
  rule. A rule of the procedure, not a compensation.
- **Every backlog write in this sweep goes through a checked writer (the 0.18.0 groom).**
  [`docs/release-management.md`](release-management.md) R8's checked-writer rule binds the groom's
  closures, folds, Log lines, filings and deletions too. That groom's first edit, an in-place rewrite
  redirected to a second path, emptied a 990 KB backlog; a copy taken seconds earlier restored it byte for
  byte, so take that copy before the first write. A compensation, since no checked writer has shipped;
  its remover is the parked `dir #193`, backlog writes as a mechanized guarantee.

**Plus the accumulator triage** — the places findings and ideas already pile up and, without a named
owner, never become anything. Inputs (a) and (b), plus the project's learnings file, run under `/triage`
per [`triage.md`](triage.md) — called by reference, never restated here (its verdicts, bound and
horizon live there); (c) is unchanged, and the groom triages (d) itself. What stays here is why each
input is on the list:

- **(a) The standing list.** Sub-bar `no-action` findings that name a real defect
  (`docs/verification-economics.md` §4's filing bar) belong on a durable, re-read list, never only in
  an audit report body — that doc's own worked case is a defect noticed three separate times, each an aside
  in an unrelated ticket's body, and never once scheduled. Keel's instance is a `## Standing list` section in
  `BACKLOG.md` itself, the file this procedure already re-reads every cycle by contract.
  `commands/delta-audit.md`'s A6 already names that section and gives it its create-if-absent duty. A
  different project names its own durable, re-read list here instead — a `KNOWN ISSUES` section, a
  papercuts ticket, whatever it already keeps and actually reads from. Re-read it each cycle: a line
  that recurs across cycles promotes to a ticket; a line a later change moots gets dropped with a
  one-line reason rather than left standing — the verdict for each is `/triage`'s.
- **(b) The ideas file.** A project's own free-form ideas/brainstorm file (where one exists) gets a
  promote-or-drop pass each cycle — its own header may already promise a periodic review that nothing
  currently owns; `/triage` is the "periodically" that gets an owner.
- **(c) Closed audit-run directories.** Confirmed at G0 above, not repeated here as a separate step —
  see G0's own paragraph, which states it in full so a compressed read of this section cannot drop it.
  The header duty sits in the G0 paragraph on the previous release's opened row: the harvest lands under its own dated
  header, never appended to an earlier run's block (dir #541).
- **(d) A spec's own follow-up list** (dir #560, applied 2026-09-20). A design session's spec routinely
  ends with "out of scope / follow-ups to file at close" — a deferred filing that assumes the
  *implementing* session will do bookkeeping at the moment (`/polish` → PR → close) it is least likely
  to, and that R8 centralizes away from workers in a managed release anyway. Any groom that runs between
  a spec and its implementation triages that list: each item becomes a ticket
  (with its re-open trigger on the row), a cross-write into the ticket that already owns it, or a drop
  with a one-line reason — and the spec's list is then annotated "all filed" so the implementer files
  nothing. The first groom to do this found six items on one spec: three tickets, three cross-writes,
  zero drops.

## G5 — every release row, seven fields and two report fields

Name, the pain it answers (G1) with its provenance, a derived ticket list (G3), its size measured
against the project's own per-release band, and named risks are the baseline fields any release row
needs. Two more, sized from
what a project's own cost-measurement work has already put on disk (where that work exists — see
`dir #313` for keel's own instance): a rough **budget estimate** for the release, and its **value
claim** stated plainly enough to be wrong in public. The claim is derived from the row's current
ticket/stage list, and the size measurement is retaken from the planned-from commit; neither is
authored (G3). Design economics — the cost of the cycle's design
sessions against two figures per spec (below) — is a **report field**, not a new
role of its own: record the data every cycle; the judgment about what it means is a later cycle's to
make once more than one data point exists. **The design-session flow produces no cost figure yet**,
so this field records the absence, per cycle (first adopter data point: *cost unmeasured, spec
accepted first-submitted, ~30 min prototype wall time*; keel's 2026-09-18 fleet left six specs with
none) — a compensation whose remover is `dir #561` (dir #560 A3, applied 2026-09-20).

**Design economics carries two figures per spec, because "accepted as first submitted" measures the
spec's review, not the spec (dir #554).** One adopter's grooms wrote "returned for rework 0 of N" eleven
times and "too early to judge" each time. Its audit run's own upstream-gate cell then answered what that
number hides: seven specs of seven were accepted as first submitted, and the run still attributed two
findings to the design level and a third to the spec and implementation boundary, all three shipped as
tickets. Zero returns and design-level defects in one release are compatible. So the field records, per
spec: (1) accepted without return, yes or no; (2) the count of release-candidate-audit findings the
run's cross-run row attributes to that spec's design level, read from the row's
`design-level findings, per spec` field ([`docs/delta-audit.md`](delta-audit.md) §8), mechanically,
never from memory. The spec's `Escapes at implementation` line (the last line `/go` appends to the
spec file, [`commands/go.md`](../commands/go.md)) is the implementation-time count of spec defects and
is read beside the audit's. The judgment about the design-session mechanism is made on the second figure,
and is still a later cycle's once more than one data point exists. This stays ONE report field: it
adds no field to the row.

**Size the budget's input side from the previous comparable release's measured TOTAL, never from a
per-item build price (the 0.12.0 groom, reading the 0.11.0 row).** That release priced thirty one-file
items at a per-item figure: output landed inside the band, input-side ran 1.6–2.1× over it. A per-item
price omits what scales with the release rather than with the item — every session's standing context,
the audit's subagent fan-out, one rebase per PR queued behind a shared changelog anchor. Divide the last
measured release total by the build tickets it actually DELIVERED (not its planned slate) and scale
that; a per-item figure is a floor only. A rule of the procedure, not a compensation — no ticket
removes it.

**An estimate names its weighting, and the actual is read at that weighting (the 0.15.0 groom, reading
the 0.14.0 row).** The 0.14.0 estimate was built on `keel tokens`' default weights
([`docs/token-economy.md`](token-economy.md)); the actual was summed with a lighter cache-write weight —
about 203M against 225M for the same transcripts — and the two cells were then compared. So the
estimate cell names its weights, the completing half
([`docs/release-management.md`](release-management.md) R7) sums the actual at the same weights, and a
row whose actual cannot be re-summed labels each figure with its weighting and does not compare them. A
rule of the procedure, not a compensation.

**The budget field may mix units, and `unmeasured` labels a part, never a whole row (dir #539,
reading one adopter's nine consecutive `unmeasured` cycles).** That adopter's budget field read
`unmeasured` every cycle because token-level session cost was unavailable, while a per-file audit
cost and a reviewer's measured spend already sat on disk. Its first fully measured release came from
a harness usage report instead (`get_usage` there: per-session usage as a percent of the 5-hour
window; keel ships no reader for it, it is the harness's own). So the field states each figure in the
unit it was measured in and names its source, for example
"≈1.2M subagent tokens + 2 waves × +15–30% window". A row never collapses to `unmeasured`
while any part of it was measured; the word marks only a part nothing captured.
Units are not converted into each other or summed (the window-points conversion below is the one
exception, at its named ratio, and a window figure follows the gauge rule there), and
[`docs/release-management.md`](release-management.md) R7 makes the estimate-vs-actual comparison
within one unit. A subagent token count is the harness's
own figure for a unit of work, not the weighted total the audit-pricing rules above sum (a leg's
count is its final context, not its spend), so the two are never mixed in one figure. A measured
figure is never invented: an absent source is `unmeasured`, never a zero or a guess. This governs the
release row's cost fields; an audit run's per-leg cost keeps the rule of its own record. A rule of the
procedure, not a compensation.

**Price the audit from the previous audit session's own weighted total (the 0.16.0 groom, reading the
0.15.0 row).** The 0.15.0 estimate gave the audit about 6M, the raw tokens its Sonnet legs read. At the
estimate's own weights the audit cost 65.4M — most of that release's miss against its 145–180M estimate —
because the orchestrator holds the release in context across many turns, the same mechanism that makes
the manager expensive ([`docs/release-management.md`](release-management.md) R7). So an audit priced as its
own line takes the previous audit session's measured total, orchestrator and legs together, at the
estimate's weights. Subtract that total from the
release total before the per-unit division above, or the audit is counted twice; the next rule splits it
into a fixed part and a part per ticket. A rule of the procedure; `tools/self/session-cost.sh weighted` sums
sessions at those weights ([`docs/session-cost.md`](session-cost.md)).

**Price the audit in two parts, a fixed part per run and a part per ticket (dir #872, reading the 0.15.0–0.17.0
rows).** An audit's whole-read legs (S2…Sn) grow with the range it reads; the rest of the run — the orchestrator,
the mechanical baseline, the diversity leg, each verifier pass, the re-check pair, any tag-time legs — grows more
slowly. So take the previous measured audit apart. Its **per-ticket part** is its whole-read legs' total over the
slate tickets that release closed, a ticket counted once whatever its slices — the slate, not the delivered count
G5's input-side rule divides by, because this line multiplies by a slate; its **fixed part** is the rest of its
total. Both parts are of the audit session's own total, as the rule above prices it: a leg billed outside that
session, such as another vendor's, is in neither. The legs' total is the sum of the whole-read legs' transcripts at
the estimate's weights (keel's own: a manifest with one line per leg's subagent transcript, summed by
`tools/self/session-cost.sh weighted`; the run record names each leg's transcript,
[`docs/delta-audit.md`](delta-audit.md) §5). A harness's per-leg token count is the leg's final context, not its
spend, and cannot stand in for it. The audit line is the previous audit's fixed part plus its per-ticket part times
this slate's tickets. Its band runs from the smallest fixed part plus the smallest per-ticket part times that count
to the largest of each, over the last three measured audits that can be split, or as many as exist; with one, the
line is a point and says so. A slate smaller or larger than every measured one makes the line an extrapolation, and
the cell says that too. A run whose whole-read legs' transcripts are not all found cannot be split: it stays out of
the band, and if it is the previous audit, the line is its total per slate ticket times this slate's tickets,
labelled unsplit, with no band. No measured audit at all → the line is unpriced, and the cell says so. Keel's three
runs (65.4M, 126.7M and 87.9M, each with a second pass): fixed parts 32.3M, 43.5M and 40.3M; per-ticket parts
1.44M, 1.51M and 1.83M (23, 55 and 26 slate tickets). Priced from the run before it alone, this shape missed 0.16.0
by -12% and 0.17.0 by -6%, where the previous total per slate ticket missed them by +23% and -32%. A run that
reaches GO in one pass is expected to come in under its line, since every measured run carried a second pass. A
rule of the procedure, not a compensation.

**A procedure change between the two releases scales that total by its own measured counterfactual (dir #860).**
When a change to the procedure between the previous comparable release and this one moves the cost, the estimate
takes that change's measured counterfactual, stated in absolute tokens at the estimate's weights with the base it was
measured on, and names it and its source in the estimate cell, never a guessed factor. It applies after the audit
subtraction above: the counterfactual says which sessions it moves, and one that leaves the audit untouched comes off
the non-audit total only. A counterfactual measured on a release that ran before another change is re-based on that
change, never stacked on it (two changes that cut the same turns count them once). Keel's first instance is the
context budget ([`docs/release-management.md`](release-management.md) R11, R3, R6): 40.3M less on 0.17.0's weighted
total at 1.0/2.0/0.1 for the three parts together (they overlap, so their separate figures do not add up), re-based
on dir #855's turn cut. That combined figure is about 15% of that release's non-audit total (272.6M) and 11.2% of the
whole (360.5M), the audit untouched. A rule of the procedure, not a compensation.

**The budget field's two counts, operator steps and the audit universe, are derived by fixed formulas,
not judged (dir #553, reading an adopter's 0.7.0 row).** They are inputs to the same budget field, not
new fields: the mixed-unit rule above says how the field states its figures, these formulas say how
its counts are derived, and both counts are derived under G3. That groom estimated 2 operator steps
and 15–20 audit files; the release measured 19 steps by class (8 by the manager's own grouped count) and 28
files, 37 with the fix batch. Both misses had one cause: the groom counted what it could see as a
design step and skipped what the slate mechanically implies.

- **Operator steps** = the sum over classes of chip clicks (workers + fixer), merges (PRs +
  batches), deploy and migrations, one-off commands, prod checks, and the tag. Each term follows from
  the slate's own numbers (N workers, N clicks; N PRs, N merges), so it is counted, never guessed.
  Design-level steps (an account, a login, a decision) go on a separate line above the sum. The row
  compares estimate and actual by class, never by a grouped count. A day-0 step is counted once, in
  its class or on the design line; one carried undone is the three-way question below, and after
  answer (2) it leaves the day-0 count and re-enters as the gated ticket's own steps, after answer
  (3) only the operator command counts.
- **Audit universe** = the code files the spec or the ticket bodies name + one test module per code
  file + the prose files touched + a fix-batch reserve of about 30% of that subtotal. That adopter's
  audit runs №4–№6 show the ratio (run №6: 28 files, 37 with its fix batch, +32%). The universe is
  priced at the per-file cost of the nearest-sized measured run (its audit total over its own universe,
  counted the same way), naming the run and the unit the cost was measured in. That price is a
  cross-check on the line the two-part rule above produces, stated beside it and never a second line;
  when both are in the same unit and weights and disagree, the cell says so, and otherwise the
  per-file price is stated without a comparison.

[`docs/release-management.md`](release-management.md) R1's intake check reads the same two counts. A
rule of the procedure, not a compensation.

**When the operator's binding limit is a subscription window, state the estimate in window points
too, as the gauge's start and end, and name the ratio it was converted at (the 0.16.0 groom, reading
the 0.15.0 row; the form, the 0.17.0 re-cut).** A weighted figure alone does not say
whether a release fits the window it has to run in. 0.15.0 moved the weekly all-models window from 47%
to 77% for 246.5M weighted, about 8.2M a point; its manager's intake calibration had assumed 10M a
point, so it under-read the draw by about a fifth. The ratio is a release-wide average and errs low: the
window also counted the groom and sessions outside the release, and phases differ (0.15.0's audit tail
ran near 10M a point). The estimate cell therefore carries both figures and names the release the ratio
was measured on; [`docs/release-management.md`](release-management.md) R7 records the points the run
moved, so the next groom converts at a fresh ratio (a plan-tier change since
then voids it: G8). Reading the window is a permanent limit, not a gap: it lives in the harness, where
no repository tool can read it. So the offer reads the gauge there once,
never from memory, and each priced option says where the gauge stands now and where the option leaves
it ("10% now, about 63–72% after"), plus the date the window, or the plan that sizes it, ends. The
0.17.0 re-cut priced its options as a bare delta ("53–62 points"); the operator asked what a point is
and read the delta as the gauge's end, which cost a question round.

**A value claim's SUBJECT SET is derived, then diffed against the slate — never asserted (two
consecutive G6 rounds, 2026-09-09 and 2026-09-11, each returned as its top finding a value claim not
bound to its slate).** The first time the claim named a mechanism that did not exist — "the drain
lowers the pool" when re-tagging had already done the lowering; the second time it named a set the
plan had not enumerated — "close the known issues", six items, of which the slate reached three, while
the plan's own G4(a) cell said "nothing promoted" in the same section. Reading the previous round as a
checklist did not prevent the repeat — the reviewer's independent enumeration did. So a claim of the
shape "after this release, X carries none of Y" must be written in three parts: the source that
defines Y (a CHANGELOG known-issues paragraph, a disclosure list — cite it, and extract its items
mechanically, by ticket token — `dir #N`, and the bare `#N` a list continues with — not by memory),
the diff of that set against the slate's live ticket list (G3), and the residue stated on the row by
number with a one-line reason per item. A row with an empty residue says so; a row with a
non-empty one has just stated where it will be wrong in public, which is the field's whole purpose.
This is a rule of the procedure, not a compensation for a defect — no ticket removes it. Before G6, run (keel's instance)
`tools/self/value-claim-lint.sh <version>` (dir #672): advisory, it reads the main checkout's `RELEASES.md` (so it runs
from a worktree) and flags each value-claim cell with
none of this rule's forms (a `Subject set:` clause, a `Residue:` clause, `no claim`, or
`no subject set — <why>`), so the reviewer's budget goes to what a lint cannot see.

**A value claim that sets a SIZE target for a cut is derived as the size, less what moves out, plus
what the cut writes back, never as the subtraction alone (dir #545).** This is the size-shaped
instance of the subject-set rule above, a derived field under G3 like the rest of the row. The felt
case (a downstream project, hermes 0.6.0, 2026-09-18): the claim "the always-loaded file is at most
27 KB" was set from 37,478 − 10,751 = 26,727 bytes, and the shipped file was 30,429 bytes, a cut of
18.8% where the claim promised 28.7%. The miss was exactly what the cut itself had to write back, a
pointer paragraph, an on-ramp and a paragraph the moved section's neighbours needed, and the G6
round that had moved the target from 24 to 27 KB repeated the subtraction instead of listing them.
So the row names the add-backs by name, each with its estimated size, and states the target as the
arithmetic over them, so the residue between the claim and the shipped size is checkable; the
add-backs go in the claim's `Residue:` clause. A rule of the procedure, not a compensation.

**Every release row also reports its decay-exposed share (`dir #842`).** Work that hardens a guard or a
check against an input a model has to produce loses value as models improve, while a felt bug or a
requested capability does not, so such a ticket carries `[model-decay]` in its heading
([`docs/verification-economics.md`](verification-economics.md) §4 defines the test). The row states the
**decay-exposed share** — the marked tickets of its slate over the slate's size — derived, never
hand-counted (keel's own: count the ticket numbers `tools/self/backlog-census.sh --list <tag> --decay` prints against those of
`tools/self/backlog-census.sh --list <tag>` for the slate's size; its "skipped" line, printed when no backlog is
readable, is no count). It is a report field, like design economics: it has no cap and changes no
slate by itself; a ceiling on the share would be a scheduling rule, which this field is not. The
marker's second reader is the rollout audit ([`docs/rollout-audit.md`](rollout-audit.md)). A rule of
the procedure, not a compensation.

**Every plan item outside a release's slate names who launches it and when (dir #820).** Inside a managed
release the manager owns the slate's workers and nothing else ([`docs/release-management.md`](release-management.md)),
and the groom that wrote the plan has ended, so an item the plan calls "parallel, not in the slate: runs now" has
no one to start it. An adopter's spec-ready spike, written that way, never started: no branch and no commit in the
five days after the patch it ran beside tagged, with no plan-shape cause behind it. The row names the launcher in the
item itself: `operator: /go <n> now`, `manager: wave N worker`, or `next groom`. One that waits for a date follows
G0's rule. An item that cannot name one is either moved into the slate as a worker or not called "parallel". G0's "did
the batch's first item start" question then has a named party to ask. A rule of the procedure, not a compensation.

**An operator day-0 step carried undone across two consecutive grooms is re-asked as a three-way
question, never listed a third time (dir #535).** A day-0 step is an operator action the plan puts
before the release's first worker starts. A list copied forward without a question stops being a
to-do and becomes plan decoration, and it mis-sizes every release whose readers assume the step is
done "by start". One adopter's plan (hermes, 2026-09-16) carried a day-0 host setup through three
grooms and one whole release; when the operator was finally asked, the answer was "not done", and
meanwhile the step's weight had doubled (two emulated bots instead of one) with nobody re-sizing it.
The check is one grep over the previous plans' rows for the step's name. A step that the two latest
plans both list and that is still undone is put to the operator, in the same sitting, as one question
with three answers: (1) do it now; (2) drop it from day 0 into a gated ticket; (3) re-assign it as an
agent half plus an operator command. The groom records the operator's answer on the row, in the
budget field's operator-step line, and re-sizes the step from it; a re-listed line is not a record.
A rule of the procedure, not a compensation.

**Two sizing rules the same adopter run forced into the open (2026-09-08).** This section says size is
"measured against the project's own per-release band" — which quietly assumes a band exists and that
the operator wants one. Neither held there, and the honest answers are worth stating rather than
leaving the next groom to improvise them.

- **A project may have no band, and the operator may decline to create one.** Asked to pick one, that
  operator answered "no band — cut by theme", on the reasoning that the project has no releases and no
  CI, so there is no closing event for a fixed-size slate to close *at*. A groom must take that answer:
  the row then states its size as the theme entire and says so, instead of trimming a theme to hit a
  number the project does not use. What must NOT happen is a band invented by the procedure to satisfy
  this field — that is exactly the "invent a theme without a pain" failure G1 forbids, applied to size.
- **Theme size is not schedulable capacity, and a single number hides the difference.** That run's
  largest row carried 13 tickets, **four of which no session can work at all** — an operator-only
  toggle, one needing hardware the machine does not have, and two more whose own bodies reserve the
  decision to the operator. A reader sizing effort off "13" is wrong by the count of items that are
  parked, blocked, or operator-only. **State both numbers when they differ** — the theme's total and how
  many of them a session could actually pick up — and name which items are in the second group and why.
  **That count is itself easy to get wrong from a readiness grade alone:** the first draft of this
  plan said two, counting only the tickets marked R0, and its own G6 round found two more that carry
  an operator decision in the body while grading as ordinary work. Read the bodies for it, the way G2
  already requires for everything else. The same row's real risk turned out to be an *ordering*
  constraint between two of its tickets, not its size at all.

## G6 — a fresh-reviewer adjudication round is mandatory

The cheapest, and on the available evidence the strongest, diversity axis
`docs/verification-economics.md` §5 names — fresh context — applied to the plan itself: hand it to a
reviewer with no shared context, told to read ticket bodies and nothing else, and re-verify every one
of its findings against the live file before accepting it — the bar is the channel that produced a
finding, never the reviewer's own authority. This is not optional polish on top of G0-G5; it is where
the 2026-09-03 groom's real defects were actually caught (17 findings, two trimmed on re-verification,
none of them mechanical — every one came from reading a ticket body or running a command, not from
re-reading the plan itself). A groom that skips this round is a groom that has not yet found its own
mistakes.

**A finding written into a ticket body carries its verification anchor and states only what was verified.** Of
all the groom's writes, an accepted finding turned into a ticket-body edit is the one a later worker reads as a
brief, and the false claim is minted in the compression between "verified X exists" and "X does Y". So each such
finding carries its anchor: `path:line`, or the command and its output. The body states only what that anchor
shows. A behavioural claim about code nobody read is written as `TO VERIFY: <claim>`, never as fact. In the
2026-09-16 groom a ticket body was corrected to say a guard hook exists, after verifying that it does; the
compressed note also described what the hook does, which nobody had read, and it was wrong (the worker who read
the hook found it refuses only one tracked file). This is G3's "derive, don't assert" applied to the groom's own
writes.

**The run record is inside the round, not after it (dir #472).** The G7 row is the one artifact of the procedure that
nothing else reviews, and the next G0 reads it as fact. So the row for this groom
is drafted before the reviewer is handed the material, and it goes into the round with the plan, never after the last
round. The reviewer is told to check the row's arithmetic against the file, like any other count: every number against
the list or range printed beside it, every "the Nth" against the values quoted, and every measurement against a
reading taken after the last write. The one cell that cannot be drafted first, the round's own result, is written
from the reviewer's return and recounted against it. Hermes' 2026-09-10 groom found three of six second-round
findings inside its own record (an "8" beside nine ids, "17 tickets" over an eighteen-id range, a curve of six values
called seven). That costs one reordering, not another round; a rule that says "check your own numbers" does not hold,
and the same record had already carried a rule against stale measurements.

**Optional second axis, same round: a genuinely different model vendor, not just a fresh context
window.** [`docs/vendor-review.md`](vendor-review.md) ships the tool — a leak-gated bundle of the
ticket bodies in scope, read by a swappable cross-vendor client. Run twice on a release plan so far
(2026-09-16, 2026-09-20), it did not behave the same way twice: the two paragraphs on the two-vendor variant
below record both runs.

**The two-vendor variant is an option, not a default (dir #530).** It runs the whole round above on the same-family
reviewer over the live files AND on a second vendor over an inline bundle of the same sources. The operator asks for
it, because a vendor round is vendor-billed and its bundle leaves the machine. The recipe lives in the project's
cross-vendor harness; three rails hold whatever it is: the bundle fits the vendor's inline cap
(`docs/vendor-review.md` states it), paths are anonymized, and the leak gate runs over the bundle before it ships
(`tools/secret-guard/secret-scan.sh -- <bundle>`). **One writer per round directory (dir #520).** The first two-vendor
attempt relaunched into a directory its first run was still using, and the relaunch overwrote the first run's reply
mid-flight; every launch gets its own directory, the same shared-scratch class as two sessions on one clone.

**The measured split is two data points, and they point opposite ways.** On 2026-09-16 the same-family reviewer read
the live tree and returned 19 findings, one a blocker, all of them needing a command (a call chain through a script,
an open ticket hidden in a "closures" count, a sum that did not add up). The second vendor, over a 171 KB bundle,
returned 6, and the second leg alone found two text-level defects (a wording defect in how a ticket number was
written, and a misattributed tool); one of its other findings was a census miscount that the bundle's own table
refuted. On 2026-09-20 the first leg returned 28 findings (2 blockers, 17 should-fix, 9 nits, none refuted, 98 tool
calls, about 26 minutes) and the second 8 (4, 3, 1), of which one was refuted as an artefact of the bundle's
truncation; the second leg's accepted findings were a strict subset of the first's, because that plan's defects were
body-versus-heading paraphrases the tree-reading leg also caught. Its one wrong call came from what the bundle could
not carry: 400-character line caps hid the tails of a standing list's entries (the trim rule in
`docs/vendor-review.md` forbids exactly that cut). Cost per second-leg run: about 110k vendor tokens and under four
minutes (first run). So the second leg's value depends on the defect class: it reads text and cannot run a command, so
it earns its cost on wording and census defects and adds little where the first leg already reads every body (the next
paragraph's fresh-edit class is the other case where it paid). Two runs do not make a pattern and two runs do not make
it a default; the next two-vendor groom decides whether the split holds, and this paragraph is the place to record it.

**Run it AFTER the same-family round's fixes are applied, never beside it (dir #823).** The vendor round earns its cost
on defects in the groom's own fresh edits, the class an earlier reviewer cannot see, having read the file before them.
In one run its four findings included the two that mattered (two swapped SHA glosses, a pull request missing from a
count), and both came from the fixes the same-family round had just triggered. **Verify what a vendor says as you
verify any finding.** Its severities inflate, since it has no tools: two "blocking" grades both fell on verification
(a prose-versus-table mismatch where the table was the intended artifact, a mis-glossed SHA with the correct range one
cell over). Its claims about tools are unverified until run: one rejected finding asserted how a generator behaves
and the tree said otherwise. Where a plan states a decision in prose and again in a table, the brief asks the
reviewer to diff every decision against the table row it cites; in one session the two drifted apart.

## G7 — the releases cross-run record

Audits already have a cross-run record; releases, until this doc, had none — a release manager's own
cost-line requirement said "append it to the run's record" without ever naming one. Keel's instance is
`private/releases/RUNS.md`, the same genre as `private/audit/RUNS.md`: a header stating what is and is
not comparable across runs of different scale, then one row per release carrying slate size, PR count,
session count, a cost line, and the count of findings filed — plus, for a project that is
infrastructure for other projects and only for such a project, the meta share since the previous
groom with its ledger colour (the paragraph below).
Record the cost in the unit it was measured in (G5, R7); `unmeasured` marks only a
part nothing captured, never the row's default while any measured source exists, and
never a fabricated zero. A different project names its own per-project location here — G9 states the
portability rule this follows.

**The meta-share field — for a project that is infrastructure for other projects, and only for it.**
Such a project's own commits can grow to outweigh the commits of the projects it exists to serve, and
no other field of the row shows it. Its row carries one more field: the meta share since the previous
groom — the percentage of all counted commits that landed in the project's own repositories rather
than in the projects it serves — and the ledger colour that share earns against the project's
threshold: green at or under it, red above it. This is the net-negative ledger of
[`PRINCIPLES.md`](../PRINCIPLES.md) with a real denominator. Compute it with
`tools/effort-share.sh --meta <repos> --product <repos> --since <date>`, the previous groom's date or a
ref that every listed repository holds (a ref missing from one repository is refused): the groom
passes both repository lists, and the tool hard-codes none. Its `--help` states the one counting
definition and the honest limit — commits are a proxy for effort, and commit granularity differs
across projects — so read the share as a trend counted the same way each groom. A reading with no
commits at all is `n/a` and takes no colour. A project that is not infrastructure for others leaves
the field out. The threshold is set by the project, never by this doc; the threshold and both
repository lists are stated in the header of the cross-run record. **Two consecutive readings
above the threshold — the previous row's and this groom's own — restrict the release this groom
plans:** it takes only rows that meet one of conditions 1 to 4 of the filing bar
([`docs/verification-economics.md`](verification-economics.md) §4), so no capability row that clears
only condition 5 (requested) enters it.

**A project with no releases at all still owes a cross-run record — of GROOMS (same run, 2026-09-08).**
This section is written in the unit "one row per
release", and G9 makes the record's *location* portable while leaving its *unit* keel-shaped. That
adopter commits directly to master, has no tags, no CI and no release event, so a literal reading
produces no record at all — the procedure's one durable output silently skipped on exactly the kind of
project G9 exists to serve. **The unit is therefore the cycle, not the release: where a project has
releases, one row per release; where it does not, one row per groom.** The fields survive the
substitution unchanged (slate size, sessions, cost line, findings filed, the G6 round's result, and
for an infrastructure project the meta share and ledger colour), and
the one that does not — PR count — is recorded as whatever the project's own delivery unit is, or
omitted with a reason. This matters more than bookkeeping: G0 opens by reading "the previous cycle's
records", so a project that never writes one can never run G0, and every groom there is permanently a
first groom.

**The groom OPENS the row; the release manager completes it at close.** The opening is
drafted before the G6 round (dir #472), so the round reads it (G6 says why). Write it into the record at this step, with this
groom's own measured figures and the plan's estimate, and leave the run's own cells explicitly empty —
the release has not happened yet, and a row that waits for it records the groom's numbers only as
retold inside the NEXT release's row, if at all. [`docs/release-management.md`](release-management.md)'s
R7 is the completing half and says so from its side. The two figures worth reading against each other
later are the estimate opened here and the measured cost line filled in there, so an estimate that was
wrong stays visible instead of being quietly overwritten. **Where there is no release event — the
release-less case the paragraph above describes — there is no second party and no "close": the groom
that opens the row fills it in the same sitting.** The two-stage split exists to stop a groom's own
figures being retold rather than measured; with one writer that risk does not arise, and waiting for a
completing half that will never come is how the record ends up empty again.

## G8 — cadence-bound, never a daemon

One groom before each release, plus on demand — never a background loop, never something that runs
without a session behind it. Every bounded-loop rule the release manager states for itself applies
here unchanged: a numeric bound on any repeated step, a budget precondition before any heavy sweep, and
a hit-the-bound outcome that stops and escalates in one line rather than retrying silently.

**Read the budget first: the limit gauge and the plan tier, before the records and the backlog (keel's fifteenth groom,
2026-12-25).** That groom read the gauge only after the procedure and the records, and found the weekly window at 99%.
The tier had changed too. A tier change since a plan was priced voids its window points: price it again before offering
it. Read the gauge by step 1 of the session-limit flow in [`docs/delegation.md`](delegation.md); take the tier from the
operator or their recorded facts, not from the gauge's plan label, which has been wrong. G5's offer still takes its own
reading. A rule of the procedure, not a compensation.

## G9 — portability

This procedure has to run on any adopter project, not only the one it was extracted from, using only
shipped conventions:

- **Backlog** resolved the way a project's own `/go` resolves it.
- **The slate and the pool** are the `→ <version>` and `→ pool` heading-tag convention a project's own
  `/backlog` already reads — the shipped mechanism, not any one project's enrichment on top of it.
  The tag namespace is a version (`0.N.0`), also on a project that has never tagged and runs no release
  manager: a sprint label (`S1`, `S2`) is not a scoped-down version, it is a second convention that the
  first tag will contradict, so it costs one re-tag cycle and a plan that can never agree with a git tag
  or a binary, where `0.N.0` costs nothing. Two adopters adopted `0.N.0` on exactly such projects and
  neither needed a release manager to do it. When the project ships a binary, the first item of the
  first release is aligning the binary's own version string with the plan, and the groom reads that
  string before cutting: one adopter's app-bundle version said `1.0.0` with no tag ever cut, another's
  Mac bundle said `0.3` (set once, never bumped) and its iOS bundle `1.0` (the IDE default). A plan
  numbered against a binary that disagrees with it is wrong on the first tester-visible screen.
  **Where a backlog mixes heading forms so the tag cannot be applied uniformly** — the adopter
  knowledge-base backlog carries half its tickets as `### KB.N` headings and half as bold bullets
  whose "heading" is a paragraph, and a bulk reformat once mangled that file (its own history says
  so) — the plan table is the assignment source and the census is the substitute for the tag read:
  the open set from the headings by the closure marker at a fixed position, the assignment from the
  table, and the reconciliation both ways (every open ticket in exactly one row; every row entry an
  open ticket). The plan says it is doing this and why,
  and names the ticket that owns where a ticket lives (there, KB.118) — a table is a compensation
  for a tag the file cannot carry yet, not a second convention.
- **A release-plan table or section** (keel keeps its plans in `RELEASES.md`, a sibling of
  `BACKLOG.md`) is that kind of enrichment: useful where it exists, never required infrastructure a
  groom depends on.
- **Every record's location** (the standing list in G4(a), the releases cross-run record in G7) is
  per-project, with a sensible default named — never a keel-only absolute path treated as the only
  valid location.

## Binding test

`tests/test_grooming_doc.sh` pins the family shape: [`commands/groom.md`](../commands/groom.md) names
this doc, this doc names the command back, and this doc carries findable anchors for G0, G3 and G6 —
the three requirements most likely to be silently dropped in a rewrite, since G0 is easy to compress
into a single line, G3 is easy to read as implied rather than stated, and G6 is the one a rewrite under
time pressure is most tempted to skip.

## Self-revision clause

This document is subject to its own G0: where a real groom's practice disagrees with what is written
here, the correction belongs in this doc, applied as part of that groom's own G0 phase — the same
retro discipline this doc asks of `docs/release-audit.md`, `docs/delta-audit.md` and `docs/drydock.md`,
applied to itself. On an adopter the correction lands as G0's adopter-side rule says: the project half
locally, the generic half filed at the engine.

## See also

The sibling docs this procedure's loop runs through — [`docs/release-management.md`](release-management.md)
and [`docs/delta-audit.md`](delta-audit.md) — are introduced at the top of this page and not re-glossed
here. The one dependency worth naming that isn't: [`docs/verification-economics.md`](verification-economics.md)
§4, for the filing bar the standing list (G4(a)) exists to satisfy, and for the per-release debt-budget
doctrine the pool report (G4) makes measurable rather than asserted.
