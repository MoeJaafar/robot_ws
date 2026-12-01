# Mohammad Jaafar

Ubuntu Linux Command Line & Git Exam

This exam tests practical Ubuntu terminal skills, progressing from basic commands to advanced Linux administration, file permissions, Git workflows, and troubleshooting.

The emphasis is on understanding commands and solving real-world engineering problems rather than memorizing syntax.

**Instructions:** Write the actual terminal command for every practical question. Multiple commands are allowed unless otherwise specified. For troubleshooting questions, explain the cause and provide a solution.

Use a temporary workspace for practical testing. Do not experiment with destructive commands or permission changes on system directories or important repositories.

## Section A — Basic Linux commands

10 questions · 10 marks

**Q1.** Display your current working directory.

**Answer:**

```
pwd
```

**Screenshot:**

![](images/image23.png)

**Q2.** List all files in the current directory, including hidden files, with their permissions, sizes and ownership.

**Answer:**

```
ls -la        # add -h for human-readable sizes: ls -lah
```

`-l` gives the long format (permissions, owner, group, size and date). `-a` also shows hidden files that start with `.`.

**Screenshot:**

![](images/image25.png)

**Q3.** Create the following directory structure using a single command.

```
robot_ws/
    ├── src/
    │   ├── navigation/
    │   └── localization/
    ├── config/
    └── logs/
```

**Answer:**

```
mkdir -p robot_ws/{src/{navigation,localization},config,logs}
```

`-p` creates the parent directories. Brace expansion `{}` creates all the branches in one command.

**Screenshot:**

![](images/image4.png)

**Q4.** Create three empty files using a single command:

- `main.cpp`
- `config.yaml`
- `README.md`

**Answer:**

```
touch main.cpp config.yaml README.md
```

**Screenshot:**

![](images/image26.png)

**Q5.** Copy the entire `robot_ws` directory into a directory called `backup`.

**Answer:**

```
mkdir -p backup && cp -r robot_ws backup/
```

`-r` copies the directory and everything inside it. The result is `backup/robot_ws/`.

**Screenshot:**

![](images/image9.png)

**Q6.** Rename `config.yaml` to `robot_config.yaml`.

**Answer:**

```
mv config.yaml robot_config.yaml
```

**Screenshot:**

![](images/image7.png)

**Q7.** Display the last 20 lines of `system.log`.

**Answer:**

```
tail -n 20 system.log
```

**Q8.** Display the absolute path of the Python 3 executable that your shell would run.

**Answer:**

```
which python3                    # or: command -v python3
readlink -f "$(which python3)"   # resolves symlinks to the real binary
```

**Screenshot:**

![](images/image16.png)

![](images/image10.png)

**Q9.** What is the difference between these commands?

```
cd /
cd ~
cd ..
cd -
```

**Answer:**

| **Command** | **Goes to** |
| --- | --- |
| `cd /` | The root of the whole filesystem<br>![](images/image15.png) |
| `cd ~` | Your home directory (`/home/moe`)<br>![](images/image27.png) |
| `cd ..` | The parent of the current directory (one level up)<br>![](images/image21.png) |
| `cd -` | The previous directory you were in (it toggles back and also prints that path)<br>![](images/image17.png) |

**Q10.** Display the manual and usage information for the `chmod` command.

**Answer:**

```
man chmod        # full manual page
chmod --help     # short usage summary
```

**Screenshot:**

![](images/image3.png)

## Section B — Intermediate Linux commands

10 questions · 15 marks

**Q11.** Find all `.cpp` files inside your home directory, including its subdirectories.

**Answer:**

```
find ~ -type f -name "*.cpp"
```

**Screenshot:**

![](images/image18.png)

**Q12.** Search recursively for the word `ERROR` inside all `.log` files in a directory, ignoring case.

**Answer:**

```
grep -rni "ERROR" --include="*.log" /path/to/dir
```

`-r` searches recursively, `-n` shows line numbers and `-i` ignores case.

**Screenshot:**

![](images/image13.png)

**Q13.** Count the number of lines containing `WARNING` in `robot.log`.

**Answer:**

```
grep -c "WARNING" robot.log
```

**Q14.** Explain the difference between:

```
echo "Robot started" > robot.log
echo "Robot started" >> robot.log
```

**Answer:**

- `>` **overwrites** the file. It creates the file if needed, and any old content is lost.
- `>>` **appends** to the end of the file. It also creates the file if needed, and the old content is kept.

