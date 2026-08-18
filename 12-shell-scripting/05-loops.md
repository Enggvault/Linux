# Loops

## Concept

Loops are control flow structures that allow a shell script to execute a block of commands repeatedly until a specific condition is met, or for every item in a list. 

## Why It Exists

System administration frequently involves batch operations: applying permissions to a hundred directories, renaming a batch of log files, or polling an API until a server comes online. Loops automate these repetitive tasks, replacing hundreds of lines of manual commands with a few lines of logic.

---

## The Three Types of Loops

Bash provides three primary loop structures: `for`, `while`, and `until`.

### 1. `for` Loops (Iterating over lists)
A `for` loop iterates over a list of items (words, numbers, or files). For each item in the list, it assigns the item to a variable and executes the loop body.

**Workflow:**
```text
List: fileA fileB fileC
      │
      ├── Loop 1: Assign "fileA" to $FILE ──► Execute commands
      │
      ├── Loop 2: Assign "fileB" to $FILE ──► Execute commands
      │
      └── Loop 3: Assign "fileC" to $FILE ──► Execute commands ──► Exit loop
```

**Example (Iterating over files):**
```bash
# Rename all .txt files to .bak
for FILE in *.txt; do
    # Check if FILE exists (in case no .txt files were found)
    [[ -e "$FILE" ]] || continue
    
    mv "$FILE" "${FILE%.txt}.bak"
    echo "Renamed $FILE"
done
```

### 2. `while` Loops (Condition-based)
A `while` loop evaluates a command (just like an `if` statement). If the command returns a `0` (Success/True) exit status, the loop body executes. It repeats this evaluation indefinitely until the command returns a non-zero exit status (False).

**Example (Reading a file line by line):**
The most robust use case for a `while` loop in Bash is reading structured text data.
```bash
# Read a CSV file line by line
while IFS=',' read -r USERNAME UID GID; do
    echo "User $USERNAME has ID $UID"
done < users.csv
```

**Example (Polling):**
```bash
# Wait until a web server responds
while ! curl -sSf http://localhost:8080 > /dev/null; do
    echo "Waiting for web server..."
    sleep 2
done
echo "Server is up!"
```

### 3. `until` Loops (Negative Condition)
An `until` loop is the exact inverse of a `while` loop. It executes the loop body *until* a condition becomes true (i.e., it loops as long as the evaluation command returns a non-zero exit status).

```bash
# Wait for a file lock to be removed
until [ ! -f "/var/run/app.lock" ]; do
    echo "App is locked. Waiting..."
    sleep 1
done
```

---

## Loop Control Commands

Inside a loop body, you can alter the execution flow dynamically using `break` and `continue`.

* **`continue`**: Immediately stops executing the current iteration and jumps back to the top of the loop to process the next item.
* **`break`**: Immediately destroys the loop entirely and continues executing the script commands that follow the loop block.

---

## Common Mistakes and Security Risks

### Parsing `ls` Output
> [!CAUTION]
> **Never parse the output of `ls` in a `for` loop.**
> ```bash
> # BAD: Breaks completely if filenames contain spaces
> for FILE in $(ls /var/log); do ...
> 
> # GOOD: Relies on shell globbing, which handles spaces perfectly
> for FILE in /var/log/*; do ...
> ```

### The Infinite Loop
A `while` loop that lacks a mechanism to change its evaluation condition will run forever, potentially consuming 100% of a CPU core.
```bash
# An intentional infinite loop (useful for continuous monitoring daemons)
while true; do
    check_system_health
    sleep 60
done
```

---

## Key Takeaways

* Use **`for`** when you have a known, finite list of items or files to process.
* Use **`while`** when you need to poll for a condition or read input streams line-by-line.
* Never use command substitution `$(ls)` in a `for` loop; use standard shell globbing (`*`).
* Always protect shell resources by placing a `sleep` command inside infinite polling loops.
