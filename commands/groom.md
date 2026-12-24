---
description: Assemble the next release from the backlog — retro first, pains from the operator, a fresh-reviewer round before the plan is trusted
argument-hint: [next-version]
---
You are running the grooming procedure for `$ARGUMENTS`, per [`docs/grooming.md`](../docs/grooming.md)
— the procedure. This command is a POINTER and an ordered checklist, never a restatement: G0-G9 stay in
the doc and are adopted by reference. Where this checklist's compression disagrees with the doc's own
text, the doc wins.
(On an install where the adopter already owns the `/groom` name, `install.sh`'s generic collision-alias
mechanism places this command under the prefixed name `keel-groom` instead — same file, same behavior.)

**Step 0 — read the doc, then resolve the target.**
Read [`docs/grooming.md`](../docs/grooming.md) WHOLE before anything else — the same structural-step
rule [`commands/manage-release.md`](manage-release.md) and [`commands/delta-audit.md`](delta-audit.md)
apply to their own docs. Resolve the backlog source the way [`commands/go.md`](go.md) resolves it.
`$ARGUMENTS`, where given, names the version the produced plan targets next; where omitted, groom
whatever the backlog's open, undecided slate needs next. Then, before G0 opens any record, read the
limit gauge and the plan tier ([grooming.md](../docs/grooming.md) G8).

**G0 — retro first.**
Read the previous cycle's records before touching the plan: the releases cross-run record, the audits'
cross-run record rows, the previous release manager's own release-record paragraph, and every ticket
the previous cycle's managers filed, and on an infrastructure project the previous row's meta-share reading
([grooming.md](../docs/grooming.md) G7). Where the project's read-trace aggregate exists (keel: `dir #387`),
it supplies a dead-doc signal and a wrap-loss-scale signal too — consume by pointing at the tool that
produces it, never by citing its internal format; skip both in one line where the mechanism doesn't
exist on this project. Produce 2-3 process amendments and APPLY them directly into the procedure doc each corrects
(`docs/release-audit.md`, `docs/delta-audit.md`, `docs/drydock.md` each carry a self-revision clause
for exactly this) — a retro that only reports findings in chat has produced nothing. Confirm the
just-closed audit run's harvest here too (G4(c)).
Where the project keeps its guards' bypass registers on the accumulator (keel's own: `dir #842`; skip in
one line where there are none): scan the sessions with `tools/self/bypass-scan.sh scan --since <the previous G0 scan's date>`
(no cursor; a one-time `accumulate.sh init` first) into a scratch file outside
every repository, adjudicate each candidate (a real session, the right actor, the real target → one
`accumulate.sh add`, FELT `yes`, between `lock` and `unlock` on `bypass-scan.sh data-dir`; a probe, audit, fixture or sandbox is
dropped), run `accumulate.sh closed`/`fixed` for each `promoted` class whose ticket closed, then
`accumulate.sh due --owner guards` and file each class it lists, tagged `[model-decay]` ([grooming.md](../docs/grooming.md) G0 has the order).

**G1 — pains are the input.**
A release row answers a named, currently-felt operator pain, stated in the operator's own words. Propose
a cut against a stated pain; never invent a theme without one. A row with no pain behind it says so
("carried-over theme, not a sprint"). A pain the operator picked from labels the groom offered is
recorded as a picked label, never as their words (the doc's G1 gives the three constraints).

**G2 — read ticket bodies, not headings.**
Read every slate ticket's body before assigning it anywhere; run each ticket's live premise check
before it is offered by name in a priced option.

**G3 — derive, don't assert.**
Every list and count in the produced plan is regenerated from live heading tags, never hand-written and
never carried forward from an earlier cycle. Cite a ticket's release tag by number only — never assert
a specific tag in prose. Run the census tool where the project's own mechanism exists (keel:
`tools/self/backlog-census.sh`, dir #496), twice — before the hygiene sweep and after the last heading edit
(a cycle that already landed: [grooming.md](../docs/grooming.md) G3).

**G4 — the hygiene sweep.**
Call each mechanism another ticket owns, never reimplement it: pool report + drain trigger, where the
project's own mechanism exists (keel: `dir #360`); staleness marker + cap check, where the project has
one; archive re-sweep when the closed share crosses its threshold, carrying whatever traps that
mechanism has recorded against itself (keel: `dir #359`). Dedup/absorption with reproduced evidence,
never a silent close. Re-examine on merit any ticket carried by ≥2 consecutive mechanical re-tags. Fold
every leftover ticket draft `→ pool` by the project's own fold procedure (keel: `/backlog` step 2b). Every
backlog write here, deletions included, goes through a checked writer
([`docs/release-management.md`](../docs/release-management.md) R8), after a copy taken before the first.
**Plus the accumulator triage:** (a) re-read the project's standing list (keel: `## Standing list` in
`BACKLOG.md`), (b) the project's ideas file, and the project's learnings file — all three run under
`/triage` ([`docs/triage.md`](../docs/triage.md)), called by reference: its verdicts decide each
entry; (c) confirmed at G0, not repeated here; (d) a spec's follow-up list, triaged by the groom itself.

**G5 — every release row, seven fields and two report fields.**
Name, pain (G1), derived ticket list (G3), size against the project's own per-release band, named
risks — plus a budget estimate sized from the project's own cost-measurement data where it exists (the
estimate names its weights, and the release's actual is summed at the same ones; where the binding
limit is a subscription window, also in window points quoted as the gauge's live start and end, with
the date the window, or the plan that sizes it, ends; the audit line the previous audit's fixed part
plus its per-ticket part times the slate's tickets), and
a value claim stated plainly enough to be wrong in public. Design economics (design-session cost
against two figures per spec: returned or not, and the audit's design-level findings) is a report
field, not a role — record it, judge it next cycle. Every row also
reports its decay-exposed share, the slate's tickets marked `[model-decay]` over the slate's size,
derived by counting the ticket numbers each census call prints (keel's own: `backlog-census.sh --list <tag> --decay`
against `backlog-census.sh --list <tag>`; a "skipped" line is no count).
A procedure change since the last release scales its total by that change's
measured counterfactual (G5), named in the estimate cell.

**G6 — fresh-reviewer adjudication is MANDATORY.**
Hand the produced plan to a reviewer with no shared context, told to read ticket bodies. Re-verify every
one of its findings against the live file before accepting it. Do not skip this round.

**G7 — the releases cross-run record.**
Append this cycle's row to the project's releases cross-run record (keel: `private/releases/RUNS.md`,
same genre as `private/audit/RUNS.md` — header on comparability, one row per release: slate size, PRs,
sessions, cost line, findings filed, and on an infrastructure project the meta-share field
([grooming.md](../docs/grooming.md) G7); `unmeasured` for a part nothing captured, in the unit it was measured in, never a fabricated
zero).

**G8 — cadence-bound, never a daemon.**
One groom before each release, plus on demand. Numeric bounds and a budget precondition on any heavy
sweep; hitting a bound stops and escalates in one line, never a silent retry.

**Portability (G9).** Backlog resolved the `/go` way; the slate and pool are the `→ <version>`/`→ pool`
tag convention; a release-plan table or section is optional enrichment, never required; every record's
location is per-project, with a sensible default named.

**What this command is not.** No new procedure — `docs/grooming.md` is the source and stays the single
point of truth; a rewrite here would only drift from it. No subagent orchestration — where this
procedure runs inside a managed release, the release manager's own worker rules apply; this command
does not invent a separate one.
