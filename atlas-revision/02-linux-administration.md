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

## 3. Process Management

### 3.1 Introduction to Process Management

Process management is an important function of the Linux operating system. It involves creating, monitoring, controlling, scheduling and terminating processes running on a system.

A process is a program that is currently being executed by the operating system.

Linux can run many processes simultaneously. These processes may belong to the operating system, users or applications running on the server.

Process management helps system administrators to:

- Monitor applications and system processes.
- Identify processes consuming too much CPU or memory.
- Stop processes that are no longer needed.
- Control how processes use CPU resources.
- Troubleshoot applications that are not responding.
- Maintain system performance and stability.

**Importance of Process Management in DevOps**

In a DevOps environment, applications and services run as processes on servers.

For example, the Atlas platform uses different processes:

- Nginx handles incoming HTTP requests and forwards them to the application.
- Gunicorn runs the Flask application and manages its worker processes.
- PostgreSQL manages database operations.
- Other background processes support the operating system and application environment.

A DevOps engineer needs to understand how to inspect and control these processes to maintain a reliable application environment.

### 3.2 Understanding Processes and Process IDs (PID)

A process is an instance of a running program.

It is important to understand the difference between a program and a process.

**Program:** A program is a set of instructions stored in a file on disk.

**Process:** A process is created when the operating system executes that program.

For example, `app.py` is a Python program. When it is executed using:

```bash
python app.py
```

Linux creates a process to run the program.

**Understanding Process IDs (PID)**

Every process running in Linux is assigned a unique Process ID (PID).

A PID is a numerical identifier that allows the operating system and administrators to identify and manage individual processes.

PIDs are useful when:

- Monitoring a particular process.
- Checking whether an application is running.
- Sending signals to a process.
- Investigating application problems.
- Managing processes using commands such as `kill`.

**Viewing the Current User's Processes**

```bash
ps
```

The `ps` command means Process Status. It displays information about processes associated with the current terminal.

**Viewing Processes Across the System**

```bash
ps aux
```

This displays a snapshot of processes across the system, including processes belonging to other users and processes without a controlling terminal.

Important parts of the output include:

| Column | Meaning |
|---|---|
| USER | User account that owns the process |
| PID | Process ID |
| %CPU | Percentage of CPU being used |
| %MEM | Percentage of memory being used |
| STAT | Current process state |
| COMMAND | Command used to start the process |

**Searching for Specific Processes**

```bash
ps aux | grep python
```

This searches the process listing for entries containing the word `python`.

The pipe (`|`) sends the output of the first command to the second command.

The `grep` command searches text for a specified pattern.

**Important:** This command may also display the `grep` command itself because its command line contains the search word.

**Practical DevOps Example**

To inspect Atlas-related processes:

```bash
ps aux | grep -E 'python|nginx|postgres'
```

This searches for processes whose command lines contain Python, Nginx or PostgreSQL.

It helps administrators inspect the processes associated with the application's major components.

### 3.3 Understanding Linux Process States

A process does not remain in the same state throughout its lifetime. Linux assigns different states to processes depending on what they are doing.

Understanding process states helps administrators identify whether a process is running, waiting, stopped or has finished execution.

**Common Linux Process States**

| State | Meaning | Explanation |
|---|---|---|
| R | Running or Runnable | The process is currently using the CPU or waiting for CPU time. |
| S | Interruptible Sleep | The process is waiting for an event or resource. |
| D | Uninterruptible Sleep | The process is usually waiting for an I/O operation to complete. |
| T | Stopped | The process has been suspended. |
| Z | Zombie | The process has finished, but its parent has not yet collected its exit status. |

**Examples of Process States**

1. Running (R): A Python application actively executing instructions.
2. Sleeping (S): An Atlas application waiting for an incoming HTTP request.
3. Uninterruptible Sleep (D): A process waiting for a disk operation to complete.
4. Stopped (T): A process suspended using `Ctrl + Z`.
5. Zombie (Z): A completed child process whose parent has not yet collected its exit status.

**Viewing Process States**

```bash
ps aux
```

The `STAT` column displays the state of each process.

For example:

```bash
ps -o pid,stat,comm
```

This displays the process ID, state and command name.

Understanding these states helps administrators troubleshoot processes that are stuck, suspended or consuming resources unexpectedly.

### 3.4 Managing and Terminating Processes Using Signals

Linux allows administrators to communicate with processes using signals.

A signal is a notification sent to a process to request or instruct it to perform a particular action.

Signals are useful when an application stops responding, needs to shut down or must be terminated.

**The kill Command**

The `kill` command sends a signal to a process using its PID.

Syntax:

```bash
kill [signal] PID
```

Example:

```bash
kill 2500
```

By default, this sends SIGTERM (signal 15) to process 2500.

**Important Linux Signals**

| Signal | Number | Purpose |
|---|---:|---|
| SIGTERM | 15 | Requests a process to terminate gracefully. |
| SIGKILL | 9 | Forces a process to terminate immediately. |
| SIGINT | 2 | Interrupts a process, commonly through Ctrl + C. |
| SIGSTOP | 19 on many Linux architectures | Suspends a process immediately. |
| SIGCONT | 18 on many Linux architectures | Resumes a stopped process. |

**Using SIGTERM**

```bash
kill -15 2500
```

SIGTERM requests that the process terminate. The process can handle the signal and perform cleanup before exiting.

**Using SIGKILL**

```bash
kill -9 2500
```

SIGKILL forces the process to terminate immediately. It cannot be caught, blocked or ignored by the process.

It should be used only when normal termination fails because the process does not get an opportunity to perform its normal cleanup.

**Finding Process IDs**

The `pgrep` command searches for processes by name.

```bash
pgrep gunicorn
```

To display the PID and command:

```bash
pgrep -a gunicorn
```

**Terminating Processes by Name**

The `pkill` command sends a signal to processes matching a specified name or pattern.

```bash
pkill gunicorn
```

By default, this sends SIGTERM to matching processes. Be careful because it may affect multiple processes.

**Checking a Specific Process**

```bash
ps -p 2500
```

This displays information about the process with PID 2500.

