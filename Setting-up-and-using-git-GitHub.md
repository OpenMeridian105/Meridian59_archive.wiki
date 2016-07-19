## Table of Contents
* [Why do we use git/GitHub?](#what-is-gitgithub)
* [Initial Setup](#initial-setup)

## What is git/GitHub?
[git](https://en.wikipedia.org/wiki/Git_%28software%29) is a 'version control system' used in software development, which provides us with the tools to easily make changes to the Meridian 59 'repository' (the code listing you see on the [OpenMeridian105 GitHub page](https://github.com/OpenMeridian105/Meridian59)). It also provides us with a history of all the changes made, further simplifying development on the game.

GitHub provides web hosting for git repositories, giving us a central location where changes to the code can be seen and discussed. It has powerful features such as [Pull Requests](https://github.com/OpenMeridian105/Meridian59/pulls), which is where contributors can submit changes to the game and [Issues](https://github.com/OpenMeridian105/Meridian59/issues), where anyone can submit ideas and bug reports.

These services combined allow all people interested in working on the game to keep an updated local (on your own computer) copy of the Meridian 59 repository, to work on code changes or new rooms/graphics in branches, and to submit changes easily.

## Initial Setup
### Create a GitHub account
If you haven't done so already, create an account from the [GitHub homepage](https://github.com).
### Download the GitHub software
To easily work with code repositories on your own computer (also known as working 'locally') you need software to run the git commands to create new branches, upload changes to GitHub and update your local copy of the codebase. The preferred software (and the one this guide assumes you will be using) is [GitHub Desktop](https://desktop.github.com/). Download and install this.
### 'Fork' the repository
You need to obtain a copy (which we call a fork) of the repository on your own GitHub account. To do this, go to the [OpenMeridian105 Meridian 59 repo page](https://github.com/OpenMeridian105/Meridian59) and click the `Fork` button in the top-right corner of the page.
### 'Clone' the repository
Next you need to download the repository. This is done from your own GitHub account page (i.e. https://github.com/your_username/Meridian59). Click on the `Clone or download` button, then click `Open in Desktop`. The GitHub Desktop software will then download the repository.
### GitHub Desktop configuration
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

Work in progress