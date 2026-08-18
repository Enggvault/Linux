# Shell Expansion

## Overview

Shell expansion is the process by which the shell analyzes the text you type and substitutes certain patterns with other text before passing the arguments to the executed command. It is the mechanism that allows variables, wildcards, and math to work on the command line.

---

## Why This Matters

Without shell expansion, commands like `rm *.txt` would attempt to literally delete a file named `*.txt`. Understanding how and when the shell expands text is crucial for writing reliable scripts and avoiding destructive errors.

---

## Types of Expansion

The shell performs expansions in a specific order. The most common types are:

### 1. Brace Expansion
Generates arbitrary strings. The shell expands comma-separated lists or ranges inside curly braces `{}`.
* **Lists**: `echo file_{a,b,c}.txt` → `file_a.txt file_b.txt file_c.txt`
* **Ranges**: `echo {1..5}` → `1 2 3 4 5`
* **Common Use**: Backing up a file quickly: `cp config.yml{,.bak}` (expands to `cp config.yml config.yml.bak`).

### 2. Tilde Expansion
Expands the tilde character `~` to the absolute path of a user's home directory.
* `~` → `/home/user`
* `~root` → `/root`
* `cd ~/Documents` → `cd /home/user/Documents`

### 3. Parameter and Variable Expansion
Replaces a variable name prefixed with `$` with its stored value.
* `echo $USER` → `user`
* `echo ${USER}_backup` → `user_backup` (The braces `{}` protect the variable name from surrounding text).

### 4. Command Substitution
Executes a command and replaces the substitution syntax with the output of that command.
* Modern syntax: `$(command)`
* Legacy syntax: `` `command` ``
* Example: `echo "Today is $(date)"` → `Today is Mon Jan 1 12:00:00`

### 5. Arithmetic Expansion
Allows the shell to perform integer math. The syntax is `$(( expression ))`.
* `echo $(( 5 + 5 ))` → `10`
* `echo $(( 10 / 2 ))` → `5`
*(Note: Bash only supports integer math. For floating-point math, use the `bc` command).*

### 6. Pathname Expansion (Globbing)
Replaces wildcard characters with matching filenames that actually exist in the filesystem.
* `*`: Matches zero or more characters. (`ls *.jpg` matches all JPEG files).
* `?`: Matches exactly one character. (`ls file?.txt` matches `file1.txt` but not `file12.txt`).
* `[abc]`: Matches any one of the enclosed characters.
* `[0-9]`: Matches any character in the range.
* *Note: If a glob pattern matches no files, Bash will leave the pattern unexpanded (e.g., `ls *.zxc` will literally pass `*.zxc` to `ls`).*

---

## Workflow Example

Imagine typing: `mkdir backup_$(date +%F)_{1..3}`

1. **Brace Expansion**: `mkdir backup_$(date +%F)_1 backup_$(date +%F)_2 backup_$(date +%F)_3`
2. **Command Substitution**: The shell runs `date +%F` (which outputs e.g. `2024-01-01`).
3. **Resulting Command**: `mkdir backup_2024-01-01_1 backup_2024-01-01_2 backup_2024-01-01_3`
4. The shell executes `mkdir` passing those three arguments, creating three directories.

---

## Controlling Expansion

Sometimes you do **not** want the shell to expand a character (e.g., if you want to print a literal `$`). This is managed via **Quoting and Escaping**, which is covered in the next chapter.

---

## Key Takeaways

* Expansion happens completely independently of the command being run. The command (`echo`, `cp`, `ls`) only sees the *result* of the expansion.
* Brace expansion `{a,b}` generates strings whether files exist or not.
* Pathname expansion `*.txt` only generates strings if matching files actually exist.
* Command substitution `$(...)` is the preferred way to capture a command's output as an argument.
