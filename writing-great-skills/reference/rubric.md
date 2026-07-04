# The skill rubric

Four axes, in order. Each has a checklist and the failure it catches.

## 1. Trigger — how the skill is invoked

Every skill can be **user-invoked** (the user names it). A skill is additionally
**model-invoked** when its `description` lives in the agent's context as a **context
pointer** the agent may follow on its own.

Neither is free:

| Choice | Cost | Pick it when |
| --- | --- | --- |
| Model-invoked (default) | **Context load** — the description burns tokens every request and adds one more thing for the agent to weigh; the agent may also just decline to follow it (unpredictable). | The skill should fire without the user remembering it exists. |
| User-invoked (`disable-model-invocation: true`) | **Cognitive load** — the user must remember the skill and when to run it. | You want full control and zero misfires; you'd otherwise have to eval that it triggers correctly. |

Checklist:
- [ ] The invocation mode matches the cost you can afford. More model-invoked skills =
      heavier context load on every request. More user-invoked skills = heavier load on
      the user.
- [ ] If model-invoked, the `description` names concrete trigger conditions (verbs and
      nouns the user will actually say), not a vague summary.
- [ ] The skill isn't model-invoked "just in case" — that unpredictability is a real cost.

## 2. Structure — the internal layout

A skill is made of two units:
- **Steps** — the step-by-step procedure to walk through.
- **Reference** — supporting material the steps need (templates, definitions, examples).

A skill can be all steps, all reference, or both. Build it by writing the steps, then
pulling out the reference each step needs into its own spot.

**Make `SKILL.md` as small as possible.** Smaller = easier to maintain and audit, and
every word cut is a token saved on every invocation.

**Branches are the lever.** List the distinct ways the skill is used. Reference material
used on *every* branch stays inline. Material used on only *one* branch moves out to a
separate file behind a **context pointer** — an **external reference** bundled with the
skill that the agent pulls in only when that branch is taken.

Checklist:
- [ ] Steps and reference are visibly separated, not interleaved into prose.
- [ ] `SKILL.md` contains only what's needed on every branch.
- [ ] Branch-only templates/examples live in `reference/` behind a context pointer.
- [ ] `SKILL.md` could not be meaningfully shorter without losing an always-used step.

## 3. Steering — getting the agent to actually do it

The core failure: "I said it clearly and the agent still didn't do it."

**Leading words.** Certain phrases pack a lot of meaning into a small space (e.g.
"vertical slice" vs a paragraph explaining not to build layer-by-layer). Put the leading
word in the skill; the agent repeats it in its thinking and output, and that re-emphasis
changes its behavior. You can *verify it worked* by watching the reasoning traces for the
word. If behavior is wrong, make leading words more consistent, more powerful, or find
better ones — English is a wide API; ask the agent to brainstorm candidates.

**Leg work.** When a step underperforms (too few clarifying questions, shallow codebase
exploration), it's usually because the agent can see a later, more attractive goal and
rushes the current step to reach it. Fix: **split the skill** so the agent only sees the
current step. Classic case: "ask clarifying questions → make a plan" always shortcuts the
questions. Splitting questioning into its own skill forces real leg work.

Checklist:
- [ ] Behaviors you care about are carried by a consistent leading word, not restated
      longhand in several places.
- [ ] Each step gets the depth of leg work it needs; steps that get rushed are candidates
      to split into their own skill with later steps hidden.
- [ ] You've confirmed (or would confirm) the leading words appear in reasoning traces.

## 4. Pruning — remove everything that isn't pulling weight

Massive skills are a symptom of one of these:

- **Duplication** — the same fact/template/step in more than one place. Enforce a
  **single source of truth**, including across reference files.
- **Sediment** — cruft that accrues when many people add to a shared markdown file and no
  one dares delete. Re-examine structure: move misplaced material to the right branch, or
  kill it if it's irrelevant or stale.
- **No-ops** — text that looks instructive but doesn't change behavior (e.g. "write a
  long detailed commit message" when the agent already would). Apply the **deletion
  test**: remove it and see if behavior degrades. If not, it stays deleted.

### The deletion test's failure mode: false positives

The deletion test is powerful but asymmetric in cost. Cutting a real no-op saves a few
tokens. Cutting a load-bearing line silently changes what the skill produces — the exact
outcome you were hired to preserve. So bias toward keeping:

- A line is a **no-op** only if it restates a default the agent already follows *in this
  context*. If it names a specific instruction, output format, edge case, threshold,
  ordering, or guardrail, it is **load-bearing** — condense it into a **leading word**,
  do not delete it.
- Verbosity is not a no-op. "Too wordy" → rewrite shorter. "Changes nothing" → delete.
  These are different findings; don't let the first masquerade as the second.
- **When unsure, keep it.** The skill's job is the outcome; a few extra tokens never
  justify risking it.
- After pruning, re-derive the behavior contract from the rewrite and confirm it matches
  the original's. Any guarantee that got lighter is a regression, not a win.

Checklist:
- [ ] No fact or template appears twice.
- [ ] No stale or off-topic sediment.
- [ ] Every removed line is a proven no-op, not a condensed-away instruction.
- [ ] The rewrite's behavior contract equals the original's — nothing the skill
      guaranteed got dropped or weakened.

## Applying the rubric to a rewrite

Work the axes in order (trigger → structure → steering → pruning). Trigger and structure
decisions reshape the file; steering and pruning tighten what remains. Always end on a
pruning pass.
