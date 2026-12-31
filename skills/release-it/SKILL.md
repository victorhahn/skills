---
name: release-it
description: Take approved work all the way out - open a PR, fix CI, merge, release, and confirm the deploy. Runs only when you invoke /release-it.
disable-model-invocation: true
argument-hint: "[patch|minor|major|vX.Y.Z]"
---

# release-it

The user has approved the work as it stands and wants it shipped. Invoking this skill authorizes you to commit it, push the branch, open a PR, merge it and release it, without asking before each step. It authorizes nothing beyond that.

Arguments, if any, name the version bump or version: `$ARGUMENTS`

## Guardrails

Never do these, even to get to green:

- Skip, delete or weaken a test, lint rule, type check or CI step.
- Change behavior the user approved. A fix may only make the approved work pass.
- Force-push, push straight to the default branch, or merge with `--admin`.
- Edit secrets, repo settings or branch protection.

**Stop and ask** when:

- The only fix you can see breaks a rule above.
- CI is still failing after three fix attempts.
- A reviewer requests changes, or a review or branch rule blocks the merge.
- The working tree or branch holds changes unrelated to the approved work.
- The release method or version number is unclear.
- A merge conflict needs a judgment call about behavior.
- The release or deploy fails after the merge, apart from the one rerun allowed in step 6. Do not roll back, re-tag or delete a release on your own.

When you stop, give the PR link, what is blocking, and your recommended option.

## 1. Find the release method

Do this first, so an unclear release is raised before anything is merged.

1. Follow the repo's `AGENTS.md`, `CLAUDE.md`, `RELEASING.md` or README if it says how to release.
2. Otherwise read `.github/workflows/` triggers, existing tags and `gh release list`:

| Signal | Release means |
|---|---|
| release-please, changesets or semantic-release is configured | Follow that tool's flow, including merging its release PR if it opens one |
| A workflow runs on `release: published` | Publish a GitHub release |
| A workflow runs on tag push | Push a version tag |
| A workflow deploys on push to the default branch | Merging is the release |

If nothing matches, or two methods conflict, ask. Do not run a local deploy command unless the repo's docs name it as the release step.

## 2. Open the PR

1. `git fetch`. If on the default branch, create a branch.
2. Run the repo's own checks (test, lint, type check, build).
3. Commit the approved changes and push.
4. Reuse the branch's open PR if there is one. Otherwise `gh pr create` with a short summary of the problem, the change and how it was verified.

## 3. Get CI green

1. `gh pr checks --watch`. If the repo has no checks, rely on the local run from step 2 and say so in the report.
2. On failure, read the log (`gh run view <run-id> --log-failed`) and fix the cause. Rerun without a code change only when the log shows an infrastructure flake, and only once.
3. Verify the fix locally where possible, commit, push and watch again.
4. Read review and bot comments. Fix real bugs, and reply with a reason to the ones you reject.

## 4. Merge

All must be true of the latest commit:

- Required checks are green and review bots have finished.
- No review still requests changes.
- The branch is mergeable and not behind. If behind, merge the default branch in (no rebase), push and return to step 3.

Merge with the repo's usual method, pinned to the commit you checked:

```bash
gh pr merge <number> --squash --match-head-commit <sha>
```

Use `--merge` or `--rebase` if that is what the repo does. If a merge queue takes over, wait until the PR shows as merged.

## 5. Release

Release the merge commit (`gh pr view <number> --json mergeCommit`), using the method from step 1.

- **Version:** use the argument if given. Otherwise follow the repo's scheme: patch for fixes, minor for features. Ask before a major bump or anything that could break users. Before 1.0, ask if the change is breaking.
- **GitHub release:** `gh release create <tag> --target <merge-sha> --generate-notes`
- **Unreleased commits:** if the default branch has commits since the last release that are not from this PR, list them and ask before releasing them too.

## 6. Confirm the deploy

1. Find the run the release or merge started (`gh run list`), then `gh run watch <run-id> --exit-status`. A workflow can take a few seconds to appear, and a path filter may mean none should.
2. If the run failed on an obvious runner failure, rerun it once without asking: `gh run rerun <run-id> --failed`, then watch again. Obvious means the log shows the runner or network breaking, such as a stalled or failed package download, checkout or cache, or a lost runner, **and** nothing had started changing the deploy target. A failing test, build or type check is not one. If in doubt, or the rerun fails too, stop and ask.
3. If the repo documents a health check or live URL, check it.

A merged PR is not a finished release. Only call it released once the run succeeded.

## Report

State the PR link, merge commit, version and release link, deploy result, any CI fixes you made or runs you reran (and why), and anything you could not verify.
