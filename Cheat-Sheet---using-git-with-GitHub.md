## Initial setup on Ubuntu
install git   
`sudo apt-get install git`

create and setup an SSH key   
`_to-do_`

config 
`config --global user.email "chris.dehaene@gmail.com"` 
`git config --global user.name "chris1807sf"` 


Make a clone of an existing repo via ssh  
`git clone git@github.com:username/your-repository.git`

## commands
`git status`

## branches
create a branch  
`git branch your-branch-name`

checkout that branch   
`git checkout your-branch-name`  

linking local branch to the remote branch ?  
`git push --set-upstream origin your-branch-name`

delete a branch  -- Remark: the branch should not be checked-out
`git branch -D first-lesson`


## create a new file & add the file to git & commit changes --> have the file on github
create a new file  
`touch new-file`

add the file  
`git add new-file`

commit your changes to the branch  
`git commit`

push to the remote branch  
`git push`  

## set of commands
`git fetch -p`  
`git checkout first-lesson`  
`git status`  
`git push --set-upstream origin first-lesson`  
`touch calc1.py`  
`nano calc1.py`  
`git add calc1.py`  
`git commit -am "initial calc1.py"`  
`git push`  

***
 
## references

[Setup SSH Keys](https://gist.github.com/developius/c81f021eb5c5916013dc)  
[Adafruit intro on using version control git/github](https://learn.adafruit.com/an-introduction-to-collaborating-with-version-control)