Running the first command twice leaves one line in the file. Running the second command twice adds two lines.

**Q15.** Execute a command and save its standard output and standard error into two separate files.

```
python3 navigation.py
```

Expected output files:

`output.log` and `errors.log`

**Answer:**

```
python3 navigation.py > output.log 2> errors.log
```

File descriptor `1` is stdout and `2` is stderr. To send both to the same file instead: `> all.log 2>&1`.

**Screenshot:**

![](images/image32.png)

**Q18.** Display the available disk space and the total size of the `robot_ws` directory in human-readable format.

**Answer:**

```
df -h            # free/used space on all mounted filesystems
du -sh robot_ws  # total size of robot_ws
```

**Screenshot:**

![](images/image2.png)

![](images/image1.png)

**Q19.** Compress the `robot_ws` directory into `robot_backup.tar.gz`, then write the command to extract it.

**Answer:**

```
tar -czvf robot_backup.tar.gz robot_ws      # create
tar -xzvf robot_backup.tar.gz               # extract here
tar -xzvf robot_backup.tar.gz -C /some/dir  # extract elsewhere
```

`c` creates, `x` extracts, `z` uses gzip, `v` is verbose and `f` is the archive filename.

**Screenshot:**

![](images/image19.png)

**Q20.** Explain the purpose of each symbol and give an example.

| **Symbol** | **Purpose** |
| --- | --- |
| `\|` | ? |
| `&&` | ? |
| `\|\|` | ? |
| `&` | ? |
| `*` | ? |
| `$` | ? |

**Answer:**

| **Symbol** | **Purpose** | **Example** |
| --- | --- | --- |
| `\|` | Pipe: sends the stdout of one command into the stdin of the next | `ps aux \| grep ros` |
| `&&` | Runs the next command only if the previous one **succeeded** (exit 0) | `mkdir build && cd build` |
| `\|\|` | Runs the next command only if the previous one **failed** (non-zero exit) | `cd robot_ws \|\| echo "missing"` |
| `&` | Runs the command in the **background** | `gazebo &` |
| `*` | Wildcard (glob) that matches any characters in filenames | `rm *.log` |
| `$` | Expands a variable or a command substitution | `echo $HOME`, `echo $(date)` |

## Section C — Advanced Linux commands

10 questions · 20 marks

**Q21. Finding large files**

Find all regular files larger than 500 MB inside `/home` and display their paths without displaying permission-denied errors.

**Answer:**

```
find /home -type f -size +500M 2>/dev/null
```

`2>/dev/null` throws away stderr, which is where the "Permission denied" messages go.

**Screenshot:**

![](images/image5.png)

**Q22. Advanced filtering**

You have the following file, `robots.txt`:

```
robot1,active,80
robot2,inactive,30
robot3,active,95
robot4,active,65
robot5,inactive,20
```

Using terminal commands, display only the names of active robots whose battery level is greater than 70.

Expected output:

```
robot1
robot3Owner: ahmed · Group: robotics · File: launch.shOwner: ahmed · Group: robotics · File: launch.sh
```

**Answer:**

```
awk -F',' '$2 == "active" && $3 > 70 {print $1}' robots.txt
```

Output:

```
robot1
robot3
```

`-F','` splits each line on commas. `$1` is the name, `$2` is the status and `$3` is the battery level.

**Q25. Symbolic and hard links**

Consider:

```
touch original.txt
ln original.txt hardlink.txt
ln -s original.txt symlink.txt
rm original.txt
```

Which links will still work after deleting the original file? Explain why and describe the relationship between links and inodes.

**Answer:**

- **The hard link still works. The symbolic link breaks** and becomes a dangling link.
- An **inode** stores a file's data and metadata. A filename is only a directory entry that points to an inode.
- A **hard link** is a second name for the **same inode**. `rm original.txt` removes one name and lowers the inode's link count from 2 to 1. The data is freed only when the count reaches 0, so `hardlink.txt` still has the data.
- A **symlink** is a separate small file with its own inode. It stores a **path** (`original.txt`), not the inode. Once that path no longer exists, the symlink points to nothing.
- Hard links cannot span filesystems or (normally) point to directories. Symlinks can do both.

**Q26. Network troubleshooting**

A ROS 2 application cannot communicate with another computer on the same network.

Write commands to check the local IP address, network interfaces, remote host connectivity, routing table and listening TCP/UDP ports.

**Answer:**

