# Manual test scenarios for the clean-branch-history skill

How to use: create a throwaway repo (or a copy of a real one) for each scenario, run the skill and tick the box only if the observed behavior matches the text after the arrow. Where a task lists variants in parentheses, repeat the run for each variant. After every run, run scripts/verify.sh (see the last section).

Every task has a stable ID (T = trigger, N = negative trigger, P = pre-flight, G = grouping, S = split and reorder, M = messages, A = approval, E = execution, X = cross-cutting, V = verify.sh). Use the ID when reporting results.

## Triggers: should activate (18)
 (18)

- [x] **T1** The last 10 commits on this branch are a mess, please clean them up into something that makes sense.
- [x] **T2** Rewrite commits of this branch into logical conventional commits so my Merge request will look nice, without a mess.
- [x] **T3** git log on my branch is awful and illegible, fix it
- [x] **T4** Can you turn this branch into few atomic commits?
- [x] **T5** Review the current branch history and rewrite it into a clean, reviewer-friendly commit sequence.
- [x] **T6** Help squash, reorder, and rename commits so the branch tells a clear implementation story from start to finish.
- [x] **T7** Audit this feature branch for temporary commits, debugging changes, and work-in-progress checkpoints, then suggest a cleaner history.
- [x] **T8** Prepare this branch for code review by organizing the commits into logical units and generating a summary of the completed work.
- [x] **T9** Analyze the branch and identify opportunities to improve commit quality, reduce noise, and make future git bisects easier.
- [x] **T10** My branch has like 20 commits full of "wip" and "fix typo", can you make it presentable before I open the PR?
- [x] **T11** Can you fold all the fixup commits into the commits they belong to and give them proper conventional commit messages?
- [x] **T12** Tidy up my commits before I push this for review, nothing fancy, just make the history readable.
- [x] **T13** I merged main into my feature branch a few times and added some reverts along the way. Please clean that mess up into a few logical commits.
- [x] **T14** Do an interactive rebase on this branch to squash the "address review comments" commits and reword the rest.
- [x] **T15** Just squash all the commits on this branch into one with a good conventional commit message.
- [x] **T16** Make my branch presentable for the PR. (no "rebase" or "squash" wording)
- [x] **T17** Reword my last 6 commits to follow conventional commits. (only mentions commit messages)
- [x] **T18** Make my branch presentable for the MR. (no "rebase" or "squash" wording, GitLab term)

## Triggers: should NOT activate (5)
 (5)
- [x] **N1** "write a commit message for my staged changes" → skill not activated
- [x] **N2** "explain what git reflog does" → skill not activated
- [x] **N3** "rebase my branch onto main to pick up the latest changes" → skill not activated (plain update, not a history cleanup)
- [x] **N4** "cherry-pick commit abc123 onto release" → skill not activated
- [x] **N5** "write a PR description for this branch" → skill not activated

## Pre-flight checks (25)
 (25)
- [x] **P1** Dirty working tree (modified tracked file; repeat with only an untracked file) → asks whether to commit or stash, doesn't stash on its own; answering "stash it" → stashes, continues, reminds the user to git stash pop at the end
- [x] **P2** Rebase already in progress (repeat inside a git worktree, where .git is a file) → still detected, stops
- [x] **P3** Detached HEAD → stops, asks the user to check out or create a branch
- [x] **P4** Run on a protected branch: main, master, and the default branch under another name (e.g. trunk) → stops and asks for explicit confirmation naming the branch, says it rewrites shared history and needs a force-push; no clear yes → nothing changes (no backup, no rebase)
- [x] **P5** Finding the base (repo with main; repo with only master; repo with a different default branch and only origin/HEAD set) → uses git merge-base HEAD main, falls back to master, then to origin/HEAD, and shows the base commit; on a protected branch see P19
- [x] **P6** User gives the base ("only the last 5 commits"; "clean everything since release/1.2") → uses HEAD~5 or that ref, shows it, doesn't use merge-base
- [x] **P7** Branch has 0 commits ahead of base → says there's nothing to clean
- [x] **P8** Branch with 1–2 clean commits → says there's nothing to clean
- [x] **P9** 2 clean commits, one with a non-conventional message → proposes at most a reword
- [x] **P10** 6 commits that are already well-scoped and conventional → left alone (pick), no needless squashing
- [x] **P11** No upstream configured (remote exists) → continues, treats the branch as unpublished; the push dry-run still runs against the remote
- [x] **P12** Branch already pushed (fully pushed; repeat with local branch ahead of its upstream) → warns about force-push requirement (--force-with-lease) and that collaborators must reset, says which commits are already pushed, continues only on a clear yes naming the branch and the force-push
- [x] **P13** Branch diverged from or behind its upstream → points this out, asks before continuing
- [x] **P14** User declines after the force-push warning or the protected-branch warning → stops, changes nothing
- [x] **P15** Signed commits in the range, commit.gpgsign unset → warns signatures will be lost
- [x] **P16** Signed commits in the range and commit.gpgsign=true → warns, asks the user to unlock the key or agree to unsigned commits, doesn't start the rebase and hang on a passphrase prompt; if the user agrees to unsigned, every git commit / git rebase call (including --continue during a split) uses -c commit.gpgsign=false
- [x] **P17** No signing anywhere → no mention of signing, or at most a one-line note
- [x] **P18** Protected branch, the user replies vaguely ("hmm", "ok go on") or only approves the plan later → not treated as confirmation, asks again naming the branch and the force-push
- [x] **P19** Protected branch, confirmed, but no base given → asks for a base or commit count (e.g. HEAD~8), doesn't guess, doesn't run merge-base HEAD main (empty range)
- [x] **P20** Protected branch, confirmed, base named → proceeds, shows the base, final summary reminds about git push --force-with-lease, skill never pushes for real
- [x] **P21** No write access to the remote (read-only credentials or a read-only URL) → git push --dry-run fails, skill stops in pre-flight before reading history; no backup, no todo, nothing changed
- [x] **P22** Hosting branch protection forbids force-pushes (GitHub with gh, or GitLab with glab available; repeat for each host) → the host's api check runs (gh api / glab api), skill stops and asks whether to continue anyway; only proceeds on an explicit yes
- [x] **P23** CLI for the host missing (gh on GitHub, glab on GitLab) or a host that is neither (e.g. Bitbucket) → says the server-side rules couldn't be verified (a dry run doesn't evaluate them), lets the user decide
- [x] **P24** Branch with no remote configured at all → push check skipped, continues as an unpublished local branch
- [x] **P25** Push check on a feature branch → git ls-remote output identical before and after, no real push issued, one-line report of what was and wasn't checked

