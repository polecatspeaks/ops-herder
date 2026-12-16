# Ops Herder

Status: Current

**A starter kit of rules for using AI agents to troubleshoot live systems and incidents.**

MIT license. Nothing to install. It is a folder of documents and one agent definition.

Looking for the build side? See the sister kit,
[agent-herder](https://github.com/polecatspeaks/agent-herder).

## In plain words

When something breaks, an AI agent can dig through logs and dashboards much faster than a
person can. That is the good part. The bad part is that an agent will grab the first idea
that fits, build a big story on top of it, and hand you that story with total confidence.

Ops Herder is how one DevOps practice keeps its agents honest while they hunt for a cause.
The ideas are simple:

- **Test the idea before you build on it.** As soon as there is a guess about the cause, a
  fresh agent attacks the guess. Only after it survives does anyone dig deeper.
- **Every number says how it was measured.** What time window? How far back does the data
  go? Was anything counted twice? A number without those answers is not a finding yet.
- **Show your proof, even for what you ruled out.** "It is not the certificate" needs
  proof just like "it is the network" does.
- **When an idea dies, kill it everywhere.** Search every document for it. Old ideas hide
  in "next steps" and summaries.
- **Looking is read-only.** An agent that is investigating never restarts, changes, or
  writes to a live system.
- **Finding the cause is not the end.** Ask one more question: can we stop this from
  costing the next person the same time?

You do not need all of it. Start small. Add a piece only when you hit the problem it
solves.

## Pick your path

| You are | Start with |
|---|---|
| New to working with agents | [New to agents? Start here](#new-to-agents-start-here) |
| Already running agents in ops or SRE work | [For people who already run agents](#for-people-who-already-run-agents) |

## New to agents? Start here

A few words you will see a lot:

| Word | What it means |
|---|---|
| **Agent** | An AI that can read files, run commands, and query systems on its own. |
| **Dispatch** | Sending a second agent off to do one job. |
| **Fork** | A second agent that starts with a copy of everything the first one knows. |
| **Fresh context** | A second agent that starts knowing nothing. This is the kind that can truly disagree. |
| **Hypothesis / premise** | The current best guess about the cause. |
| **Premise attack** | A fresh agent's attempt to prove the guess wrong. |
| **Instrument** | How a number was measured: the query, the time window, the data kept. |
| **REJECT / APPROVE** | The checker's answer. Both are good results. |
| **INVEST** | The short final report on an investigation. |
| **Provenance** | The long working record behind that report, with every dead end kept. |
| **Operator / owner** | The human in charge. The kit uses both words for the same person. The operator has the last word. |
| **Conductor** | The main session that hands out the jobs. That may be you, or your main agent. |
| **Ladder / rung** | The ladder is the list of steps an investigation climbs. A rung is one step. A work queue also has rungs: its priority levels. |
| **Blast radius** | How much breaks, or how many people are misled, if a claim is wrong. |
| **SAAR** | Sub Agent Adversarial Review. A check by a fresh agent that has the power to say REJECT. |
| **Major** | A finding serious enough to force a REJECT. |
| **Phase 1 / Phase 2** | Phase 1 finds the cause. Phase 2 builds something so the next person does not pay for the same problem. |

Three steps to begin:

1. **Read [`ADOPTION.md`](ADOPTION.md), Stage 0.** It tells you what to take on day one.
   It also tells you what to leave alone for now.
2. **Read [`LESSONS.md`](LESSONS.md).** It has twelve short lessons. Most have the story of
   the mistake that taught them.
3. **Copy the rules you want** from [`process/ops-doctrine.md`](process/ops-doctrine.md)
   into your agent's instruction file. In Claude Code that file is `CLAUDE.md`. Many other
   tools use `AGENTS.md`.

**Does it work with my tool?** Yes, if your agent tool reads written instructions. Nothing
here runs code. The one agent definition, [`agents/responder.md`](agents/responder.md), is
in Claude Code's format and is easy to adapt.

## For people who already run agents

**The prior art a troubleshooting / incident-response practice needs on day one, so it does
not pay the founding tax twice.**

Sibling to [`agent-herder`](https://github.com/polecatspeaks/agent-herder), same author,
same MIT license, deliberately a **separate repo, not a shared module**. Clone it, submodule
it, or drop it in wholesale.

### Why this is not just agent-herder with different words

`agent-herder` is a **build** doctrine: design → spec → plan → implement → review → CI. Its
unit of work is a diff, its failure classes are things like "the reviewer found the law, not
the author" and "obligations dropped between rungs."

This is an **investigation** doctrine: intake → hypothesis → attack the hypothesis → gather
evidence → cite it → report a verdict → disposition → a phase gate that asks whether the
cause is all there is to deliver. Its unit of work is a *claim about a system that already
exists and that you did not build*, its failure classes are things like "the premise was
never tested, only elaborated" and "a withdrawn theory kept living somewhere else in the
same document."

Those are different skills. A build reviewer asks "does this diff do what the spec says." An
investigation reviewer asks "is the thing you believe actually true, and would you have caught
it if it weren't." Trying to run both out of one doctrine either buries the investigation
rules under build-specific ceremony (TDD, PR ladders, a `car` agent that commits to a branch)
that an incident response has no use for, or waters down the build rules to fit both. Separate
repos keep each doctrine legible to the role that actually uses it.

### The ladder

```
intake → intake search → sort by rung → hypothesis forms
       → PREMISE ATTACK (fresh adversary, before any elaboration)
       → evidence gathering → citation pass → withdrawal sweep
       → verdict + disposition → closeout
       → PHASE GATE: is there more to deliver than the cause?
```

Each gate attacks a different failure class. The full table is in
[`process/the-investigation-ladder.md`](process/the-investigation-ladder.md). Right-size
first: a single-fact check takes one responder and a citation, not the whole ladder.

### The problem this exists to kill

Same shape as `agent-herder`'s: **rules travel, exemplars do not, and a rule without a scar
is a Chesterton's fence.** An investigation practice that only writes down "cite your
sources" without the story of the theory that shipped without one will prune that rule the
first time citing sources feels slow.

> **The founding incidents.** A housekeeping audit of a monitoring tool's alert rules ran its design,
> spec, and plan review as **self-review** - one session writing the document and reviewing
> it, labeled "review" but never adversarial. A genuinely independent, fresh-context dispatch
> against the same three documents found 3, 4, and 3 Majors respectively that the
> self-review had missed, including an audit finding the self-review had accepted that was
> **factually wrong on re-verification** and a defect class (missing disposition rows) that recurred in a section
> a fix round never re-swept. Two weeks later, a production TLS-reset investigation let a
> hypothesis - "an estate-wide synchronized onset on one specific day" - stand unattacked
> while two forks spent roughly two of three agent-hours elaborating it. A fresh adversarial
> dispatch broke it on its first query: log retention reached weeks further back than the
> window used, and the "estate-wide" step was two apps carrying most of the volume while the
> rest of the estate showed nothing. The same investigation's own withdrawal of that
> hypothesis then sat contradicted, uncorrected, 120 lines later in the same document,
> because striking a theory in one place does not strike it everywhere it was restated.

That is the class: **a hypothesis elaborated instead of attacked, and a correction that does
not propagate.** Its cheapest fix is prior art someone already paid for, written down before
the next investigation needs it.

### What is in here

| Path | What it is |
|---|---|
| `constitution.md` | Ten ratified laws, each traced to a real scar or an independently-found gap. A **worked example** of deriving laws for one practice. Write your own; do not copy it. |
| `process/` | The operating rules - the investigation ladder, the doctrine, the healing loop, the constitution guide, INVEST + its provenance (the output format), and the phase gate (what gets delivered after the cause). **Rules.** |
| `agents/` | The `responder` agent type: the evidence-gathering role and the premise-adversary role, and why they must never be the same dispatch. |
| `LESSONS.md` | Every lesson, with the scar that earned it. Read this before adopting anything. |
| `ADOPTION.md` | **Start here.** The staged path, and what NOT to install yet. |

No `templates/`, `hooks/`, or `scripts/` yet, on purpose - see `ADOPTION.md`. This kit does
not build artifacts for rungs it has not run.
[`agent-herder/scripts/Land-Verdict.ps1`](https://github.com/polecatspeaks/agent-herder/blob/main/scripts/Land-Verdict.ps1)
is the pattern to adapt when that day comes; it needs real adaptation, not a copy-paste.

### What this is not

- **Not a framework.** Documents and one agent definition. Nothing here executes anything.
- **Not a replacement for judgment.** A REJECT on a hypothesis is a success outcome, and the
  owner is always the final arbiter, same as `agent-herder`.
- **Not finished.** Rungs this practice has not yet run are marked honestly in `ADOPTION.md`.
  Building an artifact for a rung nobody has run yet is inventing prior art you do not have -
  the same failure this repo exists to prevent, one rung over.

### Provenance and honesty

Every scar in `LESSONS.md` happened in one working DevOps troubleshooting practice - not
ported from someone else's postmortem. The stories are real. Names of systems, vendors, and
teams have been made generic, exact dates have been dropped, and some numbers have been
rounded, because the lesson does not depend on them. Where a lesson is untested outside its
origin, it says so.

## License

MIT. See [`LICENSE`](LICENSE). Use it, change it, ship it.

Found a rule that did not hold up in your shop? Open an issue. A scar from a second shop is
the most useful thing this repo can get.
