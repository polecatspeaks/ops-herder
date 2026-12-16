# Lessons, each with the scar that earned it

Status: Current

Every rule here was paid for, in one working DevOps troubleshooting practice, not ported
from someone else's postmortem. A rule without its scar is a Chesterton's fence awaiting
pruning - if you cannot imagine a scar happening to you, that rule is a pruning candidate
rather than a commandment.

---

## 1. Self-review under a review label is not adversarial review

A session that writes a document and then reviews its own document, however honestly it
labels the pass as "review," produces confirmation of what it already believed - not because
it is dishonest, but because it cannot see the premise it built the document on.

*Scar: a housekeeping audit of a monitoring tool's alert rules. Design, spec, and plan documents were
each self-reviewed by the authoring session, on the reasoning that the project was too small to need more. A
genuinely independent, fresh-context dispatch against the same three documents - no shared
context with the author - returned REJECT on all three: 3, 4, and 3 Majors respectively that
self-review had missed. One finding was a cited "exact duplicate" pair of alert rules that, on
live re-verification, turned out to be two differently-named rules - a factually wrong
finding the self-review had accepted at face value. A defect class (findings recorded with no
disposition-table row) recurred in a section a fix round never re-swept.*

**Corollary: the delta re-review needs the same scrutiny as the original.** The fix for one
Major (removing a false duplicate-rule claim) accidentally reintroduced the exact defect
class of another Major (an orphaned finding with no disposition row) by deleting the row
entirely instead of correcting it. A fix creates its own new surface; a delta pass that skips
adversarial scrutiny on the fix itself will miss that.

## 2. Attack the hypothesis before elaborating it

Once a hypothesis forms, the next move tests the hypothesis, not its consequences. A fork
inherits the premise along with the context and is structurally unable to reject the
assumption that framed its own task.

*Scar: a production TLS-reset investigation, two weeks later. The hypothesis "an estate-wide
synchronized onset on one specific day" formed early. Two forks were dispatched to hunt what changed
that day (deploy history, mesh/egress configuration) - both did careful, competent work, and
both presupposed the onset was real. Zero effort went to testing whether the onset was real.
When a fresh adversarial dispatch finally ran, it broke the premise on its first query: log
retention reached weeks further back than the window used, and the "estate-wide" step
was two apps carrying most of the volume while the rest of the estate showed no step at
all. Roughly two of three agent-hours had gone into elaborating something false.*

## 3. Claims carry their instrument, or they are not claims

A number without its window, retention, aggregation, and dedup rule is not yet a claim - it is
the shape of whatever query produced it.

*Scar: the same TLS-reset investigation produced five separate wrong conclusions from
reporting measurement artifacts as system properties in a single pass: a low daily "baseline"
that was an artifact of where the query window started (the true peak, once retention was
checked, was many times higher on an earlier date); a handful of app families that became dozens once the
query stopped scoping to one team's slice of the logs; an app's apparent error onset that was
plausibly a logging-visibility artifact of its own deploy rather than a new failure; raw
counts that needed halving because the pipeline double-logs each failure; and a scope claim
that had to be widened twice before it stopped changing.*

## 4. Sweep on withdrawal - withdrawing a theory in one place does not strike it everywhere

A theory rarely lives in only one place. It gets restated as a "leading hypothesis," folded
into a "next step," said out loud in chat after the point it should have died.

*Scar: the same investigation's "shared egress / proxy" hypothesis was tested and
explicitly marked WITHDRAWN, with its reason, in one block of the working document. A
"Leading hypothesis" section 120 lines later, in the same document, kept presenting that
identical, already-withdrawn theory as the live lead - never touched when the withdrawal
happened, and repeated out loud in chat afterward. Caught only when a full re-audit was
applied retroactively - which should not have been necessary to catch a direct
self-contradiction sitting in one file.*

## 5. Verify at the primary source, not a convenience field that looks like the answer

