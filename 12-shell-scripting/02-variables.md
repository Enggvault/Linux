# Variables in Shell Scripting

## Concept

Variables in shell scripting are named memory locations used to store data strings temporarily during the execution of a script. Unlike compiled languages (like C or Java) that feature strict data typing (integers, floats, booleans), Bash variables are fundamentally treated as character strings.

## Why It Exists

Variables prevent hard-coding. They allow scripts to dynamically adapt to different environments, users, or input data. Whether storing a directory path, a counter in a loop, or the output of a system command, variables are the core building block of procedural logic in shell scripts.

---

## Internals: How Bash Handles Variables

When a shell script defines a variable, the Bash process allocates a block of memory in its own process space (the heap) to store the variable's name and its string value. 

Because shell variables live inside the process memory of the current interpreter, they follow strict scope rules:
1. **Local Scope**: Variables only exist within the current running script process.
2. **No Automatic Inheritance**: When a script launches a sub-process (like calling `grep` or another script), the sub-process does **not** receive a copy of the parent's variables unless those variables are explicitly "exported" into the *Environment*.

### Evaluation (Parameter Expansion)
When the shell parses a command line and encounters a `$` followed by a name, it performs **Parameter Expansion**. It looks up the name in its memory table, retrieves the string, and replaces the variable name with the literal string *before* executing the command.

---

## Workflow: Variable Assignment and Expansion

```text
Script Execution
      │
      ▼
Encounter: DIR="/var/log"
      │
      ▼
Bash allocates memory: Key="DIR", Value="/var/log"
      │
      ▼
Encounter: ls "$DIR"
      │
      ▼
Shell Parsing Phase (Parameter Expansion)
      │
      ▼
Command becomes literal: ls "/var/log"
      │
      ▼
Kernel executes /bin/ls with argument "/var/log"
```

---

## Syntax and Commands

### Defining Variables
The syntax is strict: **there must be no spaces around the equals sign.**
```bash
# Correct
BACKUP_PATH="/mnt/backups"
RETRY_COUNT=5

# ERROR: Command 'BACKUP_PATH' not found
BACKUP_PATH = "/mnt/backups" 
```
*(Internally, if you use spaces, Bash interprets the first word as a command to execute, rather than an assignment).*

### Referencing Variables
Use the `$` prefix to read the variable. Using curly braces `{}` is highly recommended to explicitly define the variable boundaries.
```bash
USER="admin"

# Ambiguous (looks for a variable named $USER_backup)
echo "Starting $USER_backup"

# Explicit (correctly prints "admin_backup")
echo "Starting ${USER}_backup"
```

### Command Substitution (Dynamic Variables)
You can assign the STDOUT of an executed command directly to a variable using `$()`.
```bash
CURRENT_DATE=$(date +%Y-%m-%d)
KERNEL_VERSION=$(uname -r)
```

### Readonly and Export
* **`readonly`**: Prevents the variable from being changed later in the script (creates a constant).
* **`export`**: Copies the variable into the Environment space, making it available to child processes spawned by the script.

```bash
readonly MAX_RETRIES=3
export DB_PASSWORD="secure123"
```

---

## Real-World Example

```bash
#!/bin/bash
set -e

# Configuration Variables
readonly SOURCE_DIR="/etc/nginx"
readonly DEST_DIR="/backup/nginx"
TODAY=$(date +%A) # e.g., "Monday"

echo "Backing up ${SOURCE_DIR} to ${DEST_DIR}/${TODAY}.tar.gz"

# Create destination if it doesn't exist
mkdir -p "${DEST_DIR}"

# Execute backup
tar -czf "${DEST_DIR}/${TODAY}.tar.gz" "${SOURCE_DIR}"
```

---

## Troubleshooting

### "Unbound variable" errors
If you use strict mode (`set -u`), attempting to reference a variable that hasn't been defined will crash the script.
* **Fix**: Provide a default value using shell parameter expansion syntax: `${VARIABLE:-default_value}`
```bash
# If $1 (first argument) is empty, default to "production"
ENV="${1:-production}"
```

### Word Splitting Bugs
If a variable contains spaces and is unquoted, the shell expands it and splits it into multiple arguments.
```bash
FILE="My Document.txt"

# BAD: runs `rm My` and `rm Document.txt`
rm $FILE 

# GOOD: runs `rm "My Document.txt"`
rm "$FILE"
```

---
*See also: [Quotes and Escaping](../10-shell-and-terminal/11-quotes-and-escaping.md), [Environment Variables](../10-shell-and-terminal/09-environment-variables.md)*
