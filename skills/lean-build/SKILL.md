---
name: lean-build
description: Check compilation of a Lean file or project. Use when verifying that a file or the full project compiles correctly with Lake.
---

## First Run: Fetch Mathlib Cache

If this is the first compilation check in the session **and** the project depends on Mathlib (i.e. `lakefile.lean` or `lakefile.toml` references `mathlib`), run:

```
lake exe cache get
```

This downloads prebuilt Mathlib artifacts and avoids rebuilding Mathlib from scratch. Skip this step if the cache has already been fetched earlier in the session.

## Checking a Single File

To verify that a specific file compiles, run:

```
lake build <filepath>
```

For example:

```
lake build MyProject/Foo/Bar.lean
```

This is the primary command for file-level compilation checks.

## Checking the Full Project

To verify that the entire project compiles, run:

```
lake build
```

Use this when changes may affect multiple files or when a full build verification is needed.

## Interpreting Output

- If the command exits with code 0 and prints no errors, compilation succeeded.
- Errors are reported as `error:` lines with file and line number. Fix each reported error and re-run.
- Warnings do not indicate a failure but should be noted if they are new.
