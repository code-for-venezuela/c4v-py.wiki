## Workflow Proposal
[Diagram Workflow](https://drive.google.com/file/d/1mgD4VJznw8nD_Q5UtGJLxSyUEouda3N5/view?usp=sharing)



### Min's way of working with git:  
1. Make sure I am on `master`,  
 ```git pull```  
2. Work through my changes (still on `master` branch)
3. Once I am ready to commit (on terminal or git-bash)  
  ```git status``` - to see files affected  
  ```git stash``` - to temporarily save my changes  
  ```git branch feature/i32``` - to create the new branch *feature/i{issueNumber}* or *bugfix/i{issueNumber}*  
  ```git checkout to-new-branch```  
  ```git stash pop``` - after this hopefully no merging conflicts exists, but in case they do, use PyCharm UI to resolve.  
4. Finally we are ready to commit to our new branch.  I use PyCharm commit tab to select files and add corresponding commit message.  It might be a good idea to start all commit messages including the issue number, like so: "#issueNumber: comment on the commit". Remember to keep the commit message descriptive but short.
5. Use PyCharm to push your changes
6. Create pull request and wait for feedback 😃

### Create pull request:  
TBD