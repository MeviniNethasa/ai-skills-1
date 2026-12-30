---
name: split-commits
description: Split a set of uncommitted changes or one large commit into smaller, logical commits with clear messages. Use when someone has many changes to commit, asks to split changes into smaller commits, clean up their commits, or organize Git history for easier review.
---

# Split Commits

---

## What This Skill Does

This skill organizes a collection of Git changes into smaller, meaningful commits, each representing one logical change. It inspects existing changes, groups related work, and uses selective staging to separate unrelated modifications. It also supports safely splitting a large local commit while preserving the original project content and protecting shared Git history.

---

## When to Use It

**Use it when:**

- A developer has multiple uncommitted changes that serve different purposes.
- Someone asks to split changes into smaller, meaningful commits.
- A developer wants to split one large local commit into several logical commits.
- Someone wants to improve commit organization before submitting a pull request.

**Do not use it when:**

- There are no changes or existing commits to split.
- The changes already form small, focused commits.
- A merge, rebase, cherry-pick, or conflict resolution is in progress.
- The task requires rewriting multiple historical commits without a separate approved plan.

**Before you start, you need:**

- Access to a valid Git repository.
- Access to a terminal with Git installed.
- An understanding of which changes or commit the user wants to split.
- Explicit permission before performing any history-rewriting operation.

---

## How to Do It (Step-by-Step)

1. **Inspect the current repository state.**

   Run `git status`, `git diff`, `git diff --staged`, and
   `git log -5 --oneline` to understand the repository.

   Identify staged, unstaged, and untracked files. Inspect
   untracked files separately because they are not included
   in a normal `git diff`.

   Determine whether the user wants to organize uncommitted
   changes or split an existing commit. If splitting an existing
   commit, inspect it using `git show HEAD`. If neither applies,
   report that there is nothing to split and stop.

   Check: The current branch, changed files, existing staging,
   and intended commit scope are understood.

2. **Check safety and preserve the original state.**

   Check for ongoing Git operations, conflicts, detached HEAD,
   existing staged changes, and unrelated modifications.

   Record the original HEAD, staged and unstaged diffs, changed
   file paths, and relevant untracked file contents or hashes.
   Include deleted files and file-mode changes where applicable.
   With the user's approval, preserve staged and unstaged changes
   as separate patches in a unique, secure local backup location
   outside the repository:

   `git diff --cached --binary --no-ext-diff --no-textconv --output="<approved-backup-directory>/staged.patch"`

   `git diff --binary --no-ext-diff --no-textconv --output="<approved-backup-directory>/unstaged.patch"`

   Review each patch for a specific file with
   `git diff --cached --binary -- <file-path>` or
   `git diff --binary -- <file-path>`. The `--binary` option
   preserves binary changes in the staged and unstaged patches.

   These patches do not include untracked files. Copy relevant
   untracked files separately into the same backup location.

   Never apply a recovery patch automatically. Restoring either
   patch requires a separate approved recovery plan and verification
   of the original base state before any patch is applied.

   Keep this verification information local and avoid exposing
   sensitive data. Use a safe local snapshot or file-content
   comparison to verify that intended changes and excluded work
   remain preserved after splitting.

   If a file contains both staged and unstaged changes, inspect
   both versions carefully. Preserve the original staged content
   before reorganizing it. If the staged content cannot be safely
   preserved or reconstructed, stop and ask the user.

   Do not assume that creating a backup branch protects
   uncommitted or untracked changes.

   For an existing commit, inspect local and remote references
   using `git branch -a --contains HEAD` and
   `git tag --contains HEAD`. Inspect remote-tracking references
   explicitly with `git branch -r --contains HEAD`. Refresh remote
   information when permitted. A matching remote-tracking reference
   is evidence that the commit has been shared and requires a safety stop.
   A matching local branch or tag, or no matching reference, does
   not prove whether the commit is private. Confirm the sharing
   status with the user before rewriting history.

   Check: The original state is recorded, the repository is safe
   to work on, and no user changes will be discarded.

3. **Group related changes and propose a commit plan.**

   Examine the changes and group them according to their purpose,
   rather than automatically creating one commit per file.

   Common groups include:

   - New features.
   - Bug fixes.
   - Refactoring.
   - Tests.
   - Documentation.
   - Styling or unrelated corrections.

   Arrange dependent changes in an appropriate order so each
   commit remains meaningful and consistent.

   Present the proposed commit messages and corresponding files
   or hunks to the user. Confirm which changes should be included,
   excluded, or reorganized.

   Wait for approval before creating commits or changing an
   existing staging selection.

   Check: Each proposed commit has one logical purpose, and the
   user has approved the commit plan.