**Important Safety Note**

Before terminating a process, confirm its PID and purpose.

For applications managed by a service manager, use the appropriate service-management command rather than killing a process manually. This avoids unexpected restarts or incomplete shutdowns.

### 3.5 Foreground and Background Processes

Linux allows processes to run either in the foreground or in the background.

Understanding the difference helps administrators manage applications and execute multiple tasks from a terminal.

**Foreground Processes**

A foreground process runs directly in the terminal and occupies the terminal until it finishes or is suspended.

Example:

```bash
ping google.com
```

The command runs in the foreground. The terminal remains occupied while the command is running.

To interrupt a foreground process, press:

`Ctrl + C`

This sends the SIGINT signal to the foreground process.

**Background Processes**

A background process runs without occupying the terminal, allowing the user to execute other commands.

To start a command in the background, add `&` at the end.

Example:

```bash
ping google.com &
```

Linux starts the process in the background and returns control to the terminal.

**Viewing Background Jobs**

```bash
jobs
```

The `jobs` command displays background and stopped jobs started from the current shell.

To display job numbers and process IDs:

```bash
jobs -l
```

Example output:

```text
[1]+ Running ping google.com &
```

Explanation:

- `[1]` represents the job number.
- `+` identifies the current job.
- `Running` indicates that the job is running.
- `ping google.com` is the command being executed.

**Bringing a Background Job to the Foreground**

```bash
fg %1
```

This brings job number 1 to the foreground.

**Resuming a Stopped Job in the Background**

```bash
bg %1
```

This resumes stopped job number 1 in the background.

**Suspending a Foreground Process**

Press:

`Ctrl + Z`

This suspends the foreground process and returns control to the terminal.

It does not terminate the process.

**Important Difference**

| Action | Result |
|---|---|
| Ctrl + C | Interrupts the foreground process. |
| Ctrl + Z | Suspends the foreground process. |
| `&` | Starts a command in the background. |
| `jobs` | Lists jobs belonging to the current shell. |
| `fg %1` | Brings job 1 to the foreground. |
| `bg %1` | Resumes job 1 in the background. |

**DevOps Application**

Background processes are useful when running long operations such as backups, scripts and monitoring tasks without occupying the terminal.

However, starting a command with `&` does not automatically make it a permanent system service. Production services are normally managed using a service manager.

### 3.6 Process Priorities and Scheduling

Linux uses a scheduler to decide how CPU time is shared among processes.

When several processes need CPU resources, the scheduler determines which processes receive CPU time.

Process priority helps influence how favourably a process is scheduled.

**Understanding Nice Values**

Linux uses a nice value to influence the scheduling priority of normal processes.

The nice-value range is:

- `-20`: Highest scheduling priority.
- `0`: Default nice value.
- `+19`: Lowest scheduling priority.

**Important Rule**

A lower nice value means a process receives more favourable scheduling priority.

A higher nice value means a process receives less favourable scheduling priority.

For example:

| Nice Value | Scheduling Priority |
|---:|---|
| -20 | Highest |
| -10 | High |
| 0 | Normal |
| +10 | Lower |
| +19 | Lowest |

**The nice Command**

The `nice` command starts a new process with a specified nice value.

Syntax:

```bash
nice -n VALUE COMMAND
```

Example:

```bash
nice -n 15 ./backup.sh
```

This starts the backup script with a nice value of 15, giving it a lower scheduling priority than a normal process with nice value 0.

This is useful when running background backup operations that should not compete aggressively with important application processes.

**The renice Command**

The `renice` command changes the nice value of an already-running process.

Syntax:

```bash
renice VALUE -p PID
```

Example:

```bash
renice 15 -p 3000
```

This changes the nice value of process 3000 to 15.

Changing a process to a more favourable priority by lowering its nice value generally requires elevated privileges.

**Viewing Process Priorities**

```bash
ps -eo pid,ni,pri,comm
```

Explanation:

| Column | Meaning |
|---|---|
| PID | Process ID |
| NI | Nice value |
| PRI | Kernel scheduling priority |
| COMM | Process command name |

The `NI` column displays the nice value, while `PRI` displays the kernel scheduling priority. They are related but are not the same value.

**DevOps Application**

Consider the Atlas platform running a Flask application through Gunicorn.

If a backup script is consuming too many CPU resources, an administrator may start it with a higher nice value so that important application processes receive more favourable scheduling.

Process priorities help administrators manage CPU scheduling, but they do not guarantee a fixed amount of CPU time.

### 3.7 Process Monitoring and Resource Usage

Process monitoring involves observing running processes and checking how they use system resources such as CPU, RAM and swap memory.

It helps administrators identify resource-intensive processes, investigate performance problems and ensure applications have enough resources to operate properly.

**1. The top Command**

The `top` command displays a live view of running processes and system resource usage.

```bash
top
```

It displays:

- Running processes and their PIDs.
- CPU usage.
- Memory usage.
- Process states.
- System load averages.

Press `q` to exit the display.

**2. The free Command**

The `free` command displays information about RAM and swap memory.

```bash
free -h
```

The `-h` option displays memory values in a human-readable format, such as MiB and GiB.

Important columns include:

| Column | Meaning |
|---|---|
| total | Total memory available to the system |
| used | Memory currently in use |
| free | Memory currently unused |
| shared | Memory used by shared memory mechanisms |
| buff/cache | Memory used for buffers and cache |
| available | Estimated memory available for new applications without swapping |

**Understanding Swap Memory**

Swap is disk space used as additional virtual memory when RAM is under pressure.

It is slower than physical RAM and should not be treated as a replacement for sufficient physical memory.

**3. The uptime Command**

The `uptime` command displays how long the system has been running, the number of logged-in users and the system load averages.

```bash
uptime
```

Example output:

```text
22:03:32 up 30 min, 1 user, load average: 0.04, 0.08, 0.23
```

Explanation:

- `22:03:32` represents the system time.
- `up 30 min` means the system has been running for 30 minutes.
- `1 user` means one user is logged in.
- `0.04, 0.08, 0.23` represent load averages over the last 1, 5 and 15 minutes, respectively.

