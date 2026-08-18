# Environment Variables

## Overview

Environment variables are dynamic values that affect the behavior of processes running on an operating system. They act as a global communication mechanism, allowing the shell to pass configuration settings (like language preferences, editor choices, or authentication tokens) to the applications it launches.

---

## Why This Matters

Almost all server-side applications (like Node.js, Python, or Docker containers) rely heavily on environment variables for configuration. Instead of hard-coding a database password into a script, you pass it via an environment variable. Understanding how to set, export, and read these variables is fundamental to Linux system administration and software development.

---

## Core Concepts

### Shell Variables vs. Environment Variables

* **Shell Variables**: Variables created within a shell session that are **local** to that specific shell. Child processes (programs started by the shell) do NOT inherit them.
* **Environment Variables**: Variables that have been "exported." They become part of the shell's environment and are **inherited** by all child processes launched from that shell.

### Common Environment Variables
* **`$USER`**: The username of the current user.
* **`$HOME`**: The path to the current user's home directory.
* **`$PATH`**: The list of directories searched for executables.
* **`$PWD`**: The present working directory.
* **`$EDITOR`**: The default text editor (e.g., `nano` or `vim`).
* **`$LANG`**: The system locale (language and character encoding).

---

## Setting Variables

**1. Setting a Shell Variable (Local):**
```bash
MY_VAR="hello"
```
*(No spaces are allowed around the `=` sign).*

**2. Converting to an Environment Variable (Export):**
```bash
export MY_VAR
```

**3. Setting and Exporting in One Line:**
```bash
export MY_VAR="hello"
```

**4. Passing a Variable to a Single Command:**
You can set an environment variable temporarily for just one command execution without affecting the shell:
```bash
DB_PASS="secret123" node server.js
```

---

## Reading Variables

Variables are read using the `$` prefix in the shell.

```bash
echo "My editor is $EDITOR"
```

In programming languages, they are read via standard libraries:
* **Python**: `os.getenv('MY_VAR')`
* **Node.js**: `process.env.MY_VAR`
* **C**: `getenv("MY_VAR")`

---

## Persistent Variables

Variables set in the terminal disappear when you close the window. To make them permanent:

1. **User-level**: Add `export MY_VAR="value"` to `~/.bashrc` or `~/.profile`.
2. **System-wide**: Add files to `/etc/profile.d/` or edit `/etc/environment` (note: `/etc/environment` does not support `export` syntax or variable expansion; it is strictly `KEY="VALUE"`).

---

## Important Commands / Tools

* **`env`**: Prints a list of all currently exported environment variables.
* **`printenv [VAR]`**: Prints the value of a specific environment variable without needing the `$` prefix.
* **`set`**: Prints a list of ALL variables (both shell variables and environment variables) and functions.
* **`unset [VAR]`**: Deletes a variable.

---

## Practical Examples

**Viewing your environment:**
```bash
env | less
```

**Changing the default editor to Vim for all commands in this session:**
```bash
export EDITOR="vim"
```

**Unsetting a variable:**
```bash
unset MY_VAR
```

---

## Key Takeaways

* Variables define the context in which a program runs.
* Use `export` to ensure a variable is passed to child processes.
* The `=` sign cannot have spaces around it when defining variables in Bash.
* For security, sensitive data like API keys are almost always passed to applications via environment variables.
