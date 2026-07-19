---
name: review-code
description: Review Lean 4 code for style issues, naming convention compliance, and Mathlib standards. Use when asked to review code, a PR, a branch, or to polish code.
---

Review the specified Lean 4 code for style issues, naming convention compliance, and adherence to Mathlib contribution standards.

The authoritative references for this review are:
- **PR Review Guide**: https://leanprover-community.github.io/contribute/pr-review.html
- **Code Style Guide**: https://leanprover-community.github.io/contribute/style.html
- **Naming Convention Guide**: https://leanprover-community.github.io/contribute/naming.html

## Identifying What to Review

- **PR**: Fetch the diff with `gh pr diff <number>` and read all changed files.
- **Branch**: Run `git diff <base>...<branch>` to see changes relative to a base (default: `upstream/master`).
- **Files**: Read the specified files directly.

Always read the full file context around changed lines before commenting.

## Review Checklist

Work through the following categories in order. Report findings grouped by category.

### 0. Is the PR up to date?

- [ ] There are no merge conflicts with the target branch.
- [ ] All CI are passing.

### 1. Style

Reference: https://leanprover-community.github.io/contribute/style.html

- [ ] Lines do not exceed **100 characters**.
- [ ] No `λ` — use `fun ... ↦` instead.
- [ ] No semicolons to chain tactics; each tactic on its own line.
- [ ] `by` is placed at the end of the preceding line, never alone on its own line.
- [ ] No empty lines inside declarations (enforced by linter).
- [ ] Operators placed **before** line breaks, not after.
- [ ] Space after `←` in `rw`/`simp`: `rw [← lemma]`.
- [ ] Use `·` (focusing dot) to indent side goals, not braces.
- [ ] `calc` keyword on the line before the calculation; relation operators aligned vertically.
- [ ] Use `where` syntax for instances, not enclosing braces.
- [ ] Arguments to the left of the colon in `have` statements and lemma/def declarations (not `∀` to the right of the colon).
- [ ] No `include` for section variables; repeat arguments explicitly.
- [ ] No `change` — use `rw` or rely on definitional equality; if the matching `rw` lemma is missing, add it.
- [ ] No `open Classical` — use the `classical` tactic instead.
- [ ] No `show` in tactic mode when the goal is already known.
- [ ] No `show ... from` inside `rw` calls.
- [ ] Do not squeeze terminal `simp` calls (those that close a goal or are followed only by flexible tactics).
- [ ] Prefer terminal `simp` over `simp only [...]` followed by more tactics.
- [ ] Combine consecutive `rw` steps into a single `rw [...]`.
- [ ] Merge consecutive `simp only` and `rw` calls into a single call when possible.
- [ ] `rw [...]` followed by `exact h` (a local hypothesis) should be written as `rwa [...]`.
- [ ] `simp [...]` followed by `exact h` (a local hypothesis) should be written as `simpa [...]`.
- [ ] Don't chain multiple `▸`; use `rw` instead.
- [ ] Use `refine` instead of nested `exact ⟨a, by ..., by ...⟩`; use `refine ⟨a, ?_, ?_⟩` with focused goals.
- [ ] Prefer `refine` over `apply` + `intro` chained with `;`; use `refine ... fun x hx ↦ ?_` to merge `apply` with `intro`.
- [ ] Inline trivial `have`s used only once or twice.
- [ ] No `haveI` in tactic proofs; `haveI` is only for definitions/instances at the top level. Use `have` (or `obtain`) in proofs.
- [ ] Use the `ext` tactic instead of manually invoking extensionality lemmas.
- [ ] Never refer to automatically named instances by name; use `infer_instance` instead.
- [ ] No unnecessary type annotations.
- [ ] No unrelated changes — each PR/commit should be focused on a single concern.
- [ ] No `nonrec` unless strictly necessary; qualify the conflicting name instead.
- [ ] No unnecessary parentheses; do not orphan closing parentheses.
- [ ] File header: copyright line, `import` lines (no blank line between them), then module docstring.

### 2. Naming

Reference: https://leanprover-community.github.io/contribute/naming.html

