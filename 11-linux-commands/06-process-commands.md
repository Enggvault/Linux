# Process Commands

## Overview

Process commands allow you to view, monitor, manage, and terminate the programs running on your Linux system. Understanding these tools is essential for troubleshooting high CPU usage, managing memory, and stopping unresponsive applications.

---

## Why This Matters

A Linux server might be running hundreds of background processes simultaneously. When the system slows down or an application hangs, you must be able to identify the offending process (via its PID) and send the appropriate signal to terminate or restart it.

---

## `ps` (Process Status)

Displays a snapshot of currently running processes. Unlike `top`, which updates continuously, `ps` shows the state of the system at the exact moment the command was executed.

### Syntax
```bash
ps [options]
```

### Common Options (BSD Syntax)
* `a`: Show processes for all users.
* `u`: Display the user/owner of the process and memory/CPU stats.
* `x`: Show processes not attached to a terminal (e.g., background daemons).

### Examples
```bash
# Show your current terminal's processes
ps

# The standard command to see absolutely everything running on the system
ps aux

# Find a specific process (e.g., nginx)
ps aux | grep nginx
```

---

## `top`

Provides a dynamic, real-time view of running processes, ordered by default by CPU usage. It also provides a system summary at the top (uptime, load average, total CPU/RAM usage).

### Usage
```bash
top
```

### Interactive Commands within `top`
* `P`: Sort by CPU usage (default).
* `M`: Sort by Memory usage.
* `k`: Kill a process (prompts for the PID).
* `q`: Quit.

---

## `htop`

An enhanced, interactive, and colorful alternative to `top`. It allows vertical and horizontal scrolling and provides visual meters for CPU and RAM. *(Usually needs to be installed via the package manager).*

### Usage
```bash
htop
```
* **F3**: Search.
* **F5**: Tree view (shows parent/child relationships).
* **F9**: Kill process.

---

## `kill`

Sends a signal to a process. Despite its name, it can send many different signals, though its default behavior is to send the `SIGTERM` (terminate) signal to gracefully stop a program.

### Syntax
```bash
kill [signal] PID
```

### Important Signals
* `-15` (`SIGTERM`): Graceful termination. The program is asked to clean up and exit. (Default).
* `-9` (`SIGKILL`): Force kill. The kernel destroys the process immediately. Use only as a last resort because the program cannot save data or close files.
* `-1` (`SIGHUP`): Hang up. Often used to tell a daemon to reload its configuration files.

### Examples
```bash
# Gracefully ask process 1234 to stop
kill 1234

# Force kill process 1234
kill -9 1234
```

---

## `killall` and `pkill`

These commands allow you to kill processes by their name rather than having to find their specific PID first.

### `killall`
Kills all processes matching the exact name.
```bash
# Kill all instances of the apache2 process
killall apache2
```

### `pkill`
Sends a signal to processes based on a pattern match (regular expression).
```bash
# Kill any process containing 'nginx' in its name
pkill nginx
```

---

## `pgrep`

Searches for processes by name and outputs their PIDs. It is the companion command to `pkill`.

### Examples
```bash
# Find the PID(s) of sshd
$ pgrep sshd
845
1022
```

---

## `bg`, `fg`, and `jobs`

These commands manage "job control" within your current shell session.

* **`Ctrl + Z`**: Suspends (pauses) the program currently running in your foreground.
* **`jobs`**: Lists all jobs currently suspended or running in the background of your shell.
* **`bg [job_number]`**: Resumes a suspended job in the background.
* **`fg [job_number]`**: Brings a background or suspended job to the foreground.

### Example Workflow
```bash
$ tar -czvf backup.tar.gz /large_folder
# (Takes too long, you want your terminal back)
[Press Ctrl+Z]
[1]+  Stopped                 tar -czvf backup.tar.gz /large_folder

$ bg 1
[1]+ tar -czvf backup.tar.gz /large_folder &
# (It is now running in the background)
```

---

## Key Takeaways

* Use `ps aux` to get a complete snapshot of the system.
* Use `top` or `htop` to actively monitor CPU and RAM usage.
* Always try `kill -15` (the default) before resorting to the destructive `kill -9`.
* Shell job control (`Ctrl+Z`, `bg`, `fg`) is invaluable when you accidentally start a long-running process without adding `&` to run it in the background.
