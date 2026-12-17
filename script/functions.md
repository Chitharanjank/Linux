

# Linux Shell Scripting – Functions

## 1. What is a Function?

A function is a reusable block of code that performs a specific task.

Instead of writing the same commands repeatedly, we define them once inside a function and call the function whenever required.

**Benefits:**
- Code reusability.
- Avoids repeated commands.
- Easier debugging and maintenance.
- Makes scripts modular and readable.

## 2. Function Syntax

```bash
function_name() {
    # Commands
}
```

Alternative syntax:

```bash
function function_name {
    # Commands
}
```

Both are valid in Bash.

## 3. Simple Function Example

```bash
#!/bin/bash

greet() {
    echo "Hello, welcome to shell scripting!"
}

greet
```

**Output:**

```text
Hello, welcome to shell scripting!
```

**Important:** Defining a function does not execute it. You must call it using its name.

## 4. Function with Arguments

You can pass arguments to a function just like you pass arguments to a shell script.

```bash
#!/bin/bash

greet() {
    echo "Hello $1"
    echo "Welcome to DevOps!"
}

greet Chitharanjan
```

**Output:**

```text
Hello Chitharanjan
Welcome to DevOps!
```

### Special Variables Inside Functions

| Variable | Meaning |
|---|---|
| `$1` | First argument |
| `$2` | Second argument |
| `$#` | Number of arguments |
| `$@` | All arguments |
| `$?` | Exit status of the previous command |

Example:

```bash
#!/bin/bash

add_numbers() {
    echo "First number: $1"
    echo "Second number: $2"
    echo "Total arguments: $#"

    sum=$(($1 + $2))
    echo "Sum: $sum"
}

add_numbers 10 20
```

**Output:**

```text
First number: 10
Second number: 20
Total arguments: 2
Sum: 30
```

## 5. Function with Return Value

In Bash, `return` is used to return an exit status (0–255), not a normal string or calculation result.

To return calculated values, use `echo` and command substitution.

```bash
#!/bin/bash

add_numbers() {
    sum=$(($1 + $2))
    echo "$sum"
}

result=$(add_numbers 10 20)

echo "Result: $result"
```

**Output:**

```text
Result: 30
```

### Returning Success or Failure Status

```bash
#!/bin/bash

check_service() {
    systemctl is-active --quiet nginx
    return $?
}

if check_service; then
    echo "Nginx is running"
else
    echo "Nginx is not running"
fi
```

- `return 0` means success.
- A non-zero return value indicates failure.

## 6. Practical DevOps Examples

### Example 1: Check Nginx Status

```bash
#!/bin/bash

check_nginx() {
    if systemctl is-active --quiet nginx; then
        echo "Nginx is running"
    else
        echo "Nginx is not running"
    fi
}

check_nginx
```

### Example 2: Check Disk Usage

```bash
#!/bin/bash

check_disk() {
    usage=$(df -h / | awk 'NR==2 {print $5}')
    echo "Root disk usage: $usage"
}

check_disk
```

### Example 3: Create Multiple Directories

```bash
#!/bin/bash

create_directory() {
    mkdir -p "$1"
    echo "Directory created: $1"
}

create_directory /tmp/devops
create_directory /tmp/backup
create_directory /tmp/logs
```

The same function is reused three times with different arguments.

## 7. Why Are Functions Useful in DevOps?

- Reuse common deployment commands.
- Create reusable server health checks.
- Automate backup operations.
- Monitor services and disk usage.
- Organize large shell scripts into smaller sections.

## 8. Interview Questions

1. What is a function in shell scripting?
2. How do you define and call a function?
3. How do you pass arguments to a function?
4. What is the difference between `return` and `echo` inside a function?
5. Can you call a function multiple times?
6. How would you create a function to check whether a service is running?

## 9. Hands-on Practice

Try writing these scripts yourself:

1. Create a function to print your name and designation.
2. Create a function that accepts two numbers and prints their sum.
3. Create a function that checks whether a directory exists.
4. Create a function that checks Nginx service status.
5. Create a function that accepts a service name and checks whether that service is running.

---
