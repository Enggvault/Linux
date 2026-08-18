# Exit Codes

## Concept

An exit code (or return status) is a small integer (0 to 255) that a process returns to its parent process when it terminates. It is the fundamental mechanism by which Unix processes communicate success or failure to the system. 

## Why It Exists

Shell scripts do not have advanced exception handling (`try`/`catch` blocks) like high-level languages. Instead, error handling relies entirely on examining the exit codes of the commands that execute. Without checking exit codes, a script that fails to create a directory might happily proceed to copy files into a nonexistent path, causing cascading failures.

---

## Internals: The `wait()` System Call

When a shell executes a command (e.g., `ls`), it performs a `fork()` to create a child process, and then calls `wait()` to pause its own execution until the child finishes. 

When the child process completes its task, it executes the `exit(status)` system call. The kernel terminates the child process and passes the `status` integer back to the waiting parent shell. The shell stores this integer in the special variable `$?`.

### Universal Standard
* **`0`**: Success. The program executed flawlessly.
* **`1 - 255`**: Failure. An error occurred.

While any non-zero number means failure, some numbers have conventional meanings:
* `1`: General unknown error.
* `2`: Misuse of shell builtins (e.g., syntax errors in command arguments).
* `126`: Command invoked cannot execute (permission denied).
* `127`: "Command not found" (the binary does not exist in `$PATH`).
* `130`: Script terminated by Control-C (`SIGINT`).

---

## Evaluating Exit Codes

### The `$?` Variable
The special variable `$?` always holds the exit code of the *most recently executed* foreground pipeline.

```bash
ping -c 1 8.8.8.8 > /dev/null
STATUS=$?

if [[ "$STATUS" -eq 0 ]]; then
    echo "Internet is up."
else
    echo "Internet is down. (Exit Code: $STATUS)"
fi
```
*(Note: You must capture `$?` immediately. If you run `echo "Checking..."` right after `ping`, `$?` will be overwritten by the exit code of the `echo` command).*

### Implicit Evaluation
The `if`, `while`, and `until` statements implicitly check the exit status. You do not need to check `$?` manually.

```bash
# The 'if' statement evaluates the hidden exit code of 'grep'
if grep -q "error" /var/log/syslog; then
    echo "Errors found!"
fi
```

---

## Controlling Execution Flow

Bash provides logical operators to chain commands based on their exit codes.

### Logical AND (`&&`)
Executes the second command **only if** the first command succeeds (exit code 0).
```bash
# If compilation succeeds, then install it
make && make install
```

### Logical OR (`||`)
Executes the second command **only if** the first command fails (exit code > 0).
```bash
# If the directory doesn't exist, create it
[[ -d "/backup" ]] || mkdir "/backup"

# Fallback pattern
curl http://serverA || curl http://serverB
```

---

## Exiting Your Own Script

By default, when a script finishes, it returns the exit code of the *very last command* that ran inside it. This is often unpredictable. You should explicitly declare your script's success or failure using the `exit` command.

```bash
#!/bin/bash

FILE="/etc/nginx/nginx.conf"

if [[ ! -f "$FILE" ]]; then
    echo "CRITICAL: Config missing." >&2
    exit 1   # Inform the caller that this script FAILED
fi

echo "Config found."
exit 0       # Inform the caller that this script SUCCEEDED
```

---

## Key Takeaways

* `0` means True/Success. Anything else means False/Failure.
* `$?` is ephemeral. It changes after every single command.
* Use `&&` to chain dependent commands safely.
* Use `||` to provide fallbacks or quick error handling.
* Always explicitly end scripts with `exit 0` or `exit 1` to be good citizens in the Unix ecosystem.
