# Complete Scripting Workflow

## Concept

A complete scripting workflow combines all the individual concepts (variables, arguments, conditionals, loops, functions, I/O, and error handling) into a single, cohesive, production-ready script. 

## Why It Exists

To demonstrate how these isolated concepts work together to build a robust tool. This chapter provides a definitive template for creating shell scripts that behave like professional Linux utilities.

---

## The Anatomy of a Production Script

A professional script follows a strict organizational structure:
1. **Shebang**: Tells the kernel how to execute the file.
2. **Strict Mode**: `set -euo pipefail` for fail-fast error handling.
3. **Global Constants**: `readonly` variables for configuration.
4. **Utility Functions**: `log()`, `die()`, `usage()`.
5. **Business Logic Functions**: The actual work the script does.
6. **Main Execution Block**: Argument parsing and function invocation.

---

## Production Script Template: `backup_project.sh`

This script takes a source directory and a destination directory as arguments, compresses the source, and saves it. It validates all inputs, handles errors gracefully, uses arrays for command building, and logs its output cleanly.

```bash
#!/bin/bash
# ==============================================================================
# Script Name: backup_project.sh
# Description: Safely archives a project directory.
# Author:      EnggVault Administrator
# ==============================================================================

# ------------------------------------------------------------------------------
# 1. Strict Mode & Setup
# ------------------------------------------------------------------------------
set -euo pipefail

# Global Constants
readonly SCRIPT_NAME=$(basename "$0")
readonly TIMESTAMP=$(date +%Y%m%d_%H%M%S)

# ------------------------------------------------------------------------------
# 2. Utility Functions
# ------------------------------------------------------------------------------
log_info() {
    # Output informational messages to STDOUT
    echo "[INFO] $(date +'%Y-%m-%d %H:%M:%S') - $1"
}

log_err() {
    # Output error messages to STDERR
    echo "[ERROR] $(date +'%Y-%m-%d %H:%M:%S') - $1" >&2
}

die() {
    # Log an error and exit immediately
    log_err "$1"
    exit 1
}

usage() {
    # Print usage instructions to STDERR and exit
    cat << EOF >&2
Usage: ${SCRIPT_NAME} [OPTIONS] <source_dir> <backup_dir>

Options:
  -v, --verbose    Enable verbose output for the tar command
  -h, --help       Display this help message

Example:
  ${SCRIPT_NAME} /var/www/html /mnt/backups
EOF
    exit 1
}

# ------------------------------------------------------------------------------
# 3. Main Business Logic
# ------------------------------------------------------------------------------
execute_backup() {
    local source_dir="$1"
    local backup_dir="$2"
    local is_verbose="$3"
    
    local backup_file="${backup_dir}/backup_${TIMESTAMP}.tar.gz"

    # Use an array to dynamically build the tar command arguments safely
    local tar_opts=("-c" "-z" "-f" "$backup_file")
    
    if [[ "$is_verbose" == true ]]; then
        tar_opts+=("-v")
    fi
    
    # Add the source directory to the end of the arguments
    tar_opts+=("$source_dir")

    log_info "Starting backup of ${source_dir}..."
    
    # Execute the command using the expanded array
    if tar "${tar_opts[@]}"; then
        log_info "Backup successful: ${backup_file}"
    else
        die "The tar command failed during execution."
    fi
}

# ------------------------------------------------------------------------------
# 4. Argument Parsing and Main Flow
# ------------------------------------------------------------------------------
main() {
    local verbose_flag=false
    local source_arg=""
    local dest_arg=""

    # Check if no arguments were provided
    if [[ "$#" -eq 0 ]]; then
        usage
    fi

    # Parse arguments
    while [[ "$#" -gt 0 ]]; do
        case "$1" in
            -h|--help)
                usage
                ;;
            -v|--verbose)
                verbose_flag=true
                shift
                ;;
            -*)
                die "Unknown option: $1"
                ;;
            *)
                # If it's not an option, assign to our positional variables
                if [[ -z "$source_arg" ]]; then
                    source_arg="$1"
                elif [[ -z "$dest_arg" ]]; then
                    dest_arg="$1"
                else
                    die "Too many arguments provided."
                fi
                shift
                ;;
        esac
    done

    # Validate that both positional arguments were provided
    if [[ -z "$source_arg" ]] || [[ -z "$dest_arg" ]]; then
        die "Both <source_dir> and <backup_dir> are required."
    fi

    # Validate the environment
    [[ -d "$source_arg" ]] || die "Source directory does not exist: $source_arg"
    
    # If destination doesn't exist, try to create it
    if [[ ! -d "$dest_arg" ]]; then
        log_info "Destination directory does not exist. Creating ${dest_arg}..."
        mkdir -p "$dest_arg" || die "Failed to create destination directory."
    fi

    # Ensure we have write permissions to the destination
    [[ -w "$dest_arg" ]] || die "No write permission to destination: $dest_arg"

    # Execute the core logic
    execute_backup "$source_arg" "$dest_arg" "$verbose_flag"
}

# ------------------------------------------------------------------------------
# Execution Kickoff
# ------------------------------------------------------------------------------
# Pass all script arguments to the main function
main "$@"
```

---

## Execution Workflow

When a user runs `./backup_project.sh -v /var/www /mnt/backups`:

1. **Kernel**: Detects the shebang and invokes `/bin/bash` with the script.
2. **Environment**: `set -euo pipefail` is applied. Constants are declared. Functions are loaded into memory (but not executed yet).
3. **Kickoff**: The interpreter reaches `main "$@"` at the very bottom and calls the `main` function, passing `-v`, `/var/www`, and `/mnt/backups` as arguments.
4. **Parsing**: `main` loops through the arguments, setting `verbose=true`, assigning the source and destination paths, and then `shift`ing the arguments out of the queue.
5. **Validation**: `main` verifies that `/var/www` is a real directory and that `/mnt/backups` is writable.
6. **Execution**: `execute_backup` is called. It uses an array to build the exact arguments `tar` needs, runs `tar`, and logs the success.
7. **Termination**: The script reaches the end of `main` and exits cleanly with code `0`.
