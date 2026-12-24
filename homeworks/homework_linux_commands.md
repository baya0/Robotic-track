# Ubuntu Linux Command Line & Git Exam

Each question is a heading, and its answer is written under it.

&nbsp;

════════════════════════════════════════

# Section A — Basic Linux commands

*10 questions · 10 marks*

════════════════════════════════════════

&nbsp;

### 1. Display your current working directory.

/home/bayan

### 2. List all files in the current directory, including hidden files, with their permissions, sizes and ownership.

ls -lah

### 3. Create this directory structure using a single command: robot_ws/ containing src/navigation/, src/localization/, config/ and logs/.

mkdir -p robot_ws/{src/navigation,src/localization,config,logs}

### 4. Create three empty files using a single command: main.cpp, config.yaml, README.md.

touch main.cpp config.yaml README.md

### 5. Copy the entire robot_ws directory into a directory called backup.

cp -r robot_ws backup

### 6. Rename config.yaml to robot_config.yaml.

mv config.yaml robot_config.yaml

### 7. Display the last 20 lines of system.log.

tail -20 system.log

### 8. Display the absolute path of the Python 3 executable that your shell would run.

_Answer:_ which python3

### 9. What is the difference between cd / , cd ~ , cd .. and cd - ?

_Answer:_ 
1- cd ~ : goes to home directory ||
2- cd / : goes to root of the whole filesystm which contain home dict and all other system directories ||
3- cd .. : goes up one level to parent folder ||
4- cd - : goes back to previous directory

### 10. Display the manual and usage information for the chmod command.

_Answer:_ man chmod

&nbsp;

════════════════════════════════════════

# Section B — Intermediate Linux commands

*10 questions · 15 marks*

════════════════════════════════════════

&nbsp;

### 11. Find all .cpp files inside your home directory, including its subdirectories.

_Answer:_ 

find ~ -name "*.cpp" -type f

### 12. Search recursively for the word ERROR inside all .log files in a directory, ignoring case.

_Answer:_ 

grep -ri "error" --include="*.log" ~/test_logs

### 13. Count the number of lines containing WARNING in robot.log.

_Answer:_

grep -c "WARNING" robot.log

### 14. Explain the difference between echo "Robot started" > robot.log and echo "Robot started" >> robot.log.

_Answer:_ > overwrites the files 
|| >> appends to the file

### 15.Execute a command and save its standard output and standard error into two separate files.

```
python3 navigation.py
```

Expected output files:

`output.log` and `errors.log`

_Answer:_ 
   
   python3 navigation.py > output.log 2> errors.log



### 18. Display the available disk space and the total size of the robot_ws directory in human-readable format.

_Answer:_  

df -h
du -sh robot_ws

### 19. Compress the robot_ws directory into robot_backup.tar.gz, then write the command to extract it.

_Answer:_

tar -czvf robot_backup.tar.gz robot_ws
tar -xzvf robot_backup.tar.gz


### 20. Explain the purpose of each symbol and give an example.

| Symbol | Purpose | Example |
| :---- | :---- | :---- |
| `\|` | chain ( output to input) | ls -la \| grep "test" |
| `&&` | and then (if success) | mkdir backup && cd backup |
| `\|\|` | or else (if failure) | cd logs \|\| echo "no logs folder" |
| `&` | Run in background | python3 app.py &
| `*` | anything | ls *.log
| `$` | value of var | echo $HOME

&nbsp;

════════════════════════════════════════

# Section C — Advanced Linux commands

*10 questions · 20 marks*

════════════════════════════════════════

&nbsp;

### 21. Finding large files — Find all regular files larger than 500 MB inside /home and display their paths without permission-denied errors.

_Answer:_

find /home -type f -size +500M 2>/dev/null

### 22. Advanced filtering — Using robots.txt below, display only the names of active robots whose battery level is greater than 70 (expected: robot1, robot3).

    robot1,active,80
    robot2,inactive,30
    robot3,active,95
    robot4,active,65
    robot5,inactive,20

_Answer:_

cat robots.txt | awk -F',' '$2=="active" && $3>70 {print $1}'
##
### 25. Symbolic and hard links — After running the commands below, which links still work? Explain why, and describe the relationship between links and inodes.

    touch original.txt
    ln original.txt hardlink.txt
    ln -s original.txt symlink.txt
    rm original.txt

_Answer:_

