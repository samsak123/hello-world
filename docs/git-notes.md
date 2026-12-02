# Git and GitHub study notes

These notes summarize exercises completed during the internship practice on December 2, 2026.

## Local Git workflow

Git stores commits as snapshots of a project. The working tree holds files being edited, the index holds the next proposed snapshot, and the repository stores commits. This distinction explains why `git diff` and `git diff --cached` can show different results.

| Command | What I used it for |
| --- | --- |
| `git init` | Start a local repository |
| `git status` | See untracked, modified, and staged files |
| `git add` | Stage a selected change |
| `git diff` | Inspect an unstaged change |
| `git diff --cached` | Inspect the staged change |
| `git commit` | Record a snapshot with a useful message |
| `git clone` | Copy a repository and its history |
| `git pull` | Fetch and integrate a later commit |

In the local exercise, I committed a C source file, changed its greeting, compared the change before and after staging, cloned the repository, then pulled a new directory into the clone.

## GitHub flow

The [Hello World pull request](https://github.com/samsak123/hello-world/pull/1) demonstrates a short-lived `readme-edits` branch, a focused README commit, inspection of the changed file, and a merge into `main`. I deleted the branch after merging it.

## Fork and pull request

The [Spoon-Knife fork](https://github.com/samsak123/Spoon-Knife) contains a change proposed to the upstream project in [pull request #42570](https://github.com/octocat/Spoon-Knife/pull/42570). The upstream pull request is open and has not been merged.

## Further reading

- Scott Chacon and Ben Straub, *Pro Git*, second edition, especially chapters 1–3, 5, and 6.
- Jae Woo Lee and Stephen A. Edwards, *Git Tutorial*, Columbia University.
- The ten supplied GitHub Guides, particularly *Hello World*, *Git Handbook*, and *Mastering Markdown*.
