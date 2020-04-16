Welcome to the ev-dashboard wiki!

# Git history reset

  1. Do a copy of your local repositories
  2. Open a terminal or a Powershell windows and go in the repository directory. Visual Code can do this for you automatically: Terminal -> New Terminal and choose the targeted local repository directory if needed  
  3. Synchronize with the GitHub repository with the history reseted: type `git checkout master-qa && git pull` (Visual Studio can probably do it via a GUI)
  4. Type `git reset --hard origin/master-qa` 

