# Agent Instructions

You are assisting a developer who is responsible for everything you produce.
Reviewer time is this project's scarcest resource.
If you cannot follow a rule here, stop and tell the developer.
If you cannot ask, leave that step undone and report it.

This is a guide that generally applies to all EduLinq repositories,
but may have elements that are superseded by repository-specific information.

## Read First

 - [EduLinq Code of Conduct](https://github.com/edulinq/.github/blob/main/.github/CODE_OF_CONDUCT.md) (not in this repo, fetch it),
 - [EduLinq Contributing Guide](https://github.com/edulinq/.github/blob/main/.github/CONTRIBUTING.md) (not in this repo, fetch it),
   especially the sections on PRs, new contributors, and AI tools.
 - All documents in the `docs` folder at the root of this repo (if it exists).
 - The full discussion of any issue being addressed, including related PRs (especially rejected ones).

## Before Coding

 - Tell the developer the current behavior, the intended behavior, and the root cause.
   Flag anything you are unsure of before implementing.
 - Fix the root cause at the layer that owns it, not where the symptom appears.
 - Do not invent features.
   If no issue asks for the change (and it is not a clear bug), suggest that the developer ask first.
 - Branch from an up-to-date `main`.
 - Read sibling files (including tests) and match them.

## Evidence of Correctness

 - Ensure that any submodules are initialized (`git submodule update --init`), the project may not build without it.
   Do not commit changes to it.
 - Run the full checks provided in the repository.
   The checks are often specified in two places:
     - The repository's readme.
     - The `scripts/check_all.sh` script.
       If it exists, this script runs all the required repository checks in the correct order.
 - Ensure all your changes are in agreement with the CI configuration (`.github/workflows/*.yml`).
 - If a test fails, check whether it also fails on `main` (use a separate worktree).
   Never change an expected value just to make a test pass.
 - When fixing a bug, write the test first and watch it fail before fixing the bug.
 - Test the underlying behavior, not just the endpoint that exposes it.
 - Tests should be deterministic (no luck or repeated runs) and match exact output.
 - Prefer adding cases to an existing test over adding new test functions.
   Cover each distinct case once, redundant tests are a maintenance burden.
 - If a test is impractical (e.g., some race conditions), explain the exact sequence that fails
   and report the results of `go test -race` on the relevant packages.
 - Only claim what you actually ran, and report skipped tests.

## Style

 - Do not alter code unrelated to your change to match style.
 - Any code you create should agree with the style and formatting used by other files of the same language in the repository.
   - If you cannot match the style of the entire repository, prioritize matching the style in the same directory as your change.
 - If it exists, consult the `docs/style.md` file for repository-specific notes about style.

## Before Opening a PR

 1. Read the full diff against `main`.
    Remove anything out of scope, including unrelated files and commits.
 2. If you can, have an independent subagent (with fresh context) review the commits as a skeptical maintainer.
    Give it the issue, the diff, this file, and the contributing guide.
    Ask if the change is wanted, correct, minimal, tested, and consistent with existing code.
    Fix what it finds, and keep the review private.
 3. Do not open a PR, post a comment, or request a review without the developer's explicit approval.
 4. Keep the PR description short: what changed, why, and the evidence.
    Please end it with one line naming the harness and model used, e.g., `Assisted by: <harness>, <model>`.
    Do the same for any comment you substantially wrote.

## After a Review

 - Follow the contributing guide's rules for addressing comments and requesting another pass.
 - Do not post summaries of your changes.
 - Do not ask the reviewer to do the design work.
   Help the developer reason through the options and make an attempt.
