Participation in Herd Mentality will require some basic Git usage - this page aims to provide the instructions to get started and the general knowledge required to collaborate on projects.

## What is Git?

Git is a widely used version control system that is useful due to its ability to revert projects to previously saved states, and to enable widespread collaboration on projects through the branching/pull request routine. Git works on the concept of a 'timeline' of saves (called commits). There is generally one 'master'/'main' timeline - however one may make any number of branches to create their own parallel version of the timeline in which they can safely add experimental features/further development.

At Herd Mentality, each project will be represented in its own 'repository', which is analagous to a folder on file system. You will use Git to:

* 'Clone' repositories (copy repositories to your local system);
* Create 'branches' from the main timeline;
* 'Commit' (save) your changes to your own timeline; and, 
* Request to merge your timeline into the main branch by way of Pull Request

While you can interact with Git using a GUI (such as [RStudio's Git GUI](https://r4ds.github.io/bookclub-mshiny/example-using-the-built-in-rstudio-git-gui..html) or [Visual Studio Code's Git GUI](https://code.visualstudio.com/docs/sourcecontrol/overview)), this page will focus on bash commands - since knowing and understanding these will also enable you to use GUI commands effectively.

For further reading, see the following resources:
* [Atlassian's Git tutorial](https://www.atlassian.com/git)
* [Git official documentation](https://git-scm.com/docs)
* [Oh Shit, Git!?!](https://ohshitgit.com/)
* For more on Git branching strategy, see [Trunk Based Development](https://trunkbaseddevelopment.com/)

## Installing Git

See the [Atlassian how-to](https://www.atlassian.com/git/tutorials/install-git) page for instructions on how to install Git on your machine. If on Windows it is highly recommended that you also install Git Bash.

## Initialising a Git repository

Repositories will generally be started from the herd-mentality account; however it doesn't hurt to know how to do it.

**Starting a Git repository locally**

This consists of setting up a folder on your system as a Git repository, then (optionally) pushing this to a remote GitHub repository.

1. Open bash (Git Bash on Windows), and set your project's folder as the working directory using `cd [folder_path_here]`
2. Initialise your working directory as a Git repository with `git init`
3. If you want to host this repository on GitHub, [follow these instructions to create a GitHub repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository), then under the 'Quick Setup' page follow the instructions to push an existing repository  

**Starting a Git repository on GitHub**

This consists of creating a repository on GitHub, then cloning the empty repository to your local machine.

1. [Follow these instructions to create a GitHub repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository)
2. On the 'Quick Setup' page, follow instructions to clone the repository to your local machine

## General Git workflow

Saving things to git takes a few more steps than just hitting save; you will need to stage the files you want to save first, and then commit them to the Git version history. This gives you more granular control over what you include in a commit.

**Initial setup**

Either follow the instructions in [Initialising a Git repository](#Initialising-a-Git-repository) to create your own Git repository, or clone down an existing repository:

* `git clone [git repo URL here]`
    * This copies down the repository from GitHub to wherever your current bash working directory is (change directories with the `cd` command). You should only need to do this once per repository (unless you are creating duplicates deliberately, e.g. for creating repo duplicates to run cron jobs).
    * You can find the Git repository URL by clicking the 'Code' dropdown on the top of the page for that repository 

**Development workflow**

When making major changes to a repository it is highly recommended that you create a branch off `master` where you can safely test your changes before merging them back into the main branch. Note that by default after cloning or initialising a Git repository, you will be on the main/master branch.
		
* `git pull origin master` (or just `git pull`)
    * If your repo is set up to track a remote repo (which it will be if you've followed the instructions above), this will check for any updates in the repo and will apply them to your local version
    * Running `git pull` regularly is recommended to make sure you catch all updates to the repo

* `git checkout -b [branch-name]`
    * The `-b` flag will create a new branch with the name you provide if it does not already exist
    * This command will also switch you to the new branch, you can verify which branch you're on by running `git status`

Once you're on your new branch you may make your changes, stage, and commit them. Try to keep your commits as atomic and compartmentalised as possible - this makes things easier if you need to roll back any commit/s.

* `git status`
    * After making your changes and saving them, run this command to make sure the files you've changed have been picked up as having changes and that you're on the right branch

* `git add [file/s here]`
    * Stage one file or multiple by listing them space-separated in this command
    * If you want to stage all files shown as changed in `git status`, run `git add -A`

* `git commit -m "commit message here"`
    * Commit your staged changes, thi saves your changes down to the commit history of the repository
    * Provide a succinct but descriptive commit message so you can refer back later if need be

* `git push`
    * When working on a local copy of a remote repository, there is one extra step - running this will add your commits to your branch on the remote (i.e. on the GitHub-hosted version)
    * If this is your first time pushing back to GitHub, you will get an error message which will provide you a git command you can copy-paste into the bash terminal to complete your first push. You will only have to do this once

Once your changes have been tested and are ready to go back into the master, raise a pull request for a team member to review before merging.

* [Raise a Pull Request for your branch](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request?platform=windows)
    * A pull request is a request to merge the development changes in your branch back into the master branch for everyone to use
    * Best practice is to assign at least one reviewer who will review your changes, then merge your branch into master if all looks okay

## Other possibly useful actions

* If you ever find yourself in a conundrum, Git is widely used so answers are generally only a Google search away (and generally lie on a StackOverflow page somewhere)
    * Otherwise see [Oh Shit, Git!?!](https://ohshitgit.com/) for frequently asked questions
* If you want to throw away your local commits and move back to a previous commit that exists in the remote repository (make sure there aren't any changes you've made that you want to keep): `git reset --hard [commit hash here]`
    * To get the hash of the commit you want to revert to, run `git log` and press Enter until you see the commit you want to revert to. Ctrl + C will quit the commit log.
* [Merge conflicts](https://www.atlassian.com/git/tutorials/using-branches/merge-conflicts): Sometimes if you have changes in your development branch that clash with changes that have occurred on the master branch, you will run into a 'merge conflict' (essentially git doesn't know how to combine the two branches). The steps here are generally:
    1. Do a `git pull` on the master branch to make sure you're up to date
    2. `git checkout` to your development branch
    3. `git pull origin master` (or `git merge origin master`) to merge the master branch into your development branch
    4. Git will alert you to merge conflicts, and in which files. Open up the files with merge conflicts and search for `'HEAD'`, this will bring you to any merge conflicts that git has found. See below for how merge conflicts are generally presented.
    5. You will need to make a decision as to whether you want to keep your branch's version, master's version, or if you want to modify the code to retain both changes.
    6. Once you're done, make sure the `<<<.. HEAD`, `=====`, and `>>>.. [commit hash]` have been deleted and that the script doesn't have any errors associated with the changes. Save the file.
    7. Stage and commit your merge resolution: `git add -A`; `git commit -m "Resolved merge conflicts"`

Merge conflicts will be in the form of:

```
<<<<<<< HEAD
			
*what this area of the code is in your development branch*
				
=======
			
*what this area of the code is in the master branch*
				
>>>>>>> [commit hash]
```

## Extras

### SSH Keys

If you don't want to have to authenticate with GitHub every time you `push` or `pull`, set up SSH keys using [these instructions from GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).