4. **Prepare an existing large commit for splitting, if required.**

   Skip this step when working with uncommitted changes.

   Proceed only after obtaining explicit user approval to split
   the latest private, non-merge commit that has a parent commit,
   provided the working tree and staging area are clean.

   Confirm with the user that the commit has not been pushed or
   shared. If its sharing status is uncertain, stop and ask.

   Create a uniquely named backup branch pointing to the original
   commit, for example:

   `git branch backup/split-commits-original`

   If that branch name already exists, choose a different name
   rather than overwriting it. Verify that the backup branch
   points to the original commit.

   After obtaining explicit approval, run:

   `git reset --mixed HEAD~1`

   This moves the current branch back by one commit while keeping
   the original file changes available in the working tree.

   If the commit has already been pushed to a shared branch, stop
   and request permission and a separate history-rewriting plan.

   Check: The original commit remains available through the backup
   branch, and its changes are available for selective staging.

5. **Stage only the changes for the next logical commit.**

   Inspect the existing staged selections first with
   `git status --short` and `git diff --cached --binary`.
   Before executing any staging command, identify staged-only files
   and files with both staged and unstaged changes. Preserve those
   selections unless the user approves regrouping.

   Stage complete files when all their changes belong to the same
   logical group:

   `git add -- <file-path>`

   When a file contains changes belonging to different commits,
   use interactive partial staging:

   `git add -p -- <file-path>`

   Select the appropriate hunks using:

   - `y` - stage the current hunk.
   - `n` - skip the current hunk.
   - `s` - split the hunk into smaller hunks, where possible.
   - `q` - quit while retaining selections already made.

   If interactive staging is unavailable, ask the user to select
   the hunks or use an equivalent verified staging method.

   Inspect new untracked files before staging them. If changes
   within a file cannot be separated safely, ask the user how
   to proceed.

   If unrelated changes are already staged, do not commit them
   accidentally. Obtain permission before unstaging or regrouping
   them. Use `git restore --staged -- <file-path>` only after
   preserving the staged content and receiving approval. It
   changes the staging selection but preserves working-tree edits.

   If an excluded change must remain staged and cannot be safely
   separated from the next commit, stop and ask instead of
   altering or committing it.

   A plain `git commit` includes everything staged. When unrelated
   changes must remain staged, do not stage the next file. Use
   `git commit --only` in step 6 instead, but only if all of these
   conditions are met:

   - The file is already tracked.
   - The file has no staged changes of its own:
     `git diff --cached --quiet -- <file-path>` exits with code 0.
   - You have reviewed its full unstaged diff with
     `git diff -- <file-path>`, and every change in the file belongs
     to the intended commit. This method commits the whole file, not
     selected hunks.

   If any condition is not met, stop and ask the user.

   Check: Only the files or hunks belonging to the current logical
   commit are staged, or the file meets every condition for
   `git commit --only` and the existing staging is unchanged.

6. **Review, validate, and create each commit.**

   Run `git diff --staged` to review everything selected for the
   next commit.

   Confirm that there are no unrelated changes, secrets, accidental
   modifications, or unintended files.

   Run relevant validation or tests when available and appropriate.
   Report failures before proceeding.

   If tests are run while unstaged changes remain, distinguish
   working-tree validation from validation of the individual commit.
   Do not claim that an individual commit passes tests unless it
   has been tested independently.

   Create the commit using a clear, descriptive message:

   `git commit -m "<commit-message>"`

   When unrelated changes must remain staged and the file meets the
   conditions in step 5, commit only that file:

   `git commit --only -m "<commit-message>" -- <file-path>`

   In this case, `git diff --staged` shows the excluded changes, not
   the next commit. Compare the committed diff with the unstaged diff
   reviewed in step 5, and confirm that the excluded staged and
   unstaged changes are the same as before the commit. If they are
   not, stop and ask the user.

   Commit messages must not include `Co-Authored-By` or any other
   attribution trailers.

   Inspect the actual committed diff with
   `git show --binary --format=fuller HEAD` and review its message
   using `git log -1 --format=%B`.

   Check `git status --short`, `git diff --cached --binary`, and
   `git diff --binary` for remaining staged and unstaged changes.
   Compare the actual committed diff against the staged changes
   reviewed before the commit. Verify that remaining staged,
   unstaged, and untracked changes match the expected post-commit
   state from the approved plan and preserve any excluded work.

   If a commit hook fails, adds prohibited attribution trailers, or
   unexpectedly modifies files or the intended commit content, stop
   and report the issue. Do not bypass the hook, and do not discard,
   amend, or rewrite anything without the user's approval.

   Repeat steps 5 and 6 for every approved logical group.

   Check: Each commit contains only its intended changes and has
   a meaningful message without attribution trailers.

