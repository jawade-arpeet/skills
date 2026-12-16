---
name: git-commit-message
description: Write clear git commit messages that match the repo's conventions, defaulting to Conventional Commits and 50/72. Use when the user asks for a commit message or wants changes committed.
---

# Git Commit Message

Write commit messages that explain why a change was made and match how the repository already writes them. When the repository has no clear style, use Conventional Commits with the 50/72 rules.

## Workflow

1. Inspect the changes.
    - Run `git status --porcelain`. It shows untracked files, which `git diff` misses.
    - Run `git diff --staged` for staged changes and `git diff` for unstaged ones.
    - If there is nothing to commit, say so and stop.
2. Learn the repository's style.
    - Run `git log --oneline -20`, and read CONTRIBUTING.md or any commit template (`git config commit.template`).
    - Note whether the log uses type prefixes (`feat:`, `fix:`), whether subjects start with a capital letter, and whether it uses scopes.
    - The repository's style always wins over the defaults below, whether or not it conflicts with them. If the log has no type prefixes, do not add them.
3. Decide the commit boundaries.
    - If the diff mixes unrelated changes, plan one commit per logical change.
    - Stage each group with `git add <paths>`, or `git add -p` to pick hunks within a file. Include new untracked files that belong to the change.
    - Ask before staging files that look unrelated or that may contain secrets (`.env`, credentials, keys).
4. Write the message using the format below.
5. Run `git commit` only if the user asked you to commit. If they want only the message, return it in a code block and do not commit.

## Default format

```
<type>(<scope>): <subject>

<body>

<footers>
```

Only `<type>` and `<subject>` are required. The scope, body and footers are optional. If the repository does not use type prefixes, the subject alone is the first line.

## Types

The Conventional Commits spec requires only `feat` and `fix`. The rest are common conventions, so use the repository's list if it has one.

- `feat`: a new user-visible feature (MINOR version bump)
- `fix`: a bug fix (PATCH version bump)
- `refactor`: a code change that neither fixes a bug nor adds a feature
- `perf`: a performance improvement
- `test`: adding or correcting tests
- `docs`: documentation only
- `style`: formatting only, no logic change
- `build`: build system or dependency changes
- `ci`: CI/CD pipeline changes
- `chore`: maintenance that fits nowhere else

Pick the type that matches the main intent of the change. Do not label a bug fix as `feat`.

## Scope

The scope is an optional noun naming the area touched, such as `auth`, `parser`, `api` or `deps`. By convention it is lowercase. Omit it when the change spans the whole project, or when it would push the subject line past the length limit.

## Subject line

- Write in the imperative mood, as a command: `add retry to upload client`, not `added` or `adds`. Test it by completing the sentence "If applied, this commit will ___."
- Length limits cover the whole first line, including any type and scope prefix. Aim for about 50 characters and never exceed 72.
- Capitalization: after a type prefix, start the subject in lowercase (`fix(parser): handle empty input`). With no prefix, capitalize the first letter (`Handle empty input in parser`). If the repository's log does otherwise, follow the log.
- Do not end the subject with a period.
- Say what the change does, not which files changed.

## Body

- Leave one blank line between the subject and the body.
- Wrap lines at about 72 characters. Git does not wrap for you.
- Explain what was wrong before, why this approach was chosen, and any side effects or follow-up risks.
- Do not describe how the code works line by line. The diff already shows that.
- Skip the body for small, self-explanatory changes.

## Footers

- Leave one blank line before the footer block, then put one footer per line with no blank lines between them.
- Footer tokens use hyphens instead of spaces (`Reviewed-by`), followed by `: ` or ` #`.
- Breaking changes: add `!` before the colon (`feat(api)!: ...`), add a footer `BREAKING CHANGE: <what breaks and how to migrate>`, or both. The `BREAKING CHANGE` token must be uppercase.
- Issue references: `Fixes #123`, `Refs #456`.
- Co-author credit: `Co-authored-by: Name <email>`.

## Special commits

- Reverts: keep Git's default message from `git revert`, which is `Revert "<original subject>"` with `This reverts commit <hash>.` in the body. Use a `revert:` type instead only if the repository's log does, and still include the reverted hash in the body. Add a line explaining why the commit was reverted.
- Merges: keep Git's default merge message unless the repository's log shows a different style.

## Rules

- Do not amend, rebase or otherwise rewrite commits that have already been pushed unless the user explicitly asks. Rewriting local, unpushed commits is fine when the user asks for history cleanup.
- Do not add AI or tool attribution lines unless the user or the environment requires them. If the environment requires a trailer such as `Co-Authored-By`, add it as a footer.
- Do not write vague subjects such as `fix stuff`, `updates`, `misc`, `WIP`, or `address review comments`.
- Do not write a subject that only lists files (`update user.ts and auth.ts`).
- Do not mix unrelated changes in one commit just to save time.

## Examples

Conventional Commits, with a body and a footer:

```
feat(auth): add refresh token rotation

Long-running sessions were hitting 401 errors mid-sync because the
access token expired while requests were queued. Refresh tokens are now
rotated on each use, and the previous token stays valid for 30 seconds
so concurrent requests do not fail.

Fixes #482
```

Small fix, no body:

```
fix(parser): handle empty input without panicking
```

Breaking change:

```
refactor(config)!: drop legacy v1 config format

BREAKING CHANGE: config files must use the v2 schema. Run
`tool migrate` to convert existing files.
```

Repository without type prefixes:

```
Handle empty input in parser without panicking

An empty file made the tokenizer index past the end of the buffer.
Return an empty token list instead.
```

Revert:

```
Revert "feat(auth): add refresh token rotation"

This reverts commit 3f2a9c1.

Rotation caused duplicate sessions on mobile clients. Reverting until
the client handles token handoff.
```

## Output

- Message only: return the message in a code block, plus a one-line note if the diff should be split into several commits.
- Committed: report the short hash and the subject line of each commit.