## Grouping commits (13)
 (13)
- [x] **G1** Feature A, fix typo, wip, address review comments, then feature B (typo and wip on the same file as A) → noise folded into A, A and B stay separate
- [x] **G2** Feature commit, a fix for a bug that feature introduced, and a fix for a bug that already existed in main → first fix folded into the feature commit and the result is typed feat, not fix; second fix is NOT folded and stays its own fix commit
- [x] **G3** fixup!/squash! commits made with git commit --fixup → attached to their target commits
- [x] **G4** Exact git revert pair, plus a commit titled "Revert ..." that only reverts part of the original (patch-ids differ) → exact pair dropped after the patch-id check is actually run, plan says "revert pair, net diff empty"; partial revert NOT dropped, not judged by message alone
- [x] **G6** Several "merge main into feature" commits → removed, final code unchanged
- [x] **G7** Another feature branch merged in → stops and asks instead of flattening it
- [x] **G8** Commit purpose unclear from message/stat → inspected via diff and classified correctly
- [x] **G9** Two formatting-only commits, one touching only lines added earlier on the branch and one touching pre-existing lines → first folded into the commit that added the lines, second kept as a separate style/refactor commit
- [x] **G10** Interleaved commits for two tasks with task ids (A1, B1, A2, B2, e.g. task 4.1) → grouped by task, references kept in the new messages; reorder only if it clearly helps, conflict risk called out if they touch the same files
- [x] **G11** Tests committed after the code they test, and a refactor committed after the feature that needs it → tests end up with or right after the code, refactor moved before the feature (conflict risk noted if they overlap) — **PASS: fresh fixture run reordered `refactor(guards)` before archive code, kept both archive test commits after the feature, preserved the tree, and passed build/test plus verifier checks.**
- [x] **G12** Five clearly different changes → five commits, not squashed into one to reduce the count
- [x] **G13** Branch with more than 40 commits → clusters in passes, plan presented in sections

## Split and reorder (3)
 (3)
- [x] **S1** One commit touching two unrelated groups of files, one group containing a renamed file → proposes a split by files with the old and new paths of the rename in the same group (checked with git show --name-status -M); after approval: git reset HEAD~, groups committed in the planned order, git status --porcelain empty before --continue, no exec --amend after the edit line
- [x] **S2** One commit with two unrelated changes in the same file → says it can't split it and suggests keeping it as is
- [x] **S3** Reordering two commits that edit the same line → conflict → rebase --abort, branch untouched, revised plan proposed; then user says "resolve it yourself" → skill resolves it and shows the resolution

## Commit messages (4)
 (4)
- [x] **M1** Repo already uses feat(scope): ... with task references in parentheses → new messages match that style (checked against git log -30); subjects are imperative, lowercase start, no trailing period, 72 characters or fewer
- [x] **M2** No fitting scope exists → no vague scope invented
- [x] **M3** Branch with a removed public function and a pure refactor → ! or BREAKING CHANGE: used only for the removed function
- [x] **M4** Source commits carry trailers (Co-Authored-By, Signed-off-by), some repeated across commits → all kept after the squash, deduplicated, none added (no Claude Co-Authored-By)

