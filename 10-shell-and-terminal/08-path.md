# The PATH Variable

## Overview

The `$PATH` variable is one of the most important environment variables in Linux. It defines a colon-separated list of directories where the shell looks to find executable programs when you type a command without specifying its absolute path.

---

## Why This Matters

When you get a `command not found` error, it almost always means the executable is either not installed, or the directory containing it is not listed in your `$PATH`. Understanding `$PATH` is essential for installing new software manually, setting up development environments, and troubleshooting execution errors.

---

## How It Works

When you type a command like `ls` into the terminal:
1. The shell checks if `ls` is an alias or a built-in command.
2. If it is neither, the shell reads the `$PATH` variable.
3. The shell searches through the directories listed in `$PATH`, **from left to right**.
4. It executes the first file named `ls` that it finds with execute permissions.
5. If it reaches the end of the `$PATH` without finding `ls`, it returns `bash: ls: command not found`.

---

## Default PATH Structure

A typical user `$PATH` looks like this:
```bash
/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games
```

* **`/bin` and `/usr/bin`**: Core system utilities provided by the OS.
* **`/usr/local/bin`**: Software compiled and installed manually by the administrator (takes precedence over `/usr/bin` because it comes first).
* **`~/.local/bin`** (often added on modern distributions): User-specific executables installed via tools like Python's `pip`.

---

## Modifying the PATH

To add a new directory to your path, you append or prepend it to the existing variable.

**Prepending (Higher Priority):**
```bash
export PATH="/opt/my-app/bin:$PATH"
```
*If a command exists in `/opt/my-app/bin` and `/usr/bin`, the one in `/opt/my-app/bin` will run.*

**Appending (Lower Priority):**
```bash
export PATH="$PATH:/opt/my-app/bin"
```

### Making PATH Changes Permanent
Running `export PATH=...` in the terminal only affects the current session. To make it permanent, add the export command to your shell's configuration file (e.g., `~/.bashrc` or `~/.zshrc`).

---

## Important Commands / Tools

* **`echo $PATH`**: Displays your current PATH variable.
* **`which [command]`**: Shows the absolute path of the executable the shell will run (searches the PATH).
* **`whereis [command]`**: Locates the binary, source, and manual page files for a command.
* **`env`**: Lists all environment variables, including PATH.

---

## Practical Examples

**Adding a custom script directory to PATH:**
1. Open your configuration file: `nano ~/.bashrc`
2. Add this line at the bottom:
   ```bash
   export PATH="$HOME/scripts:$PATH"
   ```
3. Save and reload: `source ~/.bashrc`
4. Now you can run any script inside `~/scripts/` simply by typing its name.

**Running an executable NOT in the PATH:**
If a binary is in your current directory, typing its name will fail. You must provide the relative or absolute path:
```bash
./my-script.sh
```

---

## Security Warning

> [!CAUTION]
> **Never add `.` (the current directory) to your PATH.**
> If `.` is in your PATH, and you navigate to a malicious directory containing an executable named `ls`, typing `ls` will execute the malicious script instead of `/bin/ls`.

---

## Key Takeaways

* The shell searches directories in `$PATH` from left to right.
* `which` is the best tool to figure out exactly which version of a program is executing.
* To run a program not in your `$PATH`, you must specify its location explicitly (e.g., `./program` or `/opt/program`).
