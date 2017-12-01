gitnotes  
Notes for commonly used git commands  
To set fresh with the project (you have no YRShell directory on your PC and want a fresh one) 

      git clone https://github.com/salsanci/YRShell.git 

Move to the YRShell directory (created by git)  

    cd YRShell  

To see the current branch  

    git branch  

To create a new branch (to keep your changes separate from master)  
__without the square brackets []__

    git checkout -b [name_of_your_new_branch]  

To change to a different branch (one that already exists in the project)

    git checkout doc

To update your local PC with this week's changes (from the development team on Sunday afternoon)

  - Get Sal's changes to MASTER
  
        git pull master

  - get Braino's documentation changes to DOC  
  
        git pull doc

  - push changes up to the doc branch

    - (pulls anybody else's changes to me) 
    
        `git pull origin doc`  
	
    - (pushes my changes out for everybody else)
    
      `git push origin doc`
  
Sal merges our changes (if he accept them) into MASTER

Check status of any file changes
      `git status`

commit todays changes to repository
     `git commit -a`



End git notes