# Overview

***

How to make a group.

When in root and on admin 01 putty in or on the centOS. 
Type "groupadd "Name""

when adding a member to group type (usermod -ag "Name of group" "name of user")

to adjust the rwx directory and file permissions for a user 

Certainly! Here's the combined information with GitHub Markdown formatting:

```markdown
### Managing Groups, Group Members, and Permissions in Unix-like Systems

**Create a Group:**

- Use the `groupadd` command to create a new group:
  ```shell
  sudo groupadd mygroup
  ```

**Add Group Members:**

- Use the `usermod` command to add users to a group:
  ```shell
  sudo usermod -aG mygroup username
  ```
   - `-aG`: Appends the user to the specified group (mygroup).
   - `username`: Replace with the username of the user you want to add to the group.

**Adjust Directory and File Permissions:**

- Use the `chmod` command to modify file or directory permissions:
  ```shell
  chmod permissions file_or_directory
  ```
   - `permissions`: Replace with the desired permission settings (e.g., `rwx` for read, write, and execute).
   - `file_or_directory`: Replace with the name of the file or directory you want to modify.

  **Permission Notation:**
   - `u` stands for the owner of the file or directory.
   - `g` stands for the group associated with the file or directory.
   - `o` stands for others (users not in the user or group category).
   - `+` is used to add permissions.
   - `-` is used to remove permissions.
   - `=` is used to set permissions explicitly.

  **Examples:**
   - Give the group (mygroup) read and execute permission on a directory (mydir):
     ```shell
     sudo chmod g+rx mydir
     ```

   - Give the owner read, write, and execute permission on a file (myfile):
     ```shell
     chmod u+rwx myfile
     ```

   - Remove write permission from others on a file (anotherfile):
     ```shell
     chmod o-w anotherfile
     ```

**Change Group Ownership (`chgrp`):**

- Use the `chgrp` command to change the group ownership of a file or directory:
  ```shell
  sudo chgrp groupname file_or_directory
  ```
   - `groupname`: Replace with the name of the target group to which you want to change ownership.
   - `file_or_directory`: Replace with the name of the file or directory for which you want to change group ownership.

The commands and explanations provided above allow you to create groups, add users to groups, modify file and directory permissions, and change group ownership in a Unix-like environment, such as Linux.

