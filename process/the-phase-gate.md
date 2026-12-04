Status: Current
Ratified by Chris Mann (practice owner). Design originated by the practice owner;
see "Provenance" at the end for how it was refined and reviewed.

# The phase gate: delivering more than the cause

Ops work has a natural flow: **the problem, the cause, the resolution.** Most practices call
the resolution "delivered" and stop there.

A DevOps practice can do better. Once the cause is known and the problem is resolved, the
same knowledge can often be turned into something that stops the *next* person from paying
for it: a workflow that prevents it, an agent that handles it, a page that explains it. This
document is the gate that asks whether that's worth doing, and the phase that does it.

## The two phases

```
INTAKE    new work arrives → INTAKE SEARCH → sort by rung
             greps `Reopen-signature:` (closed INVESTs) and `Test-event:` (open Phase 2)
             signature match? → confirm it (right-sized Phase 1 on the new intake) → Phase 2
             test-event match? → run that Phase 2's used-check on this intake

PHASE 1   problem → cause → resolution → INVEST delivered
          (the investigation ladder, in full)

          EXIT GATE: is there an additional deliverable worth building?
             ├─ no      → Phase 1 CLOSES, reason recorded; signature optional
             ├─ not yet → Phase 1 CLOSES, reason + reopen signature recorded
             │            no parked list, no review cadence
             └─ yes     → PHASE 2 opens

PHASE 2   the deliverable: ranked, owned, and checked for use
          builds hand off to agent-herder
          EXIT (a): the used-check passes
          EXIT (b): the operator closes it as unreachable, with reason + reopen signature
```

**Phase 1 always finishes on its own terms.** The cause gets delivered no matter what the gate
decides. Nobody holds a root cause hostage while debating whether a KB article is needed.

**Phase 2 begins only if there's a deliverable.** It's not a phase every investigation passes
through. Most won't.

## The exit gate

At the close of Phase 1, the INVEST's disposition answers one question: **is there an
additional deliverable worth building, beyond the cause?**

- **Yes:** Phase 2 opens, with the deliverable named and ranked (below).
- **Not yet:** Phase 1 closes. The disposition records **why**, and a **reopen signature**: the
  observable condition that would make the answer yes. For example: *"Reopen if another access
  request for this instance lands on this team."*
- **No:** Phase 1 closes, with the reason. A reopen signature is **optional** for a genuine
  one-off: `Reopen-signature: none, because <reason>` is a valid entry. Don't invent a signature
  to fill the slot; invented signatures are noise the intake search has to wade through.

**The operator decides at the gate** (constitution Law 10). The agent proposes an answer with
its reasoning and a draft signature. The operator rules.

### Why "not yet" closes instead of parking

Many deliverables aren't knowable when an investigation starts, or even when it ends. The
honest answer at close is often "we don't know if this comes back."

The tempting design is to park those items and revisit them. That's polling: someone
re-reviews a growing list on a schedule whether anything has changed or not. After a few months
it's alert fatigue by another name, and the list gets ignored, which is worse than not having
it.

A reopen signature is **event-driven instead.** Nobody reviews closed investigations. When new
work arrives, it gets checked against closed signatures. Most signatures never fire and never
cost anyone any attention. The ones that do fire surface exactly when they matter.

## Reopen signatures: format, location, and the intake search

A signature only works if something actually looks for it. So:

**Format.** One literal, greppable line in the INVEST's disposition section:

```
Reopen-signature: <observable condition, in terms new intake will contain>
```

Write it in the words a future ticket, alert, or friction entry will actually use: a
hostname, a path, an error string, a team name. Not an abstract description of the cause.

**Location.** Wherever the practice keeps its INVEST folders (see `invest-and-provenance.md`,
"Structure on disk"). One directory, so one search covers all of them.

**The intake search is a named ladder step**, not a hope. Before new work is sorted by rung,
search that directory for the new intake's key terms in two kinds of line:

- `Reopen-signature:` lines in **closed** INVESTs. A match may reopen that investigation.
- `Test-event:` lines in **open** Phase 2 dispositions. A match means this intake is the event
  that exercises a pending used-check (see Phase 2 below).

That's the first thing the ladder does (see `the-investigation-ladder.md`).

**If the step isn't run, signatures and test events are decoration.** State it plainly: this
gate is only as event-driven as the intake search is habitual. It's currently a manual search,
which is the weakest tier of the strength ordering, and that's acknowledged in `ADOPTION.md`
Stage 5.

**Make misses countable.** When a repeat is spotted some other way (someone notices, a teammate
mentions it), record it in the *new* intake's Provenance as one literal line:

```
Matcher-miss: <closed INVEST folder>   (a matching signature existed; the search didn't find it)
Gate-miss: <closed INVEST folder>      (no signature existed for a repeat)
```

Counting misses is then a grep across Provenance files. Enough matcher misses is the trigger to
build an automatic matcher. Gate misses are feedback on how signatures are being written.

