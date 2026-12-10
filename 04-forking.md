---
title: "Forking the *Using High-Performance Computing Systems* Repository"
teaching: 13 # teaching time in minutes # FIXME
exercises: 2 # exercise time in minutes # FIXME
---

:::::::::::::::::::::::::::::::::::::: questions 

- Why might an instructor need to fork the lesson repository?
- How can an instructor prepare and maintain a customized fork?
- How can an instructor contribute changes from a customized fork to the official repository?

::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: objectives

- Explain when a separate fork of the lesson repository is needed.
- Configure a local clone with `origin` and `upstream` remotes.
- Create a feature branch based on the official repository.
- Use cherry-picking to prepare a self-contained upstream contribution.
- Describe how to submit changes through a GitHub pull request.

::::::::::::::::::::::::::::::::::::::::::::::::

## Creating a Fork

You may want to customize the lesson materials to better suit your workshop objectives and learners' needs. Create a fork of the lesson repository when you need to maintain workshop-specific changes separately from the official materials.

::::::::::::: prereq

To follow this episode, you will need:

- An active GitHub account.
- Git installed on your local machine.
- Basic familiarity with Git and the command line.

This episode assumes that you have already created a fork of the official HPC Carpentry repository on GitHub.

When you fork the lesson repository, GitHub Actions workflows may be disabled by default. To build and publish your customized lesson website, enable the required workflows and configure GitHub Pages in your fork.

::::::::::::::::::::

