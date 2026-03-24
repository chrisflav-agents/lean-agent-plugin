---
name: move-lemma
description: Move a general helper lemma to the correct file earlier in the import hierarchy. Use when a lemma belongs in an earlier file, in Mathlib itself, or in the project's Mathlib mirror tree.
---

Move one or more general lemmas from their current location to the correct file earlier in the import hierarchy.

## Step 1: Determine the Target File

Use two complementary approaches:

### A. `#find_home!` (primary)

Temporarily insert `#find_home! <DeclarationName>` after the declaration in its current file and check the LSP output. This tells you which Mathlib file the declaration would most naturally belong to.

```lean
-- insert temporarily:
#find_home! myLemma
```

Read the suggestion from `lean-lsp-mcp` diagnostics, then remove the `#find_home!` line.

### B. Key definition lookup (secondary / cross-check)

Identify the key definitions and typeclasses the lemma is about. Find which Mathlib file those definitions are declared in:

```lean
#check SomeDefinition  -- then check the module it comes from
```

The lemma should live in the same file or a file that imports it. Cross-check with `#find_home!` to resolve ambiguities.

## Step 2: Determine the Destination Path

### If the repository is Mathlib itself

Place the lemma directly in the Mathlib source file indicated by `#find_home!`.

### If the repository is a project depending on Mathlib

The project has a parallel mirror tree `<root>/Mathlib/...` that shadows Mathlib. The mapping is:

- Mathlib file `Mathlib.A.B.C` (i.e. `Mathlib/A/B/C.lean` in the Mathlib repo)
  → destination: `<root>/Mathlib/A/B/C.lean`

Examples:
- `Mathlib.CategoryTheory.NatIso` → `<root>/Mathlib/CategoryTheory/NatIso.lean`
- `Mathlib.Topology.Basic` → `<root>/Mathlib/Topology/Basic.lean`

## Step 3: Create the Destination File if Needed

If `<root>/Mathlib/A/B/C.lean` does not yet exist:

1. Create any missing intermediate directories.
2. Create the file with:
   - A copyright/module header if the project uses one.
   - **Exactly one import**: `import Mathlib.A.B.C` (the corresponding Mathlib module).
   - Optionally, imports of earlier files within `<root>/Mathlib/` that this file depends on (see Step 4 constraint).

```lean
import Mathlib.A.B.C
-- optional: import <Root>.Mathlib.X.Y.Z  (only earlier files in the mirror tree)

/-- Module docstring describing what this file adds. -/

-- lemma goes here
```

## Step 4: Import Constraints

The file `<root>/Mathlib/A/B/C.lean` **must never import** files outside the `<root>/Mathlib/` tree (i.e. no imports from the main project source). It may only import:

- `Mathlib.A.B.C` (the mirrored Mathlib module)
- Other `<root>/Mathlib/...` files that appear earlier in the dependency order

If the lemma depends on project-specific definitions, it is **not** a general lemma suitable for the mirror tree — do not move it.

## Step 5: Move the Lemma

1. **Copy** the lemma (and any helper declarations it depends on that are also general) into the destination file.
2. **Remove** the lemma from its original location.
3. **Add an import** of the destination file in the original file (and any other files that used the lemma):
   ```lean
   import <Root>.Mathlib.A.B.C
   ```

## Step 6: Verify Compilation

Check both the destination file and the original file:

```
lake env lean <root>/Mathlib/A/B/C.lean
lake env lean <original-file>
```

Or use `lean-lsp-mcp` diagnostics on both files. Fix any import or name resolution errors before finishing.

## Step 7: Check for Other Consumers

Search the codebase for any other files that used the lemma in its old location and may need the new import added:

```
lean_local_search <lemma-name>
```

Add the import to any file that references the lemma and no longer has a transitive path to it.

## Step 8: Commit the new files

**If you have added new files**:

1. Run `git add <path>` for every new file you created.

2. Run `lake exe mk_all --git` to regenerate the import file.

## Notes

- Do not import files from outside `<root>/Mathlib/` in the mirror tree files — this is a hard constraint.
- If `#find_home!` is unavailable or times out, rely on the key-definition lookup alone.
- If the lemma is too project-specific to belong in the mirror tree, leave it in place and report why.
- Prefer moving groups of related lemmas together when they naturally belong in the same destination file.
