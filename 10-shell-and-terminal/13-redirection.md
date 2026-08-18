# Redirection

## Overview

Redirection is the process of changing the standard input/output streams of a command. Instead of reading from the keyboard or writing to the terminal screen, redirection allows a command to read from a file or write its output to a file or device.

---

## Why This Matters

Redirection is essential for saving the results of a command to a log file, hiding unwanted error messages, or passing a file's contents into a command that expects standard input. It is heavily used in shell scripts to control output verbosity.

---

## Core Concepts: File Descriptors

In Linux, everything is a file. When a process starts, the kernel automatically opens three "files" for it, known as Standard Streams, identified by their File Descriptor (FD) numbers:

* **0 (STDIN)**: Standard Input (default: Keyboard)
* **1 (STDOUT)**: Standard Output (default: Terminal Screen)
* **2 (STDERR)**: Standard Error (default: Terminal Screen)

Redirection works by instructing the shell to point these file descriptors somewhere else before starting the command.

---

## Output Redirection (STDOUT)

### Overwrite Output (`>`)
The `>` operator redirects STDOUT to a file. If the file exists, it is **overwritten**. If it doesn't exist, it is created.
```bash
echo "Hello World" > output.txt
```

### Append Output (`>>`)
The `>>` operator redirects STDOUT to a file, but **appends** the data to the end of the file instead of overwriting it.
```bash
echo "Line 2" >> output.txt
```

---

## Input Redirection (STDIN)

The `<` operator redirects STDIN, causing a command to read from a file instead of waiting for keyboard input.
```bash
sort < unsorted_list.txt
```
*(Note: Many commands, like `sort unsorted_list.txt`, accept a filename as an argument directly, but `<` forces the shell to stream the file via STDIN, which is required for tools that don't accept filenames).*

---

## Error Redirection (STDERR)

By default, `>` only redirects STDOUT (FD 1). Errors (FD 2) still print to the screen.

### Redirecting STDERR explicitly
To redirect only errors, specify the file descriptor `2` before the operator:
```bash
find / -name "test" 2> errors.log
```

### Redirecting STDOUT and STDERR to the same file
To combine both streams into a single file, you redirect STDOUT to the file, and then redirect STDERR to point to STDOUT.
```bash
# Traditional / Portable syntax:
command > output.log 2>&1

# Modern Bash (shorthand):
command &> output.log
```

### Discarding Output (`/dev/null`)
`/dev/null` is a special device file known as the "bit bucket" or "black hole." Anything written to it disappears forever.
If you want to run a command and hide all its error messages:
```bash
find / -name "test" 2> /dev/null
```

---

## Here Documents and Here Strings

### Here Document (`<<`)
A Here Document allows you to feed a multi-line block of text directly to a command's STDIN from within a script, up to a specified delimiter (often `EOF`).
```bash
cat << EOF > config.ini
[Settings]
enabled=true
EOF
```

### Here String (`<<<`)
A Here String allows you to pass a single string directly to STDIN without needing `echo` and a pipe.
```bash
grep "root" <<< "The root user is uid 0"
```

---

## Workflow Example

Imagine running a noisy backup script in `cron`:
```bash
backup.sh > /var/log/backup.log 2>&1
```
1. The shell creates or opens `/var/log/backup.log`.
2. It points `backup.sh`'s STDOUT (FD 1) to that file.
3. It points `backup.sh`'s STDERR (FD 2) to wherever FD 1 is pointing (the log file).
4. `backup.sh` executes, and all normal output and error messages are saved to the log file.

---

## Key Takeaways

* `>` overwrites; `>>` appends.
* `1` is STDOUT, `2` is STDERR.
* `2>&1` means "Redirect STDERR to where STDOUT is currently pointing."
* `/dev/null` is used to silently discard unwanted output or errors.
