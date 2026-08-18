# Searching Commands

## Overview

Linux provides powerful tools for locating files within the filesystem hierarchy and searching for specific text patterns within those files.

---

## Why This Matters

In an OS where "everything is a file" and configurations are spread across `/etc`, logs across `/var`, and binaries across `/usr/bin`, the ability to quickly find a specific file or a configuration parameter is essential for administration and troubleshooting.

---

## `find`

The `find` command searches for files in a directory hierarchy based on criteria like name, size, type, or modification time. It is incredibly powerful and evaluates conditions recursively.

### Syntax
```bash
find [starting_path] [expression]
```

### Common Options
* `-name`: Search by file name (supports wildcards, but they must be quoted).
* `-iname`: Case-insensitive name search.
* `-type`: Search by file type (`f` for regular files, `d` for directories, `l` for symlinks).
* `-size`: Search by file size (`+50M` for greater than 50MB, `-10k` for less than 10KB).
* `-mtime`: Search by modification time (in days).
* `-exec`: Execute a command on each file found.

### Examples
```bash
# Find a file named 'config.txt' starting from the root directory
find / -name "config.txt" 2> /dev/null

# Find all directories named 'logs' inside /var
find /var -type d -name "logs"

# Find files larger than 100MB in the home directory
find ~ -type f -size +100M

# Find files modified in the last 7 days
find /var/log -type f -mtime -7

# Find all .tmp files and delete them
find /tmp -type f -name "*.tmp" -exec rm {} \;
```
*(Explanation of `-exec rm {} \;` : `{}` is replaced by the current file name found, and `\;` signifies the end of the exec command).*

---

## `locate`

Finds files by name quickly using a pre-built database. It is much faster than `find` but does not search in real-time. If a file was created recently, `locate` will not find it until its database is updated.

### Syntax
```bash
locate [filename]
```

### Examples
```bash
# Find any path containing 'nginx.conf'
locate nginx.conf

# Manually update the locate database (requires root)
sudo updatedb
```

---

## `grep` (Global Regular Expression Print)

Searches for text patterns within files (or standard input) and outputs the matching lines.

### Syntax
```bash
grep [options] "pattern" [file...]
```

### Common Options
* `-i`: Ignore case distinctions.
* `-r` or `-R`: Search recursively through directories.
* `-v`: Invert match (show lines that do NOT match the pattern).
* `-n`: Show the line number for matches.
* `-E`: Use Extended Regular Expressions (same as the `egrep` command).

### Examples
```bash
# Find the word 'error' in a log file
grep "error" /var/log/syslog

# Case-insensitive search
grep -i "failed" /var/log/auth.log

# Search recursively through a directory
grep -r "ServerName" /etc/nginx/

# Show lines that do NOT contain the word 'debug'
tail -n 100 app.log | grep -v "debug"

# Search for either 'warn' or 'error' using Extended Regex
grep -E "warn|error" app.log
```

---

## `whereis` and `which`

These tools are specifically used to find executable binaries and system commands.

### `which`
Locates the executable file associated with a given command by searching the directories listed in your `$PATH` variable.
```bash
$ which python3
/usr/bin/python3
```

### `whereis`
Locates the binary, source code, and manual page files for a command. It searches standard system paths, regardless of your personal `$PATH` variable.
```bash
$ whereis nginx
nginx: /usr/sbin/nginx /etc/nginx /usr/share/nginx /usr/share/man/man8/nginx.8.gz
```

---

## Key Takeaways

* **`find`** is best for locating files based on metadata (size, date, type) or searching the actual live filesystem.
* **`locate`** is best for instantly finding files by name, but relies on a periodic database update (`updatedb`).
* **`grep`** is the ultimate tool for searching *inside* files for text patterns.
* **`which`** is used to determine exactly which executable file runs when you type a command.
