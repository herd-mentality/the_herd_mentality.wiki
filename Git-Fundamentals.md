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

Either follow the instructions above to create your own Git repository, or clone down an existing repository.

* `git clone [git repo URL here]`

		○ git clone [git repo URL here]
			§ This clones down the repository from BitBucket to wherever your current Linux working directory is (change directories with the cd command). You should only need to do this once per repository (unless you are creating duplicates deliberately, e.g. for creating repo duplicates to run cron jobs).
			§ Note that the git repo URL you enter here is not the same as the BitBucket link you use to view the repository in your browser. To get the proper URL, use the second icon in the left sidebar when viewing the repository in your browser:
			
				
		
		○ git checkout [branch-name]
			§ If you ever need to switch the branch you are on, this is the command for it. By default, when cloning the repository you should be on the master/main branch.
		○ git pull
			§ Once in your repository, running git pull regularly is good practice. This ensures that you are up-to-date with all updates that have been made on the master branch.
	• In general, a development workflow should start with checking out to a new working branch, making your changes and committing them to the version history of your branch, then pushing those updates back to the remote BitBucket repository. Once you are done with development, you will need to raise a Pull Request to request someone to review your changes and to have an approver merge your changes back into the master branch:
		○ git checkout -b new-branch-name
			§ Create a new branch and switch to it, this is where your changes will be staged until you're ready to merge them back into the master branch. Ensure you give the branch a descriptive name so it's easy to refer back to later. 
		○ Make and save your changes in the repository.
		○ git status
			§ See the files that have been changed, and make sure that all the changes you've made are reflected in the list of changed files.
		○ git add -A
			§ Stage your changed files, a lot of flexibility in staging for you to add/remove files that will be commited.
		○ git commit -m "[commit message here]"
			§ Commit your staged changes, this essentially saves your changes down to the commit history of the repository, provide a succinct but descriptive commit message so you can refer back later if need be.
		○ git push origin new-branch-name
			§ If this is your first time pushing back to BitBucket, you will get an error message which will provide you a git command you can copy-paste into Terminal to complete your first push.
		○ [Raise a Pull Request for your branch](onenote:#Git\Outlook\Other%20Tips&section-id={2437CAED-FD51-41DE-8618-56D998CA7CA0}&page-id={51C03E2C-820E-45F6-A475-B0C3559EAA1C}&object-id={A647DC65-1AA7-420A-ABA5-A8ABFE8E77BC}&B&base-path=https://healthgov.sharepoint.com/sites/AnalyticalDeliveryFrameworks/Shared%20Documents/Quantium%20Handover%20Notes/General%20Notes.one)
			§ A pull request is a request to merge the development changes in your branch back into the master branch for everyone to use.
			§ Best practice is to assign at least one reviewer who will review your changes, then merge your branch into master if all looks okay.
	• Other possibly useful actions
		○ Throw away your local commits and move back to a previous commit that exists in the remote repository (make sure there aren't any changes you've made that you want to keep)
			git reset --hard [commit hash here]
			§ To get the hash of the commit you want to revert to, run git log and press Enter until you see the commit you want to revert to. Ctrl + C will quit the commit log.
		○ Git is a powerful version control tool. If you ever find that you need to roll back changes (or entire commits), [there will be ways to do that](https://ohshitgit.com/)
		○ [Merge conflicts](https://www.atlassian.com/git/tutorials/using-branches/merge-conflicts): Sometimes if you have changes in your development branch that clash with changes that have occurred on the master branch, you will run into a 'merge conflict' (essentially git doesn't know how to combine the two branches). The steps here are generally:
			§ Do a git pull on the master branch to make sure you're up to date
			§ git checkout to your development branch
			§ git pull origin master (or git merge origin master) to merge the master branch into your development branch
			§ Git will alert you to merge conflicts, and in which files. In the example below, git is stating you have a merge conflict in renv.lock:
			
			wondar@evlchdprs02:racf_disability_vro(blue-report=)
			└─ $ ▶ git pull origin master
			From http://10.10.19.77:7990/scm/cov/racf_disability_vro
			 * branch            master     -> FETCH_HEAD
			Auto-merging renv.lock
			CONFLICT (content): Merge conflict in renv.lock
			Automatic merge failed; fix conflicts and then commit the result.

			§ Open up the renv.lock file, and search for 'HEAD', this will bring you to any merge conflicts that git has found. Merge conflicts will be in the form of;
		
			<<<<<<< HEAD
			
				*what this area of the code is in your development branch*
				
			=======
			
				*what this area of the code is in the master branch*
				
			>>>>>>> [commit hash]
			
			§ You will need to make a decision as to whether you want to keep your branch's version, master's version, or if you want to modify the code to retain both changes.
			§ Once you're done, make sure the <<<.. HEAD, ====, and >>>.. [commit hash] have been deleted and that the script doesn't have any errors associated with the changes. Save the file.
			§ Commit your merge resolution: git add -A; git commit -m "Resolved merge conflicts"

## Extras

### SSH Keys