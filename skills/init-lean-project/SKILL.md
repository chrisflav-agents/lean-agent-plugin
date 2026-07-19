---
name: init-lean-project
description: Initialize a new Lean 4 project that depends on Mathlib. Use when setting up an empty Lean repository from scratch, scaffolding a new formalisation project, or bootstrapping a Lean project in an existing (possibly non-empty) directory.
---

Create a new Lean 4 project with a Mathlib dependency, strip the docs job from the generated CI, and add an `.orchestra/` validation folder so agents can verify their own work.

## Step 1: Scaffold with `lake new` in a Temporary Folder

`lake new` insists on creating the project directory itself and refuses to run in a directory that already exists or is non-empty. So always scaffold in a temporary folder and copy the result into the target repository.

Pick the project name in `UpperCamelCase`-friendly form: `lake new demoproj math` produces a package named `demoproj` and a library named `Demoproj`. If you want the library called `Proetale`, pass `proetale`.

```bash
mkdir -p /tmp/lean-scaffold && cd /tmp/lean-scaffold
lake new <project-name> math
```

The `math` template is what pulls in Mathlib; without it you get a bare package with no dependencies.

This may take a while on the first run: `lake new ... math` resolves the Mathlib dependency and downloads the build cache.

Now copy the content into the target repository, excluding build artifacts and the git repo `lake new` created:

```bash
cd /tmp/lean-scaffold/<project-name>
rsync -a --exclude '.lake' --exclude '.git' ./ <target-repo>/
```

Use `rsync -a ./ ...` with the trailing slashes so that dotfiles (`.gitignore`, `.github/`) are copied too — a plain `cp -r *` silently skips them.

Then delete the temporary folder.

## Step 2: Review the Generated Layout

The scaffold contains:

```
<project-name>/
├── .github/workflows/
│   ├── create-release.yml      # tags a release when lean-toolchain changes
│   ├── lean_action_ci.yml      # builds the project on push/PR
│   └── update.yml              # opens PRs when a new Mathlib version is released
├── .gitignore                  # contains `/.lake`
├── <Libname>/Basic.lean        # `def hello := "world"` — placeholder
├── <Libname>.lean              # root module, imports `<Libname>.Basic`
├── lake-manifest.json          # pinned dependency revisions
├── lakefile.toml               # package config
└── lean-toolchain              # pinned Lean version
```

The generated `lakefile.toml` looks like this (names vary):

```toml
name = "demoproj"
version = "0.1.0"
keywords = ["math"]
defaultTargets = ["Demoproj"]

[leanOptions]
pp.unicode.fun = true # pretty-prints `fun a ↦ b`
relaxedAutoImplicit = false
weak.linter.mathlibStandardSet = true
maxSynthPendingDepth = 3

[[require]]
name = "mathlib"
scope = "leanprover-community"
rev = "v4.32.0"

[[lean_lib]]
name = "Demoproj"
```

Leave the `[leanOptions]` block alone unless asked: it matches Mathlib's own conventions and enables the Mathlib style linters.

Delete `<Libname>/Basic.lean` and its `import` line in `<Libname>.lean` once there is real content, or keep it as the first real file. Do not leave `def hello := "world"` in a project that is meant to be serious.

## Step 3: Remove the Docs Job from CI

The generated `lean_action_ci.yml` runs the docs generator, which is slow, frequently breaks on Mathlib bumps, and needs GitHub Pages configured for the repository. Remove it unless the user explicitly wants published documentation.

Delete the `docgen-action` step and, with it, the `pages`/`id-token` permissions that only existed to serve those docs. The result:

```yaml
name: Lean Action CI

on:
  push:
  pull_request:
  workflow_dispatch:

permissions:
  contents: read # Read access to repository contents

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v5
      - uses: leanprover/lean-action@v1
```

Concretely, the removed lines are:

- `- uses: leanprover-community/docgen-action@v1` from the `steps:` list
- `pages: write` and `id-token: write` from `permissions:`

Leave `create-release.yml` and `update.yml` as they are — they are cheap and useful.

## Step 4: Add the `.orchestra/` Validation Folder

`.orchestra/` tells an agent harness how to prepare the environment and how to check that a change is actually complete. Create three files.

### `.orchestra/before.sh`

Runs once before the agent starts working. Its job is to warm the build cache so the agent does not spend an hour compiling Mathlib:

```bash
# Fetch latest build cache
lake exe cache get
```

### `.orchestra/validation.sh`

Runs after the agent believes it is done. Each check must `exit 1` on failure so the harness sees a non-zero exit code. Substitute your library name for `<Libname>`:

```bash
# Verify the worktree is clean
if ! [ -z "$(git status --porcelain)" ]; then
  echo "The working tree is not clean. Commit changes or discard if temporary."
  exit 1
fi

# Verify all .lean files are imported.
lake exe mk_all --lib <Libname> --git --check || exit 1

# Fetch build cache
lake exe cache get

# Verify everything builds.
lake build --wfail
```

Why each check is there:

- **Clean worktree.** Catches the agent leaving scratch files, `.olean` debris outside `.lake`, or uncommitted edits behind. Everything the agent produced should be committed or deleted.
- **`mk_all --check`.** `mk_all` is a Mathlib executable that regenerates the root module's import list. `--lib <Libname>` targets your library, `--git` makes it enumerate git-tracked files rather than everything on disk, and `--check` makes it fail instead of rewriting. This catches the very common mistake of adding a new `.lean` file without adding the corresponding `import` to `<Libname>.lean`, which means CI never compiles it.
- **`cache get` again.** Validation may run in a fresh checkout, and a dependency bump during the task may have invalidated the cache warmed in `before.sh`.
- **`lake build --wfail`.** Builds everything and treats warnings as errors, so unused variables, deprecated lemmas, and `sorry` warnings fail the run rather than sliding through.

### `.orchestra/config.json`

Tells the harness what to say when validation fails, so the agent re-runs the script and reads the real error instead of guessing:

```json
{
    "validation": {
            "retry_prompt": "Validation failed. Re-run the bash script in .orchestra/validation.sh to check what the error was."
    }
}
```

## Step 5: Verify and Commit

From the target repository:

```bash
lake exe cache get
lake build
bash .orchestra/validation.sh
```

`lake build` should succeed. `validation.sh` will fail on the clean-worktree check until you commit, which is expected — commit the scaffold first, then re-run it and confirm it passes.

```bash
git add -A
git commit -m "Initialize Lean project with Mathlib"
```

## Notes

- Do not hand-edit `lake-manifest.json`; use `lake update` to change pinned revisions.
- The `lean-toolchain` file and the `rev` of the Mathlib requirement must stay in sync. `lake new` gets this right; `update.yml` keeps it right.
- If the target repository already has its own `.github/workflows/`, merge rather than overwrite — the copy in Step 1 will clobber same-named files.
