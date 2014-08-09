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

## Unable to `ssh` into git

If you are unable to ssh into git, there are several things that may cause this.

### Adding your `ssh` key to BitBucket

Make sure under 'Manage Account' (probably in the top right corner menu), make sure your key has been added to your account. Follow the instructions provided in this section on the site as they are the most up-to-date.

### Resetting the remote

It's possible your remote has changed or has been removed, in which case you can reset it.

    git remote remove origin

Or if you have Git version 1.7.10 or older

    git remote rm origin

To add another back in, use:

    git remote add origin xxxx

Where `xxxx` is the text below from the BitBucket Bold Hearts home page.

![2014-08-09-14:48:43.png](https://bitbucket.org/repo/ReKxga/images/1882580999-2014-08-09-14%3A48%3A43.png)

More information can be found [here](http://stackoverflow.com/questions/7259535/setting-up-a-remote-origin).