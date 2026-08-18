# File Content Commands

## Overview

Once you have located a file, you often need to view its contents. Linux provides several commands to read files, depending on the file's size and what part of the file you want to see.

---

## Why This Matters

Reading logs, reviewing configuration files, and extracting specific text from data dumps are daily tasks for system administrators and developers. Choosing the right tool (e.g., using `tail` for a live log instead of opening it in a text editor) makes these tasks efficient.

---

## `cat` (Concatenate)

Reads a file sequentially and prints its entire content to standard output. It is called "concatenate" because it can combine multiple files.

### Syntax
```bash
cat [options] [file...]
```

### Common Options
* `-n`: Number all output lines.

### Examples
```bash
# View the contents of a small file
cat /etc/hostname

# Combine two files into a third file
cat part1.txt part2.txt > full.txt
```

> [!TIP]
> **Useless Use of Cat (UUOC)**
> Avoid using `cat` just to pipe a single file into another command.
> *Bad*: `cat file.txt | grep "error"`
> *Good*: `grep "error" file.txt`

---

## `less`

A pager that allows you to view large files one screenful at a time. It is highly memory efficient because it doesn't read the entire file before starting.

### Syntax
```bash
less [options] filename
```

### Keyboard Shortcuts in `less`
* `Space` or `Page Down`: Scroll down one screen.
* `b` or `Page Up`: Scroll up one screen.
* `Up/Down Arrows`: Scroll line by line.
* `/pattern`: Search forward for a pattern.
* `n`: Go to the next search match.
* `N`: Go to the previous search match.
* `q`: Quit.

### Examples
```bash
# View a large log file
less /var/log/syslog
```

---

## `head`

Outputs the first part of files. By default, it prints the first 10 lines.

### Syntax
```bash
head [options] filename
```

### Common Options
* `-n [number]`: Print the first `N` lines.

### Examples
```bash
# Print the first 10 lines
head /var/log/auth.log

# Print the first 20 lines
head -n 20 /var/log/auth.log
```

---

## `tail`

Outputs the last part of files. By default, it prints the last 10 lines. It is heavily used for log monitoring.

### Syntax
```bash
tail [options] filename
```

### Common Options
* `-n [number]`: Print the last `N` lines.
* `-f`: "Follow" mode. Output appended data as the file grows (crucial for watching live logs).

### Examples
```bash
# Print the last 10 lines
tail /var/log/dmesg

# Print the last 50 lines
tail -n 50 /var/log/dmesg

# Follow a live log file
tail -f /var/log/nginx/access.log
```

---

## `wc` (Word Count)

Prints newline, word, and byte counts for each file.

### Syntax
```bash
wc [options] filename
```

### Common Options
* `-l`: Print only the newline (line) count.
* `-w`: Print only the word count.
* `-c`: Print only the byte count.

### Examples
```bash
# Get the number of lines in a file
wc -l users.csv

# Count the number of files in a directory (via piping)
ls | wc -l
```

---

## Key Takeaways

* Use `cat` for small files or combining files.
* Use `less` to scroll and search through large files without loading them fully into memory.
* Use `tail -f` to monitor log files in real time.
* Use `wc -l` to quickly count lines in a file or items piped from another command.