### hardlik.txt still works 
cuz it is a second name for the same file data (same inode)
deleting original.txt only remove one name ,the data stays because another name still points to it 
###
### symlink.txt does not work 
because it is a pointer to the original file path, and when the original file is deleted, the pointer becomes invalid

##

### 26. Network troubleshooting — A ROS 2 application cannot reach another computer on the same network. Write commands to check the local IP address, network interfaces, remote host connectivity, routing table and listening TCP/UDP ports.

_Answer:_

ip a # interfaces+local ip addresses
ip link show #interface state (Up/down)
ping -c 4 192.168.1.20
ip route
sudo ss -tulpn

##
### 27. Find and delete — Find all .log files older than seven days inside ~/robot_ws/logs. First display them, then write a separate command to delete them.

_Answer:_

find ~/robot_ws/logs -name "*.log" -mtime +7
find ~/robot_ws/logs -name "*.log" -mtime +7 -delete

##

### 28. System resources — Your computer becomes very slow while running Gazebo. Write commands to show CPU per process, RAM per process, available memory, NVIDIA GPU usage, disk usage, and the five processes using the most memory.

_Answer:_

top                   #live cpu per process
ps aux --sort=-%mem | head    #ram per process
free -h                #available memory
nvidia-smi             #gpu utilization
df -h                  #disk usage
ps aux --sort=-%mem | head -n 6   #five processes using most memory

##


### 29. Bash scripting — Write a script that checks whether robot_ws exists in the current directory. If it does, create a compressed backup with the current date in its filename. If not, print an error and exit with a nonzero status.

_Answer:_

```bash
#!/bin/bash

if [ -d "robot_ws" ]; then
    tar -czf robot_ws_backup_$(date +%Y%m%d).tar.gz robot_ws
else
    echo "Error: robot_ws does not exist" >&2
    exit 1
fi
```

##
### 30. Command analysis — Explain every part of ps aux | sort -nrk 3 | head -n 5 and its output. How would you sort by memory instead of CPU?

_Answer:_

ps aux  -->  list all running processes

| -- > pass the output to the next command

sort -nrk 3 --> sort by column 3 (%CPU)

head -n 5 --> show only the top 5

Output: 5 process 

 if it is by memory then 
 ps aux | sort -nrk 4 | head -n 5

&nbsp;

════════════════════════════════════════

# Section D — Linux permissions and ownership

*Very hard · 10 questions · 25 marks*

════════════════════════════════════════

&nbsp;

### 31. Understanding permissions

You execute `ls -l` and obtain:

\-rwxr-x---

Owner

# **rwx**

Value \= 7

Group

# **r-x**

Value \= 5

Others

# **\---**

Value \= ?

Owner: ahmed · Group: robotics · File: launch.sh

Answer the following:

a. What does each permission mean?

b. Can a member of the `robotics` group modify the file?

c. Can another user outside the group execute it?

d. What is the numerical representation of these permissions?

_Answer:_
```
a- r= read , w= write ,x=execute
b-no , the group has no w access so they can only read and execute 
c-no others have no permissions at all 
d-750 
```
##
### 32. Permission conversion

Complete the following table.

| Numeric permission | Symbolic permission |
| :---- | :---- |
| `755` | rwxr-xr-x |
| `644` | rw-r--r-- |
| `700` | rwx------ |
| `640` | rw-r----- |
| 770 | `rwxrwx---` |
| 660 | `rw-rw-----` |
| 555 | `r-xr-xr-x` |
| 600 | `rw-------` |


### 33. Setting specific permissions

A file called `controller.py` must have the following permissions:

| User | Read | Write | Execute |
| :---- | :---- | :---- | :---- |
| Owner | Yes | Yes | Yes |
| Group | Yes | No | Yes |
| Others | Yes | No | No |

Write two commands to achieve this:

a. Using numerical permissions.

b. Using symbolic permissions.

_Answer:_

```
a- chmod 754 controller.py
b- chmod u=rwx,g=rx,o=r controller.py
```

### ***34.Modifying existing permissions**

A file currently has permission `644`.

Without using numerical permissions:

a. Add execute permission to the owner.

b. Remove read permission from others.

c. Add write permission to the group.

d. What is the final numerical permission after all three operations?

_Answer:_ 
```
a-chmod u=rwx file
b-chmod o= file
c-chmod g=rw file
d= rwxrw which is = 760

```

