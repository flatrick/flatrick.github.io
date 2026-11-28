# Friction log

## F-001 — 2026-11-15 — First `npx quartz build` fails to load the theme

- Observation: The first build after `npx quartz create -t obsidian` installed `@quartz-themes/default`, then failed with `Cannot find module '@quartz-themes/default'`.
- Evidence: `.scratch/build-20261115-1356.log` lines 54 and 72 in the v5 worktree. The second build passed with no change.
- Effect: One extra build cycle. A CI build from a lockfile without this package would fail.
- Cause: inferred. The theme plugin installs the package during the run, but the running process cannot load a module that it installed after start.
- Status: open. Workaround: the package is now in `package.json`.

## F-002 — 2026-11-15 — The `github-pages` environment blocked the first v5 deploy

- Observation: The first deploy job failed with `Branch "v5" is not allowed to deploy to github-pages due to environment protection rules.`
- Evidence: Run 43716530677. The environment branch policy listed only `hugo`.
- Effect: One failed deploy. The fix was a new branch policy for `v5` through `gh api`.
- Cause: verified. The environment had `custom_branch_policies: true` with `hugo` as the only allowed branch.
- Status: resolved.

## F-003 — 2026-11-28 — `npx quartz upgrade` exits 0 on a merge conflict

- Observation: The upgrade from 5.1.0 to 5.3.1 stopped with merge conflicts and printed "An error occurred while pulling updates", but the exit code was 0.
- Evidence: `.scratch/upgrade-20261128-2036.log` lines 7–23 in the `upgrade-quartz-5.3.1` worktree. The shell printed `up=0`.
- Effect: A script that checks the exit code continues on a broken merge. The message also suggests `npx quartz sync --no-pull`, which pushes to GitHub.
- Cause: inferred. The upgrade handler catches the git error and does not set a non-zero exit code. NOT RE-DERIVED in the Quartz source.
- Status: open.

## F-004 — 2026-11-28 — The upgrade merge conflicts on files that the site deleted or replaced

- Observation: The merge conflicted on four upstream workflows that the site deleted, on `deploy.yml`, and on `package.json` and `package-lock.json`.
- Evidence: `.scratch/upgrade-20261128-2036.log` lines 7–16.
- Effect: Each upgrade needs a manual resolution. The four workflows must be removed again with `git rm`.
- Cause: verified. The site deleted or changed these files, and upstream changed them after the merge base.
- Status: open.

## F-005 — 2026-11-28 — The `content/` folder disappeared from disk after the upgrade commit

- Observation: After `git commit` of the upgrade merge, git printed "Applied autostash", and all 25 files in `content/` were missing from the working tree.
- Evidence: `git status` showed 25 deleted `content/` files. `git ls-tree -r HEAD content` listed all 25. `git restore content` recovered them.
- Effect: A second `git commit -a` would delete all notes. A build would publish an empty site.
- Cause: inferred. `npx quartz upgrade` moves `content/` to a cache before the pull and restores it after. The conflict stopped it before the restore. NOT RE-DERIVED.
- Status: open. Workaround: run `git status` after an upgrade, and run `npx quartz restore` or `git restore content`.

## F-006 — 2026-11-28 — The WorktreeCreate hook fails because `origin/HEAD` points to `hugo`

- Observation: `EnterWorktree` failed with `fatal: invalid reference: origin/hugo`.
- Evidence: `git symbolic-ref refs/remotes/origin/HEAD` prints `refs/remotes/origin/hugo`. The `hugo` branch no longer exists on the remote.
- Effect: The worktree was made by hand with `git worktree add`. The `.worktrees/` folder is not gitignored in this repository.
- Cause: verified. The local `origin/HEAD` is stale after the default branch changed to `v5`.
- Status: open. A fix is `git remote set-head origin --auto`. This changes git config, so it needs the owner's permission.

## F-007 — 2026-11-28 — `gh pr create` fails without `--repo`

- Observation: `gh pr create --base v5 --head <branch>` failed with `No commits between v5 and <branch>, Head ref must be a branch`.
- Evidence: `gh repo set-default --view` printed `No default remote repository has been set`. The same command with `--repo flatrick/flatrick.github.io` made PR #10 and PR #11.
- Effect: Two failed PR attempts.
- Cause: inferred. The clone has an `upstream` remote, and `gh` chose `jackyzha0/quartz` as the target repository.
- Status: open. Workaround: pass `--repo flatrick/flatrick.github.io`, or run `gh repo set-default flatrick/flatrick.github.io`.
