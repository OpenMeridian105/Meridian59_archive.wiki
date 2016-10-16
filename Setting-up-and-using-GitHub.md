## Table of Contents
* [What is git/GitHub?](#what-is-gitgithub)
* [Initial Setup](#initial-setup)
  * [Create a GitHub account](#create-a-github-account)
  * [Download the GitHub software](#download-the-github-software)
  * ['Fork' the repository](#fork-the-repository)
  * ['Clone' the repository](#clone-the-repository)
  * [Software config and intro to the command line](#github-desktop-configuration-and-intro-to-the-command-line)
    * [Changing the default text editor](#changing-the-default-text-editor)
    * [Setting up links to other GitHub repositories](#setting-up-links-to-other-github-repositories)
* [Using GitHub](#using-github)
  * [Staying up to date](#keeping-your-local-repository-up-to-date)
  * [Creating new branches](#creating-new-branches)
  * [Committing changes](#committing-changes-creating-commits)
  * [Making a Pull Request](#making-a-pull-request)
  * [How to update your existing branches](#how-to-update-your-existing-branches)
* [Troubleshooting/Advanced topics](#troubleshootingadvanced-topics)
  * [Fixing 'merge commits' during rebasing](#fixing-merge-commits-during-rebasing)
  * [Removing accidental commits to master or develop](#removing-accidental-commits-to-master-or-develop)
  * [Moving commits from one branch to another](#moving-commits-from-one-branch-to-another)
  * [Saving work without creating a commit (stashing)](#saving-work-without-creating-a-commit-stashing)
  * [Combining multiple commits (squashing commits)](#combining-multiple-commits-squashing-commits)
  * [Listing and deleting branches](#listing-and-deleting-branches)

## What is git/GitHub?
[git](https://en.wikipedia.org/wiki/Git_%28software%29) is a 'version control system' used in software development, which provides us with the tools to easily make changes to the Meridian 59 'repository' (the code listing you see on the [OpenMeridian105 GitHub page](https://github.com/OpenMeridian105/Meridian59)). It also provides us with a history of all the changes made, further simplifying development on the game.

GitHub provides web hosting for git repositories, giving us a central location where changes to the code can be seen and discussed. It has powerful features such as [Pull Requests](https://github.com/OpenMeridian105/Meridian59/pulls), which is where contributors can submit changes to the game and [Issues](https://github.com/OpenMeridian105/Meridian59/issues), where anyone can submit ideas and bug reports.

These services combined allow all people interested in working on the game to keep an updated local (on your own computer) copy of the Meridian 59 repository, to work on code changes or new rooms/graphics in branches, and to submit and share changes easily. When describing the use of the two services to work on the game, the terms 'git' and 'GitHub' are often used interchangeably.

In addition to this guide, you can read more about git commands in the [git documentation](https://git-scm.com/doc). The git features listed in this guide (everything run from the command prompt) are just a small part of the tools available for working with git repositories. There is also a [GitHub help site](https://help.github.com/) with a specific section for [git-related topics](https://help.github.com/categories/using-git/). Reading this guide first is recommended.

Another very useful tutorial about git can be found [here](http://rypress.com/tutorials/git/index) and goes into much more depth about how git works.

## Initial Setup
### Create a GitHub account
If you haven't done so already, create an account from the [GitHub homepage](https://github.com).

### Download the GitHub software
To easily work with code repositories on your own computer (also known as working 'locally') you need software to run the git commands to create new branches, upload changes to GitHub and update your local copy of the codebase. The preferred software (and the one this guide assumes you will be using) is [GitHub Desktop](https://desktop.github.com/). Download and install this.

### 'Fork' the repository
You need to obtain a copy (which we call a fork) of the repository on your own GitHub account. To do this, go to the [OpenMeridian105 Meridian 59 repo page](https://github.com/OpenMeridian105/Meridian59) and click the `Fork` button in the top-right corner of the page.

### 'Clone' the repository
Next you need to download the repository. This is done from your own GitHub account page (i.e. https://github.com/your_username/Meridian59). Click on the `Clone or download` button, then click `Open in Desktop`. Then go to the GitHub Desktop software and verify the name and location to save the repository, and click `Clone`. The GitHub Desktop software will then download the repository. The [GitHub documentation](https://help.github.com/desktop/guides/contributing/cloning-a-repository-from-github-to-github-desktop) also has good instructions with images for this section.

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

You can verify this command worked using the command `git config --global core.editor` - it should repeat back the location you just entered.

If you installed Notepad++ somewhere other than the default directory, or are on a 32-bit version of Windows, you will need to edit the location of Notepad++ in the above command. For more information on setting editors in GitHub, this [StackOverflow answer](http://stackoverflow.com/questions/10564/how-can-i-set-up-an-editor-to-work-with-git-on-windows) is the most helpful resource I've found so far.

#### Setting up links to other GitHub repositories
To download changes from GitHub repositories from Git Shell, you need the web address of the repository. For example, the web address for this repo is `https://github.com/OpenMeridian105/Meridian59.git` (the .git is added on the end for the git software to recognise it). Rather than typing this in every time you want to download something, you can set up 'remotes' to repositories, which are essentially shortcuts you can use in place of the whole address. 

When you cloned the repo in GitHub Desktop, it should have added two shortcuts:
* `origin`, which is a shortcut to your own GitHub account's web address for the Meridian59 repo.
* A link to the OpenMeridian105's copy of the Meridian59 repo, named `upstream` or `OpenMeridian105` depending on how old your copy of GitHub Desktop is.

To see which shortcuts you have set up, you can run the command `git remote -v` from Git Shell. The following screenshot shows an example of running this command:
<p align="center">
   <img src="http://i.imgur.com/AN1N7Ex.png" width="512">
</p>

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

### Creating new branches
Whenever you want to make changes to the code, or work on a new piece of art (textures, items), or work on a new room, you will want to do this in a new branch. This provides many benefits:
- Changes on your computer are kept separate from the known working copy of the code (develop/master branches).
- You can work on several different things, keeping each in a separate branch.
- It is very easy to show your work to others, by uploading the branch.
- Git keeps a log of 'commits' you make on the branch, so you can roll back (remove) some of your changes if you make a mistake.
- Uploading your changes to your GitHub account provides an online backup in case you lose work locally, and also allows you to work on the same code from multiple computers.

Branches can be created from the GitHub Desktop UI, or from the Git shell command prompt (which will be shown here). First open the Git shell as shown above, and ensure you are on the `develop` branch. Use the command `git checkout -b branchname` to create your new branch, for example to create a new branch called test_branch, type `git checkout -b test_branch`.
<p align="center">
   <img src="http://i.imgur.com/tFgcy0Q.png" width="512">
</p>
Now you can make any changes you like to the repository (code changes, room changes, new files). Note that you should **never** make changes directly on the develop or master branches - these should always be identical to the upstream (OpenMeridian105 in this case) copies to allow you to pull updates easily. If you have made changes while still on master or develop but have not yet made the commit, you can still create a new branch and your changes will be moved to that branch.

New branches that you create will contain all the changes of the branch you create them from. For the example above, the new branch was created from the `develop` branch, thus starts off identical to that branch. If you had created the new branch from the `master` branch, it would instead be identical to `master`. Note that if you then update or otherwise change the original branch (e.g. pulling updates from the 105 repo), those changes do not get applied automatically to any branches you have created yourself, and you will need to update any created branches manually.

### Committing changes (creating commits)
When you are finished making changes on a branch, or wish to save your work (e.g. if you want to upload it) you need to create a `commit`. This is most easily done from the GitHub Desktop UI as it has a nice visual indicator of which files have been changed or added, and which ones are going to be added in the commit. This screenshot shows the UI with the commit message and description filled out:
<p align="center">
   <img src="http://i.imgur.com/UjzYF5v.png" width="512">
</p>
You can see in the file listing there are two changed files, room.kod and system.kod. The box next to system.kod has a tick, which means this file will be added to the commit, whereas room.kod will not be added (no tick). The first text box underneath the file listing has the commit message (keep this fairly short), and the second box has a larger description. To create the commit, click the `Commit to test_branch` text underneath the commit messages.

Once you have created the commit, you can upload it by clicking the `Publish` (for the first commit) or `Sync` (subsequent commits) buttons in the top-right corner of the GitHub Desktop UI. From the command prompt, the same thing can be accomplished with the command `git push origin branchname`. The branch will then be available on your online GitHub account.

### Making a Pull Request
Once you have uploaded your changes, you can submit them to the OpenMeridian105 repository (or any other fork) using the website for the appropriate repo. To do this (using 105 as an example), head to the [OpenMeridian105 GitHub page](https://github.com/OpenMeridian105/Meridian59). If you have recently uploaded your branch, you will have a new option present on the page (most likely with a light instead of dark theme, but in the same place):
<p align="center">
   <img src="http://i.imgur.com/laeN6Ye.png" width="512">
</p>
You can click on the `Compare & pull request` button to create your Pull Request (PR). Doing so will send you to a PR submission form:
<p align="center">
   <img src="http://i.imgur.com/bDfpixT.png" width="512">
</p>
If you only had a single commit, the title and description will auto-fill from whatever you wrote for the commit message/description. Otherwise, you will need to fill these out. Try to make the description as useful as possible, but not too long (bullet points are fine). You should also read the [guidelines for contribution](https://github.com/OpenMeridian105/Meridian59/blob/develop/CONTRIBUTING.md) linked on the PR submission form (or read it now) which details some specifics on how to set out code, guidelines for creating good PRs, and some details on coding in the kod scripting language. The PR submission form will also let you change the source and destination branches (and repositories) of the PR. You shouldn't usually need to change these, but it provides a way to submit a PR to a different repository or branch. When you have filled out the title and description, you can click `Create pull request` to submit it.

If you want to make a PR using a branch you've had online for a while, you won't have the option to open the PR from the main repo webpage. You can still create a PR for these branches from the [Pull Requests](https://github.com/OpenMeridian105/Meridian59/pulls) page, though you will need to select the destination (the first repo and branch options, which should be set to `OpenMeridian105` and `develop` for 105) and source (your own repo and the branch to submit) from the PR submission form. Once you fill out those options, you can click `Create pull request` and you will receive the usual PR submission form to fill out with title and description.

### How to update your existing branches
Whenever the OpenMeridian105 repo `master` and `develop` branches have new commits merged into them, you will need to manually merge these commits into any new branches you have created. This is especially important for any branches you have submitted to the 105 repo as Pull Requests - if those branches do not contain all the changes present in the original (develop or master) branch it can cause merge conflicts (errors during merge).

The first step to updating your branches is to ensure the base branch (most likely develop) is up to date with the 105 develop branch as detailed above in [Keeping your local repository up to date](#keeping-your-local-repository-up-to-date).

Next, switch to your branch using the command `git checkout branchname`, then run the command `git rebase develop` (also known as 'rebasing' a branch). If the base branch for your branch is `master` instead of `develop`, you would use the command `git rebase master` instead. If there are no conflicts, you can then update the GitHub copy of the branch using the command `git push -f`. This scenario is shown in the following screenshot (including updating `develop`):
<p align="center">
   <img src="http://i.imgur.com/SbIthjG.png" width="512">
</p>

Unfortunately, you may occasionally encounter a 'merge conflict' while attempting to rebase, which looks like this:
<p align="center">
   <img src="http://i.imgur.com/y0NUyCP.png" width="512">
</p>

If this happens, follow the instructions in the [Fixing 'merge commits' during rebasing](#fixing-merge-commits-during-rebasing) section of this guide.

If at any point you need to abort the rebase, simply use the command `git rebase --abort`.

## Troubleshooting/Advanced topics
Learning to use git and GitHub effectively tends to be the most difficult part of contributing to development on the game, but if all instructions above are followed it should be a relatively painless experience. If you encounter any issues trying to work with the above guide, and are unable to find a solution in this section, please ask for help in the Meridian 59 development IRC channel on EsperNet (channel #Meridian59de, irc.esper.net) or open an issue on this repository's [Issue page](https://github.com/OpenMeridian105/Meridian59/issues).

### Fixing 'merge commits' during rebasing
When rebasing a branch, git tries to replay adding the commits on top of the updated develop branch and if there are edits on the same line of a file, or the same binary file (e.g. a room file) is modified, git requires the user to manually edit the files to resolve the conflict. For source code files this is often fairly easy, and looking at the GitHub Desktop UI will show the offending file/lines:
<p align="center">
   <img src="http://i.imgur.com/szQ5ZSs.png" width="512">
</p>
To resolve this, just edit the conflicting file and choose which code should exist at the location marked with the `<<<<<<<` and `>>>>>>>`.

If the conflict is in a binary (room, graphics) file it is harder to resolve, as there are likely changes in the base branch's copy of the file you will need to incorporate. If you encounter this kind of conflict, you should join the Meridian 59 development IRC channel (channel #Meridian59de on irc.esper.net) to get help resolving the issue.

After resolving the conflicts, you can continue the rebase by adding the changed files using `git add .` to add all files, or `git add filename` to add a specific file, followed by `git rebase --continue` as shown below:
<p align="center">
   <img src="http://i.imgur.com/oeMbgCU.png" width="512">
</p>

### Removing accidental commits to master or develop
If you accidentally create a commit on the `master` or `develop` branches (or just on the wrong branch) it can easily be moved to a new branch and removed from the base branch. Any branch you create from the base branch (lets assume `develop`) will contain all the commits for that branch, including the accidentally created one. Create a new branch using the usual command (`git checkout -b branchname`), verify the branch was created, then return to the develop branch using `git checkout develop`. Your commit will be saved on the new branch, and you can safely remove it from develop using the command `git reset --hard head~1` (the number after ~ specifies the number of commits to remove). Your develop branch should then match 105's branches exactly. If you remove too many commits from develop, you can just update from the 105 branch as per normal with `git pull upstream develop`.

### Moving commits from one branch to another
If you have two branches you are working on (e.g. both created from develop, new commits on both) and make a commit on the wrong one, you can move this commit directly to the correct branch. Each commit can be identified by a unique hash - you can see examples of these on the [OpenMeridian105/Meridian59 commit log](https://github.com/OpenMeridian105/Meridian59/commits/develop) (the hashes are the 7-character [hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal) sequences to the right of each commit). To move the commit from one branch to another, you need this hash (you only need enough characters for git to single out the commit, 5 or 6 is usually enough).

To obtain the hash for your own commits, open a Git shell use the `git log` command from the branch which will show you details on each recent commit. Press `q` to exit log printing mode (use up and down arrows to move around the log if necessary). Note down the hash that you need and move to the target branch using `git checkout branchname`. Then you can pull the commit into this branch using the command `git cherry-pick commit_hash` where `commit_hash` is the hash for your commit. You can see an example of this in the following screenshot:
<p align="center">
   <img src="http://i.imgur.com/mFlhgiA.png" width="512">
</p>
Note that this leaves the commit on the source branch, and adds it to the target branch with a different hash.

### Saving work without creating a commit (stashing)
Sometimes you need to switch branches and your work is not ready for committing. You can save your work using the git command `git stash` from Git shell, which creates a pseudo-commit of your work which can be retrieved later. To see a list of what you have stashed, use the command 'git stash list'. To retrieve the last stashed work, use the command 'git stash pop'. The [git documentation on git stash](https://git-scm.com/docs/git-stash) can provide more information on using this command.

### Combining multiple commits (squashing commits)
Occasionally you will want to combine multiple commits into a single one. For example, if you are working on a new feature in a branch and you make several small commits as you work, the result might be more easily viewed as a single commit. Another example is any commit containing small typo or syntax fixes - these should be combined into larger commits in a multi-commit branch/pull request. To do this you need to 'squash' the commits using the `rebase` command.

From the Git shell, run `git rebase -i develop` (assuming your branch was based off the develop branch). This will open your chosen GitHub editor (which if you set it in [Changing the default text editor](#changing-the-default-text-editor) will be Notepad++).
<p align="center">
   <img src="http://i.imgur.com/gHEt4yk.png" width="512">
</p>
To combine ('squash') a commit into the one above it, change the word `pick` to `fixup`. For example, to combine the last two commits from the previous screenshot, change the last commit:
<p align="center">
   <img src="http://i.imgur.com/yykodmg.png" width="512">
</p>
You can then save the document and exit the editor window, and git will resume the rebase. If you have uploaded this branch to GitHub, you can update it using `git push -f`.

### Listing and deleting branches
From Git shell, you can obtain a list of all your created branches with `git branch -a`. Your local branches are listed first, then references to 'remote' branches on GitHub (in your own repo, and those in the OpenMeridian105 repo).

If you wish to delete a branch, use the command `git branch -d branchname`. You should do this once your branch has been merged into the 105 repo, to avoid ending up with too many branches. This only deletes the branch on your computer - if you want to also delete the branch from GitHub, you must do so from your own GitHub page. The branches section of your GitHub page can be accessed here:
<p align="center">
   <img src="http://i.imgur.com/DBph7UL.png" width="512">
</p>