Load averages represent the average number of tasks running or waiting for CPU time and, on Linux, certain uninterruptible tasks. They should be interpreted in relation to the number of CPU cores.

**Importance in DevOps**

For the Atlas platform, process monitoring helps administrators determine whether the server has sufficient resources to run Gunicorn, Nginx and PostgreSQL.

It also helps identify applications that consume excessive CPU or memory.

### 3.8 Parent and Child Processes

Linux processes can create other processes. This creates a parent-child relationship.

A **parent process** is a process that creates another process.

A **child process** is a process created by another process.

Every process has a PID, while the PPID identifies its parent process.

**Understanding PID and PPID**

| Term | Meaning |
|---|---|
| PID | Process ID; identifies the process itself |
| PPID | Parent Process ID; identifies the process's parent |

For example:

```text
PID    PPID    COMMAND
1      0       systemd
1929   1       NetworkManager
2092   1       containerd
```

In this example:

- `systemd` has PID 1.
- `NetworkManager` has PID 1929 and PPID 1.
- `containerd` has PID 2092 and PPID 1.

This shows that NetworkManager and containerd are child processes of systemd.

**The pstree Command**

The `pstree` command displays processes in a tree structure, making parent-child relationships easier to understand.

```bash
pstree -p
```

The `-p` option displays the PID of each process.

To display only the first 20 lines:

```bash
pstree -p | head -20
```

**Viewing PID and PPID**

```bash
ps -o pid,ppid,comm -p 1,1929,2092
```

Explanation:

- `-o` specifies the columns to display.
- `pid` displays the process ID.
- `ppid` displays the parent process ID.
- `comm` displays the command name.
- `-p` selects the specified process IDs.

**DevOps Application**

Understanding parent-child relationships helps administrators investigate how application processes are started and managed.

For example, a Gunicorn master process can create and manage worker processes that handle requests for the Atlas Flask application.

### 3.9 Understanding the /proc Filesystem

The `/proc` directory is a virtual filesystem provided by the Linux kernel.

It contains information about running processes and details about the system and kernel.

Unlike ordinary directories, `/proc` does not primarily store permanent files on disk. Much of its content is generated dynamically by the kernel.

**Process Directories**

Each running process has a directory named after its PID inside `/proc`.

Examples:

| Directory | Information |
|---|---|
| `/proc/1` | Information about process 1 |
| `/proc/1929` | Information about process 1929 |
| `/proc/2092` | Information about process 2092 |

**Viewing Process Information**

To inspect the contents of the `/proc` directory for process 1:

```bash
ls /proc/1
```

To view the status information of process 1:

```bash
cat /proc/1/status
```

To display only the first 15 lines:

```bash
cat /proc/1/status | head -15
```

Important fields include:

| Field | Meaning |
|---|---|
| Name | Name of the process |
| State | Current process state |
| Pid | Process ID |
| PPid | Parent Process ID |
| Uid | User IDs associated with the process |
| Gid | Group IDs associated with the process |

**Understanding the Output**

For example, inspecting `/proc/1/status` may show:

```text
Name:   systemd
State:  S (sleeping)
Pid:    1
PPid:   0
Uid:    0
Gid:    0
```

This indicates that:

- The process name is systemd.
- Its current state is sleeping.
- Its PID is 1.
- Its PPID is 0.
- Its UID and GID are 0, indicating root.

**Importance in DevOps**

The `/proc` filesystem helps administrators inspect running processes, investigate process states and retrieve information about applications without stopping them.

It is useful when troubleshooting Linux servers and investigating application behaviour.

### 3.10 Practical Implementation of Process Management in Atlas

Process management is important to the successful operation of the Atlas platform because the application depends on multiple processes working together.

The main components include:

- Nginx: Handles incoming HTTP requests and forwards them to the application.
- Gunicorn: Runs the Flask application and manages worker processes.
- PostgreSQL: Handles database operations.

**Practical Commands Used**

| Command | Purpose |
|---|---|
| `ps aux` | Displays a snapshot of system processes |
| `ps aux \| grep python` | Searches for Python processes |
| `pgrep -a gunicorn` | Displays Gunicorn process IDs and command lines |
| `top` | Monitors processes and resource usage live |
| `free -h` | Displays RAM and swap usage |
| `uptime` | Displays system uptime and load averages |
| `pstree -p` | Displays process relationships |
| `ps -p PID` | Inspects a particular process |
| `kill PID` | Requests a process to terminate |
| `nice -n 15 COMMAND` | Starts a process with a lower scheduling priority |
| `renice 15 -p PID` | Changes an existing process's nice value |

**Practical Lessons Learned**

During the Atlas process-management practical, the following activities were performed:

1. Inspected running processes using `ps aux`.
2. Identified Gunicorn, Nginx and PostgreSQL processes.
3. Examined process states using the `STAT` column.
4. Practised foreground and background process management using `sleep`, `jobs`, `fg` and `bg`.
5. Started a test process using `nice` and examined its scheduling information.
6. Used `top`, `free -h` and `uptime` to monitor system resources.
7. Examined parent-child relationships using `pstree` and `ps`.
8. Inspected process information through the `/proc` filesystem.

These activities provided practical experience in monitoring and managing Linux processes in an environment similar to a real DevOps server.

### 3.11 Security Importance and Best Practices in Process Management

Process management must be performed carefully to avoid disrupting important applications and system services.

The following practices are important:

1. Always identify a process before terminating it.
2. Use SIGTERM for normal termination before considering SIGKILL.
3. Avoid terminating critical system processes unnecessarily.
4. Monitor CPU and memory usage regularly.
5. Use process priorities carefully to prevent background tasks from affecting important applications.
6. Understand the relationship between parent and child processes before terminating processes.
7. Avoid running unnecessary processes with root privileges.
8. Use appropriate service-management tools for applications managed as system services.

**Importance to Atlas**

These practices help maintain the availability, performance and security of the Atlas platform.

Unnecessary termination of Gunicorn, Nginx or PostgreSQL processes can interrupt application services and affect users.

### 3.12 Conclusion

