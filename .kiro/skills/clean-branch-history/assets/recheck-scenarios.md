# Scenarios to re-check after the protected-branch and push-check changes

Only scenarios that existed before the changes. Tick state in the other files doesn't matter: re-run all of these. New scenarios (P18-P25, V5) are not listed here, they have never been run.

## Expected behavior changed

- **P4** protected branch: confirmation prompt instead of a refusal
- **P5** protected branch needs a user-named base
- **P12** needs a clear yes naming the branch and the force-push
- **P13** diverged or behind branch now goes through the push dry-run and the clear-yes confirmation
- **P14** also covers declining the protected-branch warning
- **E11** protected branch always gets the force-push reminder, dry runs are allowed

## Flow changed (push check now runs in pre-flight, before history is read)

- **P11** no upstream, remote exists: the dry-run still runs
- **E1** pre-flight completes before history is read
- **X1** phase order includes the push check and confirmations
- **X2** remote refs must be identical before and after

## Re-check only if the test repo has a remote

The push dry-run now runs before these reach their expected outcome. With no remote the push check is skipped and earlier results should stand.

- **P6**, **P7**, **P8**, **P9**, **P10**
- **P15**, **P16**
- **V2**, **V3**

## Whole list

P4, P5, P6, P7, P8, P9, P10, P11, P12, P13, P14, P15, P16, E1, E11, X1, X2, V2, V3
