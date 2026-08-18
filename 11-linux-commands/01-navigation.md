# Navigation Commands

## Overview

Navigation commands are the fundamental tools used to move through the Linux filesystem hierarchy and understand your current location within it. Since the command-line interface lacks visual folder structures (like a GUI file manager), mastering these commands is essential for efficiently locating and interacting with files.

---

## Why This Matters

Every command you execute in Linux runs within the context of a "current working directory." If you don't know where you are or how to move around, you risk modifying the wrong files, executing scripts from the wrong path, or failing to locate necessary system configurations.

---

## `pwd` (Print Working Directory)

Displays the absolute path of the directory you are currently in.

### Syntax
```bash
pwd [options]
```

### Examples
```bash
# Display your current location
$ pwd
/home/tushar/projects

# Resolve symlinks (show actual physical path)
$ pwd -P
/mnt/storage/projects
```

---

## `cd` (Change Directory)

Changes your current working directory. It is a shell built-in command, not an external binary, because an external program cannot change the working directory of its parent shell.

### Syntax
```bash
cd [directory]
```

### Examples
```bash
# Navigate to an absolute path
cd /var/log

# Navigate to a relative path
cd apache2/

# Go up one directory level
cd ..

# Go to your home directory (~ is a shortcut for home)
cd ~
# (Or just typing `cd` with no arguments also goes home)
cd

# Go back to the previous directory you were in
cd -
```

---

## `ls` (List Directory Contents)

Lists files and directories. This is arguably the most frequently used command in Linux.

### Syntax
```bash
ls [options] [path]
```

### Common Options
* `-l`: Use a long listing format (shows permissions, owner, size, and modification date).
* `-a`: Do not ignore entries starting with `.` (shows hidden files).
* `-h`: With `-l`, print sizes in human-readable format (e.g., 1K, 234M, 2G).
* `-t`: Sort by modification time, newest first.
* `-S`: Sort by file size, largest first.
* `-R`: List subdirectories recursively.

### Examples
```bash
# Standard listing
ls

# Long listing with human-readable sizes
ls -lh

# List everything including hidden files
ls -la

# List the contents of another directory without moving there
ls -la /etc/ssh

# Sort files by newest modified
ls -lt
```

---

## `tree`

Displays the directory structure as an indented, visual tree. *(Note: `tree` is not always installed by default, but is available in most package repositories).*

### Syntax
```bash
tree [options] [directory]
```

### Common Options
* `-d`: List directories only.
* `-L level`: Max display depth of the directory tree.
* `-a`: All files are printed (including hidden ones).

### Examples
```bash
# Show the tree of the current directory
tree

# Show only directories, up to 2 levels deep
tree -d -L 2 /etc
```

---

## Navigation Workflow & Tips

1. **Tab Completion**: Always use the `Tab` key to auto-complete directory names. It prevents typos and confirms the directory exists before you hit Enter.
2. **Absolute vs. Relative Paths**:
   * Absolute paths start with a forward slash `/` (e.g., `/etc/nginx`). They work no matter where you currently are.
   * Relative paths do NOT start with a slash (e.g., `images/logo.png` or `../config`). They are interpreted relative to your current `pwd`.
3. **The `.` and `..` shortcuts**:
   * `.` represents the current directory.
   * `..` represents the parent directory.

---

## Key Takeaways

* `pwd` tells you where you are.
* `cd` moves you somewhere else.
* `ls` shows you what is around you.
* Using `cd -` is a massive time-saver when bouncing between two distant directories.