7. **Verify the final result.**

   Run `git status`, `git log --oneline`, and `git show` to review
   the resulting commits and remaining changes.

   Compare the final working-tree content with the original state
   recorded in step 2. Inspect the commits relative to the
   original HEAD and the remaining staged, unstaged, and untracked
   changes. Verify that intended changes are committed and excluded
   changes remain untouched, including their staging state unless
   the user explicitly approved changing it.

   When splitting an existing commit, compare the final committed
   content with the backup branch using:

   `git diff --exit-code backup/split-commits-original HEAD`

   Use the actual backup branch name created in step 4. The
   comparison should show no differences.

   Summarize the number of commits created, their messages,
   validation results, and any remaining uncommitted changes.

   Check: All intended changes are preserved, commits are logically
   organized, and no unrelated work has been lost or included.

**Done when:**

- Every created commit represents one logical change.
- All intended changes are committed with clear messages.
- No commit contains attribution trailers.
- Excluded or unrelated changes remain untouched.
- The final project content matches the intended original changes.
- The user receives a summary of the resulting commits.

---

## Rules

| Always | Never |
|---|---|
| Inspect staged, unstaged, and untracked changes before creating commits. | Blindly stage every change using `git add .` or `git add -A`. |
| Group related changes by their logical purpose. | Create a separate commit for every file without understanding its purpose. |
| Review the staged diff before each commit. | Commit unrelated changes, secrets, or unintended files. |
| Obtain explicit permission before rewriting history. | Rewrite commits already pushed to a shared branch without asking. |
| Preserve the original project content and existing user work. | Use `git reset --hard` or discard user changes to simplify commit splitting. |
| Use clear commit messages and verify the result. | Include `Co-Authored-By` or other attribution trailers, bypass commit hooks, or force-push changes. |

**Stop and ask if:**

- A commit has already been pushed to a shared branch or its
  sharing status is uncertain.
- A merge, rebase, cherry-pick, or conflict resolution is in
  progress, or the repository is in a detached HEAD state.
- Existing staged changes cannot be reorganized without affecting
  the user's intended staging selection.
- Changes within a file cannot be separated safely, or their
  logical grouping is unclear.
- Potential secrets, unexpected changes, validation failures, or
  commit-hook failures are discovered.
- The original project content cannot be safely preserved or
  verified.

---

## Example

**Input:**

```text
I have made changes to six files. I added an EventCard component,
wrote its tests, updated the README, and fixed an unrelated typo
in the footer.

Please split these changes into smaller, meaningful commits.
```

**Changed files:**

| File | Purpose |
|---|---|
| `src/components/EventCard.tsx` | New EventCard component |
| `src/components/EventCard.css` | EventCard styling |
| `src/components/index.ts` | Export EventCard |
| `src/components/EventCard.test.tsx` | EventCard tests |
| `README.md` | EventCard documentation |
| `src/components/Footer.tsx` | Unrelated typo correction |

**Steps taken:**

1. Inspected the repository using `git status`, `git diff`,
   and `git diff --staged`, then inspected any untracked files.

2. Confirmed that all six files contained intended changes,
   recorded the original state, and verified that no ongoing Git
   operation or unrelated staged changes would interfere.

3. Grouped the changes into four logical commits and presented
   the proposed plan to the user for approval.

4. Skipped history rewriting because the changes were
   uncommitted.

5. Staged the EventCard component, stylesheet, and export
   together, reviewed the staged diff, and committed them as
   `Add EventCard component`.

6. Repeated the staging and review process for the tests and
   documentation. Used `git add -p` to select the footer typo
   correction before creating its separate commit.

7. Verified the final commit history and confirmed that all
   intended changes were preserved.

**Result:**

```text
4 logical commits created:

1. Add EventCard component
2. Add tests for EventCard
3. Document EventCard in README
4. Fix typo in footer

All six intended files are included.
No unrelated changes were committed.
No attribution trailers were added.
The original project content was preserved.
```
