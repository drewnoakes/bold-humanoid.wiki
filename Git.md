Here's a cheat-sheet of some useful Git commands. It's meant more to jog your memory and is no substitute for the documentation.

Atlassian has an [excellent Git tutorial here](https://www.atlassian.com/git/tutorial/git-basics).

## Branches

List existing branches:

    git branch

Check out an existing branch:

    git checkout <branch>

Create a new branch from the currently checked out revision:

    git checkout -b <new-branch>
    
## Stashing

Git maintains a stack (LIFO) of 'stashed' changes. These are local to your `.git` folder, and not subject to push/pull operations.

Stash changes from your workspace.

    git stash

Apply the most recently stashed changes back to your workspace, then drop them from the stack:

    git stash pop

Drop the top of the stash stack. This is very hard to undo so make sure you mean it.

    git stash drop

## Moving a branch

To move the currently checked out branch to some other position in the history tree:

    git reset --hard <branch-or-sha>

## Working with remote repositories such as Bitbucket

To clone a remote repository (you should have your SSH key set up on Bitbucket correctly):

    git clone git@bitbucket.org:boldhearts/bold-humanoid.git

To retrieve changes from a remote repository (in this case, called `origin`, which is the default name when cloning):

    git fetch origin

If no text appears when fetching, then nothing was downloaded.

After fetching, it's a good idea to visualise what the entire tree looks like:

    gitk --all

If you can do a fast-forward merge (for example, your local `master` can fast forward to `origin/master`):

    git merge origin/master --ff-only

If you wish to push a branch back up to Bitbucket:

    git push origin <branch>