Process management is an essential part of Linux system administration. It enables administrators to monitor running applications, control processes, manage CPU scheduling and investigate system performance.

Through the practical exercises performed on the Ubuntu environment, the importance of process identification, monitoring, process states, signals, process priorities and parent-child relationships was demonstrated.

These skills provide the foundation for managing applications and maintaining reliable services in a DevOps environment.

## 4.2 Understanding Linux Package Managers

A package manager is a system tool used to install, update, configure, and remove software packages on a Linux operating system.

Instead of downloading software manually through a web browser, a Linux administrator can use package-management commands in the terminal.

Package managers also help manage software dependencies. Dependencies are other packages or libraries that an application needs to function correctly.

### Types of Package Management Tools

Ubuntu uses two important package-management tools: APT and DPKG.

**1. APT (Advanced Package Tool)**

APT is a high-level package-management tool used to manage software on Debian-based Linux distributions such as Ubuntu.

APT can:
- Install software packages.
- Update package information.
- Upgrade installed software.
- Remove unwanted packages.
- Resolve and install required dependencies.

Examples:

```bash
sudo apt update
sudo apt install nginx
sudo apt upgrade
sudo apt remove nginx
```

**2. DPKG (Debian Package Manager)**

DPKG is a lower-level package-management tool used to install, inspect, and remove Debian packages with the `.deb` file extension.

Unlike APT, DPKG does not automatically resolve and download missing dependencies.

Example:

```bash
sudo dpkg -i package.deb
```

This installs a local Debian package file.

### Difference Between APT and DPKG

| APT | DPKG |
|---|---|
| High-level package manager | Low-level package manager |
| Handles dependencies automatically | Does not automatically resolve dependencies |
| Works with configured repositories | Works directly with `.deb` files |
| Can install, update and remove packages | Can install, inspect and remove packages |

### Importance in DevOps

In the Atlas project, package managers help us install and maintain essential server software such as:

- Nginx for reverse proxy configuration.
- Python for running the Flask application.
- PostgreSQL for database management.
- Git for version control.
- Docker for containerization.

Understanding APT and DPKG helps DevOps engineers maintain software consistently and troubleshoot package installation problems.

## 4.3 Understanding Linux Package Repositories

A package repository is a storage location where Linux software packages and their related information are kept for users to download and install.

Think of a package repository as an online software store. Instead of searching the internet and downloading applications manually, Ubuntu connects to configured repositories to obtain trusted software packages.

### 1. How Package Repositories Work

When an administrator runs:

```bash
sudo apt update
```

Ubuntu contacts its configured repositories and downloads the latest package information.

This information tells APT:
- Which software packages are available.
- The latest available versions.
- Where the packages can be downloaded.
- Which dependencies are required.

When an administrator runs:

```bash
sudo apt install nginx
```

APT searches the available package information, downloads Nginx and its required dependencies, and installs them.

### 2. Where Ubuntu Stores Repository Configuration

Ubuntu stores its APT repository configuration in:

```bash
/etc/apt/
```

Two important locations are:

**A. `/etc/apt/sources.list`**

This was traditionally used to store repository information. On your Ubuntu installation, the file contains a notice that Ubuntu sources have moved to another location.

**B. `/etc/apt/sources.list.d/`**

This directory stores additional repository configuration files.

For example:

```bash
ls /etc/apt/sources.list.d/
```

Your system has an Ubuntu repository configuration file named:

```text
ubuntu.sources
```

You can inspect it using:

```bash
cat /etc/apt/sources.list.d/ubuntu.sources
```

### 3. Understanding Repository Configuration

Your Ubuntu repository configuration contains entries such as:

```text
Types: deb
URIs: http://archive.ubuntu.com/ubuntu/
Suites: resolute resolute-updates resolute-backports
Components: main restricted universe multiverse
```

Meaning of the entries:

| Entry | Meaning |
|---|---|
| Types | Specifies the type of repository packages, such as `deb`. |
| URIs | Specifies the repository address. |
| Suites | Specifies the Ubuntu release and update channels. |
| Components | Specifies categories of software packages. |
| Signed-By | Specifies the keyring used to verify repository signatures. |

### 4. Ubuntu Repository Components

Ubuntu organizes software into four major components:

| Component | Description |
|---|---|
| Main | Free and open-source software officially supported by Ubuntu. |
| Restricted | Software with licensing restrictions, often hardware drivers. |
| Universe | Free and open-source software maintained by the wider Ubuntu community. |
| Multiverse | Software with licensing or legal restrictions. |

### 5. Why Repositories Matter in DevOps

Repositories help DevOps engineers install software from known sources and maintain consistent server environments.

For example, when preparing an Atlas server, we can install Nginx using:

```bash
sudo apt install nginx
```

APT retrieves the package from a configured repository rather than requiring us to download and install it manually.

**Important:** Only add repositories from trusted sources. An untrusted repository could introduce malicious or compromised software into your system.

## 4.4 Installing Software Packages in Ubuntu

Installing software packages is one of the major responsibilities of a Linux administrator. Ubuntu provides the APT package manager, which allows administrators to install applications directly from configured repositories.

### 1. Basic Package Installation

The general syntax is:

```bash
sudo apt install package_name
```

For example:

```bash
sudo apt install nginx
```

Explanation:

- `sudo` gives the command administrative privileges.
- `apt` invokes the package manager.
- `install` tells APT to install software.
- `nginx` is the name of the package.

### 2. Installing Multiple Packages

APT allows administrators to install multiple packages in one command.

Example:

```bash
sudo apt install git curl wget
```

This installs Git, Curl and Wget.

### 3. Installing Packages Without Confirmation

The `-y` option automatically answers yes to APT's confirmation prompts.

Example:

```bash
sudo apt install nginx -y
```

This is useful in automation scripts where manual confirmation is not practical.

However, administrators should understand the proposed changes before using automatic confirmation.

### 4. Understanding Dependencies

A dependency is another software package or library that an application needs to function correctly.

For example, when installing an application, APT may identify additional packages required by that application and install them automatically.

This reduces the need to install every required component manually.

### 5. Verifying Package Installation

After installing software, verify that the package is installed.

Example:

