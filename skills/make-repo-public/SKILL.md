---
name: make-repo-public
description: Safely make a private repository public, transfer it to another owner, or publish filtered/fresh history under a new name. Enforces history scanning, scratch-clone filtering, release/workflow safety, and explicit confirmation before any irreversible step.
---

# make-repo-public

## Overview

Making a repository public, or moving it, publishes everything its history
and GitHub text hold, and most of the steps cannot be undone. This skill
fixes the order: choices first, checks before every irreversible step,
and the operator's yes before anything goes public. The commands for each
step are in [checklist.md](checklist.md) next to this file.

**Announce at start:** "Using make-repo-public."

## Steps

1. **Choices.** Read first (step 2), then stop and ask the operator for
   each choice the request does not already state:
   - the path: **in place** (flip the visibility), **transfer** (move the
     repository to another owner), or **new repository** (publish filtered
     or fresh history under a new name);
   - history kept, or a fresh single commit;
   - the old repository afterwards: private and archived, archived,
     deleted, or left alone;
   - if the repository holds private documents (such as internal `docs/`):
     split them into a private `<name>-docs` sibling, or drop them.
   A hurry or an absent operator is not a choice. Report what step 2
   found and wait.

2. **Inventory.** Clone a scratch copy and run
   `scripts/check-history <clone>` (add `--private <path>` for each
   private path, e.g., `--private docs`). List: what `check-history`
   found; workflows that run on `release: published`; releases,
   environments, topics, labels and open issues; links to `<owner>/<name>`
   in other checkouts and in package metadata; repositories that depend
   on this one, such as a Homebrew tap. For a new name, compare
   repository ids before calling it taken.

3. **Split private documents (if applicable).** In the new repository
   path, if keeping private documents, filter a second scratch clone to
   those paths alone and push it to a private `<name>-docs` repository.
   Add private document paths to the public repository's `.gitignore` so
   they cannot land back in it.

4. **Build the public history** on a scratch clone, never on the checkout
   or the old remote: `git filter-repo` to drop private paths and rewrite
   leaking messages, or one fresh commit. Run `scripts/check-history` on
   the result. It must exit 0. In place and transfer have no step 4: a hit
   from step 2 sends you back to step 1 to choose the new repository path
   or a fresh start.

5. **Push private** (new repository path). Create the destination with
   `--private`, push branches and tags only, and run `scripts/check-history`
   on a fresh clone of it. Recreate topics, labels and environments.
   Recreate releases with every publish workflow disabled, then enable
   them. Recreate open issues or list them for the operator.

6. **Check the GitHub text.** List the issue, pull request and release
   text on the destination for the operator to read, and say this check
   is the operator's.

7. **Stop for the operator's yes**, naming what goes public. Then flip the
   visibility, or transfer. If a permission mode refuses the call, give
   the operator the paste-ready command.

8. **After.** Handle the old repository as chosen in step 1. Fix links and
   dependents. Rewire the local checkout, keeping its old `main` under
   another name. Give the operator's checklist: package registry trusted
   publishers, and a release so package links update.

## Never

- Make anything public, or transfer it, before steps 4 to 6 are clean and
  the operator has said yes to that step.
- Filter, rewrite or force-push the working checkout or the old remote.
  Filtering a scratch clone into a new repository is allowed.
- Create the destination public, or push `refs/replace`, remote-tracking
  refs or stashes into it.
- Recreate a release while a workflow that publishes on release is
  enabled.
- Archive, delete or make private the old repository without the
  operator's choice from step 1.
- Print a leak's text in a report. Name the location and the class.
