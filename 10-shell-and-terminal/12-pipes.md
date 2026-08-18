# Pipes

## Overview

A pipe (represented by the `|` character) is a powerful Unix concept that allows the output of one command to be directly fed as the input to another command. It connects the Standard Output (STDOUT) of the left-hand command to the Standard Input (STDIN) of the right-hand command.

---

## Why This Matters

Pipes embody the core Unix philosophy: "Write programs that do one thing and do it well. Write programs to work together." Instead of creating complex, monolithic programs, Linux provides hundreds of small utilities (like `grep`, `sort`, `awk`, `uniq`) that you can chain together using pipes to solve complex data processing tasks.

---

## Core Concepts

### Standard Streams
To understand pipes, you must understand streams:
* **STDIN (Standard Input)**: Channel 0. How a program receives data.
* **STDOUT (Standard Output)**: Channel 1. How a program outputs normal data.
* **STDERR (Standard Error)**: Channel 2. How a program outputs error messages.

A pipe `|` **only connects STDOUT to STDIN**. It does not pass STDERR by default.

### The Pipeline
When you construct a pipeline, the shell runs all the commands simultaneously (in parallel), creating a data buffer in memory between them.
```bash
command1 | command2 | command3
```
As `command1` produces lines of output, `command2` immediately receives those lines, processes them, and passes them to `command3`.

---

## How It Works

Imagine looking for a specific process:
```bash
ps aux | grep "nginx"
```
1. The shell creates the pipe in memory.
2. The shell starts `ps aux` and `grep "nginx"` simultaneously.
3. The STDOUT of `ps` is attached to the "write" end of the pipe.
4. The STDIN of `grep` is attached to the "read" end of the pipe.
5. As `ps` generates the process list, it flows through memory into `grep`.
6. `grep` filters the lines and prints the matching ones to its STDOUT (your terminal screen).

---

## Handling Errors (STDERR) in Pipes

By default, if `command1` produces an error (STDERR), that error prints to your screen, it does **not** go through the pipe to `command2`.

If you want to pipe both STDOUT and STDERR to the next command, you use the `|&` operator (in Bash 4+), or redirect STDERR to STDOUT first:
```bash
# Modern Bash
command1 |& command2

# Traditional / Portable
command1 2>&1 | command2
```

---

## Important Commands / Tools (Pipe Filters)

Commands that read from STDIN and write to STDOUT are called **filters**. Common filters include:
* **`grep`**: Filters lines matching a pattern.
* **`sort`**: Sorts lines of text.
* **`uniq`**: Removes consecutive duplicate lines.
* **`wc`**: Counts words, lines, or characters.
* **`head` / `tail`**: Shows the beginning or end of the data.
* **`less`**: Allows you to paginate and scroll through long output.

---

## Practical Examples

**Finding the top 5 largest files in a directory:**
```bash
ls -lS | head -n 6
```
*(Lists files sorted by size, pipes the output to head to show only the top 6 lines).*

**Counting the number of running processes:**
```bash
ps aux | wc -l
```

**Viewing a dense configuration file without comments or blank lines:**
```bash
cat /etc/ssh/sshd_config | grep -v "^#" | grep -v "^$"
```

---

## Key Takeaways

* The pipe `|` sends the STDOUT of the left command to the STDIN of the right command.
* Commands in a pipeline run simultaneously, streaming data through memory buffers.
* Pipes are the foundation of the Unix command-line philosophy, allowing infinite combinations of simple tools.
* STDERR does not go through the pipe unless explicitly redirected using `|&` or `2>&1`.