A field that is cheap to read is not the same as the field that is actually authoritative.

*Scar: an early pass in the same investigation read a Kubernetes pod's
`kubectl.kubernetes.io/restartedAt` annotation as the pod's start time and concluded "no
application change explains it, pods last restarted weeks ago." That was wrong: the
annotation is a stale pod-template value carried forward from an unrelated prior rollout.
`creationTimestamp` and the Deployment's `Progressing.lastUpdateTime` showed the actual pods
were created far more recently, and the deploy tool's release record showed a deploy
a few hours before that app's own local error onset. The wrong conclusion stood
until someone checked the primary source instead of the convenience field.*

## 6. Widen scope before concluding

The person who reported a problem noticed it from inside their own scope; a report that only
widens as far as the original complaint will understate breadth every time.

*Scar: the TLS-reset investigation started as "SSL errors in one app's logs, in one team's
slice of the logs" and was reported at first as affecting a handful of app families. Widening the query to
every team's logs in the same cluster found dozens of affected families and a materially earlier true
onset. The first, narrower report was not dishonest - it was simply never widened before being
treated as a conclusion.*

## 7. Cite your sources, confirmed and disproven alike

A theory offered without evidence is a guess dressed as a finding - true of a confirmed
theory and, less obviously, just as true of one that was checked and ruled out.

*Applied directly in the TLS-reset investigation's write-up: "not a certificate problem" was
backed by "zero certificate-validation errors in 30 days, every hit the same TLS-reset chain
with no expiry, name-mismatch, or chain error" - the same citation discipline the confirmed
findings (a named stack trace, a named request path, a per-day failure count) already carried.
A "ruled out" section without that same rigor would have been the easiest place to cut the
corner, precisely because a negative result feels like it needs less proof than a positive
one.*

## 8. INVEST and its provenance are different documents with different jobs

A polished conclusion and a full working record cannot be the same document without one of them
losing its job. The polished one needs to be short enough that a handoff reads it; the working
record needs to keep every number, every dead end, and every correction, precisely because it
will get checked later against a claim someone doubts.

*Scar: the next day, a second look at an already-closed, already-handed-off TLS-reset report -
attacking its own settled premise, not investigating a new incident. That second look caught a
wrong intermediate result (a data-analysis indexing bug that had produced a false "0 failures"
conclusion) only because a teammate looked at the raw numbers still sitting in the working
record and asked "are you confident?" If the only surviving artifact had been the polished
conclusion, with that number already smoothed into prose, there would have been nothing left to
check the claim against. See `process/invest-and-provenance.md`.*

**Corollary, same investigation, caught in real time:** the polished artifact was first named
"RCA" out of habit - a label borrowed from a different practice, with that
practice's connotations, no business being forced on whoever adopts this doctrine next. Renamed
to **INVEST**, a practice-agnostic name built for this doctrine specifically, after the
practice owner caught the habit mid-draft. Worth recording as its own lesson: **a borrowed name
is itself a Chesterton's fence** - it will not visibly break anything, right up until someone
else tries to adopt the doctrine and inherits vocabulary that was never theirs to inherit.

## 9. A rung-sorted queue beats a first-in-first-out queue for triage

Incoming work sorted by a small number of standing priority rungs, with the highest live rung
worked next, surfaces what actually matters faster than working items in arrival order -
because arrival order has no relationship to blast radius, deadline, or who is blocked on the
answer.

*Applied as a standing convention rather than a single scar: a real-time working queue,
maintained under the same rung ordering every day, with completed items checked off and moved
into a "recently done" section in the same edit that closes them - never left sitting inside a
live rung looking unfinished.*

## 10. Delivering the cause ends Phase 1. It shouldn't end the work.

