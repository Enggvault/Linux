# Command Combinations

## Overview

While individual Linux commands are powerful, their true utility shines when combined. Command combinations involve chaining tools together using pipes (`|`), redirections (`>`, `<`), and command substitution (`$()`) to solve complex tasks that no single tool was designed to solve alone.

---

## Why This Matters

A system administrator rarely finds a single tool that outputs data in the exact format needed. Instead of writing custom scripts for every minor task, combining commands allows for rapid, on-the-fly data analysis, system monitoring, and troubleshooting directly from the command line.

---

## 1. Finding and Killing Processes

If you need to forcefully kill all processes matching a certain name (and `killall` isn't an option or you want to review the PIDs first):

```bash
ps aux | grep "apache2" | grep -v "grep" | awk '{print $2}' | xargs kill -9
```
* **`ps aux`**: Lists all processes.
* **`grep "apache2"`**: Filters lines containing "apache2".
* **`grep -v "grep"`**: Removes the `grep` process itself from the results.
* **`awk '{print $2}'`**: Extracts only the 2nd column (the PID).
* **`xargs kill -9`**: Takes the list of PIDs and passes them as arguments to the `kill -9` command.

*(Note: In modern systems, `pkill -9 apache2` achieves the exact same thing, but this combination illustrates a universal pattern).*

---

## 2. Analyzing Log Files for Errors

Finding the most frequent error messages in an application log:

```bash
grep -i "error" /var/log/syslog | awk -F ': ' '{print $2}' | sort | uniq -c | sort -nr | head -n 10
```
* **`grep -i "error"`**: Extracts only the lines containing "error" (case-insensitive).
* **`awk -F ': ' '{print $2}'`**: Splits the line by the colon, removing timestamps and returning only the error message text.
* **`sort`**: Sorts the lines alphabetically (required before `uniq`).
* **`uniq -c`**: Counts the consecutive duplicate error messages.
* **`sort -nr`**: Sorts the counted list numerically in reverse (highest count at the top).
* **`head -n 10`**: Shows only the top 10 most frequent errors.

---

## 3. Finding the Largest Files or Directories

When a disk is full, finding out what is consuming the space:

```bash
du -sh /var/* | sort -hr | head -n 5
```
* **`du -sh /var/*`**: Calculates the summary size of every top-level folder/file inside `/var` in human-readable format.
* **`sort -hr`**: Sorts human-readable numbers (like 1G, 500M) in reverse order.
* **`head -n 5`**: Displays the top 5 largest directories.

---

## 4. Searching for Text Across Multiple Files

Finding which configuration file contains a specific IP address:

```bash
find /etc/nginx -type f -name "*.conf" -exec grep -Hn "192.168.1.50" {} +
```
* **`find /etc/nginx -type f -name "*.conf"`**: Locates all `.conf` files inside `/etc/nginx`.
* **`-exec ... {} +`**: Takes all the found files and appends them as arguments to the `grep` command.
* **`grep -Hn "192.168.1.50"`**: Searches for the IP, printing the filename (`-H`) and the line number (`-n`).

---

## 5. Monitoring Active Network Connections

Counting the number of active established connections per IP address on a web server:

```bash
sudo ss -tunp | grep ESTAB | awk '{print $5}' | cut -d ':' -f 1 | sort | uniq -c | sort -nr
```
* **`ss -tunp`**: Lists TCP/UDP connections.
* **`grep ESTAB`**: Filters for established connections.
* **`awk '{print $5}'`**: Extracts the remote IP address and port column.
* **`cut -d ':' -f 1`**: Removes the port, leaving only the IP address.
* **`sort | uniq -c | sort -nr`**: Counts and sorts the IP addresses by connection frequency.

---

## 6. Backup Automation with Timestamps

Creating an archive with the current date automatically embedded in the filename:

```bash
tar -czvf backup_$(date +%Y-%m-%d).tar.gz /var/www/html
```
* **`$(date +%Y-%m-%d)`**: Command substitution executes first, evaluating to a string like `2024-01-01`.
* **`tar`**: Creates the archive named `backup_2024-01-01.tar.gz`.

---

## Key Takeaways

* Complex command pipelines follow a predictable pattern: Data Generation → Filtering → Formatting → Sorting/Counting → Limiting.
* `awk` and `cut` are the primary tools for columnar extraction.
* `sort | uniq -c | sort -nr` is the universal pattern for creating "Top 10" lists from unstructured data.
* Command substitution `$()` is invaluable for dynamically generating file names or parameters.
