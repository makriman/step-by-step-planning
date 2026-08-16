---
name: step-by-step-plan
description: How to write an excellent dependency-ordered, step-by-step plan document (build plan, launch plan, migration plan, removal/deprecation plan, rollout plan, refactor plan). Produces a single canonical markdown file with a decisions ledger, verified facts, executable steps with lockstep groups, compatibility notes, and an owner-blockers list. Use this skill whenever the user asks for a plan, roadmap, execution guide, migration strategy, "step by step guide", "how do we get from X to Y", a teardown/cleanup plan, or wants to turn an investigation's findings into actionable work — even if they don't say the word "plan". Also use it when asked to review or improve an existing plan document.
---

# Step-by-step plan

A great plan is **compressed verification**: every step is safe to execute because someone
already checked the facts it stands on. A mediocre plan is a wish list with numbers. The
difference shows up at execution time — the great plan never makes its executor stop and
ask a question; the mediocre one collapses at the first surprise.

The deliverable is **one markdown file** that a person (or a fleet of agents) can execute
top-to-bottom without access to your head. Write it in five phases.

## Phase 1 — Earn the facts before writing a single step

Plans fail on assumed facts, not on bad step ordering. Before drafting:

1. **Inventory reality.** Read the actual code/systems/documents the plan will touch.
   For change plans, build three lists: **remove** (delete outright), **modify** (file
   stays, name the exact change), **keep** (looks in-scope but must survive — say why).
   The keep-list is what stops an executor from overshooting.
2. **Verify the load-bearing claims in primary source.** Any claim the whole plan pivots
   on ("the column is nullable", "nothing schedules this job", "prod has this disabled")
   gets checked in the source and cited as `path:line`. If several independent
   investigations converge on a claim, still spot-check the one that would sink the plan.
3. **Run an adversarial pass.** For each planned change ask: *if we do exactly this, what
   breaks?* The recurring killers, worth hunting explicitly:
   - **Hidden dependents**: foreign keys, barrel/index re-exports, generated files
     (typings, lockfiles, codegen), contract tests that read source files by path,
     config manifests that cross-validate each other.
   - **Name collisions**: things that share a word with your target but are unrelated
     (deleting them is a self-inflicted wound). Verify by reading, not by grep.
   - **Fail-closed machinery**: pipelines that *stall forever* when a dependency is
     removed early (secrets, external services). Sequence removals after drains.
   - **Dead code wearing a uniform**: things that look scheduled/wired but aren't —
     confirm by tracing the entrypoint, then delete with confidence.
   - **Half-alive states**: what happens to in-flight work, old clients, existing rows
     when the change lands mid-stream?
4. **Record fact corrections.** When investigation overturns something you (or the user)
   believed, write it down as a correction. These go in the plan — a plan built on a
   corrected belief must say so, or the next reader re-derives the old mistake.

Scale the investigation to the stakes. A weekend refactor needs an hour of reading; a
production migration deserves independent verification passes that try to refute the
inventory (missed references, false removals, runtime breakage). If you have subagents,
this phase parallelizes beautifully: inventory agents fan out, then adversarial verifiers
attack the combined result.

## Phase 2 — Settle decisions before steps

Steps describe *how*; decisions describe *what was chosen*. Mixing them produces plans
that get relitigated mid-execution.

- Open the document with a **decisions ledger**: a table of every settled decision and
  its value, headed "all settled — do not relitigate". Include the decisions that were
  hardest fought — those are exactly the ones someone will try to reopen.
- Anything **not** settled becomes a named decision point with an owner and options
  (with your recommendation first) — never buried inside a step. A step containing an
  unmade decision is misfiled: the executor hits it and stalls.
- State the plan's **inviolable constraints** up front (e.g. "no data is ever deleted",
  "migrations apply only through the audited pipeline"). Constraints repeated at the
  point of use are fine; constraints *only* at the point of use get missed.

## Phase 3 — Write the steps

**Order by dependency, not by calendar.** No timeboxes, no phases-for-optics. Each step
names the steps it needs ("needs 3, 5"); the execution rule is *a step may start once the
steps it names are merged*. This lets any number of executors work in parallel without a
scheduler.

