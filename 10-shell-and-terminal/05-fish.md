# Fish (Friendly Interactive Shell)

## Overview

Fish (friendly interactive shell) is a smart and user-friendly command-line shell for macOS, Linux, and the rest of the family. Unlike Bash or Zsh, Fish aims to provide a rich, interactive experience out of the box with zero configuration required.

---

## Why This Matters

Fish challenges the status quo of POSIX compliance in favor of user experience. While it is excellent for daily terminal driving, understanding its deviations from standard Bash syntax is crucial because shell scripts written for Bash will generally not run in Fish.

---

## Core Concepts

### Zero Configuration
Fish provides syntax highlighting, intelligent autosuggestion (based on your history and current directory context), and beautiful colors by default. You do not need to install plugins or frameworks (like Oh My Zsh) to get a modern terminal experience.

### Autosuggestions
As you type, Fish suggests commands in a muted gray color based on your history and valid file paths. 
* Press the **Right Arrow** to accept the entire suggestion.
* Press **Alt + Right Arrow** (or Option + Right Arrow) to accept the suggestion word-by-word.

### Non-POSIX Compliance
This is the most critical aspect of Fish. It intentionally breaks POSIX compliance to provide a cleaner, more logical scripting language.
* **Variables**: Instead of `export VAR=value`, Fish uses `set -x VAR value`.
* **Conditionals**: Fish does not use `fi` to close `if` blocks. It uses a clean `if... end` structure.
* **Command Substitution**: Instead of `$(cmd)` or `` `cmd` ``, Fish uses plain parentheses: `(cmd)`.

---

## Configuration

* **Config file location**: `~/.config/fish/config.fish` (Fish follows the XDG Base Directory specification).
* **Web-based config**: Fish includes a built-in web server for configuration. Running `fish_config` opens a browser window where you can select themes, edit the prompt, and view variables.

---

## Important Commands / Tools

* **`fish_config`**: Launches the web-based graphical configuration tool.
* **`set`**: The primary command for defining variables.
* **`funced`**: Interactively edits a function.
* **`funcsave`**: Saves a function permanently.

---

## Practical Examples

**Setting an Environment Variable:**
*Bash:* `export PATH="/opt/bin:$PATH"`
*Fish:* `set -x PATH /opt/bin $PATH` (or better, use the built-in `fish_add_path /opt/bin`)

**Creating a function alias:**
```fish
function update
    sudo apt update && sudo apt upgrade -y
end
funcsave update
```

---

## Key Takeaways

* Fish is designed for out-of-the-box usability, focusing on syntax highlighting and autosuggestions.
* It is intentionally **not** POSIX compliant. You cannot copy/paste standard Bash scripts into Fish and expect them to work.
* Fish configurations are stored in `~/.config/fish/config.fish` rather than a dotfile in the home directory.
