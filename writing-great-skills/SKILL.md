---
name: writing-great-skills
description: Audit and improve a skill (or write a new one) using a four-part rubric — trigger, structure, steering, pruning. Use when the user asks to review, critique, tighten, shrink, or author a SKILL.md / agent skill, or asks why a skill isn't firing or isn't followed.
---

# Writing great skills

Score a skill against four axes, then rewrite it smaller and sharper. A great skill is
**small, single-sourced, and steers reliably**. Big skills are a symptom, not a cause.

**Prime directive: preserve the outcome.** Optimizing a skill must never change what it
produces — only shrink how it says it. Structure and pruning are **behavior-neutral
refactors**. Every instruction, output requirement, edge case, and guardrail in the
original must still hold in the rewrite. When shrinking would risk the outcome, keep the
skill larger. Smaller is the goal; **same behavior** is the constraint.

## Steps

1. **Load the target.** Read the whole skill: frontmatter, `SKILL.md`, and every
   reference file it points to. Note its **branches** — the distinct ways it gets used.
   If authoring from scratch, first name the one job it does, then draft steps.

2. **Capture the behavior contract.** Before touching anything, list what the skill
   *guarantees*: every step, output/format requirement, edge case it handles, guardrail,
   and trigger condition. This list is the invariant the rewrite must satisfy. Keep it;
   you'll check the rewrite against it in step 6.

3. **Score the four axes** using [reference/rubric.md](reference/rubric.md). For each
   axis, write the specific problem and the specific fix — not a grade.
   - **Trigger** — model-invoked vs user-invoked? Is the cost (context load vs
     cognitive load) justified? Does the description fire at the right times?
   - **Structure** — is it **steps + reference**? Is `SKILL.md` as small as possible?
     Is branch-only material hidden behind **context pointers** as **external references**?
   - **Steering** — are there **leading words** doing the work? Does each step get
     enough **leg work**, or should it split so future steps stay hidden?
   - **Pruning** — any duplication, **sediment**, or **no-ops**?

4. **Run the deletion test — conservatively.** For each suspect paragraph, ask: *if I
   delete this, does the agent behave worse?* Cut only proven **no-ops**. Distinguish
   *verbose-but-load-bearing* (a real instruction, edge case, or guardrail — condense it
   into a **leading word**, never delete it) from a true no-op (restates a default the
   agent already follows). **When unsure whether a passage is load-bearing, keep it.** A
   false cut that drops behavior is worse than a few extra tokens.

5. **Move, don't mutate.** Structure edits relocate text (inline → **external reference**
   behind a **context pointer**) and dedupe to a **single source of truth**. Relocated
   material must stay reachable on the branch that needs it — a context pointer the agent
   can follow is not a deletion.

6. **Verify behavior is unchanged.** Check the rewrite against the step-2 contract:
   every item still present or reachable? Diff old vs new and confirm each removed line is
   a no-op, not a lost instruction. If the skill is runnable, dry-run it on a
   representative input before and after and confirm the outputs match. Report any item
   you could not preserve instead of silently dropping it.

7. **Deliver.** Report findings axis-by-axis (problem → fix), then apply the edits: a
   tightened `SKILL.md`, plus any reference files split out behind context pointers. Show
   the before/after word count **and** the confirmation that the behavior contract holds.

## Vocabulary

The leading words to use while reviewing — say these, don't paraphrase them:
**context load / cognitive load**, **steps + reference**, **context pointer**,
**external reference**, **branches**, **leading words**, **leg work**, **single source
of truth**, **sediment**, **no-op**, **deletion test**. Each is defined in the rubric.

See [reference/rubric.md](reference/rubric.md) for the full checklist and examples, and
[reference/report-template.md](reference/report-template.md) for the output format.
