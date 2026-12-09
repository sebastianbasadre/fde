# Releasing

**A product made from this template replaces this file** with its own: branches, review and release commands, the steps its owner keeps (`release-gate`).

## Publishing this template

Pushing to GitHub `sebastianbasadre/fde` is the release (the private remote is not; there is no production ledger): strangers clone its `main` and install from it. What goes out is always **one reviewed commit on top of the public tip**, so private history never goes with it.

1. **Fetch the public tip:** `git fetch --no-tags https://github.com/sebastianbasadre/fde.git main`; `<public>` is `FETCH_HEAD`'s commit. A failed fetch or a missing `main` stops the release: a deleted `main` is the owner's to restore. Bring its changes since the last release into the private copy first; if it moves later, start again.
2. **Build the outgoing commit** from the working folder, untracked files included: in a temporary index (`GIT_INDEX_FILE`), `git read-tree HEAD`, `git add -A`, `git write-tree`; then `git commit-tree <tree> -p <public>`, with both `GIT_AUTHOR_*` and `GIT_COMMITTER_*` set to the public identity.
3. **Work from a detached worktree of it**, outside the repository; in `git diff --no-relative --stat <public> <outgoing>`, every file is one you mean to publish.
4. **Check** with the public tip's script: `git show <public>:scripts/check_budgets.py` into a temporary file, run with `--root <worktree>`; read the exit code. If the candidate changes `budgets.json`, write `git show <public>:budgets.json` over `<worktree>/budgets.json`, run again, then `git -C <worktree> checkout -- budgets.json`: that run may fail; it names the limits to disclose in the brief and the go request.
5. **Leak check, before any reviewer reads it:** `git cat-file commit <outgoing>` (both identities and the message), `git diff --no-relative --no-ext-diff --no-textconv --text <public> <outgoing>`, and every binary the stat names opened by hand: no secret, private path, host name or personal address.
6. **Review** that commit in that worktree, `--subject "<outgoing>^!"`, until the bar holds (`independent-review`). A fix means a new commit from step 2 and a new round.
7. **The owner's go**, which covers only a commit a clean round read.
8. **Push only that SHA**, once `git rev-parse <outgoing>^` prints `<public>`: `git push --no-follow-tags --force-with-lease=refs/heads/main:<public> https://github.com/sebastianbasadre/fde.git <outgoing>:refs/heads/main`. The lease refuses unless `main` is still `<public>`, deleted included; a refusal restarts at step 1. The lease is a force: the parent check is what keeps it a fast-forward.
9. **Verify:** `git ls-remote` answers `<outgoing>`, and a fresh clone's tree is its tree.
