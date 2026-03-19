---
name: implement-review
description: Address review comments on code, usually on a pull request. Used when asked to address or implement review feedback.
---

## Preparation

Do these steps before implementing anything.

### Checkout correct branch

Make sure you are on the correct branch before starting your work. If a pull request is given,
checkout the branch of the pull request using `gh pr checkout`.

### Fetch review comments

If you are asked to implement the **feedback on a pull request**:

- Fetch review comments from GitHub: Get all unresolved review comments (both top-level and inline):
  Invoke the MCP tool `get_pr_comments` with the review number and filter for unresolved
  comments.
  Parse and list every actionable comment.

### Read affected files

Before making any changes, read every file that has review comments so you understand the full context.

## Implementing the comments

1. **Address each comment**: For each review comment:
   - Understand what the reviewer is asking for
   - Apply the change at the commented location
   - **Search for all other places in the pull request where the same issue applies** and fix those too — do not limit fixes to only the lines the reviewer pointed at
   - Verify compilation with `lake env lean <file>` for each modified file

2. **Commit and push**:
   ```
   git add <files>
   git commit -m "address review comments"
   LEAN4_GUARDRAILS_BYPASS=1 git push
   ```

3. **Report back**: List each comment and what was done to address it.

## Important
- Address ALL comments, not just some.
- Apply fixes globally, not just at the specific line the reviewer commented on.
- If a comment is unclear, state your interpretation and proceed with the most reasonable fix.
- Do not leave any comment unaddressed.
