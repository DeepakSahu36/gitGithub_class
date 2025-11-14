# bash commands
```
pwd -> present working directory

ls -> list all the content of an directory
ls -a -> show all the file with abstract file

mkdir -> create a new directory

cd -> to go into a directory

touch [file_name] -> to  create a file ina directory

rm  [file_name] -> to remove a file

 cd ../    -> to go out from current directory

 rm -r hpv/ -> to remove a directory

cat [hello.txt] -> to read content of a file

 vi hello.txt  -> to edit content of a file (i, esc, :, qa!)but does not effect

vi hello.txt  -> to edit content of a file (i, esc, :, wqa!) to edit properly content of a file

   start index.html  -> to open something

   clear -> to clear the bash

```

# git Commands

git -> Version Control System is a tool that to track changes in code 
use -> to track the history, colaborate

gitHub -> Website that allows developers to store and manage their code using git 

```

git -> to see the git utility 

git -v(git --version) -> to see the git version

git config --global user.name  "your name"  -> to set name global(also edit)

git config --global user.email "your email"  -> to set email global (also edit)

git config --list  -> to seee the global configuration 

git config --global -e -> to see the configuration in your code editor ,can edit, but need to close the file 

git init -> Initialized empty Git repository in C:/Users/Deepak/OneDrive/Desktop/git_github_directory/.git/
 
  git status -> to see the satus of repository

 git add [file-name] -> to add a file in stage area / track

 git commit -m "mesage" -> to coommit and send into repsoitory 

git rm --cached <file>.. ->  to unstage

git rm -r --cached . -> to unsatge all file

git log -> to see all the commits 

git log --oneline -> to see all in oneline

git restore <file>... ->  to discard changes in working directory

git reset --soft HEAD~1 -> all the changes will back in stagging area (like  you never commit yet)

git reset --mixed HEAD~1 -> changes working directory me rahenge (unstaged -> that means you have to  add file before commit)

git reset --hard HEAD~1 -> to move back previous commit(the chenges were available in commit all will be removed)

git revert [commit hash ] -> revert perticulkar code in commit id

git show [commit hash] -> to see changes of perticluar commit

git restore --staged <file>..." to stage again -> to unstage with carring current changes 

git diff -> to see differenece between two commits and two branches

git blame [file_name] -> to see all the contributiion with time and code

---------------------------------------------------------------

/* git stash ek temporary storage area hai jaha tum apne current working directory (jo changes tumne kiya hain) ko save karke clean working directory me switch kar sakte ho  .

git stash ->  curent changes ko stash me save karta hai

git stash save "messsage" -> changes stash karega with message

 git stash push -m "msg"  -> changes stash karega with message(same)

 git stash list -> stash ka list dikhata hai

 git stash show -> latest stash me changes hai wo dikhata hai

 git stash apply -> latest stash ko apply karega ( stash list me entry rahegi)

git stash apply stash@{2} -> specific stash apply karega

git stash pop -> latest stash apply + remove karega

git stash pop  stash@{1} -> specific stash apply + remove karega

git stash drop -> latest stash ko delete karega list se

git stash drop stash@{1} -> specifis stash ko delet karega

git stash clear -> pura stash clear karega

git stash -u -> tracked + untracked file bhi stash karega

git stash -a -> tracked + untracked + ignored file bhi stash karega

git stash branch new-branch -> ek nayi branch create karke stash ke changes apply kar dega

git stash branch new-branch stash@{1} -> ye ek nai brach banayega aur usme specific
                                         stash apply kar dega

-------------------------------------------------------------

to create copy of repository -> alag alag feature parallel develop karne ke liye 

git branch -> shows all  brachc with current (*master)

git branch -a -> local + remote

git branch branch-name -> creates a new branch

git checkout branch-name -> branch switch karna

git switch branch-name   -> branch switch karna(new oned)

git checkout -b branch-name -> branch banana with switch

git switch -c branch-name -> branch banana with switch

git branch -d branch-namne -> delete agar branch merge ho chuki ho tab

git branch -D branch-name -> agar merge nai v hui ho

git branch -m old-name new-name -> branch rename 

git push origin branch-name  -> local bramnch ko remote repo me bhejne ke liye

git merge branch-name -> specified branch ko current branch me merge karne ke liye

```
Merge conflict aate hai 
<br/>
-> Same file ke same line me changes dono branches me kiye gaye ho
<br/>
-> Ek file ek branch me delete aur dushri branch me modify ho gayi ho
<br/>

## to solve

```
1.File Open karo
2.decide karo ki kaunsa content rakhna hai : 
Hello world <br/>
Hello git <br/>
Yaa dono combine karke Hello wor
ld and git 

<br/>
3.<<<<<,=======,>>>>> remove karo
4. Changes save karo 
5. git me mark karo as resolved


```

```
 
git rebase main -> rebase karke ek clean linear history banata hai (always rebase matser/main branch)

----------------------------------------------------------------------------------------------------------------------

rebase = branch ke commits ko dusre branch ke upar replay karnaa

git rebase main -> featuire branch ko main ke latest commit pe shift karta hai

git rebase -i main(interactive) -> Commits ko edit, squashy(combine), reorder5 karne ke liye

git rebase --continue -> Conflict solve karneke baad rebase continue

git rebase --abort -> rebase cancel karneke liye
  
git rebase --skip -> to skip the current commite


----------------------------------------------------------------------------------------------------

git remote add origin <path/link> -> to add remote server link
git remote -v ->to verify remote

git push origin main -> to push master/main branch into remote repo

git pull -> to get update from remote branch

git push -> to push all commits in remote



```

