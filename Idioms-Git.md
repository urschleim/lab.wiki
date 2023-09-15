
This is a collection of GIT stuff that is needed over and over again.
## Setup

Use [Tortoise Git](https://tortoisegit.org/) on Windows combined with the console, on all other platforms only the console.  On Windows make sure that the git.exe you use on the console is the same as the git.exe used by Tortoise. Bad things happen otherwise.

### Uername and Email

```
# Set username ...
git config --global user.name "My Name"
## ... and check username. 
#git config --global user.name
# Set email
git config --global user.email "myemail@example.com"
```

## Help

### [committed but not pushed on wrong branch](https://stackoverflow.com/questions/2941517/how-to-fix-committing-to-the-wrong-git-branch)
```
git stash                       # skip if all changes are committed
git branch my_feature.          # create a branch with the committed state.
git reset --hard origin/master. # Reset the committed branch to the version from origin.
git checkout my_feature         # Switch to the branch with the committed files.
git stash pop                   # skip if all changes were committed
```
## Simple things

### Rebase branch from master

Goal:  Master has evolved since the branch was created and the changes should be available on the branch.

On branch.

`git rebase origin`

```
git checkout branch-name
git fetch upstream # if upstream is defined, this is used in a cloned repository. Otherwise use origin.
git rebase upstream/branch-name # See above.
git push -f
```

Alternative is to pull/rebase in a single step:

```
git pull -r
```

### List the available branches:
`git branch -r `
Lists all branches, including the remote ones.

### Switch to a branch
`git checkout branch-name`

### Push a local branch
`git push -u origin $BRANCHNAME`

### Configure a proxy
#### Get current setting
git config --global
#### Set a proxy
git config --global http.proxy localhost:3128

### Revert locally

Revert all local, but not yet committed, changes.

`git reset --hard`

Delete the previous commit in local repository:
```
git reset HEAD^
```
### Commit without changes
Used to trigger build systems.

```
git commit --amend --no-edit 
git push -f
```
### Deleting/Restructuring commits

Use if you committed by accident and want to roll back the last commits on a branch.

#### Use soft reset

* Use `git log` to display the list of commits.  This list includes for every commit the git hash.
* Look for the last valid commit.
* Use `git reset --soft 9a2d33cabed1eadac7cc6a076e955489aad2ec1b` to roll back to this last valid commit.
* After the above command you are placed on the selected commit.  Your modifications since then are shown as modified files by `git status`.
* Add or remove the modified files at will and perform a `git commit` when done.
* Finally `git push -f`.

#### Not recommended

The failsafe way is:

* Switch to the branch that holds the bad commits.  Remember the name of the branch.
* Identify the last commit that is valid.
* On that commit create a new branch, with a temporary name, e.g. b_foo.
* Delete the branch that holds the bad commits ...
* ... and rename the branch with the temporary name to the name of the original branch (we just deleted).

Actually, I tried millions of alternative ways to solve this simple task, not a single one of the others worked.

#### Alternative is:
List revisions on a branch:    
`git log --oneline --graph`    
Pin head (on the current branch) to a concrete revision hash:
`git reset --hard 6d64c0d`    
Then push to the repository preventing 'repo contains work newer':    
`git push --force`

### Add upstream

`git remote add upstream ssh://git@git.lumumba.com:1103/lumumba/project.git`

### Merging a whole GIT repository into another w/o losing history
[Merging two GIT repositories](https://saintgimp.org/2013/01/22/merging-two-git-repositories-into-one-repository-without-losing-file-history/) is a cool description.   Simplified:

* Create an empty repo (called target repo below).
* Add the repository to merge (called source repo below):
* git remote add -f name_of_source_repo https://github.com/michab66/name_of_source_repo
* git merge --allow-unrelated-histories name_of_source_repo /name_of_branch_to_merge
* Note that above the name_of_branch_to_merge is the branch to merge from the source repository into the target repository, commonly master. Important is also that the target branch is simply the current branch of the target repository.
* Now you've the source repo in your target repo .  Note that content of your source repos is at the original position in the target repo.  So commonly you have to perform a handful of git moves to move the content to its final position in the target repository.
* Check-in and push.
* If you have further repositiories to merge start again at 'Add repository to merge' above.  That way you merge the repositories incrementally one after the other.

Note:  Things can get complicated if you merge and some of the files exist already.  Git gods get wet and shiver, I recommend to absolutely make sure that there are no collisions at all.  Do this for example by moving all just-imported  files from step 6 above into a new directory temp-one and counting.  That way you get no collisions.

Only at the very end -- after all stuff is imported and was moved into its directory -- start to sort things by applying the final renames and moves.

### Configuration

It is not possible to use ssh from behind a company firewall.  So https and PATs have to be used. In this case see here:  https://git-scm.com/book/en/v2/Git-Tools-Credential-Storage  Very worthwile.  In particular see the .git-configuration file information.
Otherwise follow the instructions on GitHub on generating and using SSH.

### Miscellaneous
#### Modify commit messages

```
# In repo on the respective branch ...
# Displays a list of the last 3 commits on the current branch
$ git rebase -i HEAD~3

Editor opens. Insert 'reword' where applicable.

$ git push --force origin [example-branch]
```

See [Github docs](https://docs.github.com/en/github/committing-changes-to-your-project/creating-and-editing-commits/changing-a-commit-message).  A special case we had is that we needed to rename rebase messages, see command below:
git rebase -i --rebase-merges 154629efec56590cfc89d059244260d2fd8a44ff

### Git @ Microsoft
[How Microsoft Solved Git’s Problem with Large Repositories](https://www.infoq.com/news/2017/02/GVFS/)

# To integrate

```
git remote add axel ssh://git@git.lumuba.com:7999/axe/foo-general-public-api.git

git remote add upstream ssh://git@git.lumumba.com:7999/foo/foo-general-public-api.git

git pull upstream master

git push origin master

git fetch --all

git checkout feature-app-application-id

git push axel

cmake -S . -DMBIENT_CORE_BUILD_TYPE=Developer -GNinja -B build 

cmake --build build
```


