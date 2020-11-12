## Setup

* If you have not been added as a contributor to the GitHub repository, send your username/email in the Discord or GroupMe. Make sure to accept the invitation via email afterwards.
* Install git from [this page](https://git-scm.com/downloads) or by using the following command: `sudo apt install git`
* Clone the repository to your local machine.
  * First, `cd` to your desired directory.
  * Then, use the following command: `git clone https://github.com/cdw-2014/CNIT-315-Type-Racer.git`
* Pull in the current code with `git pull`

## Making Changes

To track tasks that need to be completed, issues can be created [here](https://github.com/cdw-2014/CNIT-315-Type-Racer/issues). When the task associated with an issue is started, it will be placed on the [Kanban board](https://github.com/cdw-2014/CNIT-315-Type-Racer/projects/1). A sample issue template can be found [here](https://github.com/cdw-2014/CNIT-315-Type-Racer/wiki/Issue-Template), but it is not required to use the template or even create an issue for that matter. It's just can extra tool we can use to assign responsibilities and stay on schedule.

* First, create a branch on GitHub. To do so, click on the branch drop down in the top left and begin typing the name of your new branch. Then select "create branch ... from main"
* After creating the branch, enter the following command in your terminal to fetch the new remote branch: `git fetch`
* Checkout the branch with: `git checkout <name_of_new_branch>`.
  * Note: If you get an error when attempting to checkout the branch, make sure you don't have any local changes. Before switching branches, either:
    * Commit the changes with `git add .` then `git commit -m "commit message"`
    * Stash the changes which will temporarily remove them. They may be reapplied later to a different branch. Use: `git stash save "stash message"`. More about stashes is explained below.
  * Retry the `git checkout <branch_name>` command. If you don't know what the branch name is, use: `git branch`.
* Make your changes locally. Whenever you get to a point where you'd like to save the current version of the code, use `git add .`, then `git commit -m "commit message`. If you only what to stage some files when committing, you can list the individual file names like this: `git add <name of file.c> <anotherFile.txt> <README.md>`
* To push the changes to origin (GitHub), use `git push`. This will add the code to the remote branch with the same name as your local branch. This is why we created the branch on GitHub first. You could also create new local branches directly from your machine, but they will not be on GitHub.
  * To push to a different branch than the one you are on (not recommended), use `git push origin <branch_name>`.

In the steps described above, we will never make changes to the main branch. All changes will be made to our own feature branches, then these changes will be later merged with the main branch.

## Pull Requests
After you have finished a task and want to merge it with the main branch, you should create a pull request (PR) so others can perform code reviews. This process doesn't need to be very formal. It's just so that we can proofread each other's changes to avoid having to debug faulty code.

### Creating PRs

* On the GitHub repository, click on the "Pull Requests" tab at the top.
* Press the "New pull request" button.
* Keep the base branch as "main" and change the compare branch to your branch that has your recent changes.
* There should be an "Able to merge" message with a green check mark. Press "Create pull request".
  * If not, there is probably a merge conflict. If you need help resolving the conflict, someone else or I can help.

### Reviewing PRs

* On your local machine, perform a `git fetch --prune`. Then `git checkout <name_of_branch_in_PR>` and `git pull`.
* Run the code locally to make sure that the code works.
* Either approve the PR in GitHub or write a comment on the PR to ask a question or offer a suggestion.
* Once the PR is approved, the owner can merge the PR.

## Stashes

You can temporarily remove code from a branch in order to switch branches or try something else. Later, the code changes that were removed can be added back. This is called stashing. It is not necessary, but it can make life easier.

* Stash code by using: `git stash save "stash message"`
* A list of all past stashes can be viewed with: `git stash list`
* One of the listed stashes can be applied to your current working directory with: `git stash apply stash@{index}` where index is the number next to the stash in the list.

