# Functions

## Concept

A function is a named block of code within a script that groups several commands together. Once defined, you can invoke the function multiple times throughout the script simply by calling its name, just as you would call a built-in shell command or an external binary.

## Why It Exists

As shell scripts grow beyond simple sequential task lists, they become difficult to read, maintain, and debug. Functions provide encapsulation and reusability (the DRY principle: Don't Repeat Yourself). They allow you to modularize your script into logical components, making the main execution flow highly readable.

---

## Internals: How Functions Execute

Unlike executing an external script (which requires `fork()` to create a child process), a shell function executes entirely within the memory space of the current shell process.

This has two major implications:
1. **Performance**: Calling a function is virtually instantaneous compared to invoking an external script, because no process creation overhead occurs.
2. **Environment Access**: A function has direct access to all variables defined in the script, and any variables it modifies will remain modified after the function exits.

---

## Syntax and Structure

Bash provides two slightly different ways to declare a function. The traditional POSIX syntax is widely preferred for portability.

```bash
# POSIX Standard Syntax (Preferred)
function_name() {
    # commands go here
}

# Bash-specific Syntax (Includes the 'function' keyword)
function my_func {
    # commands go here
}
```

---

## Workflow: Passing Arguments to Functions

Functions in Bash do not define arguments in parentheses like C or Python (e.g., `def my_func(arg1, arg2):`). Instead, functions handle arguments exactly like scripts do: via positional parameters.

When you call a function and pass arguments to it, Bash temporarily overshadows the script's global `$1`, `$2`, etc., with the function's arguments. When the function returns, the original script arguments are restored.

```bash
log_message() {
    # $1 and $2 below belong to the function, not the script
    local LOG_LEVEL="$1"
    local MESSAGE="$2"
    local TIMESTAMP=$(date +'%Y-%m-%d %H:%M:%S')
    
    echo "[${TIMESTAMP}] [${LOG_LEVEL}] ${MESSAGE}"
}

# Invoking the function
log_message "INFO" "Starting database backup..."
log_message "ERROR" "Disk space is running low!"
```

---

## Variable Scope and `local`

By default, any variable created or modified inside a function becomes a **global variable** in the script. This is a massive source of bugs, as a function might accidentally overwrite a variable used elsewhere.

> [!IMPORTANT]
> **Always use the `local` keyword when defining variables inside a function.**
> The `local` keyword restricts the variable's scope to the function itself.

```bash
# BAD: Modifies the global PATH
update_path() {
    PATH="/tmp/bin:$PATH"
}

# GOOD: Safe, encapsulated execution
update_path() {
    local PATH="/tmp/bin:$PATH"
}
```

---

## Return Values

Unlike high-level languages, Bash functions cannot `return` strings or arrays. Functions can only return **Exit Statuses** (an integer between 0 and 255).

### 1. Returning Success/Failure (Exit Status)
Use `return` to indicate whether the function succeeded (0) or failed (non-zero).
```bash
check_root() {
    if [[ "$EUID" -ne 0 ]]; then
        return 1 # False/Failure
    fi
    return 0 # True/Success
}

if check_root; then
    echo "Proceeding..."
fi
```

### 2. Returning Data (Command Substitution)
To return actual data (like a string), the function must print it to STDOUT (`echo`), and the caller captures it using command substitution `$(...)`.
```bash
get_os_name() {
    local OS_NAME=$(grep "^NAME=" /etc/os-release | cut -d '"' -f 2)
    echo "$OS_NAME"
}

# Capture the STDOUT of the function
CURRENT_OS=$(get_os_name)
```

---

## Key Takeaways

* Functions must be defined *before* they are called in the script.
* They process arguments using `$1`, `$2`, just like standalone scripts.
* Always declare function variables using `local` to prevent scope pollution.
* Use `return N` for status codes, and `echo` + `$(func_name)` to pass actual string data back to the script.