### A match is a hypothesis, not a reopen

"This new intake is the same condition as a closed investigation" is a claim, and acting on it
without testing it is exactly the failure `LESSONS.md` #2 records. So a match **does not skip
straight to Phase 2.** It opens a right-sized Phase 1 on the *new* intake.

**Right-sized means:** for a routine match, confirm it against the old cause with a citation
(same instance, same symptom, same cause). That's the ladder's single-fact rule: one responder
and a citation. **Law 6 in full** (a fresh-context adversary attacking the match) applies when
the match is disputed, or when what Phase 2 would build on it carries a blast radius. Only
after confirmation does Phase 2 open on the old investigation. A match that doesn't hold up is
its own finding, and the new intake proceeds as fresh work.

## Phase 2: choosing the deliverable

### Rank by strength, choose by proportion

Use the same ordering the constitution guide applies to laws: *a structural impossibility beats
a review rule; a review rule beats a procedure; a procedure beats vigilance.*

| Rank | Deliverable | What it does |
|---|---|---|
| 1. **Prevent** | A workflow rule, guard, or form change | The problem can't happen, or can't reach the wrong people |
| 2. **Automate** | A tool, script, or agent capability | The scut work happens without a human doing it |
| 3. **Document** | A published Reference or KB page | The next human (and their agent) can do it right, fast |

Choose the **highest proportionate rank**: the strongest deliverable whose cost fits how often
and how badly the problem bites. The answer is usually a **stack**. A Reference page often *is*
what an agent-level automation reads, so ranks 2 and 3 reinforce each other. Where rank 1 needs
someone else's system or approval, name that and pursue it, and ship ranks 2 and 3 in the
meantime.

### Every deliverable names four things

- **Consumer:** who hits this next. A person, a team, or an agent working for either.
- **Owner:** who keeps it current once it exists.
- **Used-check:** the observable sign that it worked. For example: *"the next request for this
  instance routes to the right team without this team touching it."*
- **Test event:** the event that will exercise the used-check (usually "the next matching
  intake"), recorded as one literal line in the Phase 2 disposition, in the words that intake
  will contain:
  `Test-event: next access request for reports01.example`
  The intake search greps these lines, which is what makes checking the used-check
  event-driven instead of a thing someone has to remember to go look at. When a test event
  matches, run the used-check on that intake and record the result (Law 9).

**Delivered means used, not merely existing.** A KB page nobody opens and a workflow rule
nobody approves have delivered nothing.

### Phase 2 has two exits

- **(a) The used-check passes**, stated with what was checked and what was seen (Law 9).
- **(b) The operator closes it as unreachable.** For example: the rank-1 rule was declined by
  the system's owner, or the deliverable's owner left and nobody took it over. The operator
  records the reason and a reopen signature, the same shape as the exit gate. Partial
  deliverables that did ship (a published page, say) stay published and stay owned.

Without exit (b), Phase 2 would become the parked backlog this design exists to avoid.

**On either exit, rewrite the test-event line** so the intake search stops matching it:
`Test-event (closed a, <date>): next access request for reports01.example`. A plain grep for
`Test-event:` then finds only open Phase 2s. A closed Phase 2 that exited by (b) carries its
new reopen signature instead.

### Rules for a published Reference

A Reference has a different reader from both INVEST and the Provenance: **whoever does this task
next, and their agent.** It's also a **claim reaching requesters**, and a second copy of the
investigation's findings outside the investigation folder. So it has its own rules:

- **Sanitized.** No customer PII (Law 1, absolute). No findings about named individuals. No
  pointers into private working repos. Discoverable infrastructure (hostnames, group names,
  owning teams) is fine to publish.
- **Cited and dated per entry.** "Verified <date> by checking the access settings directly," not just a
  fact (Law 3). Staleness has to be visible to the reader.
- **Structured for machines as well as people.** Fixed sections, headings keyed on the literal
  values a request will contain (a hostname, a path), and small fixed tables. Prose search is
  fuzzy; literal keys make an agent's lookup reliable.
- **Drafted inside the investigation's folder, published to a team-visible home.** The draft
  keeps its link back to the INVEST and Provenance, and records where it was published
  (`Published-at: <location>`). The published page doesn't link to anything private.
- **Binding independent review before publishing** (Law 5): a fresh-context pass with binding
  REJECT authority, evaluated honestly (Law 7), attacking for leaks, staleness, and claims the
  investigation doesn't actually support. Same loop as any other reviewed claim.
- **Covered by the withdrawal sweep** (Law 8). If a finding the Reference relies on is withdrawn
  or corrected, the sweep includes every Reference drafted from that investigation (found via
  `Published-at:`), and the published copy is corrected, not just the draft.

### Builds hand off to agent-herder

A rank 2 deliverable that needs software built is no longer investigation work. It's a
**build**, and it goes through `agent-herder`'s ladder (constitution, design, spec, plan,
implementation, review), not this one. **This gate is the defined point where work crosses from
one doctrine to the other.** This is written ahead of the first real rank-2 handoff from this
gate; treat it as a pointer, and refine it when that handoff actually happens.

