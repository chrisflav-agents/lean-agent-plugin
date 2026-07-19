---
name: pr-description
description: Write a pull request description, use when making a pull request or when updating a pull request description.
---

## PR title and description guidelines

- Follow the Conventional Commits format for both the PR title and description.
- Keep descriptions short and to the point. Avoid unnecessary padding or filler sentences.
- Use minimal formatting — no headers unless genuinely needed, no bullet points for single items.
- Never add a "Test plan" section.
- Do not add a "Summary" header.
- Write in present tense (e.g., "add support for X", not "added support for X").
- The PR title must follow the conventional commit format: `<type>[optional scope]: <description>`.
- When adding new features, include a brief usage example in the description. Never include usage examples for mathematics formalisation.

## Example PR title

```
feat(auth): add OAuth2 support for GitHub login
```

## Example PR description

```
Introduce GitHub OAuth2 login by adding a new provider to the auth module. Redirect users to the GitHub authorization URL on login and exchange the returned code for an access token.
```
