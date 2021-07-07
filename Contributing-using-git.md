This page is intended at detailing the flow of contribution. Git is sometimes a complicated flow thus we detail here some processes that can be useful when contributing.

# How to contribute?

First, you need to fork the repository you want to contribute in. To do so, use you favorite git manager such as GitLab or GitHub and import the existing repository.

You can then clone your repository locally, and work in it the way you want. However, if you intend at contributing to the original repository, you must ensure your changes are fast-forward regarding the `main` branch.

When you're satisfied with a change and want to contribute it to the main repository, you must fill a merge request.

# How to synchronize my own repository with the original?

The original repository is likely to be changed during the time you develop, or between two contributions of yours. You'll then need to synchronize your fork with the original repository.

To do so, you must add the original repository to your local copy. For example, if you're working with the `Core` repository:

`git remote add owntech https://gitlab.laas.fr/owntech/power-api/core.git`

You can then pull the changes (you can omit the `--rebase` parameter if you didn't make any changes yet):

`git pull --rebase owntech main`

Finally, to synchronize your own repository (assuming it is called `origin` in your remote list), type:

`git push origin main`

# Wow, this seems complicated! Is there another way to do?

A simpler way to do would be to work on a branch different from `main` on your own fork.

At the time your code is stable, pull the `main` branch from the original repository:

`git pull owntech main`

Then import all the code from your branch to the `main` branch, commit and push to your own repository. You can then prepare a merge request.