- [ ] Propositions (proof terms) use `snake_case`.
- [ ] Types, structures, and classes use `UpperCamelCase`.
- [ ] Functions use `lowerCamelCase` unless naming follows return-type convention.
- [ ] `UpperCamelCase` components embedded in `snake_case` names are lowercased (e.g. `isUnit_of_...` not `IsUnit_of_...`).
- [ ] American English spelling (e.g. `factorization` not `factorisation`).
- [ ] Symbol names follow the standard table: `mul`/`add`/`zero`/`one`/`neg`/`sub`/`inv`/`div`/`pow`/`smul`/`dvd`/`le`/`lt`/`sup`/`inf`/`mem`/`union`/`inter` etc.
- [ ] Theorem names describe the conclusion; conditions introduced with `of` in hypothesis order.
- [ ] Lemma names must accurately reflect the statement type: a name ending in `_iff` must state a biconditional; a one-directional lemma should be named accordingly (e.g., `foo_of_bar`), and a separate `foo_iff` lemma should be added.
- [ ] Use `pos`/`neg`/`nonpos`/`nonneg` abbreviations rather than ordinal descriptions.
- [ ] Extensionality lemmas named `.ext` with `@[ext]`; bidirectional form `.ext_iff`.
- [ ] Injectivity lemmas: `f_injective` (full) or `.inj` (dot notation).
- [ ] `Is`-prefix for noun-based Prop-valued classes (e.g. `IsTopologicalRing`); no prefix for adjective-based (e.g. `Normal`).
- [ ] No namespace duplication in lemma names when the namespace already provides context.

### 3. Documentation

Reference: https://leanprover-community.github.io/contribute/pr-review.html

- [ ] All important definitions and theorems have docstrings (`/-- -/`).
- [ ] Docstrings describe **what** the declaration states, not **how** it is proved; do not add docstrings that merely restate the type signature.
- [ ] Non-obvious proof steps have inline comments inside the proof body; do not explain proof strategy in docstrings.
- [ ] Only add inline comments when the proof step is non-obvious; omit comments for straightforward steps.
- [ ] Remove debugging/temporary comments before submitting.
- [ ] Module docstring (`/-! -/`) present and accurate (title, summary of main results, notation, references).
- [ ] Literature citations included when formalizing published results.
- [ ] Cross-references to related declarations where helpful.

### 4. Location and Imports

Reference: https://leanprover-community.github.io/contribute/pr-review.html

- [ ] Code is placed in the most appropriate file (use `#find_home` if uncertain).
- [ ] No duplicate declarations already present in Mathlib (check with `exact?`/`apply?`).
- [ ] Imports are minimal — no unused imports.
- [ ] General helper lemmas that are not project-specific belong in the `Mathlib/` subfolder, mirroring the Mathlib file structure.
- [ ] Files do not exceed ~1000 lines; split if they mix loosely related topics.

### 5. Code Quality and Proof Style

- [ ] No `sorry` placeholders.
- [ ] No `axiom` declarations.
- [ ] No `set_option maxHeartbeats` directives; refactor instead.
- [ ] Long proofs (>200 lines for a single declaration) are factored into helper lemmas.
- [ ] Helper lemmas are as general and reusable as possible; use the weakest sufficient hypotheses.
- [ ] Remove trivial helper lemmas that add no mathematical value and are never reused.
- [ ] Prefer rewriting with iff lemmas (`rw [← isIso_iff_of_reflects_iso f F]`) over constructing intermediate instances.
- [ ] Avoid intermediate `have` statements when the goal can be massaged directly with `refine`.
- [ ] Use `obtain rfl` instead of `have : a = b := ...; subst this`.
- [ ] For structure field definitions with `∀`-types, put binders before `:=` rather than using `by intro`.
- [ ] No `show ... from` inside `rw`.
- [ ] Universe levels: prefer `α β : Type*` over `α β : Type _`.

### 6. Library Integration (for contributions to Mathlib or upstream)

Reference: https://leanprover-community.github.io/contribute/pr-review.html

- [ ] `@[simp]` attributes are appropriate: simp lemmas should fire in the expected direction and not cause loops.
- [ ] `@[ext]` attributes present for types with extensionality lemmas.
- [ ] Instance safety: no diamonds, no non-defeq or non-propeq mismatches.
- [ ] Bundled morphisms use `FunLike` API; bundled subobjects use `SetLike` API.
- [ ] API design is general enough for anticipated future uses.
- [ ] Transparency: default to `semireducible`; use `irreducible_def` only when profiling documents necessity.

## Reporting

For each issue found:
1. State the **file and line number**.
2. Quote the problematic code.
3. Explain the rule it violates (with a link to the relevant guide section where possible).
4. Suggest the corrected form.

Apply fixes **globally**: if a pattern appears in multiple places, fix all occurrences, not just the one spotted first.

After reporting, apply all fixes to the files. Verify compilation with `lake env lean <file>` for each modified file.
