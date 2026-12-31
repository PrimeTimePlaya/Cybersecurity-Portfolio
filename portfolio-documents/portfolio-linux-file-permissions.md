# Managing File Permissions in Linux

**Reynaldo Campos — Google Cybersecurity Certificate, Course 4: Tools of the Trade (Linux and SQL)**
Portfolio document — December 2026

## Scenario

In this lab, I worked as a security analyst reviewing file permissions in the `/home/researcher2/projects` directory. Some files and directories had permissions that gave unauthorized users access they should not have. My job was to examine the current permissions, identify the ones that were incorrect, and change them to remove unauthorized access and strengthen security on the system. This follows the principle of least privilege: users should only have the access they need to do their job, and nothing more.

## Examining permissions

First, I navigated to the projects directory and listed its contents with their permissions:

```
cd /home/researcher2/projects
ls -l
```

The `ls -l` command shows a detailed listing. Each line starts with a 10-character permission string, followed by the number of links, the owning user, the owning group, the file size, the date and time last modified, and the file name. For example:

```
drwx--x--- 2 researcher2 research_team 4096 Oct 14 18:40 drafts
-rw-rw-rw- 1 researcher2 research_team   46 Oct 14 18:40 project_k.txt
-rw-r----- 1 researcher2 research_team   46 Oct 14 18:40 project_m.txt
```

The first character shows the file type: `d` for a directory, `-` for a regular file. The next nine characters are three groups of three: permissions for the user (owner), the group, and other (everyone else). Each group can have read (`r`), write (`w`), and execute (`x`) permissions, or a hyphen (`-`) where a permission is not granted.

From this listing, I identified that the group that owns the files is **research_team**, and the owning user is **researcher2**.

## Removing write access for other users

None of the files should allow other users to write to them. Checking the last three characters of each file, I found that **project_k.txt** (`-rw-rw-rw-`) granted write permission to other users. I removed it:

```
chmod o-w project_k.txt
```

The `chmod` command changes file permissions. Here, `o` stands for other, and `-w` removes write permission. The minus sign means take a permission away.

## Restricting a sensitive file

The file **project_m.txt** is restricted and should only be readable and writable by the user — not by the group or other. Its permissions (`-rw-r-----`) showed the group had read-only access (`r--`). I removed the group's read permission:

```
chmod g-r project_m.txt
```

Here, `g` stands for group and `-r` removes read permission, leaving `-rw-------` so only the owning user can read and write the file.

## Fixing a hidden file

Next, I checked a hidden file, **.project_x.txt**. Hidden files begin with a dot and do not appear in a normal `ls` listing, so I used `ls -la` to show all files, including hidden ones, with their permissions:

```
ls -la
```

This archived file should be readable by the user and group, but not writable by anyone. Both the user and the group had incorrect write permissions, so I removed write from both in one command:

```
chmod u-w,g-w .project_x.txt
```

Here, `u` stands for user and `g` for group; the comma joins both changes in a single command. After checking with `ls -la`, the file showed `-r--r-----`: user and group can read, and nobody can write.

## Securing a directory

Finally, I checked the **drafts** directory (`drwx--x---`). Only the researcher2 user should access it, but the group had execute permission (`--x`). For a directory, execute permission is what allows someone to enter it and access its contents. I removed the group's execute permission:

```
chmod g-x drafts
```

This left the directory as `drwx------`, so only the owning user can access it.

## Summary

In this lab I used `ls -l` and `ls -la` to examine permissions, including hidden files, and `chmod` to remove unauthorized access: write permission for other users on project_k.txt, group read on the restricted project_m.txt, user and group write on the archived hidden file .project_x.txt, and group execute on the drafts directory. After each change, I verified the result with a new listing. Managing permissions this way is a core security skill: it enforces least privilege and prevents unauthorized users from reading, modifying, or entering files and directories they should not access.

![Lab terminal screenshot — examining and changing permissions in /home/researcher2/projects](portfolio-permissions-screenshot.png)

*Screenshot: final verification with `ls -la` after all permission changes — .project_x.txt is `-r--r-----` (user and group read only), drafts is `drwx------` (only the owning user can access it), project_k.txt is `-rw-rw-r--` (other can no longer write), and project_m.txt is `-rw-------` (only the user can read and write).*