### ***35. Ownership and groups***

A directory has the following ownership:

```
drwxr-x--- root root robot_ws
```

You have a user called `developer` and a group called `robotics`.

Write commands to:

a. Change the owner to `developer`.

b. Change the group to `robotics`.

c. Apply ownership changes recursively.

d. Add `developer` to the `robotics` group without removing existing group memberships.

e. Verify that the user belongs to the group.

_Answer:_
```
a-sudo chown developer robot_ws
b-sudo chown :robotics robot_ws
c-sudo chown -R developer:robotics robot_ws
d-sudo usermod -aG robotics developer
e-groups developer
```

### 36.Directory permissions

Consider the following directory:

```
drwxr--r-- ahmed robotics workspace
```

A member of the `robotics` group attempts to execute:

```
cd workspace
```

They receive:

```
Permission denied
```

Explain why this happens even though they have read permission.

Explain what read, write and execute permissions mean for a directory compared with a regular file.

_Answer:_
 the group has read only no execute ...

| Permission | On a **file** | On a **directory** |
|---|---|---|
| r | read contents | list names inside |
| w | modify contents | create/delete/rename files inside it |
| x | run it  | enter it and access files within |
 



### 37.Recursive permission challenge

You have the following project:

robot\_ws/  
&nbsp;&nbsp;&nbsp;&nbsp;├── src/  
&nbsp;&nbsp;&nbsp;&nbsp;│   ├── main.cpp  
&nbsp;&nbsp;&nbsp;&nbsp;│   └── controller.cpp  
&nbsp;&nbsp;&nbsp;&nbsp;├── config/  
&nbsp;&nbsp;&nbsp;&nbsp;│   └── params.yaml  
&nbsp;&nbsp;&nbsp;&nbsp;└── scripts/  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── start.sh  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── stop.sh

Configure permissions according to these requirements:

| Type | Required permission |
| :---- | :---- |
| All directories | `755` |
| Regular non-script files | `644` |
| Shell scripts | `755` |

Write commands that work regardless of how many nested directories or files exist.

Why would the following command be inappropriate?

```
chmod -R 755 robot_ws
```
_Answer:_
```
find robot_ws -type d -exec chmod 755 {} +
find robot_ws -type f ! -name "*.sh" -exec chmod 644 {} +
find robot_ws -type f -name "*.sh" -exec chmod 755 {} +


```
the following command applies 755 to all directories and files which does not fill the requirements of different permissions per type
##

### 38.Understanding umask

A user executes:

```
umask 027
touch test.txt
mkdir test_dir
```

Assuming normal file creation modes and no inherited ACLs:

a. What is the permission of `test.txt`?

b. What is the permission of `test_dir`?

c. Why are the permissions different?

d. How would you configure the default permissions so that only the owner has access?

_Answer:_
```
a-files start with 666 so 666-027 = 640 so rw-r-----
b-folder start with 777 so 777-027= 750 so rwxr-x---
c-cuz files and folders have different default permissions folders keep the x to enter them 
meanwhiile files have read and write only
d-owner mearn removing rwx from group and others 
so umask 077 
```

##
### 39 -**Special permissions**

Explain the following special Linux permissions:

| Permission | Numeric value | Purpose |
| :---- | :---- | :---- |
| SUID | `4000` | Allows a user to execute a file with the permissions of the files owner |
| SGID | `2000` | Allows a user to execute a file with the permissions of the files group |
| Sticky bit | `1000` | Allows only the owner of a file/directory to delete or rename it, even if others have write permissions |

Then explain these permission outputs:

```
-rwsr-xr-x  : file with suid the owners x became s (rws) = runs as owner

drwxrwsr-x  : directory with sgid the groups x became s (rws) = new files inherit group

drwxrwxrwt  : directory with sticky bit the others x became t (rwx) = only owner can delete
```

Why does `/tmp` normally have the sticky bit enabled?

_Answer:_

The sticky bit keeps the folder shared while making sure only a file's owner (or root) can remove it.
and everyone must be able to cretae files in tmp

##
### 40. Shared engineering workspace

You are managing a robotics engineering team.

There are three users:

`ahmed`, `omar`, `sara`

Create a shared directory:

```
/opt/robot_project
```

Requirements:

- All three users belong to the `robotics` group.  
- All three can read, create and modify ordinary shared project files.  
- Other users cannot access the directory.  
- Newly created files inherit the `robotics` group.  
- Newly created ordinary files are group-writable by default.  
- New subdirectories remain accessible to the team.

