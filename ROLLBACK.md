# Rolling back solar-quote-form-data

Restore points are annotated tags named `stable-YYYY-MM-DD` on `main` (a second one on the same day gets `-2`). Each one has a GitHub Release that says what it contains and which checks passed. The newest Release marked Latest is the default place to go back to. Never move or delete a stable tag.

```bash
git fetch origin --tags
git tag --list 'stable-*'                 # restore points
git show <tag> --stat                     # what a restore point contains
git diff <tag> origin/main                # what changed since
```

## Make a restore point

Only when the owner asks, and only after the checks in AGENTS.md pass on that exact commit:

```bash
git tag -a stable-YYYY-MM-DD <sha> -m "<one line>"
git push origin stable-YYYY-MM-DD
gh release create stable-YYYY-MM-DD --verify-tag --title "Stable YYYY-MM-DD" --notes "<what is in it, checks that passed>"
```

## Go back: roll forward on main, never force-push

Open a normal pull request that puts main's files back to the tag:

```bash
git switch -c rollback/<tag> origin/main
git restore --source=<tag> --staged --worktree -- .
git commit -m "Roll back to <tag>"
git push -u origin rollback/<tag>          # open a pull request; the owner merges it
```

To undo one bad pull request instead, use `git revert <merge-sha>` on a new branch and open a pull request the same way.

## What a rollback also changes

GitHub Pages serves the proposal page from `docs/` on `main`, so merging the rollback pull request puts that page back too. The checker's output fields feed podio-lab's import, so if a rollback changes them, roll podio-lab back to a matching point as well.