```bash
dpkg -l nginx
```

You can also inspect package information using:

```bash
apt show nginx
```

To check the installed version of a package:

```bash
nginx -v
```

### 6. Importance in DevOps

In the Atlas project, package installation is necessary when preparing an Ubuntu server.

For example, a DevOps engineer may install:

- Git for version control.
- Nginx for reverse proxy configuration.
- Python for application execution.
- PostgreSQL for database management.

Installing software through APT makes server preparation easier and more consistent.

## 4.5 Removing and Purging Software Packages

Linux administrators sometimes need to remove software packages that are no longer required. Ubuntu provides different APT commands for removing applications.

### 1. Removing a Package

The `apt remove` command uninstalls a package but generally leaves its system-wide configuration files behind.

Syntax:

```bash
sudo apt remove package_name
```

Example:

```bash
sudo apt remove nginx
```

This removes the Nginx package but may leave its configuration files.

### 2. Purging a Package

The `apt purge` command removes a package together with its system-wide configuration files managed by the package.

Syntax:

```bash
sudo apt purge package_name
```

Example:

```bash
sudo apt purge nginx
```

This removes Nginx and its package-managed configuration files.

**Important:** Purging a package does not necessarily remove every file associated with it. Manually created files, logs, data and files outside the package manager's control may remain.

### 3. Removing Unnecessary Dependencies

When software is installed, APT may install additional packages required by that software.

After removing an application, some dependencies may no longer be needed.

The command below identifies and removes automatically installed packages that are no longer required:

```bash
sudo apt autoremove
```

Review the list of packages APT proposes to remove before confirming.

### 4. Difference Between Remove, Purge and Autoremove

| Command | Function |
|---|---|
| `sudo apt remove nginx` | Removes Nginx but generally retains package-managed configuration files. |
| `sudo apt purge nginx` | Removes Nginx and its package-managed configuration files. |
| `sudo apt autoremove` | Removes automatically installed dependencies that are no longer needed. |

### 5. Importance in DevOps

In the Atlas environment, removing unnecessary packages helps reduce:

- Unused software.
- Unnecessary dependencies.
- Potential security vulnerabilities.
- Unnecessary disk-space consumption.

However, administrators must avoid removing packages required by running applications or essential system services.

Always review APT's proposed changes before confirming a removal.

## 4.6 Updating and Upgrading Packages

Linux software developers regularly release updates to fix bugs, improve performance, introduce new features and address security vulnerabilities.

As a Linux administrator or DevOps engineer, it is important to keep server software updated.

Ubuntu uses APT to manage package updates and upgrades.

### 1. Updating Package Information

The `apt update` command refreshes the local package information from configured repositories.

Command:

```bash
sudo apt update
```

This command:
- Contacts configured package repositories.
- Downloads updated package information.
- Checks for newer available package versions.
- Updates APT's local package database.

**Important:** `apt update` does not install or upgrade software. It only refreshes package information.

### 2. Upgrading Installed Packages

The `apt upgrade` command installs available upgrades for packages already installed on the system.

Command:

```bash
sudo apt upgrade
```

This helps keep installed applications and system components updated.

### 3. Understanding Full Upgrade

The `apt full-upgrade` command performs package upgrades and can install or remove packages when necessary to complete the upgrade.

Command:

```bash
sudo apt full-upgrade
```

Unlike a normal upgrade, this command may remove installed packages to resolve dependency changes.

Administrators should carefully review the proposed changes before confirming.

### 4. Checking Available Package Upgrades

Before upgrading software, administrators can inspect which packages have available updates.

Command:

```bash
apt list --upgradable
```

This displays installed packages for which newer versions are available.

### 5. Simulating an Upgrade

APT allows administrators to preview an upgrade without actually installing the changes.

Command:

```bash
sudo apt upgrade --simulate
```

This helps administrators understand what APT intends to upgrade before carrying out the operation.

### 6. Difference Between Update, Upgrade and Full-Upgrade

| Command | Function |
|---|---|
| `sudo apt update` | Refreshes local package information. |
| `sudo apt upgrade` | Upgrades installed packages without deliberately removing installed packages to resolve dependency changes. |
| `sudo apt full-upgrade` | Upgrades packages and may install or remove packages to complete the upgrade. |

### 7. Importance in DevOps

In the Atlas project, keeping software updated helps maintain a secure and reliable server environment.

For example:
- Nginx updates can fix security vulnerabilities.
- PostgreSQL updates can improve database reliability.
- Python updates can provide bug fixes and security improvements.
- Docker updates can introduce improvements and security fixes.

Before updating production servers, DevOps engineers should consider backups, testing, maintenance windows and application compatibility.

## 4.7 Understanding DPKG (Debian Package Manager)

DPKG stands for Debian Package Manager. It is a low-level package management tool used by Debian-based Linux distributions, including Ubuntu.

Unlike APT, which manages packages through configured repositories, DPKG works directly with individual Debian package files ending in `.deb`.

### 1. Installing a Package Using DPKG

The `dpkg -i` command installs a local Debian package file.

Syntax:

```bash
sudo dpkg -i package-name.deb
```

Example:

```bash
sudo dpkg -i example.deb
```

The `-i` option means install.

### 2. Checking Installed Packages

To list installed packages, use:

```bash
dpkg -l
```

To check the installation status of a particular package, use:

```bash
dpkg -s nginx
```

This displays information about the package, including its installation status and version.

### 3. Removing Packages Using DPKG

The `dpkg -r` command removes an installed package.

Example:

```bash
sudo dpkg -r nginx
```

This removes the package but generally leaves its configuration files.

### 4. Understanding DPKG Dependencies

DPKG does not automatically download and resolve missing dependencies.

If a package installation fails because of missing dependencies, APT can help resolve the problem.

Command:

```bash
sudo apt --fix-broken install
```

This asks APT to fix broken package dependencies or complete interrupted package installations.

### 5. Difference Between APT and DPKG

| APT | DPKG |
|---|---|
| High-level package manager | Low-level package manager |
| Uses configured repositories | Works directly with local `.deb` files |
| Automatically handles dependencies | Does not automatically resolve dependencies |
| Can install, update and remove packages | Can install, inspect and remove packages |

