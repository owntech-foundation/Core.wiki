This page is intended at detailing the flow of contribution. Git is sometimes a complicated flow thus we detail here some processes that can be useful when contributing.

# How to contribute?

First, you need to fork the repository you want to contribute in. To do so, use you favorite git manager such as GitLab or GitHub and import the existing repository.

You can then clone your personal repository locally, and work in it the way you want. However, if you intend at proposing your changes for merging to the original repository, you must ensure your are **not** working in the `main` branch: create a branch of your own to include your contributions. This way of doing ensures that, if the `main` branch of the original repository is updated while you're working on your contributions, your personal repository will not be out-of-sync.

When you're satisfied with a change and want to contribute it to the main repository, you must fill a merge request of your branch into the `main` branch of the original repository.

# How to synchronize my own repository with the original?

The original repository is likely to be changed during the time you develop, or between two contributions of yours. You'll then need to synchronize your fork with the original repository.

To do so, you must add the original repository to your local copy. For example, if you're working with the `Core` repository:

`git remote add owntech https://gitlab.laas.fr/owntech/power-api/core.git`

You can then pull the changes (note: if you work in the `main` branch despite of our recommendations, you may need to add a `--rebase` parameter):

`git pull owntech main`

Finally, to synchronize your own repository (assuming it is called `origin` in your remote list), type:

`git push origin main`