# Archive and Compression Commands

## Overview

Archive and compression commands are used to bundle multiple files and directories into a single file, and to reduce the overall file size to save disk space or network bandwidth. 

---

## Why This Matters

In Linux, software distribution, system backups, and log rotation heavily rely on archiving and compression. Because the Unix philosophy separates concerns, Linux generally uses one tool to bundle files together (archiving) and a completely separate tool to shrink them (compression).

---

## The Difference: Archiving vs. Compression

* **Archiving**: Taking 100 files and wrapping them into 1 single file. The resulting file size is roughly the same as the 100 files combined. (Tool: `tar`)
* **Compression**: Applying a mathematical algorithm to a file to shrink its size. Compression tools in Linux usually operate on a **single file at a time**. (Tools: `gzip`, `bzip2`, `xz`)

To compress a directory, you must first archive it into a single file, and then compress that single file. (This is why Linux downloads are often `.tar.gz` files—a `tar` archive compressed with `gzip`).

---

## `tar` (Tape Archive)

The standard tool for creating archives. Modern `tar` has built-in flags to automatically call compression tools on the fly.

### Syntax
```bash
tar [options] [archive_name] [files_to_archive]
```

### Mnemonic for common options
* `c`: **C**reate an archive.
* `x`: e**X**tract an archive.
* `t`: lis**T** the contents of an archive without extracting.
* `v`: **V**erbose output (list files as they are processed).
* `f`: Specifies the **F**ilename of the archive (must be the last flag before the filename).

### Compression Flags
* `z`: Compress using `gzip` (creates `.tar.gz` or `.tgz`).
* `j`: Compress using `bzip2` (creates `.tar.bz2`).
* `J`: Compress using `xz` (creates `.tar.xz`).

### Examples
```bash
# Create an uncompressed archive of a directory
tar -cvf backup.tar /var/www/html

# Create a gzip-compressed archive (Most common)
tar -czvf backup.tar.gz /var/www/html

# Extract an archive into the current directory
tar -xzvf backup.tar.gz

# Extract an archive to a specific directory (-C)
tar -xzvf backup.tar.gz -C /tmp/restore

# List contents of an archive without extracting
tar -tzvf backup.tar.gz
```

---

## Compression Utilities

If you only have a single large file (like a massive SQL dump or a log file), you don't need `tar`. You can use compression tools directly.

### `gzip` / `gunzip`
The most common compression algorithm. Balances speed and compression ratio.
```bash
# Compress a file (Replaces 'data.sql' with 'data.sql.gz')
gzip data.sql

# Decompress the file
gunzip data.sql.gz
```

### `bzip2` / `bunzip2`
Older alternative to gzip. Slower, but usually yields a smaller file. Creates `.bz2` files.

### `xz` / `unxz`
Modern, highly efficient compression. Slower to compress, but yields the smallest file sizes and has fast decompression. Used heavily for distributing Linux kernel sources and packages. Creates `.xz` files.

---

## `zip` and `unzip`

The `.zip` format is the standard for Microsoft Windows. Unlike the `tar`+`gzip` combo, the `.zip` format handles both archiving and compression in a single step.

While native Linux environments prefer `.tar.gz`, `zip` is frequently used when sharing files with Windows users or uploading code to cloud services (like AWS Lambda).

*(Note: `zip` and `unzip` often need to be installed via the package manager).*

### Examples
```bash
# Zip a file
zip archive.zip file.txt

# Zip an entire directory recursively (-r)
zip -r backup.zip /var/www/html/

# Unzip an archive in the current directory
unzip backup.zip

# Unzip to a specific directory
unzip backup.zip -d /tmp/restore/
```

---

## Key Takeaways

* `.tar` files are just bundled files. They are not compressed.
* `.tar.gz` files are bundled files compressed with `gzip`.
* Use `tar -czvf name.tar.gz folder/` to create a compressed backup.
* Use `tar -xzvf name.tar.gz` to extract it.
* Use `zip -r` if you need to send the folder to a Windows machine.
