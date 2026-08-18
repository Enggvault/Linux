# Script Input and Output

## Concept

Input and Output (I/O) within a shell script dictates how the script communicates with the user and the system. A script must be able to read interactive input from users, consume data piped from other commands, output readable status messages, and route error messages appropriately so they don't corrupt data pipelines.

## Why It Exists

If a script mixes diagnostic messages ("Calculating... Please wait") with its actual data output, anyone trying to pipe that script's output into another command (e.g., `./calculate.sh | sort`) will encounter massive formatting errors. Mastering script I/O separates amateur scripts from professional, Unix-compliant utilities.

---

## Output Routing: STDOUT vs. STDERR

A well-behaved Linux script respects the separation of Standard Output (FD 1) and Standard Error (FD 2).

* **STDOUT (1)**: The actual data the script produces. This is what should be piped to other commands.
* **STDERR (2)**: Diagnostic information, warnings, progress bars, and error messages.

### Writing to STDERR
By default, the `echo` and `printf` commands write to STDOUT. To send a message to STDERR, you must redirect it inside the script using `>&2` (which means "redirect FD 1 to wherever FD 2 is pointing").

```bash
# Good: Data goes to STDOUT
echo "server1.example.com"

# Good: Log/Error messages go to STDERR
echo "ERROR: Unable to reach server2" >&2
echo "INFO: Processing complete." >&2
```

### Workflow Impact
If a user runs your script: `./script.sh > output.txt`
* The "server1.example.com" string goes into `output.txt`.
* The "ERROR" and "INFO" messages print to their screen, keeping them informed without polluting the text file.

---

## Input Collection: Interactive vs. Non-Interactive

Scripts can gather data in multiple ways.

### 1. Interactive Input (`read`)
The `read` command pauses the script and waits for the user to type something on their keyboard.

```bash
# Prompt the user (-p) and store input in the variable 'USER_INPUT'
read -p "Enter your username: " USER_INPUT
echo "Welcome, $USER_INPUT"

# Silent input (-s) for passwords
read -s -p "Enter password: " DB_PASS
echo # Print a newline since the user's Enter key was hidden
```

### 2. Piped Input (STDIN)
Unix utilities like `grep` and `awk` can read from files OR from piped STDIN. Your scripts should be able to do this too. If a user runs `cat servers.txt | ./check_servers.sh`, the script needs to consume that stream.

You consume STDIN using a `while read` loop.
```bash
#!/bin/bash

# Check if STDIN is connected to a terminal (-t 0)
# If it is NOT a terminal, we assume data is being piped in.

if [ ! -t 0 ]; then
    # Read line by line from STDIN
    while IFS= read -r LINE; do
        echo "Processing piped data: $LINE"
    done
else
    echo "No piped data detected. Please provide a file argument." >&2
    exit 1
fi
```

---

## Output Formatting: `echo` vs `printf`

While `echo` is simple, it behaves inconsistently across different Unix systems regarding escape characters (like `\n` or `\t`).

For production scripts, `printf` is vastly superior because it provides predictable formatting, padding, and alignment, functioning much like the C language `printf()`.

```bash
# Printf requires explicit newlines (\n)
printf "Starting backup...\n"

# Formatting columns: 
# %-15s means "String, left-aligned, padded to 15 characters"
# %04d means "Integer, padded with leading zeros to 4 digits"
printf "%-15s | %04d\n" "Web Server" 42
printf "%-15s | %04d\n" "DB" 9
```

**Output:**
```text
Web Server      | 0042
DB              | 0009
```

---

## Key Takeaways

* Never echo errors or progress updates to STDOUT. Always append `>&2` to send them to STDERR.
* Use `read -p` for interactive scripts.
* Use `printf` instead of `echo` when aligning text or printing complex variables.
* A professional script should operate silently on success (outputting only requested data) and loudly on STDERR upon failure.
