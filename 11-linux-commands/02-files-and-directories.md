# Files and Directories Commands

## Overview

These commands handle the creation, copying, moving, and deletion of files and directories. They are the core tools for manipulating the filesystem hierarchy.

---

## Why This Matters

Managing files is the most common task on any operating system. In Linux, since "everything is a file" (including devices, sockets, and pipes), understanding how to safely manipulate files is paramount to avoiding accidental data loss.

---

## `mkdir` (Make Directory)

Creates new directories.

### Syntax
```bash
mkdir [options] directory_name
```

### Common Options
* `-p`: Create parent directories as needed. No error if the directory exists.

### Examples
```bash
# Create a single directory
mkdir backups

# Create a nested directory structure in one command
mkdir -p /opt/app/data/logs
```

---

## `touch`

Updates the access and modification times of a file to the current time. If the file does not exist, it creates an empty file.

### Syntax
```bash
touch [options] filename
```

### Examples
```bash
# Create an empty file (or update its timestamp if it exists)
touch new_file.txt
```

---

## `cp` (Copy)

Copies files and directories.

### Syntax
```bash
cp [options] source destination
```

### Common Options
* `-r` or `-R`: Copy directories recursively.
* `-i`: Interactive mode. Prompt before overwriting an existing file.
* `-v`: Verbose mode. Explain what is being done.
* `-a`: Archive mode. Preserves ownership, permissions, and timestamps while copying recursively.

### Examples
```bash
# Copy a single file
cp config.txt config.txt.bak

# Copy a directory and all its contents
cp -r /var/www/html /backup/html_backup

# Preserve all file attributes (useful for backups)
cp -a /home/user /backup/user
```

---

## `mv` (Move / Rename)

Moves or renames files and directories. In Linux, renaming a file is technically moving it to the same directory with a new name.

### Syntax
```bash
mv [options] source destination
```

### Common Options
* `-i`: Prompt before overwriting.
* `-v`: Verbose mode.

### Examples
```bash
# Rename a file
mv old_name.txt new_name.txt

# Move a file into a directory
mv report.pdf ~/Documents/

# Move a directory (does not require -r)
mv /tmp/project /var/www/
```

---

## `rm` (Remove)

Removes files or directories. By default, it does not remove directories.

### Syntax
```bash
rm [options] file_or_directory
```

### Common Options
* `-r` or `-R`: Remove directories and their contents recursively.
* `-i`: Prompt before every removal.
* `-f`: Force. Ignore nonexistent files and arguments, never prompt.

### Examples
```bash
# Remove a single file
rm old_log.txt

# Remove an empty directory (or use rmdir)
rm -d empty_folder/

# Remove a directory and all its contents
rm -r old_project/

# Danger: Force remove a directory without prompting
rm -rf /tmp/cache_files/
```

> [!CAUTION]
> **The `rm -rf` command is extremely dangerous.** It will recursively delete everything without asking. A simple typo like `rm -rf / usr/bin` (extra space after `/`) will destroy the entire operating system.

---

## `ln` (Link)

Creates links (shortcuts) between files.

### Syntax
```bash
ln [options] target link_name
```

### Common Options
* `-s`: Create a symbolic link (symlink) instead of a hard link.

### Examples
```bash
# Create a hard link (Points directly to the inode)
ln original.txt hardlink.txt

# Create a symbolic link (Points to the path of the target file)
ln -s /etc/nginx/sites-available/app /etc/nginx/sites-enabled/app
```

---

## Key Takeaways

* `mkdir -p` is essential for creating nested folder structures cleanly.
* `cp` requires `-r` to copy directories; `mv` does not require `-r` to move directories.
* `rm -rf` should be used with extreme caution. Double-check your paths before hitting Enter.
* Symbolic links (`ln -s`) are heavily used in Linux configuration (like enabling/disabling services or virtual hosts).