```
ip addr show          # local IP addresses (or: hostname -I)
ip link show          # network interfaces and their up/down state
ping -c 4 <remote_ip> # remote host connectivity
ip route              # routing table
ss -tulpn             # listening TCP/UDP ports (+ owning process with sudo)
```

Extra ROS 2 checks: both machines need the same `ROS_DOMAIN_ID` (`echo $ROS_DOMAIN_ID`). Check the firewall with `sudo ufw status`. Test multicast discovery by running `ros2 multicast receive` on one machine and `ros2 multicast send` on the other.

**Screenshot: can’t show my ip address sorry mr khaled**

![](images/image14.png)

**Q27. Find and delete**

Write a command to find all `.log` files older than seven days inside `~/robot_ws/logs`.

First display the matching files, then write a separate command to delete them.

**Answer:**

```
find ~/robot_ws/logs -type f -name "*.log" -mtime +7          # preview
find ~/robot_ws/logs -type f -name "*.log" -mtime +7 -delete  # delete
```

**Q28. System resources**

Your Ubuntu computer becomes extremely slow while running Gazebo.

Write commands to identify:

- CPU consumption per process.
- RAM consumption per process.
- Available memory.
- GPU utilization (NVIDIA).
- Disk usage.
- The five processes consuming the most memory.

**Answer:**

```
top                               # live CPU/RAM per process (or htop)
ps aux --sort=-%cpu               # CPU per process, highest first
ps aux --sort=-%mem               # RAM per process, highest first
free -h                           # available memory
nvidia-smi                        # NVIDIA GPU utilization & memory
df -h                             # disk usage per filesystem
ps aux --sort=-%mem | head -n 6   # top 5 by memory (+1 header line)
```

**Screenshot:**

![](images/image28.png)

![](images/image8.png)

![](images/image20.png)

![](images/image11.png)![](images/image30.png)![](images/image22.png)

**Q29. Bash scripting**

Write a Bash script that checks whether a directory called `robot_ws` exists in the current working directory.

If it exists, create a compressed backup containing the current date in its filename. Otherwise, print an error message and return a nonzero exit status.

**Answer:**

```
#!/usr/bin/env bash

if [ -d "robot_ws" ]; then
    backup="robot_ws_backup_$(date +%Y-%m-%d).tar.gz"
    tar -czf "$backup" robot_ws
    echo "Backup created: $backup"
else
    echo "Error: robot_ws directory not found in $(pwd)" >&2
    exit 1
fi
```

To run it: `chmod +x backup.sh && ./backup.sh`.

**Screenshot:**

![](images/image12.png)

**Q30. Command analysis**

Explain every component of this command and its final output:

```
ps aux | sort -nrk 3 | head -n 5
```

How would you modify it to sort by memory usage instead of CPU usage?

**Answer:**

- `ps aux` lists every process: `a` covers all users, `u` gives the user-oriented format, and `x` includes processes with no terminal. The columns are `USER PID %CPU %MEM ...`.
- `|` passes that list to `sort`.
- `sort -nrk 3`: `-n` sorts numerically, `-r` reverses the order (highest first) and `-k 3` uses column 3, which is `%CPU`.
- `head -n 5` keeps the first 5 lines.

The final output is **the 5 processes using the most CPU**. The header line is not numeric, so it sorts to the bottom and disappears.

To sort by memory, use column 4 (`%MEM`):

```
ps aux | sort -nrk 4 | head -n 5
```

## Section D — Linux permissions and ownership

Very hard

10 questions · 25 marks

**Q31. Understanding permissions**

You execute `ls -l` and obtain:

-rwxr-x---

Owner

# rwx

Value = ?

Group

# r-x

Value = ?

Others

# ---

Value = ?

Owner: ahmed · Group: robotics · File: launch.sh

Answer the following:

a. What does each permission mean?

b. Can a member of the `robotics` group modify the file?

c. Can another user outside the group execute it?

d. What is the numerical representation of these permissions?

**Answer:**

- The leading `-` means a regular file.
- Owner `rwx` = 4+2+1 = **7**. Group `r-x` = 4+0+1 = **5**. Others `---` = **0**.

a. `r` = read the contents, `w` = modify the contents, `x` = run it as a program. Here the owner can read, write and execute. The group can read and execute. Others have no access.

b. **No.** The group has no `w`, so its members can read and run the file but cannot modify it.

c. **No.** Others have `---`, so they cannot even read it.

d. **750**

**Q32. Permission conversion**

Complete the following table.

