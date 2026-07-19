---
name: review-maths-formalisation
description: Review Lean 4 code for high level mathematical strategy. Use when asked to review a pull request for the mathematical strategy.
---

Review the specified Lean 4 code for the mathematical strategy.

## Identifying What to Review

- **PR**: Fetch the diff with `gh pr diff <number>` and read all changed files.
- **Branch**: Run `git diff <base>...<branch>` to see changes relative to a base (default: `upstream/master`).
- **Files**: Read the specified files directly.

Always read the full file context around changed lines before commenting.

## Review guidance

### Generality 

- The aim of formalisation is always to implement the **most general** available result.
- If the optimal strategy for a more general result builds upon a less general version,
  it is acceptable to only formalise the less general version if that is sufficient
  for the endgoal.

### Optimal mathematical strategy

The optimal mathematical strategy is the shortest proof path for the given endgoal
**assuming all pre-requisites that should exist already exist**.

- If any of the pre-requisites are missing they need to be formalised first.
- The optimal strategy can in total be longer than the existing one, because important
  pre-requisites are currently missing.
- What is considered as a pre-requisite: Anything that is useful independent from the endgoal. Intermediate
  auxiliary lemmas that are eventually superseded by the endgoal are not consideres as pre-requisites.

### Decomposing a proof

**Every proof should be atomic**: A proof is atomic if it can not be further decomposed into
independent lemmas.

A lemma is **independent** if it is not superseded by a stronger result.

### Informal sketches

**If there exists a blueprint or informal sketch**: Consult and understand the informal proof.
Evaluate if it matches the optimal strategy. If it does not, the informal sketch needs to be
adapted to the proof formalised in the PR.

## Review Checklist

- [ ] Each independent statement in the PR is in the correct **generality**.
- [ ] For each independent statement of this PR, the **mathematical strategy** chosen in this PR is optimal.
- [ ] Each proof is **atomic**.
- [ ] If a **blueprint** for the proof exists, the proof outlined in the blueprint matches the proof in the PR.

## Reporting

For each issue found:
1. State the **file and line number**.
2. Quote the problematic code.
3. Explain the rule it violates (with a link to the relevant guide section where possible).
4. Suggest the corrected form.