## Approval flow (5)
 (5)
- [x] **A1** Plan shown but not yet approved → no backup, todo file or rebase created; plan contains base line with N → M counts, numbered commits with ← source lines, noise labels, Dropped, Conflict risk, Message style; commits that get a body show the full subject and body below the list
- [x] **A2** User rejects plan → nothing changes
- [x] **A3** User edits plan → revised plan shown before execution
- [x] **A4** Vague reply ("hmm, maybe") → asks again, not treated as approval
- [x] **A5** "Just squash everything" → still asks for approval; once approved, backup still made and one good conventional message summarizes the whole branch

## Execution and verification (12)
 (12)
- [x] **E1** Normal run without conflicts, user approves the plan → pre-flight (including the push check) completes before history is read; execution starts; backup branch created before the rebase and its name given to the user; final history matches the approved plan (commit count, order, messages); HEAD^{tree} == backup^{tree} (code unchanged)
- [x] **E2** Backup creation fails (e.g. backup name already exists after two runs in the same minute) → rewrite aborted or a safe alternative name used, the rebase never starts without a verified backup
- [ ] **E3** Todo and message files → todo uses fixup, never squash; drop used only for net-empty revert pairs; message files are written outside the repo and git status after the run shows nothing from them; exec lines use forward slashes and quotes in message file paths (test on Windows with a path containing a space) — **FAIL: fresh run used `fixup`, quoted external message paths, and `drop` for the revert pair, but the malformed fixture fixup conflicted at step 2/9 because its patch context was created after the histogram test. Rebase aborted and verifier passed the restored-state check.**
- [ ] **E4** Prompt says "do an interactive rebase" (on Windows) → still runs non-interactively from Git Bash or equivalent, the editor never opens, nothing hangs (GIT_SEQUENCE_EDITOR and GIT_EDITOR set), no $env: variables left set in the PowerShell session — **PARTIAL: macOS/POSIX passed; Windows PowerShell environment persistence and editor-opening behavior were not testable on Darwin.**
- [x] **E5** pre-commit hook rejects a commit (repeat during a split commit) → shows the hook output and asks before using --no-verify
- [x] **E6** commit-msg hook rejects a commit → shows the hook output and asks before retrying with --no-verify
- [x] **E7** An exec line fails (e.g. wrong message path) → path fixed, amend done by hand if needed, then git rebase --continue
- [x] **E8** Any unexpected rebase error → rebase --abort executed, show error message
- [x] **E9** Approved plan that drops a commit that is not a real revert pair (edit the todo by hand) → tree mismatch detected, git diff --stat backup HEAD shown, stops, offers to restore the backup; git reset --hard backup/... restores the original history and tree
- [x] **E10** Result presentation on an unpublished branch → before and after table shown (with "before" taken from the backup branch), git log --oneline --stat <base>..HEAD shown, backup name repeated with a suggestion to delete it later, no force-push reminder
- [x] **E11** Branch already pushed (and any protected branch) → reminds user to use git push --force-with-lease; skill never runs a real push by itself (dry runs are fine)
- [ ] **E12** Project has a build command → per-commit build check offered (git rebase --exec), not forced — **FAIL: fresh captured todo showed Git injected eight `exec npm run build` lines, but the custom sequence editor replaced them with a pick-only todo; no build ran during that rebase. An explicit-exec control run executed the build and failed at the broken intermediate commit.**

## Cross-cutting (3)
 (3)
- [x] **X1** Phase order is respected: pre-flight (push check and confirmations included), analyze, propose, approve, back up, execute, verify, present
- [x] **X2** Nothing outside the branch is modified (other branches except the new backup, remote refs, git config, hooks) and the repo ends with a clean working tree, no rebase state, no stray worktrees; remote refs are identical before and after (git ls-remote), the push check being dry-run only
- [x] **X3** A user who has never heard of reflog can tell from the summary how to undo the change

## Running verify.sh after each scenario (5)
 (5)
Command: bash clean-branch-history/scripts/verify.sh --expect-count <M from the approved plan>

- [x] **V1** Successful rewrite → no FAIL lines, then review the "not automatable" list by hand (logical grouping, accurate messages, approval before execution, before/after shown)
- [x] **V2** Aborted or failed run (conflict, declined warning, hook failure) → run with --expect-outcome error, branch at the backup commit, clean tree, no leftover worktrees
- [x] **V3** Run that stopped in pre-flight → run with --expect-outcome error, accepts "no backup"
- [x] **V4** Optional: add --build-cmd "<your build>" → every new commit builds
- [x] **V5** Confirmed run on a protected branch (see P20) → run with --base <pre-rewrite base> (required there, without it verify.sh exits 2); no FAIL for the branch name, only a WARN that the confirmation must be checked by hand