Write all required administration commands. Consider ownership, SGID and default ACLs.

_Answer:_

```
1- create the group :
sudo groupadd robotics
sudo mkdir -p /opt/robot_project

2-add  users to the group :
sudo usermod -aG robotics ahmed
sudo usermod -aG robotics omar
sudo usermod -aG robotics sara

3-Owner = root, group = robotics:
sudo chown root:robotics /opt/robot_project

4- Permissions: owner rwx, group rwx, others nothing  = 770 :
sudo chmod 770 /opt/robot_project

5-new files inherit the group:
sudo chmod g+s /opt/robot_project

6- Default ACLs: new files group-writable, new dirs keep group access :

sudo setfacl -d -m u::rwx,g::rwx,o::--- /opt/robot_project

sudo setfacl -d -m g:robotics:rwx /opt/robot_project

```


&nbsp;

════════════════════════════════════════

# Section E — Git and real-world troubleshooting

*10 questions · 30 marks*

════════════════════════════════════════

&nbsp;

### 41.Git fundamentals

Explain the differences between the following four areas.

**Working directory**

Which Git command?

**Staging area**

Which Git command?

**Local repository**

Which Git command?

**Remote repository**

Write the commands required to transfer changes from the working directory to the remote repository..

_Answer:_

| Area | What it is | Command |
|---|---|---|
| **Working directory** | Files on disk you edit | (edit files directly) |
| **Staging area** | Files marked for the next commit | `git add <file>` |
| **Local repository** | Committed history in `.git` | `git commit -m "msg"` |
| **Remote repository** | Copy on GitHub/GitLab | `git push origin main` |


| Step | Command |
|---|---|
| Working → Staging | `git add .` |
| Staging → Local | `git commit -m "msg"` |
| Local → Remote | `git push origin main` |
| Remote → Local | `git pull origin main` |


##

### 42 -Git repository setup

You have an existing project in `~/robot_ws`.

Write commands to:

a. Initialize a Git repository.

b. Configure your Git username and email.

c. Stage all files.

d. Create your first commit.

e. Rename the current branch to `main`.

f. Connect it to a remote GitHub repository.

g. Push the branch and configure upstream tracking.

_Answer:_

```
git init
git config --global user.name "baya0"
git config --global user.email "bayanar00@gmail.com"
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/baya0/Robotic-track.git
git push -u origin main
```

### 43. Branch management — From main: create feature/localization, switch to it, commit, push it to GitHub, merge it into main locally, then delete the local feature branch.

_Answer:_

```
git checkout -b feature/localization
git add .
git commit -m "Add localization feature"
git push -u origin feature/localization
git checkout main
git merge feature/localization
git push origin main
git branch -d feature/localization

```



### 44. Git merge conflicts — Two engineers changed the same line in controller.cpp:

    <<<<<<< HEAD
    double max_speed = 1.0;
    =======
    double max_speed = 2.0;
    >>>>>>> feature/navigation

(a) What happened? (b) What does HEAD mean here? (c) Resolve it with the value 1.5. (d) Which commands finish the merge? (e) How do you abort the merge?

_Answer:_

```
a-Two branches changed the exact same line in controller.cpp. Git doesn't know which version to keep, so it stopped the merge and inserted conflicted markers to ask us to choose 

b-head is our current branch the one we are merging into 

c- we have to edit the file so it contains only the correct code, with all three marker lines deleted:
double max_speed = 1.5;

d- 
git add controller.cpp
git commit -m "Resolve merge conflict"
git push origin main

e-git merge --abort


```
##
### 45. Git reset and revert — What happens to the history, staging area and working directory with git reset --soft HEAD~1, git reset --mixed HEAD~1, git reset --hard HEAD~1 and git revert HEAD? Which is better if commit D was already pushed to a shared branch, and why?
*(The commit history diagram is missing T_T)*

_Answer:_



##
### 46. Git stash — On feature/slam with unfinished work (including untracked files), you must fix a bug on main now. Write the workflow to save your work, switch, fix and commit, come back, and restore your work. What is the difference between git stash apply and git stash pop?

_Answer:_
```
git stash -u  //save current work include untracked files
git checkout main
git add .
git commit -m "Fix bug on main"
git checkout feature/slam
git stash pop

```