:::::::::: callout
Follow the instructions in the [Carpentries Handbook](https://docs.carpentries.org/resources/curriculum/lesson-forks.html) to complete this initial setup.
::::::::::::::::::

## Contributing Changes Back to Upstream Repository

Once your fork is configured, you can use its `main` branch for workshop-specific customization. Keep these changes separate from contributions intended for the official repository.

**The Carpentries** encourages community contributions to improve lesson materials through feedback and collaboration. You are welcome to propose corrections, clarifications, and other improvements to the official HPC Carpentry lesson.

The following workflow assumes that you have already forked the official HPC Carpentry repository on GitHub to your account (or another workspace/organization you have access to).
When cloning a repository, Git automatically configures a remote named `origin`, which refers to the repository from which you cloned (in this case, your fork).

The official HPC Carpentry repository must then be configured as an additional remote named `upstream`.

::: callout

The following table summarizes the Git references used in this workflow:

| Name | Description |
| ---- | ----------- |
| `main` |  The branch in your fork used for workshop-specific customizations. |
| `upstream` | The remote name associated with the official HPC Carpentry repository. |
| `upstream/main` | The remote-tracking branch representing the official repository's `main` branch, as last fetched. |
| `upstream-main` | A local branch configured to track `upstream/main`. |
| Feature branches | Local branches created from `upstream-main` for proposed contributions. |

:::

### Configure the Git remotes

First, clone your fork if you have not already done so:

```sh
$ git clone https://github.com/<YOUR_ACCOUNT_OR_ORGANIZATION>/hpc-intro.git
$ cd hpc-intro
```

::: callout
Replace `YOUR_ACCOUNT_OR_ORGANIZATION` with the GitHub username or organization name that owns your fork.
:::

Check the configured remotes:

```sh
$ git remote -v
```

You should see `origin` pointing to your fork on GitHub, which is the remote repository from which you cloned:

```output
origin	https://github.com/<YOUR_ACCOUNT_OR_ORGANIZATION>/hpc-intro.git (fetch)
origin	https://github.com/<YOUR_ACCOUNT_OR_ORGANIZATION>/hpc-intro.git (push)
```

By default, cloning your fork configures only the `origin` remote.
The official HPC Carpentry repository is not automatically configured as a remote.
We therefore need to add it explicitly as `upstream`.

### Configuring `upstream`, fetching and checking out the upstream `main` branch

Because your fork's `main` branch contains workshop-specific changes, it is not an appropriate starting point for contributions intended for the official repository.

Adding the official repository as `upstream` allows you to retrieve its latest changes independently of the customizations in your fork.

```sh
$ git remote add upstream https://github.com/hpc-carpentry/hpc-intro.git
# Verify the configured remotes
$ git remote -v
```

The expected configuration looks like:

```output
origin	https://github.com/<YOUR_ACCOUNT_OR_ORGANIZATION>/hpc-intro.git (fetch)
origin	https://github.com/<YOUR_ACCOUNT_OR_ORGANIZATION>/hpc-intro.git (push)
upstream	https://github.com/hpc-carpentry/hpc-intro.git (fetch)
upstream	https://github.com/hpc-carpentry/hpc-intro.git (push)
```

::: callout
In this workflow, we use `upstream` to refer to the official HPC Carpentry repository and retrieve its changes.
We use`origin` to refer your own fork, where you can publish your contributions.
Do not push directly to the official repository.
:::

Fetch the latest branches and commits from the official repository:

```sh
$ git fetch upstream
```

Fetching from `upstream` retrieves the latest branches and commits from the official repository and updates your local remote-tracking references without changing your working branches.

With access established via `upstream`, create a new local tracking branch (e.g., `upstream-main`) based on the official repository's `main` branch:

```sh
# `-c`: `--create` flag
# Optional `-t`: `--track` flag
$ git switch --create upstream-main --track upstream/main
```

The `upstream-main` branch now provides a clean starting point for preparing contributions to the official lesson repository.

### Creating a feature branch

You can then create branches containing suggested contributions intended for pull requests back into upstream using:

```sh
$ git fetch upstream
$ git switch upstream-main
$ git merge --ff-only upstream/main
# `--ff-only`: update only when the local branch can be fast-forwarded.
# This prevents accidental merge commits or divergent history.
$ git switch --create <your-new-feature-branch>
```

Periodically fetch changes from the upstream repository and fast-forward your local `upstream-main` branch to incorporate the latest official changes.
Create new feature branches from this updated baseline when preparing further contributions.
Keep your customized `main` branch separate from upstream contribution branches to prevent site-specific modifications from entering proposed upstream changes.

:::::::::: callout

The fewer modifications made to the official lesson episodes in your customized fork, the easier it is to maintain your fork.

::::::::::::::::::

### Cherry-picking modifications from your main branch

**Keeping commits focused** and **self-contained** makes it easier to select individual changes for upstream contributions.
[**Cherry-picking**](https://git-scm.com/docs/git-cherry-pick) allows you to apply a specific commit from your customized `main` branch to a feature branch based on the upstream repository.

To identify a commit to cherry-pick, first inspect the history of your customized `main` branch.

```sh
$ git switch main
$ git log --oneline
```

::: callout
The following output can change from time-to-time.
:::

```output
a1b2c3d Update head-node information
e4f516a Clarify ssh-key generation
f748a9b Add snippet on module output
...
```

Suppose commit `e4f516a` contains a clarification that would also benefit the official lesson. You can apply this commit to your upstream-based feature branch using cherry-picking.


```sh
$ git switch upstream-main
$ git switch --create <your-new-feature-branch>
```

Now you can cherry-pick the specific commit into your feature branch

```sh
$ git cherry-pick e4f516a
```

Cherry-picking creates a new commit on the feature branch. The original commit remains in your customized `main` branch.

:::::::: callout
Before cherry-picking, verify that the selected commit is self-contained and does not depend on other workshop-specific commits. If dependencies exist, include the required changes or prepare a separate self-contained commit.

Double-check that your contribution is self-contained by building the lesson material from your feature branch.
::::::::::::::::

### Submitting your contribution upstream

Once you have cherry-picked the relevant commit and verified that the lesson builds successfully, push your feature branch to your fork:

```sh
$ git push -u origin <your-new-feature-branch>
```

You can now create a pull request on GitHub to propose merging your changes into the official HPC Carpentry repository.

When creating the pull request, ensure that:

- The base repository is `hpc-carpentry/hpc-intro`
- The base branch is `main`
- The head repository is your fork
- The compare branch is `<your-new-feature-branch>`

The upstream maintainers can review your proposed changes and decide whether to merge them.


:::::: challenge

## Preparing an upstream contribution

An instructor has customized the SSH instructions in their fork's `main` branch. They identify a correction that would also benefit the official HPC Carpentry lesson.

Which approach should they use to contribute the correction without including unrelated workshop-specific changes?

1. Create a feature branch directly from the customized `main` branch.
2. Create a feature branch from an updated upstream-based branch and cherry-pick the self-contained correction.
3. Push the customized `main` branch directly to the official repository.

::: solution
The correct answer is option **2**.

An upstream-based feature branch provides a clean starting point.
Cherry-picking transfers the selected contribution without including unrelated workshop-specific changes.
:::
::::::

::::::::::::::::::::::::::::::::::::: keypoints 

- When the official lesson materials already support the workshop's Magic Castle-based HPC environment, a separate fork may not be necessary.
- Fork the lesson repository when you need to customize its materials for your workshop.
- Use `origin` for your fork and `upstream` for the official HPC Carpentry repository.
- Keep workshop-specific changes separate from contributions intended for upstream.
- Create feature branches from an updated upstream baseline.
- Use self-contained commits and GitHub pull requests to propose improvements to the official lesson.

::::::::::::::::::::::::::::::::::::::::::::::::
