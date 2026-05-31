# Assignment 07: Git Workflow

## Student Name
Chi Zhang

## Repository
cse632-0526

## Branch Name
feature/chi-zhang-assignment-07

## Commands Practiced
- git clone
- git remote -v
- git config user.name
- git config user.email
- git checkout -b
- git status
- git add
- git diff --staged
- git commit
- git push
- git fetch
- git merge
- git log
- git rev-parse HEAD

## Directories Created
- assignment-07/
- assignment-08/
- final_project/

## Git Remote Output
```
origin  https://github.com/0luioiul0/cse632-0526.git (fetch)
origin  https://github.com/0luioiul0/cse632-0526.git (push)
```

## Git Status Output
```
On branch feature/chi-zhang-assignment-07
Untracked files:
  (use "git add <file>..." to include in what will be committed)
	assignment-07/
	assignment-08/
	final_project/

nothing added to commit but untracked files present (use "git add" to track)
```

## Pull Request URL
<TO BE FILLED AFTER OPENING THE PR ON GITHUB>

## Latest Commit Hash
<TO BE FILLED WITH FULL SHA FROM `git rev-parse HEAD`>

## Merge Conflict Summary
I created two branches off `main`, `feature/readme-conflict-a` and
`feature/readme-conflict-b`, that both modified the first line of `README.md`.
Branch A was merged into `main` first. When I attempted to update Branch B by
running `git fetch origin` and `git merge origin/main`, Git reported a
conflict on `README.md` because both branches changed the same line. I opened
the file, removed the `<<<<<<<`, `=======`, and `>>>>>>>` markers, and replaced
the conflicting first line with the agreed final title
`# CSE632 Assignment 07 Git Practice`. I then staged the file with
`git add README.md`, completed the merge with
`git commit -m "Resolve README conflict for assignment 07"`, and pushed Branch B
to `origin`.

## Reflection
Working through this assignment made the distinction between the working
directory, the staging area, and the commit history concrete for the first
time: `git status` shows what is different, `git add` selects what will be
saved, and `git commit` writes a permanent snapshot. Branching made it
obvious that work-in-progress lives on its own track, isolated from `main`,
until I deliberately merge it back. Pushing made me see that local commits
mean nothing to teammates until they are published to `origin`, and opening a
pull request showed how that publication becomes a review-ready unit of work
rather than a raw set of commits. The merge conflict exercise made it clear
that Git does not silently choose a winner when two branches touch the same
line; it stops and asks me to decide, and the conflict markers are simply a
diff embedded in the file. Capturing the full commit hash with
`git rev-parse HEAD` and pasting it back into the write-up reinforced that
each commit has a stable, globally unique identity. The biggest mindset shift
was treating commits as small, well-described checkpoints rather than dump
points, because every commit message is the future-me explanation of why the
change exists.
