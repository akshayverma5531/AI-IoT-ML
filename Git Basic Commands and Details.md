1. To clone/copy repo/folder into your pc -> git clone **copy URL link from github**
2. To download main branch to your pc - > git pull origin main
3. To create new branch inside your main branch -> git checkout -b new-branch
4. To create new file in this new branch - > notepad login.html
5. To stages all new, modified, and deleted files in your current directory and its subdirectories so they are ready to be saved in your next git commit - > git add .
6. To save file into github -> git commit -m "login file updated" -> enter

   **Breakdown of the Command:**

   **git**- add moves changes from your working directory into Git's staging area (index), telling Git which updates to include in the next snapshot.

    **.** - (dot) represents your current folder and everything nested inside it (excluding anything listed in .gitignore).

7. 

# Pull Request (PR) Creation, merging into main branch after approval:-
1. open CMD -> mkdir D:\AI-IoT-ML -> cd AI-IoT-ML -> git clone **copy URL link from github** -> cd AI-IoT-ML (repository (**repo**) name) -> git pull origin main (download latest code from github) -> git checkout -b **new branch name (eg login)** (to make new feature branch) -> enter -> notepad login.html (create new login.html file in new-branch) - >Enter -> git add .   (changes finalized) -> git commit -m "login file updated"  (save the file and print message login file updated)-> enter  -> git push origin **new branch name** (eg **login**) (to upload new branch in github site)-> enter
2.  
