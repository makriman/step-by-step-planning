# Annotated plan template

The full skeleton with commentary on what each section is for. Copy the structure, not
the placeholder prose. Sections marked *(optional)* are dropped when they'd be empty —
an empty section teaches the reader to skim.

---

```markdown
# <Thing> — the <plan type>

**What:** <One paragraph. What this plan achieves end-to-end, in outcome language.
End with the scope creed in bold — short absolute sentences that kill scope drift:>
**One coordinated change series. No phone verification. No attestation. One auth system.**

**Context:** <where this executes — repo, systems, environments touched.>

**Reads with:** <the documents an executor may also open> — and the authority clause:
Where any document conflicts with this plan, **this plan wins**.

**<Inviolable constraint> (absolute):** <the rules no step may break, stated once,
up front, with their consequences — e.g. "no table, row, or migration is ever deleted;
the one new migration rebuilds-and-copies; nothing is lost.">
```

**Why the header works:** the executor knows in four paragraphs what winning looks like,
what they're allowed to read, which document is boss, and which lines they must never
cross. Everything else in the plan can be skimmed; this can't.

---

```markdown
## Decisions ledger (all settled — do not relitigate)

| Decision | Value |
|---|---|
| <Area> | **<the chosen value>** — <one clause of why/what it implies> |
```

- One row per decision, hardest-fought decisions included *especially*.
- Values carry their consequences inline ("Survives, slimmed. It is the sole writer of
  X, and Y FKs onto it") so the ledger is useful without cross-referencing.
- Below the table, add **fact corrections** when investigation overturned prior belief:
  "(verified in source, <date>): <corrected fact>". Datestamp them — facts age.

---

```markdown
## Steps

Steps are ordered by dependency; a step may start once the steps it names are merged.
<Name the trains and their relationship:> Server Steps 3–7 and mobile Steps 13–16 form
two lockstep trains (each lands as one deploy); the trains are independent except where
noted.

### Part A — <train name>

**Step 1 — <imperative title> (blocks Steps 3, 10).**
<or: (needs 3, 4).> <Exact work: paths, function names, the specific change. Then:>

- <sub-changes as bullets, each self-contained>
- **Keep verbatim:** <the things that look in-scope but must survive, with reasons>

<Snippet whenever prose is ambiguous:>
```sql
-- what the migration does, sketched precisely enough to review
```

<The verified failure mode this step prevents or clears:>
Verified failure modes this step must clear: with a naive change, X throws at
`path/file.ts:123` and leaves <bad state>, which then <downstream consequence>.

> **<Fence name>:** flag <irreversible thing> for explicit approval before it reaches
> any shared environment. This plan authorizes writing it — not applying it.
```

**Step-writing rules embodied above:**
- Title is imperative and self-describing; dependencies in the title line.
- Failure modes cited with `path:line` — the executor can recognize the problem when
  they see it, and the reviewer can check the claim.
- Keep-lists live inside the step that would otherwise delete them.
- Approval fences are blockquoted so they survive skimming.
- A step containing an unmade decision is misfiled — extract it to the owner list.

---

```markdown
### Part <last> — <rollout>

**Step N — Staging soak → production enablement → release.**
1. Land <train> in staging; soak with the transition matrix: new server + old client
   (expect: <exact degraded behavior> — accepted), new server + new client (green).
2. <staged deploy order with verification checkpoints>
3. <what "done" means, per release tier>

**Step N+1 — Deferred retirement (separate, explicitly-approved change; not part of
this release).** <The cleanup that must wait for drains/retention windows. Listing it
here prevents both premature deletion and forgotten debt.>
```

---

```markdown
## Compatibility notes (read before deploying anything)

- **Lockstep group:** <changes> ship in one deploy — any one alone <exact breakage>.
- **In-flight state:** <what happens to work mid-stream across the deploy.>
- **Old clients:** <exact behavior, and whether it's accepted or needs a gate.>
```

This section exists because deploy-time is when plans get violated. It repeats the
lockstep warnings from the steps on purpose: the person deploying may never have read
the steps.

---

```markdown
## Things needed from <owner name>

<Console access, sign-offs, decisions — work only they can do.> Each item blocks only
the steps named.

1. **<Item>** — <exactly what and why>. *(Blocks 3, 28.)*
2. **<Decision item>** — <the question, options, your recommendation first>. *(Blocks 21.)*
```

Naming which steps each item blocks lets the owner triage: an item blocking Step 28
can wait; one blocking Step 3 is today's problem.
