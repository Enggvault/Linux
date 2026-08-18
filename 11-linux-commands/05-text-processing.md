# Text Processing Commands

## Overview

Text processing commands are utilities designed to format, extract, translate, or transform text streams. Because Linux heavily uses plain text files for configuration and logs, these commands are the bread and butter of command-line administration.

---

## Why This Matters

When combined with pipes (`|`), these text processing tools allow you to extract exactly the data you need from messy logs, reformat command outputs into CSVs, or perform bulk search-and-replace operations across multiple files without opening a text editor.

---

## `sort`

Sorts lines of text alphabetically or numerically.

### Syntax
```bash
sort [options] [file]
```

### Common Options
* `-n`: Sort numerically (treats "10" as larger than "2").
* `-r`: Reverse the sorting order.
* `-k [column]`: Sort by a specific column.
* `-t [char]`: Use a specific delimiter character (default is whitespace).

### Examples
```bash
# Sort alphabetically
cat names.txt | sort

# Sort numerically, in reverse order
sort -nr scores.txt

# Sort a CSV file based on the 3rd column
sort -t ',' -k 3 data.csv
```

---

## `uniq`

Filters out adjacent duplicate lines from a text file or stream. **Note:** `uniq` only detects duplicates that are directly next to each other. Therefore, you almost always must run `sort` before running `uniq`.

### Syntax
```bash
uniq [options] [file]
```

### Common Options
* `-c`: Count the number of occurrences of each line.
* `-d`: Only print lines that are duplicated.
* `-u`: Only print lines that are unique.

### Examples
```bash
# Remove all duplicates
sort names.txt | uniq

# Count how many times each name appears
sort names.txt | uniq -c | sort -nr
```

---

## `cut`

Extracts specific columns or fields from each line of input.

### Syntax
```bash
cut [options] [file]
```

### Common Options
* `-d [char]`: Specifies the delimiter (default is Tab).
* `-f [fields]`: Specifies which fields to extract (e.g., `1`, `2-4`, `1,5`).
* `-c [chars]`: Extract based on character position instead of delimited fields.

### Examples
```bash
# Extract the usernames (1st column) from /etc/passwd (colon delimited)
cut -d ':' -f 1 /etc/passwd

# Extract columns 1 and 3 from a CSV
cut -d ',' -f 1,3 data.csv
```

---

## `sed` (Stream Editor)

A powerful stream editor used primarily for finding and replacing text, though it can also delete lines or insert text. It operates line-by-line.

### Syntax
```bash
sed [options] 'script' [file]
```

### Common Options and Commands
* `s/old/new/`: Substitute 'old' with 'new'.
* `g`: Global flag. Replace all occurrences on a line (not just the first one).
* `-i`: In-place editing (saves changes back to the file directly).
* `d`: Delete lines.

### Examples
```bash
# Replace 'foo' with 'bar' on the screen (only the first match per line)
sed 's/foo/bar/' file.txt

# Replace all occurrences of 'foo' with 'bar' and save to the file
sed -i 's/foo/bar/g' file.txt

# Delete lines containing the word 'error'
sed '/error/d' file.txt
```

---

## `awk`

`awk` is actually a complete programming language designed for advanced text processing and data extraction. It excels at processing structured data (like tables or logs) where fields are separated by whitespace.

### Syntax
```bash
awk [options] 'script' [file]
```

### Core Concept
`awk` automatically splits each line into variables based on whitespace:
* `$0`: The entire line.
* `$1`: The first field (column).
* `$2`: The second field, and so on.

### Examples
```bash
# Print only the 1st and 3rd columns of a file
awk '{print $1, $3}' data.txt

# Print the line only if the 2nd column is greater than 50
awk '$2 > 50 {print $0}' data.txt

# Calculate the sum of all numbers in the 1st column
awk '{sum += $1} END {print sum}' numbers.txt
```

---

## `tr` (Translate)

Translates or deletes characters. It works entirely on STDIN (it does not accept a filename as an argument).

### Syntax
```bash
tr [options] set1 set2
```

### Examples
```bash
# Convert lowercase to uppercase
cat file.txt | tr 'a-z' 'A-Z'

# Squeeze multiple spaces into a single space
cat file.txt | tr -s ' '

# Delete all newline characters
cat file.txt | tr -d '\n'
```

---

## Key Takeaways

* Use **`cut`** for simple column extraction.
* Use **`sort | uniq -c`** to count frequencies of text.
* Use **`sed`** for simple search and replace operations (`s/old/new/g`).
* Use **`awk`** when you need conditional logic or complex columnar formatting.
* Use **`tr`** for character-level translation (like changing case or deleting specific symbols).
