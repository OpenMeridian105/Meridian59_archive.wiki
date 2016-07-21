## Table of Contents
* [What is git/GitHub?](#what-is-gitgithub)
* [Initial Setup](#initial-setup)
* [Using GitHub](#using-github)

## What is git/GitHub?
[git](https://en.wikipedia.org/wiki/Git_%28software%29) is a 'version control system' used in software development, which provides us with the tools to easily make changes to the Meridian 59 'repository' (the code listing you see on the [OpenMeridian105 GitHub page](https://github.com/OpenMeridian105/Meridian59)). It also provides us with a history of all the changes made, further simplifying development on the game.

GitHub provides web hosting for git repositories, giving us a central location where changes to the code can be seen and discussed. It has powerful features such as [Pull Requests](https://github.com/OpenMeridian105/Meridian59/pulls), which is where contributors can submit changes to the game and [Issues](https://github.com/OpenMeridian105/Meridian59/issues), where anyone can submit ideas and bug reports.

These services combined allow all people interested in working on the game to keep an updated local (on your own computer) copy of the Meridian 59 repository, to work on code changes or new rooms/graphics in branches, and to submit and share changes easily. When describing the use of the two services to work on the game, the terms 'git' and 'GitHub' are often used interchangeably.

## Initial Setup
### Create a GitHub account
If you haven't done so already, create an account from the [GitHub homepage](https://github.com).
### Download the GitHub software
To easily work with code repositories on your own computer (also known as working 'locally') you need software to run the git commands to create new branches, upload changes to GitHub and update your local copy of the codebase. The preferred software (and the one this guide assumes you will be using) is [GitHub Desktop](https://desktop.github.com/). Download and install this.
### 'Fork' the repository
You need to obtain a copy (which we call a fork) of the repository on your own GitHub account. To do this, go to the [OpenMeridian105 Meridian 59 repo page](https://github.com/OpenMeridian105/Meridian59) and click the `Fork` button in the top-right corner of the page.
### 'Clone' the repository
Next you need to download the repository. This is done from your own GitHub account page (i.e. https://github.com/your_username/Meridian59). Click on the `Clone or download` button, then click `Open in Desktop`. The GitHub Desktop software will then download the repository.
### GitHub Desktop configuration and intro to the command line
When the repository download is complete, GitHub Desktop should should you a window similar to this:
<p align="center">
   <img src="http://i.imgur.com/HQpII9Z.png" width="512">
</p>

There are two settings that most users will want to modify:
- The text editor GitHub Desktop will open for editing commit messages.
- The web address of other GitHub repositories (apart from OpenMeridian105) to send or download changes.

To change these, open a GitHub shell (command line prompt) using the gear icon in the top-right hand corner of the GitHub Desktop window:
<p align="center">
   <img src="http://i.imgur.com/5mArZFy.png" width="512">
</p>

You should be presented with a command prompt like this:
<p align="center">
   <img src="http://i.imgur.com/FuoiRzI.png" width="512">
</p>

The screenshot shows an important visual feature - the name of the current 'branch', shown in the above screenshot in light blue (branch name develop). You will use the command prompt for many useful git functions in the future, so take note of how to open it.

#### Changing the default text editor
The default text editor for GitHub Desktop is Vim, which many users may be unfamiliar with. You can switch this to any text editor, but the recommended one is [Notepad++](https://notepad-plus-plus.org). To switch to this editor, download it first if you do not already have it, then paste the following command in the command prompt and press enter:

`git config --global core.editor "'C:/Program Files (x86)/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"`

If you installed Notepad++ somewhere other than the default directory, or are on a 32-bit version of Windows, you will need to edit the location of Notepad++ in the above command. For more information on setting editors in GitHub, this [StackOverflow answer](http://stackoverflow.com/questions/10564/how-can-i-set-up-an-editor-to-work-with-git-on-windows) is the most helpful resource I've found so far.

#### Setting up links to other GitHub repositories
The following screenshot shows the result of running the git command `git remote -v` which will show you which GitHub repositories you already have shortcuts set up for:
<p align="center">
   <img src="http://i.imgur.com/AN1N7Ex.png" width="512">
</p>
The defaults you are likely to have on setup are `origin`, which should point to your own GitHub account page, and `upstream` or `OpenMeridian105`, which should point to the main 105 repository (shown as `upstream` in the screenshot).

You can add other repositories using the following command (shown with the server 112 repo as example):
`git remote add Server112 https://github.com/Arantis/Meridian59_112.git`

For more information on adding remotes, GitHub has a [help page on the subject](https://help.github.com/articles/configuring-a-remote-for-a-fork/).

## Using GitHub
The most important feature of git are its `branches`, and this is often the most difficult part of git to fully understand. Branches can be viewed as copies of the repository that can have changes made to them, without affecting other copies (i.e. other branches) of the repository. The Meridian59 repository you cloned to your computer should already have several branches, and two of these are very important:
- The `master` branch

The master branch is the version of the code that is currently running on 105. This is always as stable as possible, and is only updated by merging hotfixes or during patches when the `develop` branch is merged into it.
- The `develop` branch

The develop branch is the 'main' branch of the repo, and when you go to the OpenMeridian105 repo page, this is the branch displayed by default. This branch is (as the name suggest) where development on the game occurs. All Pull Requests (except for pre-approved hotfixes) should be targeted at the develop branch. Also when you create new branches to make changes to the game, these branches are made from the develop branch.

This process (master/develop branches, hotfixes) is similar to the [git branching model described here](http://nvie.com/posts/a-successful-git-branching-model/). 

### Keeping your local repository up to date
Whenever changes are made to the OpenMeridian105 copy of the Meridian59 repo, you will need to download these changes to your computer and then upload them to your GitHub repo. It is possible to do this through the GitHub Desktop UI, but the safest way is through the Git shell command prompt (the same one opened when setting up GitHub Desktop above).

To update from the command prompt, open Git Shell from the gear icon in the top-right of the GitHub Desktop UI. From the command prompt, make sure you are on the correct branch (develop to update from the main develop code, master to update from the production 105 code). You can change branches using the command `git checkout branchname`, so to switch to the `develop` branch you would type `git checkout develop`.
<p align="center">
   <img src="http://i.imgur.com/a4dc4MH.png" width="512">
</p>

To 'pull' the changes from the OpenMeridian105 repository's copy of the develop branch to your local develop branch, use the command `git pull upstream develop`. Note that if you have the 105 repo saved under a different shortcut (i.e. not `upstream`) you will need to swap upstream for whatever your link is. You can see a listing of these with `git remote -v`.

To 'push' the changes to your GitHub account, use the command `git push origin develop`. All the commands are shown in the following screenshot:
<p align="center">
   <img src="http://i.imgur.com/loQrMWF.png" width="512">
</p>

To update your `master` branch, the same commands are used except with `develop` replaced with `master`, so checkout the master branch using `git checkout master`, followed by `git pull upstream master` and `git push origin master`.
<p align="center">
   <img src="http://i.imgur.com/XLdSLNH.png" width="512">
</p>