**Answer:**

| **Numeric permission** | **Symbolic permission** |
| --- | --- |
| `755` | `rwxr-xr-x` |
| `644` | `rw-r--r--` |
| `700` | `rwx------` |
| `640` | `rw-r-----` |
| `770` | `rwxrwx---` |
| `640` | `rw-r-----` |
| `555` | `r-xr-xr-x` |
| `600` | `rw-------` |

**Q33. Setting specific permissions**

A file called `controller.py` must have the following permissions:

| **User** | **Read** | **Write** | **Execute** |
| --- | --- | --- | --- |
| Owner | Yes | Yes | Yes |
| Group | Yes | No | Yes |
| Others | Yes | No | No |

Write two commands to achieve this:

a. Using numerical permissions.

b. Using symbolic permissions.

**Answer:** The owner needs rwx (7), the group r-x (5) and others r-- (4).

```
chmod 754 controller.py            # a. numeric
chmod u=rwx,g=rx,o=r controller.py # b. symbolic
```

**Q34. Modifying existing permissions**

A file currently has permission `644`.

Without using numerical permissions:

a. Add execute permission to the owner.

b. Remove read permission from others.

c. Add write permission to the group.

d. What is the final numerical permission after all three operations?

**Answer:** The file starts at `644` (`rw-r--r--`).

```
chmod u+x file   # a. → rwxr--r-- (744)
chmod o-r file   # b. → rwxr----- (740)
chmod g+w file   # c. → rwxrw---- (760)
```

d. The final permission is **760** (`rwxrw----`).

**Q35. Ownership and groups**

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

**Answer:**

```
sudo chown developer robot_ws                 # a.
sudo chgrp robotics robot_ws                  # b. (or: sudo chown :robotics robot_ws)
sudo chown -R developer:robotics robot_ws     # c.
sudo usermod -aG robotics developer           # d. -a = append, keeps other groups
groups developer                              # e. (or: id developer)
```

Without `-a`, `usermod -G` would **replace** all of the user's other supplementary groups. The new group membership takes effect at the user's next login (or run `newgrp robotics`).

**Q36. Directory permissions**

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

**Answer:** For `drwxr--r--`, the group has `r--`, which means **no** `x`. On a **directory**, `cd` (entering or traversing it) needs **execute (**`x`**)**. Read only lets you list the names of the entries. Without `x`, you cannot even access the files inside or see their details.

| **Permission** | **Regular file** | **Directory** |
| --- | --- | --- |
| `r` | Read the file's contents | List the names of entries (`ls`) |
| `w` | Modify the file's contents | Create, delete or rename entries inside it (needs `x` too) |
| `x` | Run it as a program | Enter it (`cd`) and access the files inside by name |

Fix: `chmod g+x workspace`, or `chmod 750 workspace`.

**Q37. Recursive permission challenge**

You have the following project:

```
robot_ws/
    ├── src/
    │   ├── main.cpp
    │   └── controller.cpp
    ├── config/
    │   └── params.yaml
    └── scripts/
        ├── start.sh
        └── stop.sh
```

Configure permissions according to these requirements:

| **Type** | **Required permission** |
| --- | --- |
| All directories | `755` |
| Regular non-script files | `644` |
| Shell scripts | `755` |

Write commands that work regardless of how many nested directories or files exist.

Why would the following command be inappropriate?

```
chmod -R 755 robot_ws
```

**Answer:**

```
find robot_ws -type d -exec chmod 755 {} +               # all directories
find robot_ws -type f -exec chmod 644 {} +               # all regular files
find robot_ws -type f -name "*.sh" -exec chmod 755 {} +  # shell scripts
```

The order matters: the last command re-adds execute only to the scripts.

**Why** `chmod -R 755 robot_ws` **is inappropriate:** it makes **every file executable**, including `main.cpp`, `controller.cpp` and `params.yaml`. That is wrong, because source and config files should never be run as programs. It also breaks the principle of least privilege and creates noisy mode changes in Git.

**Screenshot:**

![](images/image29.png)

**Q38. Understanding umask**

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

**Answer:** Files start from `666` and directories from `777`. The umask removes bits from these base modes.

a. `test.txt` → 666 &minus; 027 → **640** (`rw-r-----`)

b. `test_dir` → 777 &minus; 027 → **750** (`rwxr-x---`)

c. The permissions differ because the base modes differ. New files never get execute by default (base 666), for safety. Directories need `x` to be entered, so their base is 777.

