Welcome to the ev-dashboard wiki!

# Git history reset

## Syncing with GitHub

  1. Do a copy of your local repositories
  2. Open a terminal or a Powershell windows and go in the repository directory. Visual Code can do this for you automatically: Terminal -> New Terminal and choose the targeted local repository directory if needed  
  3. Checkout master-qa branche: type `git checkout master-qa` (Visual Studio can probably also do it via a GUI)
  4. Type `git reset --hard origin/master-qa` to reset your local history index and tree in master-qa with GitHub remote
  5. Repeat 3 and 4 if you want to sync other branch with GitHub master-qa 
  7. Type `git push -f` to force your branch push on GitHub   

## Dealing with your local changes

In the local repositories, you will find all the local changes you've made in each of your branches if you have not sync it with GitHub master-qa. 