### 6. Importance in DevOps

DPKG is useful when administrators need to install software distributed as individual `.deb` files.

APT and DPKG work together to help administrators manage software installations and troubleshoot package-related problems.

## 4.8 Package Maintenance and Security Updates

Package maintenance involves keeping installed software updated, secure and functioning correctly.

Linux administrators must regularly maintain software packages to protect servers against security vulnerabilities, fix bugs and improve system performance.

### 1. Understanding Security Updates

Security updates are software updates released to fix vulnerabilities that could expose a system to security threats.

For example, if a security vulnerability is discovered in Nginx, Ubuntu may release an update to address the problem.

Installing security updates helps protect servers from known vulnerabilities.

### 2. Checking Available Updates

To check which installed packages have newer versions available, use:

```bash
apt list --upgradable
```

This displays packages that can be upgraded.

### 3. Understanding Automatic Updates

Ubuntu supports automatic package maintenance through a feature called unattended upgrades.

Unattended upgrades can automatically install configured package updates, including security updates.

The configuration file can be inspected using:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Example output:

```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Explanation:

- `Update-Package-Lists "1"` enables automatic refreshing of package information.
- `Unattended-Upgrade "1"` enables automatic unattended package upgrades.

The actual updates performed depend on the unattended-upgrades configuration.

### 4. Importance of Automatic Updates

Automatic updates help administrators:

- Keep software security patches current.
- Reduce manual maintenance work.
- Maintain system reliability.
- Reduce exposure to known vulnerabilities.

However, automatic updates must be managed carefully on production servers.

### 5. Package Maintenance in DevOps

For the Atlas project, package maintenance is important because the server depends on several software components, including:

- Nginx.
- Python.
- PostgreSQL.
- Docker.
- Git.

Before applying updates to production systems, DevOps engineers should consider:

1. Backing up important data.
2. Testing updates in a development or staging environment.
3. Checking application compatibility.
4. Reviewing packages scheduled for upgrade.
5. Planning maintenance windows where necessary.

This helps prevent unexpected service interruptions.

## 4.9 Package Management Troubleshooting and Verification

Package management troubleshooting involves identifying and resolving problems that occur during software installation, removal, upgrades and configuration.

Linux administrators use different commands to inspect package status and identify package-related problems.

### 1. Checking Package Installation Status

To check whether a particular package is installed, use:

```bash
dpkg -s nginx
```

This displays information about the package, including its installation status and version.

### 2. Listing Installed Packages

To display installed packages, use:

```bash
dpkg -l
```

This provides a list of packages known to DPKG and their installation status.

### 3. Checking for Broken Package Dependencies

Sometimes package installations or upgrades may be interrupted, leaving dependencies unresolved.

The following command helps APT identify and fix broken dependencies:

```bash
sudo apt --fix-broken install
```

### 4. Auditing Package Installation

The `dpkg --audit` command checks for packages that are partially installed or improperly configured.

Command:

```bash
dpkg --audit
```

If the command produces no output, it means the audit found no package problems to report.

### 5. Checking Package Management History

Administrators can inspect previous APT commands and package operations.

For example:

```bash
history | grep apt
```

This searches the current shell's command history for commands containing `apt`.

For a record of package transactions, administrators can also inspect:

```bash
less /var/log/apt/history.log
```

### 6. Importance in DevOps

Package troubleshooting is important when maintaining the Atlas server because software installation and upgrades can sometimes fail.

A DevOps engineer should be able to:

- Verify whether software is installed.
- Identify broken package dependencies.
- Inspect package installation history.
- Check for partially configured packages.
- Resolve package management errors.

Regular verification helps maintain a stable and reliable Linux environment.

# 5. System Services and systemd

## 5.1 Introduction to System Services

A system service is a program that runs in the background to perform specific tasks and provide functionality to the operating system or other applications.

Examples in the Atlas project:

- **Nginx:** Handles incoming web requests and acts as a reverse proxy.
- **PostgreSQL:** Manages database operations.
- **SSH:** Allows secure remote access to the server.

## 5.2 Understanding Daemons

A daemon is a background process that runs without requiring direct interaction from the user.

Examples:
- `nginx` – Web server daemon.
- `postgresql` – Database service.
- `sshd` – Secure Shell daemon.

## 5.3 Understanding systemd

systemd is the system and service manager used by Ubuntu. It manages system startup and controls services running on the machine.

The `systemctl` command communicates with systemd to manage services.

## 5.4 Checking Service Status

```bash
sudo systemctl status nginx
```

Displays information about Nginx, including its current state, process information and recent log messages.

Common service states:

| State | Meaning |
|---|---|
| `active (running)` | Service is currently running |
| `inactive (dead)` | Service is not running |
| `failed` | Service encountered an error |
| `active (exited)` | Service's startup task completed; no running main process is indicated |

## 5.5 Starting, Stopping and Restarting Services

**Start a service:**
```bash
sudo systemctl start nginx
```
Starts Nginx immediately.

**Stop a service:**
```bash
sudo systemctl stop nginx
```
Stops Nginx immediately.

**Restart a service:**
```bash
sudo systemctl restart nginx
```
Stops and starts Nginx again.

**Reload a service:**
```bash
sudo systemctl reload nginx
```
Applies supported configuration changes without a full service restart.

Before reloading Nginx, test its configuration:

```bash
sudo nginx -t
```

If the test succeeds:

```bash
sudo systemctl reload nginx
```

## 5.6 Enabling and Disabling Services

**Enable automatic startup:**
```bash
sudo systemctl enable nginx
```

**Disable automatic startup:**
```bash
sudo systemctl disable nginx
```

**Enable and start immediately:**
```bash
sudo systemctl enable --now nginx
```

Important distinction:

- **Active:** The service is currently running.
- **Enabled:** The service is configured to start automatically during system boot.

## 5.7 Checking Service States

**Check whether a service is running:**
```bash
systemctl is-active nginx
```

**Check whether a service is enabled:**
```bash
systemctl is-enabled nginx
```

These commands help administrators quickly verify the current state and boot configuration of services.

## 5.8 Reloading systemd Configuration

```bash
sudo systemctl daemon-reload
```

This tells systemd to reload its unit-file configuration after unit files have been created, modified or deleted.

It does not automatically restart running services.

## 5.9 Systemd Unit File Locations

Common locations for system-wide unit files include:

- `/etc/systemd/system/` – Administrator-created or locally customized unit files.
- `/usr/lib/systemd/system/` – Unit files installed by software packages on many Linux systems.

## 5.10 Managing Failed Services

When a service fails, an administrator should investigate the cause before attempting to restart it.

**Step 1: Check service status**
```bash
sudo systemctl status nginx
```

**Step 2: View the latest 20 log entries**
```bash
sudo journalctl -u nginx -n 20
```

**Step 3: Follow logs in real time**
```bash
sudo journalctl -u nginx -f
```

Press `Ctrl + C` to stop following the logs.

**Step 4: Restart after resolving the problem**
```bash
sudo systemctl restart nginx
```

## 5.11 Understanding journalctl

`journalctl` is a command used to view and examine logs collected by the systemd journal.

**1. Display available Nginx logs**
```bash
sudo journalctl -u nginx
```
Displays available journal entries for Nginx.

**2. Display the latest 20 Nginx log entries**
```bash
sudo journalctl -u nginx -n 20
```
Displays the 20 most recent entries.

**3. Follow Nginx logs in real time**
```bash
sudo journalctl -u nginx -f
```
Continuously displays new log entries as they occur.

**4. Display Nginx logs from the current boot**
```bash
sudo journalctl -u nginx -b
```

**5. Display Nginx logs from the previous boot**
```bash
sudo journalctl -u nginx -b -1
```

**6. Display Nginx error-level messages**
```bash
sudo journalctl -u nginx -p err
```

**7. Display system warning-level messages and more serious messages**
```bash
sudo journalctl -p warning
```

### 5.12 Understanding Journal Priority Levels

| Priority | Meaning |
|---|---|
| `emerg` | Emergency |
| `alert` | Immediate action required |
| `crit` | Critical condition |
| `err` | Error |
| `warning` | Warning |
| `notice` | Normal but important |
| `info` | Informational |
| `debug` | Debugging details |

When filtering with `-p`, the selected priority and more severe priorities are included.

## 5.13 Atlas Practical: Service Verification

The following practical activities were performed on the Atlas Ubuntu server.

**Nginx verification:**
```bash
sudo systemctl status nginx
```

Observed:
- Service state: `active (running)`.
- Service configuration: `enabled`.
- Nginx process was running successfully.

**PostgreSQL verification:**
```bash
sudo systemctl status postgresql
```

The PostgreSQL service showed `active (exited)`. This is possible for a service that starts and manages database clusters through a separate process.

The actual database cluster was verified using:

```bash
pg_lsclusters
```

Observed:
- PostgreSQL version: 18.
- Cluster: `main`.
- Port: `5432`.
- Status: `online`.
- Owner: `postgres`.

This confirmed that the PostgreSQL database cluster was online.

## 5.14 Practical Importance in Project Atlas

Atlas depends on services such as Nginx and PostgreSQL to operate correctly.

A DevOps engineer should be able to:

1. Check whether Nginx and PostgreSQL are running.
2. Start a service that is inactive.
3. Stop or restart a service when necessary.
4. Reload Nginx after supported configuration changes.
5. Enable important services to start automatically after reboot.
6. Investigate services that have failed.
7. Read and interpret system logs.

**Conclusion:** Understanding systemd and journalctl allows administrators to control, monitor and troubleshoot the services that keep Linux servers and applications running.   

# 6. SYSTEM LOGS AND TROUBLESHOOTING

## 6.1 Introduction to System Logs

System logs are records of activities, events, warnings and errors that happen inside a Linux operating system.

They help system administrators and DevOps engineers understand what is happening on a computer or server.

### Importance of System Logs

1. Identify errors and system failures.
2. Troubleshoot problems.
3. Monitor system activities.
4. Investigate failed login attempts.
5. Check whether services are working correctly.
6. Monitor application behaviour.

### Types of Log Information

- Informational logs: Record normal system activities.
- Warning logs: Indicate potential problems.
- Error logs: Record problems that have occurred.
- Authentication logs: Record login and authentication activities.
- Service logs: Record activities involving system services.

## 6.2 Important Linux Log Locations

Most traditional Linux log files are stored in:

`/var/log`

Important log files include:

| Log location | Purpose |
|---|---|
| `/var/log/syslog` | General system messages on Ubuntu |
| `/var/log/auth.log` | Authentication and login activities |
| `/var/log/kern.log` | Kernel messages |
| `/var/log/apt/` | Package management activities |
| `/var/log/nginx/` | Nginx access and error logs |
| `/var/log/postgresql/` | PostgreSQL log files |
| `/var/log/boot.log` | Boot-related messages |
| `/var/log/dpkg.log` | Package installation and removal records |

Some logs may be available through the systemd journal instead of traditional text files.

### Practical Commands

List available log files:

`ls /var/log`

Display detailed information:

`ls -lah /var/log`

## 6.3 Reading Log Files

### Using cat

Displays the contents of a file:

`cat /var/log/syslog`

### Using less

Allows you to read a file page by page:

`sudo less /var/log/syslog`

### Using tail

Displays the last lines of a file:

`sudo tail -n 20 /var/log/syslog`

### Using tail -f

Continuously monitors new log entries:

`sudo tail -f /var/log/syslog`

Press `Ctrl + C` to stop monitoring.

## 6.4 Searching and Filtering Logs with grep

`grep` is a Linux command used to search for specific words or patterns inside files.

Examples:

Search for errors:

`sudo grep -i "error" /var/log/syslog`

Search for failed authentication messages:

`sudo grep -i "failed" /var/log/auth.log`

Search for Nginx-related messages:

`sudo grep -i "nginx" /var/log/syslog`

The `-i` option makes the search case-insensitive.

### Combining Commands with Pipes

Example:

`sudo tail -n 50 /var/log/syslog | grep -i "error"`

This displays matching error messages from the last 50 lines of the system log.

## 6.5 Viewing System Logs with journalctl

`journalctl` is a command used to view and examine logs collected by systemd.

Important commands:

| Command | Purpose |
|---|---|
| `sudo journalctl` | View system journal entries |
| `sudo journalctl -n 20` | View latest 20 entries |
| `sudo journalctl -u nginx` | View Nginx service logs |
| `sudo journalctl -b` | View logs from current boot |
| `sudo journalctl -b -1` | View logs from previous boot |
| `sudo journalctl -p err` | View error-level and more severe messages |
| `sudo journalctl -f` | Follow new journal entries |
| `sudo journalctl -u nginx -n 20` | View latest 20 Nginx journal entries |

### Difference Between systemctl and journalctl

- `systemctl` manages services.
- `journalctl` views system and service logs.

Example:

`sudo systemctl status nginx`

Checks the Nginx service status.

`sudo journalctl -u nginx`

Displays Nginx journal logs.

## 6.6 Troubleshooting Linux Services

Troubleshooting is the process of identifying, investigating and correcting problems in a computer system or application.

A DevOps engineer should investigate the cause of a problem before taking corrective action.

### General Troubleshooting Process

1. Check the service status.
2. Examine the service logs.
3. Identify the error.
4. Investigate the underlying cause.
5. Correct the problem.
6. Restart or reload the service if necessary.
7. Verify that the service works correctly.

### Useful Commands

Check Nginx:

`sudo systemctl status nginx`

View Nginx logs:

`sudo journalctl -u nginx -n 30`

Test Nginx configuration:

`sudo nginx -t`

Check PostgreSQL:

`sudo systemctl status postgresql`

View PostgreSQL journal entries:

`sudo journalctl -u postgresql -n 30`

## 6.7 Nginx Access Logs and Error Logs

Nginx maintains two important types of logs.

### A. Access Log

Location:

`/var/log/nginx/access.log`

Records HTTP requests made to the web server.

Examples:
- Users visiting a website.
- Requests sent to an API.
- HTTP response status codes such as 200, 404 and 500.

Command:

`sudo tail -n 20 /var/log/nginx/access.log`

### B. Error Log

Location:

`/var/log/nginx/error.log`

Records problems encountered by Nginx.

Examples:
- Connection failures to the backend.
- Configuration errors.
- Permission problems.
- Upstream server errors.

Command:

`sudo tail -n 20 /var/log/nginx/error.log`

Monitor new errors:

`sudo tail -f /var/log/nginx/error.log`

### Difference

- Access log: Records requests received by Nginx.
- Error log: Records problems encountered while processing requests.

## 6.8 Practical Atlas Troubleshooting

### Scenario

The Atlas Notes API is not responding.

The objective is to identify whether the problem is caused by Nginx, Gunicorn or the Flask application.

### Step 1: Check Nginx status

`sudo systemctl status nginx`

### Step 2: Inspect Nginx error logs

`sudo tail -n 30 /var/log/nginx/error.log`

### Step 3: Test the Flask backend directly

`curl -I http://127.0.0.1:5000`

