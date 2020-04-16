Welcome to the ev-dashboard wiki!

# Git history reset

## Syncing with GitHub

  1. Do a copy of your local repositories
  2. Open a terminal or a Powershell windows and go in the repository directory. Visual Code can do this for you automatically: Terminal -> New Terminal and choose the targeted local repository directory if needed  
  3. Synchronize with the GitHub repository with the history reseted: type `git checkout master-qa && git pull` (Visual Studio can probably also do it via a GUI)
  4. Type `git reset --hard origin/master-qa` to reset your local history index and tree in master-qa with GitHub remote. 

## Dealing with your local changes

In the copied local repositories, you will find all the local changes you've made in each of your branches.
