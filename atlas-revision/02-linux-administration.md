# Linux Administration Essentials

## 1. User and Group Manangement.

## 2.File Ownership and Permissions.

## 3. Process Management.

## 4 Package Mangement.

## 5 System Services and systemd.

## 6 System Logs and Troubleshooting.


### 1. User and Group Management

#### 1.1 Introduction to Linux Users

Linux is a multi-user operating system that allows multiple users to access and use the same computer or server with different permissions and levels of access.

User management helps administrators control who can access the system and what each user is allowed to do.

#### 1.2 Types of Linux Users 
**Root User**

The root user is the superuser in Linux. It has almost complete control over the system and can perfrom administrative tasks such as installing software,managing users, modifying system configurations and controlling sevices.

The root user has a UID of 0.

**Regular Users**

Regular users are ordinary accounts created for people who need to access the system. they have limited perssions and generally require elevated privileges to modify protected system files.

**System Users**

System users are accounts used by system services and applications to perform background operations. Examples include WWW-data and postgres.

#### 1.3 Understanding UID

UID stands for User ID. It is a numerical identifier assigned to every Linux user.

- Root user:UID 0.
- Regular user:commonly UID 1000 and above.
- System users:commonly assigned lower UIDs, depending on system configuration.

#### 1.4 Important User Management Commands

| command | Purpose |
|---------|---------|
|`whoami` | Displays the current username. |
|`id` | Displays users ID and grup information. |
| `who` | Shows currently logged in users. |
|`sudo` | Executes commands with elevated privileges. |
| `su` | Switches to another user. |
| `useradd` | Create a user account. |
| `usermod` | Modifies a user account. |
| `userdel` | Deletes a user account. |
| `passwd` | Changes a user's password. |

#### 1.5 Understanding User Identification Commands
**whoami**

Displays the Username of the currently logged-in user.

**id**

Displays the UID, primary GID and supplement group memberships of a user.

**Exanple:**
```bash
id
```
These commands are useful for identifying users and uderstanding their access privileges on the Linux system.

#### 1.6 Adding User to Groups
```bash
sudo usermod -aG developers atlasdev1
```
**Explanation:**

- `usermod:` Modifies a user account.
- `-a:` Appends membership without replacing existing supplementary groups.
- `-G:` Specifies supplementary groups.
- `developers:` The target group.
- `atlasdev1:` The user being modified.

**To add another developer:**
```bash
sudo usermod -aG atlasdev1 developers
```
To remove a user from a suppliementary group:

```bash
sudo gpasswd -d atlasdev1 developers
```
**Important:** usemod -G without -a replaces the user's existing supplementary group list. use it carefully.

#### 1.7 Practical: Atlas Developer Team Scenario

The Atlas project requires two developers to collaborate. instead of managing thier access separately, a shared group called developers is created.

**Create the group**
```bash
sudo groupadd developers
```
**Create developer accounts**

```bash
sudo adduser atlasdev1
sudo adduser atlasdev2
```
**Add both developers to the group**

```bash
sudo usermod -aG developer atlasdev1
sudo usermod -aG developer atlasdev2
```
**Verify membership**

```bash
groups atlasdev1
groups atlasdev2
id atlasdev1
id atlasdev2
```

**Expected result**

Both account should show developers among their supplementary groups.

#### 1.8 Practical Results

The following account were successfully created:

| **Username** | **UID** | **Primary Group** | **Suppplementary Group** |
|--------------|---------|-------------------|--------------------------|
| atlasdev1 | 1004 | atlasdev1 | developers |
| atlasdev2 | 1005 | atlasdev2 |developers |

- Developer group GID: 1013
- Both users were successfully added and verified.

The developers were successfuly added to the developers group and their group memebership were verified using the  `groups` and `id` commands.

#### 1.8 Security Importance

User and group management supports:

- Access control.
- Least privilege.
- Accountability.
- Separation of responsibilities.
- Easier administration of shared resources.

#### 1.9 Conclusion
User and group management is an important part of Linux administration. It enable DevOps engineers to create accounts, organise users into groups and manage access to system resources securely.

## 2. File Ownership and Permissions

### 2.1 Introduction

File ownership and permission are important aspects of Linux system administration. they determine who owns a file directory and what actions different users are allowed to perform on it.

Linux is a multi-user operating system. this means that multiple users can access and work on the same computer or server.

However, not every users should have unrestricted access to every file and directory. for example in DevOps environment, developers may need permission to access application files, while sensitive configuration files containing database credentials should only be accessible to authorised users.

Linux uses file ownership and permission settings to control access to these resources.

Understanding file ownership and permissions helps system administrators and DevOps engineers to:

- Protect sensitive files and directories.
- Prevent unauthorised access.
- Control who can read, modify, or execute files.
- Manage shared directories among team members.
- Maintain security through the principle of least privilege.
- Prevent accidental modification or deletion of important files.

**Real world DevOps application:**

In my Atlas project, different users may need access to application files, deployment script, logs, and configuration files. proper ownership and permissions ensure that each user has only the access required to perform their responsibilities.