d. Use `umask 077`. New files then get `600` and new directories `700`, so only the owner has access. To make it permanent, add `umask 077` to `~/.bashrc` (or `~/.profile`).

**Q39. Special permissions**

Explain the following special Linux permissions:

| **Permission** | **Numeric value** | **Purpose** |
| --- | --- | --- |
| SUID | `4000` | ? |
| SGID | `2000` | ? |
| Sticky bit | `1000` | ? |

Then explain these permission outputs:

```
-rwsr-xr-x
drwxrwsr-x
drwxrwxrwt
```

Why does `/tmp` normally have the sticky bit enabled?

**Answer:**

| **Permission** | **Numeric value** | **Purpose** |
| --- | --- | --- |
| SUID | `4000` | An executable runs with the **file owner's** privileges, not the caller's. Example: `/usr/bin/passwd` runs as root so it can edit `/etc/shadow`. |
| SGID | `2000` | On an executable, it runs with the **file's group**. On a **directory**, new files and subdirectories **inherit the directory's group** instead of the creator's primary group. |
| Sticky bit | `1000` | On a directory, only the **owner of a file** (or the directory owner, or root) can delete or rename it, even if others have write permission on the directory. |

- `-rwsr-xr-x`: a file with **SUID**. The `s` sits in the owner's execute position, so the file runs as its owner (e.g. `passwd`).
- `drwxrwsr-x`: a directory with **SGID**. The `s` sits in the group's execute position, so new files inherit the group. This is typical for shared team folders.
- `drwxrwxrwt`: a world-writable directory with the **sticky bit**. The `t` sits in the others' execute position. This is what `/tmp` looks like.

A capital `S` or `T` means the special bit is set but the underlying `x` is not.

**Why** `/tmp` **has the sticky bit:** every user must be able to create files in `/tmp`, so it is world-writable (`777`). Without the sticky bit, any user could delete or replace **other users'** temporary files. That would allow sabotage and symlink attacks. The sticky bit means users can only remove their own files.

**Q40. Shared engineering workspace**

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

**Answer:**

```
# 1. Group and members
sudo groupadd robotics                 # skip if it already exists
sudo usermod -aG robotics ahmed
sudo usermod -aG robotics omar
sudo usermod -aG robotics sara

# 2. Directory and ownership
sudo mkdir -p /opt/robot_project
sudo chown root:robotics /opt/robot_project

# 3. Permissions: rwx for group, nothing for others, + SGID (2) so new files inherit the group
sudo chmod 2770 /opt/robot_project

# 4. Default ACLs so new files/dirs stay group-writable regardless of each user's umask
sudo apt install acl                   # if setfacl is not installed
sudo setfacl -m g:robotics:rwx /opt/robot_project
sudo setfacl -d -m u::rwx,g::rwx,g:robotics:rwx,o::--- /opt/robot_project

# 5. Verify
ls -ld /opt/robot_project              # drwxrws---+ root robotics
getfacl /opt/robot_project
id ahmed
```

How each requirement is met:

- `2770` blocks other users entirely, and the SGID bit makes new files inherit the `robotics` group.
- The **default ACL** means new ordinary files are created group read/write. Files still don't get `x`, because programs create files with mode 666. New subdirectories get group `rwx` and inherit the SGID bit and the default ACL, so they stay accessible to the team.
- A default ACL overrides the user's umask, so the setup works even if someone has `umask 022`.
- Users must log out and back in for their new group membership to take effect.

## Section E — Git and real-world troubleshooting

10 questions · 30 marks

**Q41. Git fundamentals**

Explain the differences between the following four areas.

**Working directory**

Which Git command?

**Answer:** The actual files on disk that you are editing. Commands: `git status`, `git diff` (shows unstaged changes).

**Staging area**

Which Git command?

**Answer:** The index, which holds the changes selected for the next commit. Commands: `git add <file>`, `git diff --staged`, `git restore --staged <file>`.

**Local repository**

Which Git command?

**Answer:** The committed history stored in `.git` on your machine. Commands: `git commit -m "..."`, `git log`.

**Remote repository**

Write the commands required to transfer changes from the working directory to the remote repository.

**Answer:** The shared copy on a server (e.g. GitHub). Commands: `git push`, `git fetch`, `git pull`.

```
git add .
git commit -m "Describe the change"
git push origin main
```

**Q42. Git repository setup**

You have an existing project in `~/robot_ws`.

Write commands to:

