<div align=right>
<b>English | <a href="https://github.com/PaddlePaddle/FlyCV/wiki/%E5%B7%A5%E4%BD%9C%E6%B5%81">简体中文</a></b>
</div>
<hr>

The detailed workflow for contributing code is described below.

### :footprints: Step 1: Sign into GitHub

First, sign into your GitHub account. If you don't have an account yet, just [create one](https://github.com/).

<br>

### :footprints: Step 2: Fork the repository

Go to the [FlyCV](https://github.com/PaddlePaddle/FlyCV) repository, fork it by clicking the `Fork` button in the upper right corner.

<img width="50%" src="https://github.com/PaddlePaddle/FlyCV/blob/develop/docs/assets/github_fork.png" />

Then a forked repository will appear on your profile page.

<img width="50%" src="https://github.com/PaddlePaddle/FlyCV/blob/develop/docs/assets/forked_repository.png" />

<br>

### :footprints: Step 3: Clone the fork

Use the `git clone` command to copy the forked repository to the local.

<br>

### :footprints: Step 4: Checkout a new branch & contribute code

For daily works like adding a new feature or fixing a bug, please open your feature branch before coding:

```
git checkout -b my-work
```

We use the `pre-commit` to check the code style. Before your first commit, please install [pre-commit](http://pre-commit.com/) by running the following commands:

```
pip install pre-commit
cd FlyCV
pre-commit install
```

<br>

### :footprints: Step 5: Set the upstream repository for synchronizing
For easy synchronization of the original repository, use the following command to add the upstream repository.

```
cd FlyCV && git remote add upstream https://github.com/PaddlePaddle/FlyCV.git
```

Before coding, it's a good practice to first synchronize your local repository with the project repository. Use `git pull upstream develop` to pull any changes from the develop branch of the upstream into your local repository.

<br>

### :footprints: Step 6: Create pull request

Push your changes to your fork repository by using `git push origin <branch name>`. 

Return to your fork on GitHub, You can see a highlighted area that displays your recently pushed branch:

<img width="80%" src="https://github.com/PaddlePaddle/FlyCV/blob/develop/docs/assets/highlight-pull-request.png" />

Click the `Compare & pull request` button to create pull request, and then just waiting for the review.


