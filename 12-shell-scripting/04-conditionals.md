# Conditionals

## Concept

Conditionals allow a shell script to make decisions. They evaluate whether a specific condition is true or false and alter the flow of execution accordingly. Without conditionals, a script would blindly execute commands from top to bottom, regardless of whether previous commands failed, files went missing, or unexpected input was provided.

## Why It Exists

In a systems administration context, environments are unpredictable. A script might need to restart a service *only if* it has crashed, or create a directory *only if* it doesn't already exist. Conditionals provide the logical branching required to build robust, fault-tolerant automation.

---

## Internals: The Exit Status (`$?`)

Understanding conditionals in Bash requires understanding how Linux processes report their success or failure. 

When any process (e.g., `grep`, `ls`, or `curl`) terminates, it sends a tiny integer back to its parent process (the shell) via the `exit()` system call. This integer is the **Exit Status**.

* **`0`**: Success (True).
* **`1 - 255`**: Failure (False). Different numbers often map to specific error types (e.g., `127` usually means "command not found").

**Bash conditionals do not evaluate boolean data types (`true` or `false`). They evaluate exit statuses.**
When you write an `if` statement, Bash executes a command and checks its exit status. If the status is `0`, the `then` block runs.

---

## Syntax and Evaluation: `test`, `[`, and `[[`

While you can evaluate the exit status of *any* command (e.g., `if grep -q "error" file.log; then...`), you often need to evaluate expressions (like "is 5 greater than 3?"). For this, Bash uses the `test` command, which is usually aliased as `[`.

### The `[` Command (POSIX Standard)
`[` is actually an executable binary (usually `/usr/bin/[`), although modern Bash has it built-in for speed. Because it is a command, it requires spaces around its arguments.
```bash
if [ "$USER" = "root" ]; then
    echo "You are root."
fi
```

### The `[[` Keyword (Bash Extension)
`[[` is a shell keyword, not an external command. It is vastly superior to `[` because it:
* Prevents word-splitting on variables (you don't strictly need to quote variables, though it's still best practice).
* Supports pattern matching and regular expressions.
* Handles logical operators (`&&`, `||`) more cleanly.

> [!TIP]
> **Always use `[[` instead of `[` in Bash scripts.** It prevents a huge class of common scripting bugs.

---

## Workflow: Conditional Execution

```text
Evaluate: if [[ -f "/etc/nginx/nginx.conf" ]]
      │
      ▼
Bash evaluates the expression internally
      │
      ▼
Check filesystem: Does this path exist as a regular file?
      │
      ├── Yes ──► Exit Status 0 (True) ──► Execute 'then' block
      │
      └── No ───► Exit Status 1 (False) ─► Execute 'else' block
```

---

## Common Operators within `[[ ]]`

### File Operators
* `-e FILE`: True if the file or directory **exists**.
* `-f FILE`: True if it exists and is a **regular file**.
* `-d DIR`: True if it exists and is a **directory**.
* `-s FILE`: True if it exists and is **not empty** (size > 0).

### String Operators
* `-z STRING`: True if the string is **empty** (zero length).
* `-n STRING`: True if the string is **not empty**.
* `STRING1 == STRING2`: True if strings are exactly equal.
* `STRING1 != STRING2`: True if strings are not equal.

### Integer Operators
* `-eq`, `-ne`: Equal, Not Equal.
* `-gt`, `-ge`: Greater Than, Greater Than or Equal.
* `-lt`, `-le`: Less Than, Less Than or Equal.

---

## Practical Examples

**Checking if a user is root:**
```bash
if [[ "$EUID" -ne 0 ]]; then
    echo "ERROR: This script must be run as root." >&2
    exit 1
fi
```

**Checking if a command succeeded:**
Instead of checking `$?` manually, you can put the command directly in the `if` statement.
```bash
if systemctl is-active --quiet nginx; then
    echo "Nginx is running."
else
    echo "Nginx is stopped or failed."
    systemctl restart nginx
fi
```

**Using logical AND (`&&`) / OR (`||`):**
```bash
if [[ -f "$CONFIG_FILE" ]] && [[ -s "$CONFIG_FILE" ]]; then
    echo "Config file exists and is not empty."
fi
```

---

## Troubleshooting

### "Too many arguments" or "Unary operator expected"
* **Cause**: You used `[` with an unquoted variable containing spaces. `[ $FILE = "test" ]` expands to `[ My Document.txt = "test" ]`. The `[` command sees 4 arguments instead of 2 and crashes.
* **Fix**: Use `[[` and quote your variables: `[[ "$FILE" == "test" ]]`.

---
*See also: [Exit Codes](08-exit-codes.md), [Process Management](../05-process-management/01-programs-vs-processes.md)*
