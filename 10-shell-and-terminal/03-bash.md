# Bash (Bourne Again SHell)

## Overview

Bash (Bourne Again SHell) is the default, most widely used shell on almost all Linux distributions. Created by the GNU Project in 1989 as a free software replacement for the original Unix Bourne shell (`sh`), Bash has become the universal standard for Linux command-line interaction and shell scripting.

---

## Why This Matters

Because Bash is the default shell on Debian, Ubuntu, RHEL, Fedora, and countless others, learning Bash means your skills are transferable across almost the entire Linux ecosystem. Even if you use a different shell (like Zsh) for your personal terminal, scripts meant to be shared or run on servers should almost always be written in Bash.

---

## Core Concepts

### POSIX Compliance
POSIX (Portable Operating System Interface) is a standard to ensure compatibility across different Unix-like systems. Bash is highly POSIX-compliant, meaning scripts written strictly to POSIX standards will run perfectly in Bash. However, Bash also includes many "Bashisms"—extra features and extensions that are not POSIX-compliant and won't run in simpler shells like `dash`.

### Bash Configuration Files
Bash uses specific configuration files to set up the environment, aliases, and variables upon startup.

* **`/etc/profile`**: System-wide configuration for all users (Login shells).
* **`~/.bash_profile`** (or `~/.profile`): User-specific configuration (Login shells).
* **`~/.bashrc`**: User-specific configuration (Non-login interactive shells).

*Best Practice:* Most users place their aliases and custom variables in `~/.bashrc`. On many distributions, `~/.bash_profile` is configured to automatically load `~/.bashrc`.

### The Bash Prompt (`PS1`)
The text displayed before your cursor is controlled by the `PS1` environment variable. 
By default, it often looks like: `user@hostname:~$`
* `\u`: Username
* `\h`: Hostname
* `\w`: Current working directory
* `$`: Prompt character (changes to `#` for the root user)

---

## Key Features of Bash

### 1. Command History
Bash remembers the commands you type.
* Use the `Up` and `Down` arrows to navigate history.
* Press `Ctrl + R` to reverse-search your history interactively.
* The history is saved to the `~/.bash_history` file when you exit the shell.

### 2. Tab Completion
If you start typing a command, filename, or directory and press the `Tab` key, Bash will attempt to auto-complete it. Pressing `Tab` twice will show all possible completions.

### 3. Job Control
Bash allows you to run multiple programs from a single terminal.
* Append `&` to a command to run it in the background.
* Press `Ctrl + Z` to suspend a running foreground job.
* Use `bg` to resume it in the background.
* Use `fg` to bring a background job back to the foreground.
* Use `jobs` to list all current background jobs.

---

## Important Commands / Tools

* **`source ~/.bashrc`**: Reloads the `.bashrc` configuration file into the current shell without logging out.
* **`history`**: Displays the numbered command history.
* **`!n`**: Executes command number `n` from your history.
* **`!!`**: Re-executes the last command (useful as `sudo !!` if you forgot to use sudo).

---

## Practical Examples

**Editing your Bash prompt:**
Open `~/.bashrc` and add:
```bash
PS1='[\u@\h \W]\$ '
```
*Run `source ~/.bashrc` to apply the change.*

**Using History Expansion:**
```bash
$ apt update
Permission denied.
$ sudo !!
sudo apt update
```

**Running a long task in the background:**
```bash
$ tar -czvf backup.tar.gz /var/www &
[1] 45892
```

---

## Key Takeaways

* Bash is the ubiquitous default shell and scripting language of Linux.
* `~/.bashrc` is where you put your personal shell customizations.
* Mastering Bash's `Ctrl + R` (reverse search) and `Tab` completion drastically increases terminal efficiency.
* `sudo !!` is the most famous Bash shortcut for rerunning a rejected command with root privileges.
