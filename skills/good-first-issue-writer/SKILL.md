---
name: good-first-issue-writer
description: Turn a rough idea, bug note, or small task into a beginner-friendly GitHub issue with verified file paths, step-by-step hints, acceptance criteria, and suggested labels. Use when a maintainer wants to prepare a good first issue for a new contributor or an onboarding session.
---

# Good First Issue Writer

---

## What This Skill Does

Takes a rough bug note, feature idea, or bare GitHub issue and turns it into a clear, newcomer-ready issue. It inspects the repository to verify the real file paths and context, then drafts a structured issue with what is wrong or wanted, why it matters, where to look, step-by-step hints, acceptance criteria, and suggested labels. It stops at the draft and does not create or edit GitHub issues unless asked.

---

## When to Use It

**Use it when:**

- A maintainer has a small, self-contained task and wants to hand it off to a new contributor.
- Preparing issues ahead of Hacktoberfest, a workshop, or an onboarding session.
- An existing issue is too brief or missing file paths, hints, and acceptance criteria.

**Do not use it when:**

- The task requires a design or architecture decision that has not been made yet.
- The change touches many parts of the codebase or needs to be split into several issues.
- The report is too vague to locate in the code without a separate investigation first.

**Before you start, you need:**

- Access to the repository files.
- The rough idea, bug note, or existing issue text.

---

## How to Do It (Step-by-Step)

1. **Check that the task fits a good first issue.** Read the rough note and confirm the task is small, clear, and does not need a design decision. If it spans multiple unrelated areas, stop and suggest splitting it.
   Check: You can state the single problem or small change in one sentence.

2. **Search the codebase for real paths.** Locate the relevant files, components, routes, or tests in the repository and read them to confirm how the code works today. Never guess file paths or symbol names.
   Check: Every file path and symbol you plan to mention has been read directly in the repository.

3. **Write a clear title and summary.** State what is wrong or wanted in plain language, and add one or two sentences explaining why it matters to users or contributors.
   Check: Someone new to the project can understand the goal without asking for context.

4. **Add reproduction steps or current behavior.** For a bug, list short steps to see the issue. For a small enhancement, describe what happens now versus what should happen instead.
   Check: A contributor can see how to trigger the bug or verify the gap.

5. **List where to look and step-by-step hints.** Include the verified repository-relative file paths and 2 to 4 short hints pointing to what to check or update.
   Check: A newcomer can open the listed files and know where to start without asking anyone.

6. **Define acceptance criteria and labels.** Write 2 to 4 objective checkboxes (including how to run tests or check the result) and suggest labels such as `good first issue` plus a type label (`bug`, `enhancement`, or `documentation`).
   Check: Both the contributor and a reviewer can tell when the issue is done.

7. **Review and present the draft.** Confirm all paths are real, the scope fits one pull request, and the issue is ready to copy or post.
   Check: The output contains title, summary, context/reproduction, files, hints, acceptance criteria, and labels.

**Done when:**

- The drafted issue is self-contained and understandable by a first-time contributor.
- Every file path, symbol, and check command mentioned was verified in the repository.

---

## Rules

| Always | Never |
|---|---|
| Read the code to verify file paths and symbols | Guess file paths, line numbers, or code behavior |
| Keep the scope small enough for one pull request | Turn a multi-part redesign into a good first issue |
| Include objective, testable acceptance criteria | Leave vague criteria like "make it work" |
| Present the draft for review before posting | Create or update a live GitHub issue without asking |

**Stop and ask if:** the task needs a design decision, touches many unrelated files, or you cannot find the relevant code in the repository.

---

## Example

**Input:**

```text
medium page is down
```

**Steps taken:**

1. Confirmed this is a focused bug in the blog/Medium feed integration rather than a redesign.
2. Searched the repository, found `src/lib/medium.ts` and `src/app/blog/page.tsx`, and read both to see how the feed is fetched and handled on error.
3. Wrote a clear title and explained why it matters (visitors see an empty blog page).
4. Added short steps to reproduce the empty page.
5. Listed `src/lib/medium.ts` and `src/app/blog/page.tsx` with hints about checking the `403` response status and error fallback.
6. Added testable acceptance criteria and suggested `good first issue` and `bug` labels.
7. Presented the formatted draft for review.

**Result:**

```markdown
**Title:** Blog page shows no posts because the Medium feed request fails

**Suggested labels:** `good first issue`, `bug`

## What is wrong
The blog page currently renders no posts when the Medium feed request returns a `403` error.

## Why it matters
Visitors opening the blog page see an empty section instead of articles or a helpful fallback message.

## Steps to reproduce
1. Start the app locally and open `/blog`.
2. Observe that no Medium posts appear and the network/server log shows a `403` response.

## Where to look
- `src/lib/medium.ts` — fetches and parses the Medium RSS feed
- `src/app/blog/page.tsx` — renders the posts returned by `getMediumPosts()`

## Hints
- Check the request headers in `src/lib/medium.ts` (for example, adding a `User-Agent` header or handling non-200 responses).
- Make sure `src/app/blog/page.tsx` shows a clear fallback state if the feed cannot be loaded.

## Acceptance criteria
- [ ] Posts load on the `/blog` page when the feed succeeds.
- [ ] If the feed request fails, a friendly fallback message is shown instead of a blank page.
- [ ] Existing lint and test scripts pass.
```