## How this relates to the constitution

- **Law 1** binds every published Reference, absolutely.
- **Law 2(b), read-only investigation, is unchanged.** Phase 2 deliverables are *changes*, not
  investigation. A workflow rule, a published page, or a new tool goes through the normal
  approval path for a change of that kind. Phase 2 is never a back door for acting on a live
  system under the banner of "investigating." Confirming a signature match is investigation,
  so it's read-only like any other.
- **Law 3** binds each Reference entry's citation and method.
- **Law 5** binds the Reference's review before publishing, with binding REJECT.
- **Law 6** binds a signature match in full when the match is disputed or carries a blast
  radius (fresh-context attack). A routine match is right-sized to a cited confirmation under
  the ladder's single-fact rule. Either way, nothing builds on a match until it's confirmed.
- **Law 7** binds every review pass here: an APPROVE and a REJECT are equally valid.
- **Law 8** extends the withdrawal sweep to published References.
- **Law 9** binds the used-check.
- **Law 10:** the operator rules at the gate, on whether a used-check passed, and on closing
  Phase 2 as unreachable.

## Right-sizing

- **The gate is a required question, not a required artifact.** "No additional deliverable" with
  a reason passes. Forcing a deliverable out of every investigation produces ceremony.
- **A single-fact check skips the gate entirely**, the same way it skips the full ladder.
- **Count what the gate does** (see `ADOPTION.md`, the counter-organ): signatures that fired,
  matcher misses, gate misses, and Phase 2 exits by (a) versus (b). If signatures never fire and
  deliverables never pass their used-checks, the gate is decoration and should be revisited.

## The worked example (Phase 2 still open)

Report-access routing on a shared reporting server. A discovery investigation closed with the full
finding, but with no deliverable and no signature recorded. About a week later two misrouted access
tickets for the same instance arrived on the same day, and the operator spotted the repeat.
This predates the rule, so there was no signature to match. The repeat was confirmed the way a
routine match now would be: same instance (both requests point at the same server
folder), same routing cause (that folder belongs to the owning team found the first time), cited to
the closed INVEST. Then Phase 2 opened with two deliverables:

- a **routing Reference page** (rank 3), structured so an agent can use it for lookup (serving
  rank 2), drafted in the investigation folder and pending review and the owning team's
  sign-off;
- a **proposed intake-form workflow rule** (rank 1), pending the form owner's approval.

**Used-checks: pending.** The test event for both is the next access request for that instance,
recorded as `Test-event: next access request for reports01.example`.

---

## Provenance

**Origin.** The practice owner's framing, after two same-day report-access tickets
repeated work a closed investigation had already done: ops work runs problem, cause,
resolution, and ops calls resolution "delivered." A DevOps practice asks what else it can
deliver. Refined in conversation the same day, each step by the owner:

1. A single required question ("what's the best deliverable?"), with a strength ranking and
   "none" as a legitimate answer.
2. A three-way fork: yes, no, and unknown (parked).
3. **A phase gate**, which replaced the fork. The owner caught that a parked "unknown" branch is
   polling in disguise ("alert fatigue by another name"), and collapsed it: the cause ends
   Phase 1, and Phase 2 opens only if there's a deliverable. The agent's contribution was the
   event-driven reopen signature that replaced the parked list.

**Independent review (SAAR),** one fresh-context reviewer, briefed as a skeptical SRE and
process designer, with a binding verdict and REJECT stated as equally valid:

- **Round 1: REJECT, 4 Majors / 4 Minors.** Nothing actually searched for reopen signatures, so
  "event-driven" was really vigilance. A signature match skipped straight to Phase 2 without
  being confirmed (Law 6). Phase 2 had no exit except success, which would have made it a
  backlog. Published References had no binding review (Law 5) and weren't covered by the
  withdrawal sweep (Law 8). Minors: a stale line, the example described inconsistently, a
  draft presented as current, and a signature required even for a genuine "no."
- **Round 2 (delta): REJECT, 1 Major / 3 Minors.** Seven of eight fixes held. The Major was
  introduced by a fix: the new "test event" was described as event-driven, but nothing
  searched for it. That's the same defect class as round 1's first Major, one layer down.
  Minors: a Law 6 overclaim, no place to log misses, and the worked example skipping its own
  confirmation step.
- **Round 3 (delta): APPROVE, 0 Majors / 1 Minor.** The remaining Minor (closed Phase 2s still
  matching the intake search) was fixed after the verdict by rewriting the exit's test-event
  line, a wording change the reviewer itself proposed.

The reviewer also confirmed the change doesn't quietly amend the ratified constitution: the
right-sizing of routine matches rests on the ladder's single-fact rule, which predates the
constitution's ratification.
