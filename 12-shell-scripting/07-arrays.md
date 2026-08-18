# Arrays

## Concept

An array is a single variable that can hold a list of multiple, distinct values, rather than just a single string. Bash supports two types of arrays: Indexed Arrays (lists accessed by numerical indexes) and Associative Arrays (key-value pairs, often called dictionaries or hash maps in other languages).

## Why It Exists

When dealing with a list of servers, a collection of configuration files, or dynamically passing multiple arguments to a command, using a single string with spaces is dangerous and prone to word-splitting bugs. Arrays safely encapsulate lists of items, ensuring that elements containing spaces (like `"My File.txt"`) are processed as a single entity rather than being torn apart by the shell.

---

## Indexed Arrays

Indexed arrays are standard lists ordered by numbers starting from `0`.

### Declaration and Assignment
You can declare an array by assigning multiple items enclosed in parentheses.
```bash
# Define an array
SERVERS=("web01" "db01" "cache01")

# Add an element to the end of the array
SERVERS+=("lb01")

# Assign an element to a specific index
SERVERS[5]="backup01"
```

### Accessing Data
Accessing array elements requires curly braces `{}` to prevent the shell from misinterpreting the syntax.

```bash
# Print the first element (index 0)
echo "${SERVERS[0]}"

# Print ALL elements as distinct words (Crucial: Use [@] and double quotes)
echo "${SERVERS[@]}"

# Print the total NUMBER of elements in the array
echo "${#SERVERS[@]}"
```

### Workflow: Iterating over an Indexed Array
The most robust way to process a list of items is to load them into an array and iterate using `"${ARRAY[@]}"`.

```bash
SERVERS=("10.0.0.1" "10.0.0.2" "10.0.0.3")

for IP in "${SERVERS[@]}"; do
    echo "Pinging ${IP}..."
    ping -c 1 "$IP" > /dev/null
done
```

---

## Associative Arrays

Associative arrays map arbitrary strings (keys) to values, rather than using sequential numbers. They are only available in Bash 4.0+.

### Declaration
You **must** explicitly declare an associative array using `declare -A` before using it.
```bash
# Explicit declaration is mandatory
declare -A USER_ROLES

# Assignment
USER_ROLES["admin"]="root"
USER_ROLES["guest"]="nobody"
USER_ROLES["dev"]="tushar"
```

### Accessing Data
```bash
# Retrieve the value for a specific key
echo "Admin runs as: ${USER_ROLES["admin"]}"

# Print all KEYS in the array (notice the !)
echo "Defined roles: ${!USER_ROLES[@]}"
```

### Workflow: Iterating over an Associative Array
You usually iterate over the keys, and use the key to fetch the value.

```bash
declare -A PORTS
PORTS["http"]=80
PORTS["https"]=443
PORTS["ssh"]=22

for SERVICE in "${!PORTS[@]}"; do
    echo "The ${SERVICE} service listens on port ${PORTS[$SERVICE]}"
done
```

---

## Practical Example: Safe Argument Building

One of the most powerful uses of arrays in Bash is dynamically building complex commands. If you build a command string using a standard variable, quoted arguments inside the variable will break during expansion. Building an array guarantees safety.

```bash
#!/bin/bash

# We want to run: rsync -av --exclude "node_modules" /src /dest
# Building this dynamically:

RSYNC_ARGS=("-av")

# Conditionally add an argument containing a space
if [[ "$IGNORE_NODE" == true ]]; then
    # The array protects the space between --exclude and the folder name
    RSYNC_ARGS+=("--exclude" "node_modules")
fi

# Add the source and destination
RSYNC_ARGS+=("/src/" "/dest/")

# Execute the command safely
# The shell expands "${RSYNC_ARGS[@]}" into distinct arguments
rsync "${RSYNC_ARGS[@]}"
```

---

## Key Takeaways

* Arrays are essential when lists of items contain spaces or special characters.
* Always access all elements using double quotes: `"${ARRAY[@]}"`.
* Indexed arrays are declared via assignment `()`.
* Associative arrays (dictionaries) require `declare -A`.
* Array expansion is the safest way to dynamically construct complex commands with conditional flags.
