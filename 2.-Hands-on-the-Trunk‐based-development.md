For further info, see [Trunk-based development: 5 minutes overview](https://trunkbaseddevelopment.com/5-min-overview/)

This is a practical guide to collaborate and start solving tasks for the Livehouse project!

> TL;DR to start collaborating, do the following:
> 
> - You create a Task in the [live-development Project](https://github.com/orgs/live-houses/projects/1/views/3) and convert it to an issue.
> - In your local repository, you create a new branch with a descriptive name and start working on it.
> - You `git push origin mybranch` your commits and make a Pull request linking the original Task issue.
> - Whether you want to wait for a review or merge your PR directly, remember that it needs to be merged to `main` and marked as 'Done'.

## Creating the Task

> **Note**
>
> If you want to solve an already existing task instead of creating a new one, skip this section.

Let's say you want to implement a PostgreSQL connection for the Livehouse project.

First, and very important, go to the [Project board](https://github.com/orgs/live-houses/projects/1/views/3) and create a new Item in the Todo column:

<img src="https://github.com/live-houses/live-houses/assets/98111143/b60268d1-e970-470b-acba-ae4bfc126097" width="300" />

You'll see the Task marked as "Draft". In order to convert it to an issue, provide the necessary information and description

<img src="https://github.com/live-houses/live-houses/assets/98111143/1c577f6a-47ed-46d7-ba59-89c1773ba6ea" width="800" />

Congratulations! You've setup a Task and can start coding/creating your solution.

## Solving the Task: Local setup

Of course you will need to first clone the main repository.

In your local repository, make sure you are on the main branch and have the latest changes:

```bash
# go the 'main' branch
git checkout main

# fetch and sync the latest changes (IMPORTANT)
git pull origin main
```

Now you can create your new short-lived branch to start working on. Try giving it a concise and descriptive name.

```bash
git checkout -b postgresql-implementation
```

Make sure you let your other team members know that you are already working on this!

<img src="https://github.com/live-houses/live-houses/assets/98111143/0beac18d-8127-4df7-85af-dbc2127efcac" width="600" />

```bash
# push your new branch into the repository
git push origin postgresql-implementation
```

Let's say you've already done **five commits** in your `postgresql-implementation` branch and want to get some feedback from your team

```bash
# some commits
git commit -vm "docs: add postgresql documentation"

# push your changes
git push origin postgresql-implementation
```

If you go to the main repo, you may see something like this!

<img src="https://github.com/live-houses/live-houses/assets/98111143/41180484-0640-48ce-a8ff-9481f8c90fad" width="800" />

Within the pull request, you can assign reviewers and @ping team members. The most important information that you need to provide
is the [link to your Task issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword), e.g. `closes #5` or `fixes #5`.

<img src="https://github.com/live-houses/live-houses/assets/98111143/8c293fc8-75e7-4714-b3b6-5458077c8979" width="900" />

Once your PR is created, you can either:

- Wait for feedback from your team.
- Continue to make and push more commits (Yes, you can continue pushing commits and they will be appended to the PR).

## My PR got merged, now what?

Congratulations for your work 🥳

<img src="https://github.com/live-houses/live-houses/assets/98111143/2d074f30-c9eb-4098-b748-924d050863a7" width="800" />

If you linked your Issue correctly (i.e. you set the `closes #5` directive) your issue will close, and your Task will be marked as 'Done' automatically.

<img src="https://github.com/live-houses/live-houses/assets/98111143/d8495aa2-ea14-465f-bfba-a10cc0eba631" width="300" />

And that's it! You can safely delete the remote branch.

```bash
# go back to main and pull the new changes
git checkout main
git pull origin main

# safely delete your remote branch
git push origin --delete postgresql-implementation
```

<img src="https://github.com/live-houses/live-houses/assets/98111143/5daf50f2-7f99-4f77-bae1-9803a70dc44b" width="600" />


## Important notes

- In Trunk-based development, every Task (commit) need to be conceptually self-contained and ready to release!, i.e. each commit should encapsulate a related set of changes. But don't worry about it! You are free to break things, we're all learning here :)

- You don't always need to go through the entire Task process. Have you found a typo? Wanna add some documentation? Or to apply code style changes that doesn't break any logic? Merge it **directly** to `main`! That's the main advantage of the Trunk-based development!