### Step 4: Check whether a process is listening on port 5000

`sudo ss -ltnp | grep :5000`

### Step 5: Test the complete Nginx reverse proxy connection

`curl -i http://127.0.0.1`

Expected Atlas response:

`{"message":"Atlas Notes API is running"}`

### Practical Results

During the Atlas troubleshooting exercise:

- Nginx was confirmed as active and running.
- No recent entries were displayed in the Nginx error log.
- Flask responded successfully on port 5000.
- Gunicorn was listening on `127.0.0.1:5000`.
- Nginx successfully forwarded requests to the Flask backend.
- The Atlas Notes API returned its expected response.

This practical demonstrated how to investigate a web application systematically instead of restarting services without identifying the cause.

## 6.9 Log Rotation

Log rotation is the process of managing log files by archiving older logs, creating new ones and optionally compressing previous logs.

It prevents log files from growing indefinitely and consuming excessive disk space.

Linux commonly uses a utility called `logrotate`.

### Example of Rotated Logs

- `auth.log` — current log.
- `auth.log.1` — previous log.
- `auth.log.2.gz` — older compressed log.
- `auth.log.3.gz` — another older compressed log.

### Logrotate Configuration

Main configuration file:

`/etc/logrotate.conf`

Application-specific configurations:

`/etc/logrotate.d/`