a. Initialize a Git repository.

b. Configure your Git username and email.

c. Stage all files.

d. Create your first commit.

e. Rename the current branch to `main`.

f. Connect it to a remote GitHub repository.

g. Push the branch and configure upstream tracking.

**Answer:**

```
cd ~/robot_ws
git init                                              # a.
git config --global user.name "Your Name"             # b.
git config --global user.email "you@example.com"
git add .                                             # c.
git commit -m "Initial commit"                        # d.
git branch -M main                                    # e.
git remote add origin https://github.com/<user>/robot_ws.git   # f.
git push -u origin main                               # g. -u sets upstream
```

**Screenshot:**

![](images/image24.png)![](images/image6.png)

**Q43. Branch management**

Your repository contains a `main` branch.

Create a new branch called `feature/localization`, switch to it, commit your changes, push it to GitHub and then merge it into `main` locally.

Finally, delete the local feature branch.

**Answer:**

```
git switch main
git pull                                   # be up to date first
git switch -c feature/localization         # create + switch
# ...edit files...
git add .
git commit -m "Add localization feature"
git push -u origin feature/localization    # push to GitHub
git switch main
git merge feature/localization             # merge locally
git push origin main                       # (optional) publish the merge
git branch -d feature/localization         # delete local branch
```

![](images/image31.png)

**Q44. Git merge conflicts**

Two engineers modify the same line in `controller.cpp`.

Git produces:

```
<<<<<<< HEAD
double max_speed = 1.0;
=======
double max_speed = 2.0;
>>>>>>> feature/navigation
```

Explain:

a. What happened?

b. What does `HEAD` represent here?

c. How do you resolve the conflict if the correct value is `1.5`?

d. What commands complete the merge?

e. How can you abort the merge before completing it?

**Answer:**

a. Both branches changed the **same line** of `controller.cpp`, so Git cannot decide which version to keep. It stops with a **merge conflict** and inserts conflict markers into the file.

b. `HEAD` is the **current branch**, the one you are merging *into* (e.g. `main`). The part between `<<<<<<< HEAD` and `=======` is your version. The part between `=======` and `>>>>>>> feature/navigation` is the incoming branch's version.

c. Edit the file, delete all three marker lines and both old values, and leave only:

```
double max_speed = 1.5;
```

d. Then complete the merge:

```
git add controller.cpp
git commit            # or: git merge --continue
```

e. To abort the merge:

```
git merge --abort
```

**Q45. Git reset and revert**

Consider the following commit history:

Explain what happens to the commit history, staging area and working directory when executing each command independently:

```
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
git revert HEAD
```

Which approach is preferable when commit D has already been pushed to a shared branch? Why?

**Answer:** The diagram is missing from the exam; I assume the history `A — B — C — D` with `HEAD` → `D`.

| **Command** | **Commit history** | **Staging area** | **Working directory** |
| --- | --- | --- | --- |
| `git reset --soft HEAD~1` | Branch moves back to C (D is removed from the branch) | D's changes stay **staged** | Unchanged |
| `git reset --mixed HEAD~1` (default) | Branch moves back to C | Staging is reset, so D's changes become **unstaged** | Unchanged (the changes are still in the files) |
| `git reset --hard HEAD~1` | Branch moves back to C | Reset | Reset to C, so **D's changes are discarded** |
| `git revert HEAD` | **Adds a new commit E** that undoes D: `A—B—C—D—E` | Clean | Files match C's content |

**When D has already been pushed to a shared branch, use** `git revert`**.** It **adds** history instead of rewriting it, so teammates who already pulled D are not affected. `reset` rewrites history. Pushing after a reset needs `--force`, which breaks everyone else's copy of the branch and can destroy their work.

**Q46. Git stash**

You are working on `feature/slam`. Your changes are incomplete and include untracked files.

Your team leader asks you to immediately fix a bug on `main`.

Write a Git workflow that temporarily saves your current work, switches branches, fixes and commits the bug, returns to your original branch and restores your unfinished work.

Explain the difference between:

```
git stash apply
git stash pop
```

**Answer:**

```
# on feature/slam with unfinished work + untracked files
git stash push -u -m "WIP: slam"   # -u includes untracked files
git switch main
git pull
# ...fix the bug...
git add <fixed files>
git commit -m "Fix <bug>"
git push origin main
git switch feature/slam
git stash pop                      # restore unfinished work
```

