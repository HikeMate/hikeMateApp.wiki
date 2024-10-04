Coding is fun. But as Sartre once said

> Hell is other people.

Sources tell he said this after a colleague of his pushed terrible commits to the `main` branch without doing a PR first.

The goal of this wiki page is to have all team members of the same page when it comes to how things should be named or done.

1. [General development workflow](#general-development-workflow)
2. [Branch naming convention](#branch-naming-convention)
3. [How to write a PR](#how-to-write-a-pr)
4. [Conflicts resolution](#conflicts-resolution)

## General development workflow

When working on Hike Mate, no code is to be directly pushed to the `main` branch. The `main` branch is the last stable version of the code, where everything needs to be merged eventually.

The general workflow of creating a feature/fix for Hike Mate is

1. Create a new branch (see [naming convention](#branch-naming-convention))
1. Work on that particular feature or fix on the branch. **Only changes relative to that feature should exist on the branch.** To add changes related to another fix or feature, create yet another branch.
1. Write tests. Note that CI checks will not pass under 80% code coverage. For bug fixes, write regression tests.
1. Once ready, push a first version of the feature/fix to GitHub
1. Open a Pull Request (PR) from the created branch to `main`
1. Ask someone to review the PR (selecting the person to ask is a process that still needs to be discussed internally)
1. Answer the reviewer's comments and perform appropriate changes until the PR is approved
1. Once the PR is approved, the person who created it can merge it. **Do not simply merge, use squash and merge** so that a single commit is added to `main`.

## Branch naming convention

> [!NOTE]
> This section has to be updated. Meanwhile, keep in mind that the branch naming is **not with initials anymore**. In the latest meeting, it was decided that branches shall be named with a similar convention as for [Git commits](https://www.conventionalcommits.org/en/v1.0.0/). Basically, the branch name is prefixed by a type of change (`fix`, `feat`, `test`, ...), followed by a `/` character and then a descriptive name of what the branch is about.
>
> For example, if someone wants to work on a sign-in screen, he might create a branch named `feat/sign-in-screen`. `feat` is the type (see accepted types in the [Git commits](https://www.conventionalcommits.org/en/v1.0.0/) convention), and `sign-in-screen` is a short, descriptive name of what code the branch will hold.
>
> The developer is free to choose the description, meeting those criteria:
>
> - The name is all lowercase (no uppercase letters in the branch name)
> - The only separator used is `-` (no spaces, underscores, ...)

## How to write a PR

Opening a PR with a quick title and no message shall not be accepted, except for very simple PRs where what was done and how it was done is obvious to anyone reading the changes.

Most of the time, the changes are not obvious, hence, the person that creates the PR shall provide:

- A descriptive title
- A summary of **what** the end goal was (for example: *Adds a sign-in screen and redirects to the overview screen once the user is logged-in*)
- A summary of **how** the end goal was achieved (conceptually). The objective of this section should be to ease the review process. The reviewer should have a high-level idea of what sections were changed and what each section is meant to do.
- Details about the **how** if relevant.

## Conflicts resolution

Because the software is getting more and more complex as the time passes, PR might get harder to merge when several people are working in the same area.

When a Git conflict occurs, it shall be resolved together by:

- The person who wrote the PR
- The person who wrote the code that conflicts with the PR. In case of several conflicts, several people might need to review the resolution, each reviewing the part they wrote that conflicts with the PR.
- The person that is assigned to review the PR.
