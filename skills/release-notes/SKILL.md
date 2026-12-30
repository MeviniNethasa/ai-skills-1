---
name: release-notes
description: Write plain-language release notes or a what's new summary from merged pull requests over a date range or since the last release, grouping changes and crediting contributors. Use when preparing a release, summarizing a month or event, or answering what changed since a date or tag.
---

# Release Notes

---

## What This Skill Does

Collects merged pull requests over a date range or since the last release tag and turns them into clear, plain-language release notes. It groups changes into categories such as new features, fixes, and content updates, and credits every contributor. It stops at the draft and does not publish a GitHub release or post the summary unless asked.

---

## When to Use It

**Use it when:**

- Preparing release notes before tagging a new release.
- Summarizing what the community shipped at the end of a month or event (such as Hacktoberfest).
- Someone asks "What changed since `<date>` or `<tag>`?"

**Do not use it when:**

- Someone wants a raw commit-by-commit git log instead of a plain-language summary.
- The repository has no git history or GitHub pull request access to verify what was merged.

**Before you start, you need:**

- The repository name or local git clone.
- The date range, release tag, or starting commit to cover.

---

## How to Do It (Step-by-Step)

1. **Confirm the scope.** Identify the repository and the exact date range or starting tag. If the range is missing or ambiguous, ask before fetching.
   Check: You can state the repository and the start and end points of the summary.

2. **Fetch merged pull requests.** Use the GitHub CLI (for example `gh pr list --state merged --search "merged:YYYY-MM-DD..YYYY-MM-DD"`) or `git log` since the last tag to list every merged PR, its title, and its author. Never rely on memory.
   Check: Every PR and contributor you plan to include came directly from command output.

3. **Review unclear PRs.** If a PR title is vague (such as "fix stuff" or "update"), inspect its PR body or changed files so you can describe the user-facing change accurately.
   Check: You understand what each merged PR actually changed.

4. **Group changes in plain language.** Sort the changes into clear categories—such as **New**, **Fixed**, and **Content updates**—and rewrite technical titles into short, readable items. Skip internal-only noise unless it affects contributors or users.
   Check: Someone who did not read the code can understand what shipped.

5. **Credit contributors.** Collect the GitHub handle of every author whose PR is included, deduplicate the list, and add a **Thanks to** line.
   Check: Every included PR's author is credited once.

6. **Review and share the draft.** Verify all items match the fetched PRs, check that no unmerged work slipped in, and present the formatted release notes.
   Check: The output has grouped changes, plain-language descriptions, and contributor credits.

**Done when:**

- All merged PRs in the requested range are accounted for from git or GitHub CLI output.
- Changes are grouped in plain language and every contributor is credited.

---

## Rules

| Always | Never |
|---|---|
| Fetch merged PRs from `gh` or `git`, never from memory | Invent or guess PRs, dates, or contributor handles |
| Write changes in plain, user-facing language | Copy raw commit hashes or cryptic titles as-is |
| Credit every contributor whose PR is included | Leave out authors or misspell handles |
| Present the draft before publishing | Create a GitHub release or post notes without asking |

**Stop and ask if:** the date range or tag is unclear, `gh` or `git` cannot access the repository, or no merged PRs are found in the requested range.

---

## Example

**Input:**

```text
Release notes for sliitwif for November 2026.
```

**Steps taken:**

1. Confirmed the repository (`sliitwomeninfoss/sliitwif`) and range (`2026-11-01` to `2026-11-30`).
2. Ran `gh pr list --repo sliitwomeninfoss/sliitwif --state merged --search "merged:2026-11-01..2026-11-30" --json number,title,author` to get the merged PRs.
3. Checked one vague PR title by viewing its changed files.
4. Grouped the changes into **New** and **Fixed** in plain language.
5. Collected and deduplicated the contributor handles.
6. Reviewed the draft against the PR list and shared it.

**Result:**

```markdown
## What's New — November 2026

**New:**
- 2026 photo gallery
- Subcommittee 2026/27 section

**Fixed:**
- Blog posts not loading
- Hero text contrast

**Thanks to:** `@contributor-one`, `@contributor-two`
```