Ops practice calls a resolved problem "delivered." A DevOps practice can do more: once the cause
is known, the same knowledge can often prevent the problem, automate the toil around it, or
document it so the next person doesn't pay for it again. But forcing a deliverable out of every
investigation produces ceremony, and parking "maybe later" items for periodic review produces
alert fatigue. The answer is a **phase gate**: the cause is always delivered; Phase 2 opens only
if there's a real deliverable; "not yet" closes with a reopen signature that the intake step
searches for, event-driven rather than polled. See `process/the-phase-gate.md`.

*Scar: report-access routing on a shared reporting server. A discovery investigation closed
with a full finding: which instance and folder belongs to which owning team and access group.
It stopped there, with no further deliverable, and with nothing recorded about what would make
one worthwhile. About a week later two misrouted access tickets for the same instance arrived on the same
day. Each needed the same four manual steps (read the request, map the server to its owner, work
out the likely group, draft the reroute) that the closed investigation already knew the answers
to. The operator, not any recorded trigger, spotted the repeat, and it was confirmed before
anything was built on it: both requests pointed at the same instance and folder the closed
INVEST had already assigned to its owning team. Phase 2 opened that day with
two deliverables: a routing Reference page structured for agent lookup (rank 3, which also
serves rank 2) and a proposed intake-form workflow rule (rank 1). Both are drafted, not yet
delivered: used-checks pending, test event the next access request for that instance. A reopen
signature recorded at that first close would have given the first ticket something to match against, *if*
the intake search had been run. That condition is why the search is a named ladder step and
not an assumption.*

**Corollary, same day, from the operator's own refinement of this lesson:** the first design
was a three-way fork (yes, no, unknown), with "unknown" parked for revisiting. The operator
caught that the parked branch was polling in disguise ("alert fatigue by another name") and
collapsed it into the phase gate. Worth recording as its own lesson: **a "we'll revisit it"
list is a review cadence nobody signed up for.** Make the revisit event-driven or don't make it.

## 11. The second look goes to a different model, and the cheap one is often enough

A fresh-context reviewer has none of the author's history. If it is the same model, it still
has the author's habits of reading. For a claim about WHY something happened, nothing
executable settles the question, so the reviewer's independence is all there is.

- **Send the second look on a cause, a scope or a severity to a different model** than the
  one that wrote the claim.
- **Pick the cheapest model that does the job well.** Reading twelve files and reporting what
  each one does is not a job for the strongest tier.
- **Hand the claim over as a claim to attack,** and say that "the claim is wrong" is a
  success outcome (lesson 1 still applies: a check by the author is not a review).
- **Record both models and the catch.** One catch is evidence, not proof, that the pairing
  was the reason. The record is how you find out.

*Scar: a platform upgrade changed when background services start. The session running the
investigation read two files and told the owner, and wrote on the ticket, that on the old
version one service always started before another, and that the upgrade had opened a gap
between them. Before anything was built on that, a cheaper, different model was sent to read
every such service with the claim stated as a claim. It found the first statement of the
"earlier" service was a yield: on the old version the order had been the reverse of what the
author said, and no gap had existed. The size of the risk came out smaller, the planned fix
changed, and the author's sentence had to be corrected in four places. Whether a same-model
reviewer would have caught it is unknown. What is known: the author had read that file and
missed the line.*

**The tell:** the reviewer's report agrees with the author in the author's own words.

## 12. A second look that is not recorded when it lands cannot be counted later

Write down every second look where the investigation is tracked, in a fixed shape, when
the verdict arrives. The reviewer writes it; the investigator posts it unchanged.

*Scar: asked how often its binding second looks had been right, a shop could not say. The
verdicts were spread over documents, commit messages, tickets and chat. Rebuilt by hand,
the record showed proof for about 72% of rejections where the review text had been kept,
and about 5% where it had not. No rejection was recorded as wrong, because there had never
been a place to record one. This is lesson 3 turned on ourselves: the claim "our reviews
are right" had no instrument.*

A cited cause needs its evidence in the same breath (lesson 7). So does a verdict about
that cause: what the reviewer ran or opened, what it showed, and who made the proof.
