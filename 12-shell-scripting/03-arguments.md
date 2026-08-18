# Command Line Arguments

## Concept

Command line arguments (also known as positional parameters) are the data strings passed to a script at the exact moment of invocation. They allow a single, static script to perform dynamic actions based on user input.

## Why It Exists

A script that hardcodes a specific file path is brittle and has limited reusability. By designing scripts to accept file paths, IP addresses, or flags as arguments, they behave like native Unix utilities (e.g., `ls /etc` vs `ls /var`). This modularity is a core Unix philosophy.

---

## Internals: How Arguments Reach the Script

When you type `./deploy.sh staging --force`, the arguments must traverse from your terminal to the script's internal memory.

1. **The Parent Shell**: Your interactive shell parses the input and uses the `execve()` system call to ask the kernel to execute `./deploy.sh`. It passes an array of strings (`argv[]`) to the kernel containing `["./deploy.sh", "staging", "--force"]`.
2. **The Kernel**: Detects the shebang, loads `/bin/bash`, and passes the `argv[]` array to the Bash interpreter process.
3. **The Interpreter**: Bash maps this `argv[]` array to special internal variables known as positional parameters.

---

## Positional Parameters Syntax

Bash assigns incoming arguments to numbered variables based on their position.

* **`$0`**: The name/path of the script being executed (e.g., `./deploy.sh`).
* **`$1`, `$2`, `$3`, ... `$N`**: The 1st, 2nd, 3rd arguments passed to the script. *(Note: Arguments greater than 9 must be enclosed in braces: `${10}`)*.
* **`$#`**: The total **number** of arguments passed (excluding `$0`).
* **`$@`**: An array representing **all** arguments passed (`"$1" "$2" "$3"`). Always use it double-quoted as `"$@"` to preserve spaces within individual arguments.
* **`$?`**: The exit status of the last executed command (Not strictly an argument, but closely related to execution flow).

---

## Workflow: Processing Arguments

```text
Execution: ./user_add.sh jdoe "John Doe"
      │
      ▼
Kernel passes argv to Bash
      │
      ▼
Bash initializes internal state:
  $0 = "./user_add.sh"
  $1 = "jdoe"
  $2 = "John Doe"
  $# = 2
      │
      ▼
Script references $1 and $2
      │
      ▼
Variables expand in memory
      │
      ▼
Commands execute (e.g., useradd -c "John Doe" jdoe)
```

---

## Real-World Example

A script that creates a new directory and navigates into it. This demonstrates argument validation.

```bash
#!/bin/bash
set -euo pipefail

# 1. Validation: Ensure exactly 1 argument is provided
if [ "$#" -ne 1 ]; then
    echo "Usage: $0 <directory_name>" >&2
    exit 1
fi

# 2. Assignment for clarity
DIR_NAME="$1"

# 3. Execution
echo "Creating and navigating to ${DIR_NAME}..."
mkdir -p "${DIR_NAME}"
cd "${DIR_NAME}" || exit 1
```

---

## Advanced Argument Handling: `shift`

When processing a long list of arguments (or parsing flags like `--verbose`), scripts use the `shift` command. 

`shift` destroys `$1`, moves `$2` into the `$1` position, `$3` into `$2`, and decrements `$#` by 1. This allows a `while` loop to continuously examine `$1` until no arguments are left.

### Example: Parsing Flags
```bash
#!/bin/bash

VERBOSE=0
FILE=""

while [ "$#" -gt 0 ]; do
    case "$1" in
        --verbose|-v)
            VERBOSE=1
            shift # Move past the flag
            ;;
        --file|-f)
            FILE="$2"
            shift 2 # Move past the flag AND its value
            ;;
        *)
            echo "Unknown argument: $1" >&2
            exit 1
            ;;
    esac
done

echo "Verbose: $VERBOSE"
echo "File: $FILE"
```

---

## Troubleshooting

### Missing Arguments
If a script expects `$1` but the user doesn't provide it, an unquoted `$1` evaluates to an empty string. If used in a command like `rm -r /var/log/$1`, it resolves to `rm -r /var/log/`, which is catastrophic.
* **Fix**: Always validate `$#` at the top of your script.
* **Fix**: Use default variable expansion: `TARGET="${1:-default_target}"`.

### Quoting during Invocation
If a user passes an argument with spaces (e.g., `./script.sh hello world`), the shell passes *two* arguments (`$1="hello"`, `$2="world"`).
* **Fix**: The user must quote the argument during invocation: `./script.sh "hello world"`.

---
*See also: [Shell Workflow](../10-shell-and-terminal/14-shell-workflow.md), [Conditionals](04-conditionals.md)*