### 2.2 Understanding Linux File Ownership
In Linux, every file and directory has an owner and an associated group. 

The two main ownership categories are:

1. User(Owner)
2. Group

**1. User(Owner)**

The user owner is the specific Linux account that owns a file or directory. for example, If the user `bethel` creates a file called `appy.py`, the file will normally belong to `bethel`. 

**Group**

The group owner is the Linux group associated with the file or directory. Group ownership allows multiple users who belong to the same group receive shared access according to the group's assigned permissions.

**Important distinction:**

Owner and permissions are related but different concepts.
- Ownership identifies the user and group associated with a file.
- Permissions determine what the owner, group, and other users can do with that file.

### 2.3 Understanding Linux File Permissions

Linux permission control the type of access users have to files and directories. There are three basic permission types in Linux:
| **Permission** | **Sysmbol** | **Meaning** |
|----------------|-------------|-------------|
| `Read` | r | Allows reading a file or listing directory contents. |
| `Write` | w | Allows modifying a file or changing directory entries.|
| `Execute` | x | Allows executing a file or accessing a directory. |

1. **Read permission(r)**
- For a file. Allows a user to view its contents.
- For a directory: Allows a user to list the names of files and subdirectories inside it.

2. **Write permission (w)**
- For a file: Allows a user to create, its contents.
- For a directory: Allows a user to create, delete, pr rename entries inside it, provided the required directory access is available.

3. **Executable permission(x)**
- For a file: Allows a user to execute it as program or script, provided it is in an excutable format.
- For a directory: Allows a user to enter or traverse the directory and access items within it, subject to permissions on the path.

### 2.4 Permission Categories
Linux assigns permssions to three categories:
1. **Users(u):** The owner of the file or directory.
2. **Group(g):** User who belong to the file's associated group
3. **Others(o):** All other user who neither the owner nor members of the associated group.

**Example:**
```bash
-rwx-xr--
```
**This represents:**
- `User`: rwx --read, write and execute.
- `Group`: r-x --read and execute.
- `Others` : r-- --read only.

**Important:** Linux check the application permission category when a user accesses a file. The owner, group and others permissions are not simply added together.

### 2.5 Viewing File Ownership and Permissions

Linux provides commands that allows system administrators to inspect the ownership and permissions assigned to a files and directories. The most commonly used command is `ls -l`.

1. The `ls -l` command displays files and directories in long-listing formart. It provide detailed information about each item, including its permissions, owner, group, size and modification date.

**syntax:**
```bash
ls -l
```
**Example:**

```bash
ls -l
```
**Possible output:**
```plain text
-rw-r--r-- 1 bethel developers 2048 nov 27 10:30 app.py
```
**Understanding the Output:**

Let's break down the output:

| **Part** | **Value** | **Explanation** |
|----------|-----------|-----------------|
| File type and permisions | -rw-r--r-- | Shows the file type and access permissions. |
| Hard links | 1 | Numbers of hard links to the file. |
| Owner | bethel | User who owns the file. |
| Group | developets | Group associated with the file. |
| Size | 2048 | File size in bytes. |
| Date | Nov 27 10:30 | Last modification date and time. |
| Filename | app.py | Name of the file. |

3. **Understanding the Fist Character**

The first character in the permission field identifies the type of filesystem object.

| **Character** | **Meaning** |
|---------------|-------------|
| ~ | Regular file |
| d | Directory |
| l | Symbolic link |
| c | Character device |
| b | Block device |

**For example:**
```plain text
-rw-r--r--
```
The first character - tells us that this is a regular file.

Another example:
```plain text
drwxr-x-r-x
```
The first character d tells us that this is a directory.

4.**Other Useful Commands**

A. `ls -ld`

Displays information about a directory itsef rather than listing its contents.
```bash
ls -ld /opt/atlas-dev
```
B. `stat`

Displays detailed information about a file or directory, including its permission, ownership, size and timestamps.
```bash
stat app.py
```
C. `id`

Displays the current user's UID, primary group and supplementary group memberships.
```bash
id
```
D. `groups`

Displays the groups to which a user belongs.
```bash
groups
```
5. **Practical Apllication in Atlas**

During my Atlas practical, i used:
```bash
ls -ld /opt/atlas-dev
```
My output included:
```plain text
drwxrwsr-x bethel developers /opt/atlas-dev
```
This help me verify:

- `bethel` was the directory owner.
- `developers` was the group owner.
- The directory had group read, write and execute permissions.
- The s indicated that SGID was enabled.

**Why this matters in DevOps:** Before changing permissions or ownership on an application directory, an adminstrator should inspect its existing configuration. This helps prevent accidental permission changes that could disrupt an application or expose senstive files.

### 2.6 Chnging File Permissions Using `chmod`.

The `chmod` command is used to change the permission or files and directories in Linux. The word `chmod` means **change mode.** It allows administrators to controls who can read, write, or execute files and access directories.

1. **Syntax**
```bash
chmod [options] MODE FILE
```
Where:

- `chmod -- command used to change permissions.
- ` options` -- additional instructions, such as recursive changes.
- `MODE` -- the permissions to assign.
- `FILE` -- the target file or directory.

### 2 Changing Permissions Using Numeric Mode
Linux represents permissions using numbers:

| **permission** | **Number** |
|----------------|------------|
| Read(r) | 4 |
| Write(w) | 2 |
| Execute(x) | 1 |

The numbers are added together to produce the required permission.

Examples:

| **Number** | **Permission** |
|------------|----------------|
| 7 | rwx |
| 6 | rw- |
| 5 | r-x |
| 4 | r-- |
| 3 | -w-x |
| 2 | -w- |
| 1 | --x |
| 0 | --- |

### 3. Understanding Numberic Permissions 

Numberic permission usually conatin three digits:
```plain text
750
```
Each digit represents a different category:
- First digit: Owner.
- Second digit: Group.
- Third didit: Others.

**Example 1:**
```bash
chmod 755 script.sh
```
Breakdown:
- Owner:7 = read, write and excute.
- Group:5 = read and excute.
- Others:5 = read and excute.

Result:
```plain text
-rwxr-xr-x
```
**EXample 2:**
```bash
chmod 640 config.py
```
Breakdown:
- Owner:6 = read and write.
- Group:4 = read only.
- Others:0 = no permission.

Result:
```plain text
-rw-r-----
```
This is useful for files that should be readable by a specific group but inaccessible to other users.

### 4. Changing Permissions Using Symbolic Mode
Symbolic mode uses letters instead of numbers to modify permissions. The permission categories are:
| **Symbol** | **Meaning** |
|------------|-------------|
| u | user/owner |
| g | Groups |
| o | Others |
| a | All users |

Operations:
| **Operator** | **Meaning** |
|--------------|-------------|
| + | Add permission |
| - | Remove permission |
| = | Set permission exactly |

Examples:

Add execute permission to the owner:
```bash
chmod u+x script.sh
```
Add write permission to the group:
```bash
chmod g+w app.py
```
Remove write permission from others:
```bash
chmod o-w app.py
```
Give other read-only permission:
```bash
chmod o=r app.py
```
### 5. Recursive Permission Changes
Thius applies the specified permissions to the directory and everything inside it.

**Important security warning:** Applying one permission recursively can be dangerous. Directories need excute permission for traversal, while oridnary files do not necessarilly need excute permission. Always  inspect the contents before making recursive changes.

### 6 Practical Aplication in Atlas
In my atlas project, we used:
```bash
sudo chmod 2775 /opt/atlas-dev
```
This configure the directory with:
- SGID enable.
-Full permissions for the owner.
- Full permissions for the developers group.
- Read and execte permissions for others.

We also used:
```bash
sudo chmod g+rw /opt/atlas-dev/test-fromdev1.text
```
This give the developers group read and write access to the test file.

**why `chmod` matters in DevOps:** It helps administrators control access to application files, deployment scripts, shared directories and sensitive configuration files.

### 2.7 Changing File Ownership Using `chmod` and `chgrp`
Linux provides commands that allows administrators to change the ownership of a directories. The two important command are.
1. `chown` --changes the user owner and optionally the group owner.
2. `chgrp` --changes the group owner only.

These commands are useful when managing appplication files, shared directories and deployment environments.
1. **The `chown` Command**

The `chown` command means chage owner. It is used to change the user ownership of a file or directory. It can also change the group ownership.

**Syntax:**
```bash
chown [options]  USER FILE
```
**Example**
```bash
sudo chown bethel app.py
```
This changes the owner of app.py to bethel. The exiting group ownership remains unchanged.

**Changing both user and group ownership:**
```bash
sudo chown bethel:developers app.py
```
Explanation:
- `chown` --changes ownership.
- `bethel` --new user owner.
- `developers` --new group owner.
- `app.py` --target file.

The file now belong to the user `bethel` and group `developers`.

#### 2. Changing Ownership of a Directory
Example:
```bash
sudo chown bethel:developers /opt/atlas-dev
```
This assigns `bethel` as the directory owner and `developers` as its group owner. 

#### 3. Recursive Ownership Changes

The `-R` option allows ownership changes to apply recursively to a directory and its contents.

**Example:**
```bash
sudo chown -R bethel:developers /opt/atlas-dev
```
This changes  the ownership of the directory and everything inside it. 

**Important:** Recursive ownership changes should be used carefully. Applying them to the wrong directory can affect important system files or application operations.

#### 4. The `chgrp` Command

The chgrp command means **change group.** It is used to change the group  ownership of a file or directory without changing its user owner.

**Syntax:**
```bash
chgrp [options] GROUP FILE
```
**Example:**
```bash
sudo chgrp developers app.py
```
This changes the group ownership of `app.py` to `developers`, while leaving the user owner unchanged.

**Change the group of a directory recursively:**
```bash
sudo chgrp -R developers /opt/atlas-dev
```
This changes the group ownership of the directory and its contents.

#### 5. Different Between `chown` and `chgrp`
| **Command** | **Function** |
|-------------|--------------|
| `chown bethel app.py` | changes the user owner. |
| `chown bethel:developers app.py` | changes both users and group ownership. |
| `chgrp developers app.py` | changes only the group owner. |

#### 6 Practical Application in Atlas

During our Atlas pratical, we exected:
```bash
sudo chown bethel:developers /opt/atlas-dev
```
This assigned:
- User owner: `bethel`
- Group owner: `developers`

We verified the configuration using:
```bash
ls -id /opt/atlas-dev
```

The output showed:
```plain text
drwxrwxr-x bethel developers /opt/atlas-dev
```
This confirmed that the ownership change was successful.

#### Why this matters in DevOps:

When deploying applications, files may be created by different users, including root, deployment accounts and application service accounts. Correct ownership ensures that applications and authorised team members can access the resources they need without granting unnecessary privileges.

### 2.8 Special Permissions in Linux

#### 1 intrudction

In Linux, normal file permissions control what the owner, group and other users can do with files and directories.

However, Linux also provides special permissions that control certain security-related behaviours.

These special permission are:
1. **SUID(Set User ID)**
2. **SGID(Set Group ID)**
3. **Sticky Bit**

They are useful in muiti-suer environments because they allow specific permissions and behaviours to be applied without giving every user administrative peivileges.

### 2 Set User ID(SUID)
SUID stands for set User ID.

When SUID is applied to an executable filoe, the program runs with the affective user ID of the file owner rather than the user who started it.

This allows certain Programs to perform specific privileged operations on behalf of oridnary users.

**Example:**

The passwd command allows users to change their passwords. On many Linux systems, it uses SUID so it can update protected password information. to inspect its permissions:
```bash
ls -l /usr/bin/passwd
```
A permission listing may look like:
```bash
-rwsr-xr-x 1 root root ... /usr/bin/passwd
```
The lowercase `s` in the owner's execute position indicates that SUID is enabled.

**Commands for managing SUID:**

Enable SUID:
```bash
chmod u+s filename
```
Remove SUID:
```bash
chmod u-s filename
```

Numberic example:
```bash
chmod 4755 filename
```
The leading 4 represents SUID.

**IMPORTANT:** SUID should only be applied to trusted executable programs. An improperly Configured SUID program can create a security vulnerability.

#### 3 Set Group ID (SGID)
SGID stands for set Group ID.

Its behaviour depends on whether it is applied to a file or directory.

**ON EXECUTABLE FILES:**

The program runs with the effective group ID of the file's group owner.

**On directories:**

New files and subdirectories created inside the directory inherit the directory's group ownership. This is particularly useful when several developers need to work within a shared project directory.

**Example:**
```bash
sudo mkdir -p /opt/atlas-dev
sudo chown bethel:developers /opt/atlas-dev
sudo chmod 2775 /opt/atlas-dev
```
Explanation:
- mkdir -p creates the directory.
- chown assigns ownership to user `bethel` and group `developers`.
- chmod 2775 sets SGID and grants the owner and group full access, while others receive read and execute access.

To inspect the directory:
```bash
ls -ld /opt/atlas-dev
```

Expected permission pattern:
```palin text
drwxrwxsr-x
```
The `s` in the group execute position indicate SGID.

**Practical observation from Atlas:**

We created files inside /opt/atlas-dev using atlasdev1 and atlasdev2.

This results showed:
- File created by atlasdev1 had atlasdev1 as their user owner.
- File created by atlasdev2 had atlasdev2 as their user owner.
- Both files inherited developers as thier group owner.

This confirmed that SGID was working.

**Commands for managing SGID:**

Enable SGID:
```bash
chmod g+s directory_name
```
Remove SGID:
```bash
chmod g-s directory_name
```
Numeric example:
```bash
chmod 2775 directory_name
```
The leading 2 represents SGID.

**Important:** SGID provides group inheritance on direction, but it does not automatically give group memners write permission. the ordinary group permission bits must also allow writing.

### 4 Sticky Bit

The Stricky Bit is a special permission commanly used on shared directories. It prevents ordinary users from deleting or renaming files belonging to other users, even when they have write permission on the shared directory. A file can generally be deleted or renamed by:
- The Owner of the file.
- The owner of the directory.
- A privileged user as root.

**EXample:**

The /tmp directory is a common example of a directory that uses the Sticky Bit.

Inspect it using
```bash
ls -ld /tmp
```
A typical permission pattern is:
```plain text
drwxrwxrwt
```
The lowercase `t` in the others execute position indicates that the sticky Bit is enabled.

**Commands for managing the stricky Bit:**

Enable: 
```bash
chmod +t directory_name
```
Remove:
```bash
chmod -t directory_name
```
Numeric example:
```bash
chmod 1777 directory_name
```

The leadin`1` represents the sticky Bit.

**Important:** The sticky Bit controls deletion and renaming within a shared directory. it does not prevent users from reading or editing files when their permissions allow those actions.

### 5 Numeric Values special Permissions

Linux represents special permissions using an additional leading digit in numeric permission notation.

| **Special permission** | **Numberic value** |
|------------------------|--------------------|
| SUID | 4 |
| SGID | 2 |
| Sticky Bit | 1 |

Examples:

| **Command** | **Meaning** |
|-------------|-------------|
| chmod 4755 file | SUID with normal permissions 755 |
| chmod 2775 directory | SGID with normal permission 775 |
| chmod 1777 directory | sticky Bit with normal permissions 777 |

### 6 Comparison of Special Permissions

| **Permission** | **Main purpose** | **Symbol** |
|----------------|------------------|------------|
| SUID | Runs an executable with the file owner's effective user ID | s |
| SGID | Runs an executable with the file group's effective group ID; on directories, supports group inheritance | s |
| Sticky Bit | Restricts deletion or renaming of other users' files in shared directories | t |

### 7 Important of Special Permissions in DevOps

Specail permissions are useful in environments where multiple users or developers work on the same system.

In the Atlas project:
- SGID allows files created in a shared developers group.
- SUID is relevant when a trusted excutable needs to perform a specific operation using its owner's effective privileges.
- The Sticky Bit is useful for protecting files in shared temporary directories.

These permissions help improve collaboration, access control and system security. 

**Security consideration:** Special permissions should be applied carefully. Avoid granting SUID or SGID to untrusted programs, and always inspect existing permissions before changing them.

### 2.9 Understanding umask in linux

1 **Introduction**

In Linux, umask stands for User File Creation Mode MAsk. It determines which permissions are created. Linux uses umask to control the default permissions assigned to newly created files from automatically receiving permissions that may expose them to unnecessary access.

#### Default Permissions Before Applying umask

Linux uses the following starting permission values:

| **Object** | **Starting permission** | **Numeric value** |
|------------|-------------------------|-------------------|
| Regular files | rw-rw-rw- | 666 |
| Directories | rwxrwxrwx | 777 |

Regular files do not recive excute permission by default. This is because ordinary files should not automatically be treated as executable programs.

The umask removes selected permissions from these starting values. 

#### Checking the Current umask Value

To check the current umask, run:
```bash
umask
```
On our Atlas VM, the Output was:
```plain text
0002
```
This means that the umask is set to 0002.

The final digit, 2, represents the write permission that is removed from the permissions of other users.
#### How umask Works
The umask removes permissions from the default starting permissions. For example, with a umask of 0002:

**For regular files:**
```plain text
Starting permission: 666
Umask: 002
Result: 664
```
The resulting permission is:
```plain text
-rw-rw-r--
```
This means:
- owner: Read and write.
- Group: Read and write.
- Others: Read only.

For directories:
```plain text
starting permission: 777
umask: 002
Result: 775
```
The resulting permission is:
```plain text
drwxrwxr-x
```
This means:
- Owner: Read, Write and execute.
- Group: Read, write and execute.
- Others: Read, and execute.

#### 5 Common umask Values

| **umask value** | **New file permissions** | **New directory permissions** |
|-----------------|--------------------------|-------------------------------|
| 0000 | 666 | 777 |
| 0002 | 664 | 775 |
| 0022 | 644 | 755 |
| 0027 | 640 | 750 |

These are the typical results for ordinary files and directories created with the standard starting modes.

#### Temporarily Changing umask

You can change the umask for the current shell session.

Example:
```bash
umask 0022
```

Check the new value:
```bash
umask
```
To restore the original value on our Atlas VM:
```bash
umask 0002
```
**Important:** A temporary umask change normally affects the current shell and processes started from it. it does not automatically make the change permanent across future login sessions.

#### 7 Making umask Changes Persistent

If a particular umask should be used whenever a user start a login shell, it can be configured in the user's shell startup configuration.

For example, add the following line to ~/.profile:
```bash
umask 0002
```
After changing the configuration, start a new login session or reload the appropriate configuration to apply it. The exact startup file used depends on the shell and login configuration.

#### 8 Important of umask in DevOps

In DevOps environments, applications, scripts and deployment processes regularly create files and directories. The umask helps control the default permissions of those newly created resources.

In the Atlas project:
- A suitable umask helps prevent newly created files from receiving unnecessary broad permissions.
- It helps control access to the files created by deplotment scripts.
- It supports safer collaboration between users working in shared directories.
- It reduces default permissions after file creation.

#### 9 Conclusion

The umask is an important Linux security mechanism that controls the default permissions assigned to newly created files and directories. Understanding umask helps DevOps engineers manage file access, protect application resources and maintain caonsistent permissions across development and deployment environments.

## 2.10 Access Control Lists (ACLs) in Linux

### 2.10.1 Introduction

ACL stands for Access Control List.

In Linux, normal file permissions assign access rights to three main categories:

- Owner
- Group
- Others

However, there are situations where these three categories are not sufficient.

For example, suppose a file belongs to the `bethel` user and the `developers` group, but we want to give a particular user, `atlasdev1`, read-only access without changing the file's normal ownership or group permissions.

This is where ACLs become useful.

An Access Control List allows administrators to assign specific permissions to individual users and groups beyond the traditional owner, group and others permission structure.

### 2.10.2 Why ACLs Are Important

ACLs provide more flexible access control in multi-user Linux environments.

They allow administrators to:

1. Give a specific user access to a file without changing its owner.
2. Give a particular group additional permissions.
3. Provide read-only or read-and-write access to selected users.
4. Manage access to shared project resources.
5. Apply more detailed access control in development and production environments.

### 2.10.3 Important ACL Commands

Linux provides commands for creating, viewing and removing ACL entries.

**1. setfacl**

The `setfacl` command is used to create or modify ACL permissions.

General syntax:

```bash
setfacl [options] ACL_SPECIFICATION FILE
```

Example:

```bash
sudo setfacl -m u:atlasdev1:rw app.py
```

Explanation:

- `setfacl` manages ACL permissions.
- `-m` modifies or adds an ACL entry.
- `u` identifies a user.
- `atlasdev1` is the selected user.
- `rw` grants read and write permissions.
- `app.py` is the target file.

This command gives `atlasdev1` read-and-write access to `app.py` through an ACL entry.

**2. getfacl**

The `getfacl` command displays the ACL entries associated with a file or directory.

Example:

```bash
getfacl app.py
```

It displays information such as:

- File owner.
- Group owner.
- Owner permissions.
- Group permissions.
- Other permissions.
- Additional ACL entries, if present.

**3. Removing a specific ACL entry**

The `setfacl -x` command removes a particular ACL entry.

Example:

```bash
sudo setfacl -x u:atlasdev1 app.py
```

This removes the ACL entry assigned to `atlasdev1`.

**4. Removing all extended ACL entries**

The following command removes extended ACL entries from a file:

```bash
sudo setfacl -b app.py
```

This removes additional ACL entries while retaining the traditional owner, group and others permission entries.

### 2.10.4 Examples of ACL Permissions

**Grant read-only access to a user:**

```bash
sudo setfacl -m u:atlasdev1:r app.py
```

**Grant read-and-write access to a user:**

```bash
sudo setfacl -m u:atlasdev1:rw app.py
```

**Grant read-and-execute access to a user on a directory:**

```bash
sudo setfacl -m u:atlasdev1:rx project_directory
```

**View the ACL configuration:**

```bash
getfacl project_directory
```

### 2.10.5 Understanding the ACL Mask

The ACL mask defines the maximum effective permissions available to named users, named groups and the owning group entry.

For example, a user may have an ACL entry showing `rw-`, but if the ACL mask is `r--`, the user's effective permissions will be read-only.

When inspecting ACLs, look out for entries such as:

```text
user:atlasdev1:rw-
mask::r--
```

The effective permission for `atlasdev1` is read-only because the mask limits the granted permissions.

The `getfacl` command can display the effective permissions.

### 2.10.6 Default ACLs on Directories

Linux also supports default ACLs on directories.

A default ACL allows newly created files and subdirectories to inherit ACL entries from their parent directory, subject to the permissions requested when they are created.

Example:

```bash
sudo setfacl -m d:u:atlasdev1:rwX /opt/atlas-dev
```

The `d:` indicates that the ACL entry is a default ACL.

The uppercase `X` applies execute permission to directories and to files that already have execute permission for at least one user, group or other class.

To inspect the default ACL:

```bash
getfacl /opt/atlas-dev
```

Default ACLs are useful when a team needs consistent access rules for newly created resources in a shared directory.

### 2.10.7 ACLs in the Atlas Project

In the Atlas project, different developers may need different levels of access to application files.

For example:

- `atlasdev1` may require read-only access to an application configuration file.
- `atlasdev2` may require read-and-write access to a development file.
- Other users should not automatically receive additional access.

ACLs make it possible to provide these specific permissions without changing the file's ownership.

**Important security consideration:** Always inspect existing permissions and ACL entries before modifying them. Grant only the access required for each user or group.

### 2.10.8 Conclusion

Access Control Lists provide a more flexible way of managing permissions in Linux.

They allow administrators to assign specific access rights to individual users and groups beyond the traditional owner, group and others permission structure.

For DevOps engineers, understanding ACLs is important when managing shared project directories, controlling developer access and protecting application resources.

## 2.11 Practical Implementation of File Ownership and Permissions in Atlas

### 2.11.1 Introduction

After studying Linux file ownership, permissions, special permissions, umask and Access Control Lists, we applied these concepts to the Atlas project.

The purpose of this practical was to understand how Linux administrators manage file access in a multi-user development environment.

We used two development accounts:

- `atlasdev1`
- `atlasdev2`

Both accounts belonged to the `developers` group.

We carried out the practical in a separate development directory to avoid making unnecessary changes to the existing Atlas application files.

### 2.11.2 Inspecting the Atlas Project Directory

We started by navigating to the Atlas project directory.

```bash
cd /home/bethel/Atlas-Platform1
```

We inspected the directory ownership and permissions:

```bash
ls -ld .
```

The output showed:

```text
drwxrwxr-x ... bethel bethel
```

This indicated that:

- The directory owner was `bethel`.
- The group owner was `bethel`.
- The owner had read, write and execute permissions.
- The group had read, write and execute permissions.
- Other users had read and execute permissions.

We also inspected the ACL configuration:

```bash
getfacl -p .
```

This confirmed the directory's owner, group and traditional permissions. No extended ACL entries were present.

### 2.11.3 Checking the umask Configuration

We checked the current umask:

```bash
umask
```

The output was:

```text
0002
```

This meant that newly created regular files would normally receive `664` permissions, while directories would normally receive `775` permissions, assuming the standard starting modes.

### 2.11.4 Creating a Shared Development Directory

We created a separate directory for shared development work:

```bash
sudo mkdir -p /opt/atlas-dev
```

We assigned ownership to the current administrator account and the developers group:

```bash
sudo chown bethel:developers /opt/atlas-dev
```

We then applied SGID and the required directory permissions:

```bash
sudo chmod 2775 /opt/atlas-dev
```

Explanation:

- `2` enables SGID.
- `7` gives the owner read, write and execute permissions.
- `7` gives the group read, write and execute permissions.
- `5` gives others read and execute permissions.

We verified the result:

```bash
ls -ld /opt/atlas-dev
```

The permission output was:

```text
drwxrwsr-x ... bethel developers /opt/atlas-dev
```

The lowercase `s` in the group execute position confirmed that SGID was enabled.

### 2.11.5 Testing File Creation with Different Developers

We tested the shared directory using `atlasdev1`:

```bash
sudo -u atlasdev1 touch /opt/atlas-dev/test-from-dev1.txt
```

We then created another file using `atlasdev2`:

```bash
sudo -u atlasdev2 touch /opt/atlas-dev/test-from-dev2.txt
```

To inspect the files, we ran:

```bash
ls -l /opt/atlas-dev
```

The results showed:

- `test-from-dev1.txt` was owned by `atlasdev1`.
- `test-from-dev2.txt` was owned by `atlasdev2`.
- Both files belonged to the `developers` group.

This demonstrated that the file owner remained the user who created the file, while the group ownership was inherited from the SGID-enabled directory.

### 2.11.6 Testing Group Write Permissions

Initially, the file created by `atlasdev1` had permissions:

```text
-rw-r--r--
```

This meant:

- Owner: Read and write.
- Group: Read only.
- Others: Read only.

Although the file belonged to the `developers` group, other group members could not write to it.

We corrected this by granting the group read and write permissions:

```bash
sudo chmod g+rw /opt/atlas-dev/test-from-dev1.txt
```

We then tested access using `atlasdev2`:

```bash
sudo -u atlasdev2 touch /opt/atlas-dev/test-from-dev1.txt
```

The command completed without an error, confirming that the group had write access to the file.

**Important observation:** SGID controls group inheritance, but it does not automatically grant group write permission. The ordinary file permission bits must also allow writing.

### 2.11.7 Inspecting Access Control Lists

We inspected the ACL information for the shared directory:

```bash
getfacl -p /opt/atlas-dev
```

This allowed us to examine the owner, group and permission entries.

We also inspected the ACL configuration of the main Atlas project directory:

```bash
getfacl -p .
```

This helped us understand how Linux displays traditional permissions and extended ACL entries.

### 2.11.8 Lessons Learned from the Practical

The practical helped us understand the following concepts:

1. **Ownership:** Every file has a user owner and a group owner.
2. **chmod:** Permissions can be modified using numeric and symbolic methods.
3. **chown:** Ownership can be changed from one user or group to another.
4. **SGID:** Files created inside an SGID-enabled directory inherit the directory's group ownership.
5. **Group permissions:** Belonging to a group does not automatically guarantee write access.
6. **umask:** Controls the default permissions assigned to newly created files and directories.
7. **ACLs:** Provide additional control over access for individual users and groups.
8. **Security:** Proper permission management helps protect application files and supports collaboration.

### 2.11.9 Conclusion

The Atlas practical demonstrated how Linux ownership and permission management works in a real development environment.

By creating a shared directory, assigning group ownership, enabling SGID and testing access with different developer accounts, we gained practical experience managing permissions in a multi-user Linux system.

These skills are important for DevOps engineers responsible for application deployment, server administration and system security.

## 2.12 Security Importance and Best Practices for Linux File Permissions

### 2.12.1 Introduction

Linux file ownership and permissions are important aspects of system security.

They determine who can access files and directories and what actions users are allowed to perform.

In DevOps environments, poor permission management can expose sensitive application files, configuration details, credentials and system resources to unauthorised users.

Therefore, Linux administrators and DevOps engineers must understand how to manage permissions securely.

### 2.12.2 Apply the Principle of Least Privilege

The principle of least privilege means that users should receive only the permissions they need to perform their assigned responsibilities.

For example, a developer who only needs to read a configuration file should not automatically receive permission to modify it.

This reduces the possibility of accidental changes and unauthorised access.

### 2.12.3 Avoid Unnecessary Use of Root Privileges

The root account has extensive administrative privileges.

Running every command as root increases the risk of accidental system damage and security problems.

Best practices include:

- Use ordinary user accounts for everyday activities.
- Use `sudo` only when administrative privileges are required.
- Avoid logging in directly as root unnecessarily.
- Assign administrative privileges only to trusted users.

### 2.12.4 Avoid Excessive Permissions

Avoid granting permissions that users do not need.

For example:

```bash
chmod 777 filename
```

This gives the owner, group and others full read, write and execute permissions.

It can expose files to unnecessary modification or execution.

Instead, assign permissions according to the purpose of the file.

Examples:

```bash
chmod 640 config.py
chmod 750 deploy.sh
chmod 755 application_directory
```

The appropriate permissions depend on the application's requirements and the users who need access.

### 2.12.5 Protect Sensitive Files

Files containing passwords, database credentials, API keys and other sensitive information should have restricted access.

For example:

```bash
chmod 600 .env
```

This gives the file owner read and write permissions while denying access to the group and others.

The file should also be protected from accidental exposure through source control. Sensitive environment files should normally be excluded from Git using `.gitignore`.

### 2.12.6 Manage Shared Directories Carefully

Shared directories should have appropriate ownership and permissions.

For example, the Atlas development directory uses the `developers` group and SGID to support group ownership inheritance.

```bash
sudo chown bethel:developers /opt/atlas-dev
sudo chmod 2775 /opt/atlas-dev
```

The Sticky Bit can also be used where users share a directory but should not be allowed to delete or rename files belonging to other users.

### 2.12.7 Use ACLs Only When Necessary

ACLs provide additional flexibility when traditional owner, group and others permissions are insufficient.

However, unnecessary ACL entries can make permission management difficult.

Best practices include:

- Grant access only to users who need it.
- Inspect ACL entries using `getfacl`.
- Remove unnecessary entries using `setfacl`.
- Review default ACLs on shared directories.
- Understand how the ACL mask affects effective permissions.

### 2.12.8 Be Careful with Recursive Permission Changes

Commands such as:

```bash
chmod -R
chown -R
```

apply changes recursively to a directory and its contents.

They should be used carefully because files and directories often require different permissions.

For example, making every file executable or giving every file the same ownership may introduce security problems.

Always inspect the target directory before applying recursive changes.

### 2.12.9 Review Special Permissions

SUID, SGID and Sticky Bit should only be used when there is a clear requirement.

Best practices include:

- Avoid granting SUID to untrusted executables.
- Review SGID directories to ensure group access is appropriate.
- Use the Sticky Bit for suitable shared directories.
- Periodically inspect special permission settings.

### 2.12.10 Regularly Audit File Permissions

System administrators should regularly inspect ownership, permissions and ACL configurations.

Useful commands include:

```bash
ls -l
ls -ld directory_name
stat filename
id username
getfacl filename
```

These commands help identify incorrect ownership, excessive permissions and unexpected ACL entries.

### 2.12.11 Importance in the Atlas Project

Proper permission management helps protect the Atlas Notes API and its supporting resources.

For example:

- Application files should only be writable by authorised users.
- Database credentials should be protected.
- Deployment scripts should have appropriate execution permissions.
- Shared development directories should have controlled group access.
- Administrative privileges should be restricted to authorised accounts.

Applying these practices reduces security risks and supports a more reliable deployment environment.

### 2.12.12 Conclusion

Linux file ownership and permissions are essential for maintaining system security.

By applying least privilege, protecting sensitive files, managing shared directories carefully and regularly reviewing permissions, DevOps engineers can reduce unauthorised access and protect application resources.

Effective permission management is therefore an important responsibility in Linux system administration and DevOps operations.

## 2.13 Conclusion

Linux file ownership and permissions are fundamental aspects of Linux system administration and DevOps engineering.

Throughout this topic, we studied how Linux controls access to files and directories through ownership, permission categories and special permission mechanisms.

We covered the following areas:

1. **File Ownership:** Understanding users, groups and ownership of files and directories.
2. **File Permissions:** Understanding read, write and execute permissions.
3. **chmod:** Changing file and directory permissions using numeric and symbolic methods.
4. **chown and chgrp:** Changing user and group ownership.
5. **Special Permissions:** Understanding SUID, SGID and the Sticky Bit.
6. **umask:** Controlling the default permissions assigned to newly created files and directories.
7. **Access Control Lists:** Providing additional access permissions for specific users and groups.
8. **Practical Implementation:** Applying ownership and permission management in the Atlas development environment.
9. **Security Best Practices:** Applying least privilege and protecting sensitive application resources.

The practical exercises helped demonstrate how different users can work within a shared development environment while maintaining appropriate access controls.

These concepts are important in managing Linux servers, protecting application files, controlling developer access and supporting secure application deployment.

Having completed this topic, the next stage of the Linux Administration Essentials module will build on these foundations by introducing additional system administration concepts and practical applications.