- `git stash apply` restores the stash but **keeps it** in the stash list. This is useful if you want to apply it to several branches.
- `git stash pop` restores the stash and **removes it** from the list if it applies cleanly. If there is a conflict, it keeps the stash so nothing is lost.

**Q47. Git merge vs rebase**

Consider the following commit history:

Draw the resulting commit history for each scenario independently, starting from the diagram above.

Scenario A:

```
git switch main
git merge feature
```

Scenario B:

```
git switch feature
git rebase main
```

Explain which approach rewrites commit history and why rebasing a shared branch can cause problems.

**Answer:** The diagram is missing from the exam; I assume this history:

```
A — B — C          (main)
     \
      D — E        (feature)
```

**Scenario A — merge:**

```
A — B — C ——— M    (main)
     \       /
      D — E        (feature)
```

Git creates a new **merge commit M** with two parents, C and E. All original commits are kept unchanged.

**Scenario B — rebase:**

```
A — B — C          (main)
         \
          D' — E'  (feature)
```

D and E are replayed on top of C as **new commits D' and E'**. They have different hashes, and the result is a linear history.

**Rebase rewrites history:** it creates new commits that replace the old ones. If others have already based work on the old D and E, their history no longer matches yours. You would have to force-push, which can overwrite their commits and cause duplicate commits and confusing conflicts. Rule: **only rebase branches that you alone use.**

**Q48. GitHub authentication and permissions**

You attempt to push to a company repository:

```
git push origin feature/navigation
```

You receive:

```
remote: Permission to company/robotics.git
denied to developer.

fatal: unable to access repository:
The requested URL returned error: 403
```

Answer the following:

a. What are the possible causes of this error?

b. What is the difference between authentication and authorization?

c. How can you verify the configured remote URL?

d. Can you use your GitHub account password to authenticate Git operations over HTTPS?

e. How would you configure authentication using a personal access token or SSH?

f. Does successful authentication automatically give you write access to the repository?

g. Would executing `sudo git push` solve this problem? Explain.

**Answer:**

a. **Possible causes:**

- Your account has no write access to `company/robotics`. You may have read-only access, not be a collaborator, or not be in the right team.
- Git is using stale or cached credentials for the wrong account.
- An expired personal access token (PAT), or one without the right scopes (e.g. `repo`).
- The organization requires SSO authorization for your token.
- Branch protection rules block the push.
- The remote URL is wrong (e.g. it points to the company repo instead of your fork).

b. **Authentication** checks *who you are* (login, token or SSH key). **Authorization** decides *what you are allowed to do* (read or write access). A 403 error means you **authenticated** successfully but are **not authorized**.

c. Check the configured remote URL:

```
git remote -v
```

d. **No.** GitHub removed password authentication for Git operations in 2021. You must use a personal access token, SSH or a credential manager instead.

e. With a **personal access token** over HTTPS:

```
# Create a token on GitHub: Settings → Developer settings → Personal access tokens
git remote set-url origin https://github.com/company/robotics.git
git config --global credential.helper store   # or a credential manager
git push            # username = GitHub username, password = the token
# (or simply: gh auth login)
```

With **SSH**:

```
ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub      # paste into GitHub → Settings → SSH keys
ssh -T git@github.com          # test
git remote set-url origin git@github.com:company/robotics.git
git push origin feature/navigation
```

f. **No.** Authentication only proves your identity. Write access must be granted separately by a repository or organization admin.

g. **No.** `sudo` grants **local** root privileges on your machine, and GitHub knows nothing about them. It can make things worse: root uses different credentials and SSH keys (`/root/.ssh`) and different Git config, and it can leave root-owned files inside `.git`.

**Q49. Recovering lost commits**

You accidentally execute:

```
git reset --hard HEAD~3
```

You discover that the three removed commits contained important work.

Assuming the commits are still available locally:

a. How can you find their commit hashes?

b. How can you recover them?

c. Can Git also recover uncommitted changes discarded by `git reset --hard`?

d. What is the difference between `git log` and `git reflog`?

**Answer:**

a. Find the hashes with the reflog:

```
git reflog
```

It lists every position `HEAD` has been in, including the commit from before the reset.

b. Recover them:

```
git reset --hard HEAD@{1}       # go back to where HEAD was before the reset
# or, using the hash from the reflog:
git reset --hard <hash>
# or keep them safely on a new branch:
git branch recovered <hash>
```

