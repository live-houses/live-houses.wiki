## Context

Did you remember that git utopia where every member has **its own branch**, push code, merge it into main and continue working on more features?

We are not doing that, at all. In fact, nobody does that. What real projects usually do is that they setup a Git Branching strategy (also called a Branching Workflow). There are several strategies documented out there, such as:

- [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow): work is made with `feature` branches and merged to the `develop` branch. After some features, a `release` branch is created, prepared, and merged into `main`. There is an error in production? A `hotfix` branch arises from `main` and get merged directly to both `main` and `develop`.
- [Trunk-based development](https://trunkbaseddevelopment.com/): avoids long-live branches. Developers collaborate on a single branch called 'trunk' (main), usually with techniques like pair programming. Other branches are short-lived so they don't produce any conflicts.
- [GitHub flow](https://docs.github.com/en/get-started/quickstart/github-flow): a general-purpose workflow based on: branch creation, changes, pull request, feedback, revision/conflict resolution, and finally merge. All done taking full advantage of the GitHub platform.
- [GitLab flow](https://about.gitlab.com/topics/version-control/what-is-gitlab-flow/): It's based on DevOps pipelines integrated directly into GitLab. There are two feedback loops: The inner loop (for each change) and the outer loop (for the whole application itself).
- [Ship/Show/Ask](https://midu.dev/ship-show-ask-estrategia-git/): quite simple and controversial strategy where, depending on YOUR OWN criteria, you choose when to commit directly to main (Ship), whether to run the CI checks or not (Show), or when to wait for feedback by opening a PR (Ask).

Basically, every strategy is a set of rules, integrations and automations. If you are working alone, you don't really need them, as they are intended to avoid conflicts, facilitate communication, integrate CI/CD pipelines, and ship changes faster so they don't interfere with the rest of the team.

## What strategy we'll be using?

See [Livehouse development](https://github.com/live-houses/live-houses/issues/3) for context.

After a heated and productive reasoning, and based on our goal to make an issue-oriented software development, we end up choosing the **Trunk-based development strategy**.

<p align="center">
<img src="https://github.com/live-houses/live-houses/assets/98111143/6d3fa3a7-447c-46dc-a9df-d29ab9656eda" width="400" />
<p align="center"><small>Figure 1: Trunk-based development rationale</small></p>
</p>

### Motivations for choosing the Trunk-based strategy

- We don't really need complex release pipelines and CI/CD. Once the project is stable, there will be very few software updates.
- We want to take advantage of pair and mob programming sessions.
- We prefer to keep tasks short-lived and manageable.
- We want to avoid merge conflicts as much as possible.
- We want to always be able to release and test our software.
- We closely work with each other, and develop confidence within the team members.
- Each new solved task is a potential new release!

So we will end up with the following branching

<p align="center">
<img src="https://github.com/live-houses/live-houses/assets/98111143/a9ce64d2-8881-45be-85a9-8c3b9765ee41" width="700" />
<p align="center"><small>Figure 2: Trunk-based development branching diagram</small></p>
</p>

Here you can see the concept of short-lived branches in action. They are intended to be fast-reviewed and merged directly to `main` through a Pull Request. After merge has been done, that branch can be safely deleted.
