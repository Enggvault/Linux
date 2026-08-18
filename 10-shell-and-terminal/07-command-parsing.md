# Command Parsing

## Overview

Command parsing is the sequence of steps the shell takes from the moment you hit the `Enter` key to the moment it instructs the kernel to execute a program. The shell does not simply pass your raw text to the system; it actively interprets, expands, and restructures the input.

---

## Why This Matters

Understanding how the shell parses commands is critical for troubleshooting "command not found" errors, resolving quoting issues, and understanding why variables or wildcards don't behave as expected in complex commands. It explains the "magic" behind the command line.

---

## The Parsing Workflow

When you type a command and hit Enter, the shell performs the following steps in strict order:

### 1. Tokenization (Lexical Analysis)
The shell reads the raw text and splits it into "tokens" (words) using whitespace (spaces and tabs) as delimiters. It also identifies metacharacters like `|`, `<`, `>`, and `&`.

### 2. Alias Expansion
If the very first token is an alias, the shell replaces it with its defined value. 
*(e.g., `ll` is replaced by `ls -alF`).*
The shell then restarts the parsing process on the new expanded string.

### 3. Brace Expansion
The shell expands comma-separated lists inside curly braces.
*(e.g., `file_{a,b}.txt` becomes `file_a.txt file_b.txt`).*

### 4. Tilde Expansion
The shell replaces the tilde `~` with the path to the user's home directory.
*(e.g., `~/Documents` becomes `/home/user/Documents`).*

### 5. Parameter and Variable Expansion
The shell replaces variables starting with `$` with their actual values.
*(e.g., `echo $USER` becomes `echo user`).*

### 6. Command Substitution
The shell looks for text inside backticks `` `...` `` or `$(...)`. It executes the command inside, captures its output, and replaces the substitution syntax with that output.
*(e.g., `echo $(date)` becomes `echo Mon Jan 1 12:00:00`).*

### 7. Word Splitting
The shell takes the results of the parameter, variable, and command expansions and splits them into separate words based on the `$IFS` (Internal Field Separator) variable, which defaults to space, tab, and newline. **This is a frequent source of bugs if variables contain spaces and are not quoted.**

### 8. Pathname Expansion (Globbing)
The shell looks for wildcard characters (`*`, `?`, `[]`) and replaces them with a list of matching filenames in the filesystem.
*(e.g., `*.txt` becomes `file1.txt file2.txt`).*

### 9. Execution Preparation
The shell removes any quote marks (`'` or `"`) that were used to protect text during the parsing steps. It then sets up any necessary I/O redirection (`>`, `<`).

### 10. Command Execution
Finally, the shell determines what the command is (built-in, function, or external executable), sets up the environment, and executes it, passing the resulting tokens as arguments.

---

## Workflow Example

Let's trace: `ls -l ~/dir/*.txt > out.log`

1. **Tokens**: `ls`, `-l`, `~/dir/*.txt`, `>`, `out.log`
2. **Alias**: `ls` might expand to `ls --color=auto`
3. **Tilde**: `~/dir/*.txt` becomes `/home/user/dir/*.txt`
4. **Globbing**: `/home/user/dir/*.txt` becomes `/home/user/dir/a.txt /home/user/dir/b.txt`
5. **Redirection**: The shell removes `> out.log` and opens `out.log` for writing on File Descriptor 1 (STDOUT).
6. **Execution**: The shell executes the binary `/bin/ls` and passes arguments: `--color=auto`, `-l`, `/home/user/dir/a.txt`, `/home/user/dir/b.txt`.

---

## Common Mistakes

**Unquoted Variables:**
```bash
FILE="my file.txt"
rm $FILE
```
*Parsing error:* The shell expands `$FILE` to `my file.txt`. During Word Splitting (Step 7), it breaks this into two arguments: `my` and `file.txt`. The `rm` command attempts to delete two non-existent files.
*Fix:* Always quote variables: `rm "$FILE"`.

---

## Key Takeaways

* The shell completely processes and alters your command text *before* the target program ever sees it.
* Programs like `ls` or `rm` do not know what `*` or `~` means. The shell expands them into raw paths before executing the program.
* Order matters: Variable expansion happens *before* word splitting, which is why unquoted variables containing spaces break scripts.
