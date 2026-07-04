# Review output format

Use this shape when reporting on an existing skill.

```
## Skill review: <skill-name>

Verdict: <one line — is it small, single-sourced, and does it steer?>
Size: <words in SKILL.md before> → <after> (<n> reference files)

### 1. Trigger
- Problem: <specific>
- Fix: <specific>

### 2. Structure
- Branches: <list them>
- Problem: <e.g. branch-only template inlined in SKILL.md>
- Fix: <e.g. move to reference/foo.md behind a context pointer>

### 3. Steering
- Leading words present: <list, or "none">
- Problem: <weak/absent leading word; step that gets rushed>
- Fix: <the leading word to introduce; the split to make>

### 4. Pruning
- Deletion-test casualties: <paragraphs that are no-ops>
- Duplication / sediment: <list>
- Fix: <what to cut>

### Behavior preserved
- Contract items (from step 2): <list of guarantees the original made>
- Each still present or reachable in the rewrite? <yes / call out any at risk>
- Dry-run outputs match before/after? <yes / n/a — not runnable / diff>
```

The "Behavior preserved" block is mandatory — a review that shrinks a skill without it is
incomplete. If any contract item could not be preserved, say so explicitly rather than
shipping a smaller-but-different skill.

Then apply the edits and, if the user wants, show a diff or the rewritten `SKILL.md`.
When authoring a new skill instead of reviewing one, skip the "before" size and produce
the finished `SKILL.md` plus any reference files directly.