c. **Generally no.** Uncommitted changes were never stored as commits, so they are gone. The one exception is changes that had been **staged** with `git add`: their contents exist as dangling blobs, which `git fsck --lost-found` can sometimes recover. Changes that were never staged are lost.

d. `git log` shows the **commit history reachable from the current branch**. That history is shared and pushed with the repository. `git reflog` is a **local-only log of everywhere** `HEAD` **and the branches have pointed**, including commits no longer reachable after a reset or rebase. Reflog entries expire after about 90 days by default.

**Screenshot:**

**Q50. Final troubleshooting challenge**

You join a robotics project and encounter the following problems:

```
$ ls -ld robot_ws
drwx------  root root  robot_ws

$ cd robot_ws
bash: cd: robot_ws: Permission denied
```

Assume you have authorized `sudo` access. After fixing the directory access, you encounter:

```
$ ./scripts/start.sh
bash: ./scripts/start.sh: Permission denied
```

After fixing the script:

```
$ git push origin main
! [rejected] main -> main (non-fast-forward)
error: failed to push some refs
```

After resolving the branch synchronization issue:

```
$ git status
Changes not staged for commit:
    modified: config/params.yaml

Untracked files:
    build/
    install/
    log/
```

Your objectives:

1. Fix the project ownership and permissions without using `chmod 777`.
2. Make the startup script executable.
3. Synchronize your local Git branch with the remote without losing existing work.
4. Prevent `build/`, `install/` and `log/` from being tracked.
5. Commit only the intended configuration and repository-management changes.
6. Successfully push your changes, assuming you have the required remote authorization.
7. Explain why using `sudo` for every command or force-pushing to `main` is considered bad practice.

Provide the complete sequence of commands and explain your decisions.

**Answer:**

```
# 1. Fix ownership & permissions (no 777)
sudo chown -R "$USER":"$USER" robot_ws      # take ownership (or "$USER":robotics for a team)
find robot_ws -path robot_ws/.git -prune -o -type d -exec chmod 755 {} +
find robot_ws -path robot_ws/.git -prune -o -type f -exec chmod 644 {} +
cd robot_ws

# 2. Make the startup script executable
chmod +x scripts/start.sh scripts/stop.sh   # 755
./scripts/start.sh

# 4. Ignore build artifacts (ROS 2 colcon output)
cat >> .gitignore <<'EOF'
build/
install/
log/
EOF

# 5. Commit only the intended changes (not build/install/log)
git status
git add .gitignore config/params.yaml scripts/start.sh scripts/stop.sh
git commit -m "Update params, make scripts executable, ignore colcon build output"

# 3. Synchronize with the remote without losing work
git fetch origin
git pull --rebase origin main      # replay my commit on top of the remote's
#   if conflicts: edit files → git add <file> → git rebase --continue
#   (alternative: git pull origin main to merge instead of rebase)

# 6. Push
git push origin main
```

Why I did it this way:

- **Ownership:** the directory belonged to `root` with `700`, so nobody else could even enter it. `chown` hands it to the developer. The `find` commands then set 755 on directories and 644 on files, which gives everyone exactly the access they need. `777` would let **any** user modify the code and scripts, which is a security hole. The `.git` directory is left alone so its internal permissions stay intact.
- **Script:** it lacked the `x` bit. Git records that bit, so committing it fixes the script for teammates too.
- **Non-fast-forward:** the remote has commits you don't have. Committing first and then running `pull --rebase` (or a merge) **integrates** both histories without discarding anyone's work.
- **.gitignore:** `build/`, `install/` and `log/` are generated by `colcon build`. They are large, machine-specific and can always be rebuilt. If any of them had already been committed, also run `git rm -r --cached build install log`.
- **Selective** `git add`**:** staging the files explicitly, instead of using `git add .`, makes sure only the intended changes are committed.
1. **Why** `sudo` **everywhere and force-pushing to** `main` **are bad practice:**
- `sudo` **for everything:**
   - Files end up owned by root (which caused this exact problem).
   - Git then uses root's credentials, keys and config instead of yours.
   - A small mistake can damage the whole system.
   - It breaks the principle of least privilege.
   - `sudo` should be used only for genuine administration tasks, such as the single `chown` above.
- `git push --force` **to** `main`**:**
   - It overwrites the remote history with yours, permanently deleting teammates' commits that you didn't have.
   - It breaks everyone's local clones.
   - It is usually blocked by branch protection.
   - The correct fix is to **pull, integrate and then push normally**. If you ever truly need to force-push to your *own* branch, use `--force-with-lease`.
