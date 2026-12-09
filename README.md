# Git merge and rebase demo

Kali, Arun, Kumar, Priya, Ravi, Suresh, and Divya each add and then update a
text file. Each developer starts from the same demo setup commit and works
on a separate branch and file, so the changes integrate without conflicts.
Kali creates the demo setup on top of the repository's original commit.

## Create the feature branches

Create all seven branches from the setup commit before integrating any of
them. For example, starting at the setup commit on `main`:

```sh
git branch feature/arun main
git switch feature/arun
# Create arun.txt.
git add arun.txt
git -c user.name=Arun -c user.email=arun@example.com commit -m "[Arun] Added feature file"
# Edit arun.txt.
git add arun.txt
git -c user.name=Arun -c user.email=arun@example.com commit -m "[Arun] Updated feature file"
```

## sample-merge

Integrate the branches into `main` in team order. For example:

```sh
git switch main
git -c user.name=Arun -c user.email=arun@example.com merge --no-ff feature/arun -m "[Arun] Merged feature branch"
```

Each merge creates a two-parent commit. The graph shows where each branch
split off and where it joined `main`. The feature commits keep their
original IDs.

## sample-rebase

Use the same order. Before integrating each branch, rebase it onto the
current `main`. For example:

```sh
git switch feature/arun
git -c user.name=Arun -c user.email=arun@example.com rebase main
git switch main
git merge --ff-only feature/arun
```

Rebase replays the feature commits when `main` has advanced. The commits
keep their authors and messages and get new IDs when replayed. Kali goes
first, so Kali's branch already starts at the tip of `main`. The
fast-forward moves `main` to the tip of each branch without a merge commit.

## Compare the results

```sh
git log --graph --oneline --all --decorate
```

Both repositories end with the same files and all 14 feature commits on
`main`. Look for seven merge commits in `sample-merge` and a single line
of commits in `sample-rebase`. The feature branches are kept in both
repositories.