difference between apply and pop ...
| Command | Action | Deletes stash? |
| :--- | :--- | :--- |
| `git stash apply` | Restores changes | **No** (keeps a backup in the stash list) |
| `git stash pop` | Restores changes | **Yes** (removes it from the stash list) |


##
### 47. Git merge vs rebase — Draw the history after (A) git switch main + git merge feature, and (B) git switch feature + git rebase main. Which rewrites history, and why is rebasing a shared branch a problem?
*(The commit history diagram is missing too t_T )*

_Answer:_

##
### 48. GitHub authentication and permissions — git push origin feature/navigation fails with "Permission to company/robotics.git denied to developer … error: 403". (a) Possible causes? (b) Authentication vs authorization? (c) How to check the remote URL? (d) Can you use your GitHub password over HTTPS? (e) How to set up a token or SSH? (f) Does authentication give write access automatically? (g) Would sudo git push fix it?

_Answer:_
**a. Causes:** Wrong GitHub account/token, no collaborator access.

**b. Authentication vs. Authorization:** 
Authentication = who you are. Authorization = what you can do.

**c. Verify remote URL:**
git remote -v

**d. Use password?** 
No. GitHub requires a PAT or SSH.

**e. Configure:**
- **PAT:** Use the token instead of a password when prompted.
- **SSH:** Add public key to GitHub, then: git remote set-url origin git@github.com:company/robotics.git

**f. Does auth give write access?** 
No. Auth proves identity, permissions is separate.

**g. Does sudo git push work?** 
No. GitHub checks your GitHub account, not local Linux root privileges.

##
### 49. Recovering lost commits — You ran git reset --hard HEAD~3 and lost three important commits. (a) How do you find their hashes? (b) How do you recover them? (c) Can Git recover uncommitted changes lost by reset --hard? (d) What is the difference between git log and git reflog?

_Answer:_

a. Run git reflog to see the hashes of the recent commits.

b. Copy the hash of the lost commit and run git reset --hard <hash>

c. No. git reset --hard permanently deletes uncommitted changes.

d. git log shows the current branch's commit history. git reflog shows the local history of all HEAD movements, including "lost" commits.


##
### 50. Final troubleshooting challenge — You join a project and hit these problems one after another:

    $ cd robot_ws
    bash: cd: robot_ws: Permission denied      (robot_ws is drwx------ root root)

    $ ./scripts/start.sh
    bash: ./scripts/start.sh: Permission denied

    $ git push origin main
    ! [rejected] main -> main (non-fast-forward)

    $ git status
    modified: config/params.yaml
    untracked: build/  install/  log/

Give the full command sequence and explain it: (1) fix ownership and permissions without chmod 777, (2) make the script executable, (3) sync with the remote without losing work, (4) stop build/, install/ and log/ from being tracked, (5) commit only the intended changes, (6) push, (7) explain why using sudo for everything or force-pushing to main is bad practice.

_Answer:_


**1. Fix project ownership and permissions**

    sudo chown -R $USER:$USER robot_ws
    chmod 755 robot_ws

I used chown to change the project ownership from root to my user. This allows me to work with the files without using sudo every time.

The `755` permission gives the owner full access, while others can only read and access the directory.

**2. Make the startup script executable**

    chmod +x scripts/start.sh

The script needs execute permission before it can run. I used `chmod +x` to make it executable.

**3. Synchronize the local branch without losing work**

    git pull --rebase origin main

The push was rejected because the remote branch had new commits. I used `--rebase` to update my local branch and place my commits on top of the latest remote changes.

**4. Prevent build folders from being tracked**

    echo -e "build/\ninstall/\nlog/" >> .gitignore

These folders contain generated files, so there is no need to track them in Git. I added them to `.gitignore` to keep the repository clean.

**5. Commit only the intended changes**

    git add .gitignore config/params.yaml
    git commit -m "Update config and add build folders to gitignore"

I staged only the two files I wanted to commit. This avoids accidentally including generated files or unrelated changes.

**6. Push the changes**

    git push origin main

After committing the changes, I pushed the updated local branch to the remote repository.

**7. Why should I avoid using sudo for everything and force-pushing to main?**

- Using sudo for everything can create root-owned files and cause permission problems later. It is better to use administrator privileges only when necessary.
- Force-pushing to main can overwrite remote commits and rewrite shared Git history. This may cause problems for other team members working on the same branch.
