1. To clone/copy repo/folder into your pc -> git clone **copy URL link from github**
2. To download main branch to your pc - > git pull origin main
3. To create new branch inside your main branch -> git checkout -b **new branch name**
4. To go back to your main branch - > git checkout main or git switch main -> enter
5. To check branch/tracked/untracked/not staged/committed/staged  file  - > git status
6. To create & open new file in this new branch - > notepad login.html
7. To stages all new, modified, and deleted files in your current directory and its subdirectories so they are ready to be saved in your next git commit - > **git add .**  (for single file - > **git add** first.txt)
8. To save file into github -> **git commit** -m "login file updated" -> enter

   **Breakdown of the Command:**

   **git**- add moves changes from your working directory into Git's staging area (index), telling Git which updates to include in the next snapshot.

    **.** - (dot) represents your current folder and everything nested inside it (excluding anything listed in .gitignore).

9. To make a folder/directory as repository(project container that tracks version history and collaboration features.) -> **git inti**

10. To create silently (without opening) a new .txt file -> **touch** first.txt  (it is a untracked file)

11. To remove a tracked file -> git rm --cached filename.txt (o untrack an entire folder, add -r: git rm -r --cached foldername/ )

## Pull Request (PR) Creation, merging into main branch after approval:-
1. **cloning and new branch creation:-**
   open CMD -> mkdir D:\AI-IoT-ML -> cd AI-IoT-ML -> git clone **copy URL link from github** -> cd AI-IoT-ML (repository (**repo**) name) -> git pull    origin main (download latest code from github) -> git checkout -b **new branch name (eg login)** (to make new feature branch) -> enter -> notepad     login.html (create new login.html file in new-branch) - >Enter -> git add .   (changes finalized) -> git commit -m "login file updated"  (save the file and print message login file updated)-> enter  -> git push origin **new branch name** (eg **login**) (to upload new branch in github site)->     enter
   
2. **PR creation:-** open github.com site and login -> open your repo where your new branch added (AI-IoT-ML) -> you will see **compare and pull request** in green quote -> enter - > add title & description if required - > create pull request (PR) (in green quote) - > enter
   
3. Now you can copy created PR link in your team to review/approval/comment/changes. (go to pull requests section -> copy google search bar add. to send)
   
4. **merge pull request** (in green quote) if its content is ok/approved/reviewed/changed then merge into main branch.
## Direct updatioon/changes into main branch file:-
  git clone **copy URL link from github** -> cd AI-IoT-ML (repository (**repo**) name) -> git pull    origin main (download latest code from github) -> notepad filename.md (open existed file where changes req.) - >Enter -> git add .   (changes finalized) -> git commit -m "file updated"  (save the file and print the message file updated)-> enter  -> git push origin main -> enter

  ## Push/Pull flow:- Main branch and feature branch merging flow
  1. **Cloning and New Branch Creation:-** cd Dev1Project (create at folder of Dev1Project)-> git clone URL -> cd Learning-Git -> git checkout -b feature-login -> touch login.html -> git add . -> git commit -m "added login file" -> git push origin feature-login (upload new branch to github **if required**)
  
  2. **Merging new branch in main branch:-** git checkout main -> git merge feature-login -> git push (merging new branch in main branch in Github **if required**) 

  * ![Push/Pull flow](feature_branch_flow.png)

  












  
