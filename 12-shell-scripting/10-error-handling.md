# Error Handling

## Concept

Error handling in shell scripting is the proactive anticipation and management of command failures. Because a shell script is essentially a list of standalone executable programs chained together, the failure of one program (like `wget`) does not inherently stop the next program (like `rm`) from executing, unless the script is explicitly designed to handle that failure.

## Why It Exists

If a script meant to delete old backups in `/mnt/backups` fails to mount the network drive, but proceeds to run `rm -rf *` anyway, it will wipe out the current directory. Robust error handling turns unpredictable script behavior into controlled, graceful exits.

---

## The Fail-Fast Paradigm: Strict Mode

The absolute foundation of shell script error handling is preventing the script from proceeding after an unhandled error occurs. This is achieved by enabling "Strict Mode" at the very top of every script.

```bash
#!/bin/bash
set -euo pipefail
```

### Breakdown of the Flags
* **`set -e` (Exit on error)**: Instructs Bash to immediately exit if any command returns a non-zero status. (Exceptions exist: commands within `if` statements or `&&` / `||` chains do not trigger an exit).
* **`set -u` (Unbound variables)**: Instructs Bash to exit immediately if it encounters a variable that has not been defined. This prevents catastrophic logic errors like `rm -rf /${UNSET_VAR}`.
* **`set -o pipefail`**: By default, Bash only looks at the exit code of the *last* command in a pipeline. If you run `false | true`, Bash considers the command a success because `true` succeeded. `pipefail` changes this: if *any* command in the pipeline fails, the whole pipeline fails, triggering `set -e`.

---

## Defensive Programming Workflows

Even with `set -e` enabled, you still want to handle specific errors gracefully rather than having the script abruptly crash with no explanation.

### 1. The Custom Error Function
Create a dedicated function to standardize error messages and ensure they are sent to STDERR.

```bash
#!/bin/bash
set -euo pipefail

# Error handler function
die() {
    local msg="$1"
    echo "ERROR: $msg" >&2
    exit 1
}

# Example Usage
FILE="/etc/important.conf"
[[ -f "$FILE" ]] || die "Configuration file $FILE is missing. Aborting."
```

### 2. Guard Clauses (Input Validation)
Before doing any actual work, validate the environment, the user permissions, and the required binaries.

```bash
# Verify root permissions
[[ "$EUID" -eq 0 ]] || die "This script must be run as root."

# Verify required commands exist
command -v rsync >/dev/null 2>&1 || die "rsync is required but not installed."

# Verify arguments
[[ "$#" -eq 1 ]] || die "Usage: $0 <target_directory>"
```

### 3. The `trap` Command (Cleanup on Failure)
If your script creates temporary files or holds system locks, you must ensure those are cleaned up, even if the script crashes or the user hits `Ctrl+C`. The `trap` command catches system signals (like `SIGINT` or `EXIT`) and runs a designated command before the script dies.

```text
Workflow: trap execution
      │
      ▼
Script creates /tmp/tempfile.txt
      │
      ▼
Script declares: trap 'rm -f /tmp/tempfile.txt' EXIT
      │
      ▼
...Script encounters an error and set -e triggers...
      │
      ▼
Bash prepares to exit
      │
      ▼
Bash looks for EXIT traps and executes 'rm -f /tmp/tempfile.txt'
      │
      ▼
Script terminates cleanly
```

**Implementation:**
```bash
#!/bin/bash
set -euo pipefail

TEMP_DIR=$(mktemp -d)

# Ensure the temp directory is deleted whenever the script exits
trap 'rm -rf "${TEMP_DIR}"' EXIT

echo "Working in temporary directory: $TEMP_DIR"
# If the script fails here, the trap still fires.
# If the user presses Ctrl+C, the trap still fires.
```

---

## Bypassing `set -e` Intentionally

Sometimes you *expect* a command to fail, and you want to handle it without the script crashing.

```bash
#!/bin/bash
set -euo pipefail

echo "Checking for user..."

# We append '|| true' to force the pipeline to return 0, preventing set -e from firing.
# We capture the output instead.
USER_EXISTS=$(grep -q "jdoe" /etc/passwd || true)

if [[ -z "$USER_EXISTS" ]]; then
    echo "User does not exist. Creating..."
fi
```

---

## Key Takeaways

* Never write a Bash script without `set -euo pipefail`.
* Create a `die()` function for readable, structured error messages.
* Validate all inputs (arguments, files, permissions) before executing the main logic.
* Use `trap ... EXIT` to guarantee temporary files are deleted, regardless of how the script ends.