Commands:

Display the main configuration:

`cat /etc/logrotate.conf`

List application-specific configurations:

`ls /etc/logrotate.d/`

### Important Logrotate Directives

| Directive | Meaning |
|---|---|
| `weekly` | Rotate logs weekly by default |
| `rotate 4` | Keep four rotated log files |
| `create` | Create a new empty log file after rotation |
| `compress` | Compress rotated logs when enabled |
| `include` | Load additional configuration files |

Individual application configurations may override global settings.

## 6.10 System Resource Monitoring

System resource monitoring helps administrators identify resource-related problems.

Important commands:

| Command | Purpose |
|---|---|
| `df -h` | Check disk space |
| `free -h` | Check RAM and swap memory |
| `uptime` | Check system uptime and load averages |
| `top` | Monitor running processes and resource usage |
| `ps aux` | Display running processes |

### Important Differences

- `df -h` checks disk usage.
- `free -h` checks memory usage.
- `uptime` displays how long the system has been running and its load averages.

## 6.11 Best Practices for System Logs and Troubleshooting

1. Monitor system logs regularly.
2. Investigate errors instead of ignoring them.
3. Use `journalctl` to examine service-related logs.
4. Use log rotation to manage log file sizes.
5. Protect sensitive authentication logs.
6. Avoid deleting important logs without a proper reason.
7. Check service status before restarting services.
8. Verify that applications work after troubleshooting.

## 6.12 Section Summary

System logs provide important information about activities, errors and events occurring inside Linux.

The ability to read, search and interpret logs is essential for system administration and DevOps.

In Project Atlas, these skills were applied to investigate Nginx, Gunicorn and Flask, verify the reverse proxy connection and understand how Linux manages log files.