- **Group steps into parts/trains** that ship together (e.g. "server train", "client
  train"), and mark **lockstep groups** — changes that must land in one deploy — stating
  exactly what breaks if they're split ("any one alone 409s every bind and kills push").
  The *why* is the enforcement; a bare "must ship together" gets ignored under pressure.
- **Make each step executable without your context.** Exact paths, exact function/route
  names, the specific edit. Include a code/SQL/config snippet whenever prose is
  ambiguous. Name the failure mode the step prevents — "verified: completion throws at
  `arena-session-completion.ts:2779`, leaving the session stuck" tells the executor both
  why the step exists and how to recognize they've hit the problem.
- **Write the keep-list into the steps.** "Keep verbatim: X, Y (reason)" prevents the
  eager executor from cleaning up load-bearing code that merely looks related.
- **Fence irreversible actions.** Anything destructive, migration-shaped, or outward
  facing gets an explicit approval gate — "flag for approval; this plan authorizes
  writing it, not applying it". Blockquote the fence so it can't be skimmed past.
- **Sequence around fail-closed dependencies.** Removals that stall other machinery get
  a drain-first ordering and a follow-up step (often "Step N — deferred retirement:
  separate, explicitly-approved change; not part of this release").
- **End with the rollout**, not the last code change: the staged deploy order, the
  transition matrix (new server + old client, old server + new client), verification
  checkpoints, and what "done" means.

## Phase 4 — Format and voice

Use this skeleton (full annotated version: `references/template.md`, read it when
writing your first plan with this skill or when the document is large):

```markdown
# <Thing> — the <plan type>
**What:** one paragraph; bold the scope sentence ("One coordinated change series. No X. No Y.")
**Context/Repo:** where this executes.
**Reads with:** related docs + the authority clause: "Where any document conflicts with
this plan, this plan wins."
**Inviolable constraints:** the rules no step may break.

## Decisions ledger (all settled — do not relitigate)
| Decision | Value |
(+ a "Fact corrections" note: verified facts that overturn prior beliefs, with dates)

## Steps
### Part A — <train name>
**Step 1 — <imperative title> (needs —; blocks 3, 5).**
What, exactly, with paths and snippets. Verified failure mode it prevents.
> Fence: approval gates for anything irreversible.
...

## Compatibility notes (read before deploying anything)
Lockstep groups, old-client behavior, in-flight state, transition matrix.

## Things needed from <owner>
Numbered external blockers — console access, sign-offs, decisions — each naming the
steps it blocks: "*(Blocks 3, 28.)*"
```

Voice rules that earn trust:

- **Declarative, cited, unhedged.** "Verified: X (path:line)" beats "it seems that X".
  If you didn't verify it, either verify it or mark it explicitly as an assumption with
  a verification step.
- **Bold the load-bearing clauses** — the reader skims; make the skim safe.
- **No filler.** Every sentence either states a fact, an instruction, or a consequence.
  Cut throat-clearing ("In this step we will...").
- Keep it to **one file**. A plan split across documents develops contradictions.

## Phase 5 — Verify the plan itself

Before delivering, attack your own draft the way Phase 1 attacked the codebase:

1. **Contradiction sweep**: no item on both a remove-list and a keep-list; no step that
   depends on a later step; no decision stated two different ways.
2. **Completeness sweep against the inventory**: every removal accounts for its tests,
   its importers, its config mirrors, its docs. Every "modify" names the companion test.
3. **Read it as the executor**: walk each step asking "could I do this right now without
   asking anyone anything?" Where the answer is no, either add the missing detail or
   extract the buried decision into the owner list.
4. **Read it as the skeptic**: which step would you attack first? If a step's
   justification is thin, the verification was thin — go back to Phase 1 for that claim.

## When not to use this

Don't build this machinery for a task you could just do, a TODO list, or a plan nobody
else will execute. The format earns its cost when the work spans multiple
sessions/people/agents, touches production or data, or has enough steps that ordering
mistakes are expensive. For a small task, three verified bullet points beat a ledger.
