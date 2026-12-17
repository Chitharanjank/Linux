# Linux Shell Scripting: If, Else, and Conditions

An `if` condition lets a shell script make decisions.

For example:

- If a service is running, print `Service is running`.
- Otherwise, print `Service is not running`.

This is useful in Linux administration, monitoring, deployment scripts, and DevOps automation.

## 1. Basic `if` condition

Syntax:

```bash
if [ condition ]; then
    # Commands run when the condition is true
fi
```

Example:

```bash
#!/bin/bash

age=25

if [ "$age" -ge 18 ]; then
    echo "You are eligible to vote"
fi
```

Output:

```text
You are eligible to vote
```

Meaning:

- `if` starts the condition.
- `[ condition ]` evaluates the test.
- `then` starts the commands to run if the test succeeds.
- `fi` closes the `if` block.

Remember: `fi` is `if` written backwards.

**Important:** Keep spaces inside the brackets:

```bash
if [ "$age" -ge 18 ]; then
```

## 2. `if-else` condition

Use `else` to run another block when the condition is false.

```bash
#!/bin/bash

age=16

if [ "$age" -ge 18 ]; then
    echo "Eligible to vote"
else
    echo "Not eligible to vote"
fi
```

Output:

```text
Not eligible to vote
```

The `if` block runs when the condition succeeds. Otherwise, the `else` block runs.

## 3. `if-elif-else` condition

Use `elif` when you need to check multiple conditions.

Example: a simple grading system.

```bash
#!/bin/bash

marks=75

if [ "$marks" -ge 90 ]; then
    echo "Grade A"
elif [ "$marks" -ge 70 ]; then
    echo "Grade B"
elif [ "$marks" -ge 50 ]; then
    echo "Grade C"
else
    echo "Fail"
fi
```

Output:

```text
Grade B
```

Conditions are evaluated from top to bottom. Once one condition succeeds, the remaining branches are skipped.

## 4. Numeric comparison operators

Use these operators to compare integer values.

| Operator | Meaning | Example |
|---|---|---|
| `-eq` | Equal to | `[ "$a" -eq "$b" ]` |
| `-ne` | Not equal to | `[ "$a" -ne "$b" ]` |
| `-gt` | Greater than | `[ "$a" -gt "$b" ]` |
| `-lt` | Less than | `[ "$a" -lt "$b" ]` |
| `-ge` | Greater than or equal to | `[ "$a" -ge "$b" ]` |
| `-le` | Less than or equal to | `[ "$a" -le "$b" ]` |

Example:

```bash
#!/bin/bash

a=20
b=10

if [ "$a" -gt "$b" ]; then
    echo "A is greater than B"
else
    echo "A is not greater than B"
fi
```

Output:

```text
A is greater than B
```

## 5. String comparison operators

Use string operators to compare text.

| Operator | Meaning |
|---|---|
| `=` | Strings are equal |
| `!=` | Strings are not equal |
| `-z` | String is empty |
| `-n` | String is not empty |

Example:

```bash
#!/bin/bash

username="admin"

if [ "$username" = "admin" ]; then
    echo "Welcome Admin"
else
    echo "Access denied"
fi
```

Output:

```text
Welcome Admin
```

Check whether a variable is empty:

```bash
#!/bin/bash

name=""

if [ -z "$name" ]; then
    echo "Name is empty"
else
    echo "Name is not empty"
fi
```

## 6. File and directory conditions

These tests are especially useful in DevOps scripts.

| Operator | Meaning |
|---|---|
| `-f` | Path exists and is a regular file |
| `-d` | Path exists and is a directory |
| `-e` | Path exists |
| `-r` | Path is readable |
| `-w` | Path is writable |
| `-x` | Path is executable |
| `-s` | File exists and has a size greater than zero |

### Example 1: Check whether a file exists

```bash
#!/bin/bash

FILE="/etc/passwd"

if [ -f "$FILE" ]; then
    echo "File exists"
else
    echo "File does not exist"
fi
```

### Example 2: Check whether a directory exists

```bash
#!/bin/bash

DIR="/var/log"

if [ -d "$DIR" ]; then
    echo "Directory exists"
else
    echo "Directory does not exist"
fi
```

### Example 3: Check whether a script is executable

```bash
#!/bin/bash

FILE="deploy.sh"

if [ -x "$FILE" ]; then
    echo "Script is executable"
else
    echo "Script is not executable"
fi
```

## 7. Logical operators: AND, OR, and NOT

Sometimes you need to check more than one condition.

### A. AND (`&&`)

Both conditions must succeed.

```bash
#!/bin/bash

age=25
country="India"

if [ "$age" -ge 18 ] && [ "$country" = "India" ]; then
    echo "Both conditions are satisfied"
else
    echo "One or more conditions are not satisfied"
fi
```

### B. OR (`||`)

At least one condition must succeed.

```bash
#!/bin/bash

environment="dev"

if [ "$environment" = "dev" ] || [ "$environment" = "qa" ]; then
    echo "Non-production environment"
else
    echo "Production or unknown environment"
fi
```

### C. NOT (`!`)

Negates a condition.

```bash
#!/bin/bash

FILE="deployment.yaml"

if [ ! -f "$FILE" ]; then
    echo "Deployment file is missing"
else
    echo "Deployment file exists"
fi
```

| Operator | Meaning |
|---|---|
| `&&` | AND: both conditions must succeed |
| `||` | OR: at least one condition must succeed |
| `!` | NOT: reverses the test result |

## 8. Check whether a command succeeds

A command's exit status tells you whether it succeeded.

- Exit status `0` generally means success.
- A non-zero exit status indicates failure.

You can inspect the previous command's exit status with `$?`:

```bash
ls /etc
echo "$?"
```

A cleaner approach is to put the command directly in the `if` statement:

```bash
#!/bin/bash

if ping -c 1 8.8.8.8 > /dev/null 2>&1; then
    echo "Internet connectivity check succeeded"
else
    echo "Internet connectivity check failed"
fi
```

Bash evaluates the command's exit status. The `if` block runs when the command succeeds.

## 9. Practical DevOps examples

### Example 1: Check whether a service is running

```bash
#!/bin/bash

if systemctl is-active --quiet nginx; then
    echo "Nginx is running"
else
    echo "Nginx is not running"
fi
```

- `systemctl is-active` checks the service state.
- `--quiet` suppresses normal output.
- The `if` statement checks the command's exit status.

### Example 2: Check disk usage

```bash
#!/bin/bash

usage=$(df / | awk 'NR==2 {print $5}' | tr -d '%')

if [ "$usage" -gt 80 ]; then
    echo "WARNING: Disk usage is above 80%"
else
    echo "Disk usage is normal"
fi
```

- `df /` displays disk usage for the root filesystem.
- `awk` extracts the usage percentage.
- `tr -d '%'` removes the percent sign.
- The condition checks whether usage is above 80%.

### Example 3: Check whether a deployment file exists

```bash
#!/bin/bash

FILE="deployment.yaml"

if [ -f "$FILE" ]; then
    echo "Deployment file found"
    echo "Starting deployment..."
else
    echo "ERROR: Deployment file not found"
    exit 1
fi
```

`exit 1` stops the script and returns a non-zero exit status.

This example checks for the file and prints a message; it does not perform an actual deployment.

### Example 4: Check command success

```bash
#!/bin/bash

if ls /etc > /dev/null 2>&1; then
    echo "Directory listing succeeded"
else
    echo "Directory listing failed"
fi
```

This checks the command directly instead of checking `$?` in a separate statement.

## 10. Common beginner mistakes

### Mistake 1: Missing spaces inside `[ ]`

Incorrect:

```bash
if ["$age" -gt 18]; then
```

Correct:

```bash
if [ "$age" -gt 18 ]; then
```

### Mistake 2: Forgetting `fi`

Incorrect:

```bash
if [ "$age" -gt 18 ]; then
    echo "Adult"
```

Correct:

```bash
if [ "$age" -gt 18 ]; then
    echo "Adult"
fi
```

### Mistake 3: Using numeric operators for strings

Incorrect:

```bash
if [ "$username" -eq "admin" ]; then
```

Correct:

```bash
if [ "$username" = "admin" ]; then
```

### Mistake 4: Not quoting variable expansions

Prefer:

```bash
if [ -f "$FILE" ]; then
```

Quoting protects against word splitting and pathname expansion, including when a path contains spaces.

## 11. Hands-on practice

Create a file called `if-else-practice.sh`:

```bash
#!/bin/bash

# Ask for age
read -p "Enter your age: " age

# Validate that input contains only digits
if [[ ! "$age" =~ ^[0-9]+$ ]]; then
    echo "Please enter a valid whole number"
    exit 1
fi

# Check age
if [ "$age" -ge 18 ]; then
    echo "You are an adult"
else
    echo "You are a minor"
fi

# Check whether a file exists
FILE="/etc/passwd"

if [ -f "$FILE" ]; then
    echo "File exists"
else
    echo "File not found"
fi

# Check service status
if systemctl is-active --quiet ssh; then
    echo "SSH service is running"
else
    echo "SSH service is not running"
fi
```

Run the script:

```bash
chmod +x if-else-practice.sh
./if-else-practice.sh
```

**Note:** Some Linux distributions name the SSH service `sshd` instead of `ssh`. If needed, replace `ssh` with `sshd`.

## 12. Quick knowledge check

1. Which keyword closes an `if` block?
2. Which operator checks whether 20 is greater than 10?
3. Which operator checks whether a path is a regular file?
4. What does `&&` mean?
5. What does `||` mean?
6. What does `-z` check?
7. How can you check a command's success directly in an `if` statement?

## 13. Quick reference

| Syntax | Meaning |
|---|---|
| `if [ condition ]; then` | Start a condition |
| `else` | Run when the `if` condition fails |
| `elif` | Check another condition |
| `fi` | End the condition |
| `-eq`, `-ne` | Numeric equal / not equal |
| `-gt`, `-lt` | Numeric greater than / less than |
| `-ge`, `-le` | Numeric greater/equal / less/equal |
| `=`, `!=` | String equal / not equal |
| `-z`, `-n` | String empty / not empty |
| `-f`, `-d`, `-e` | Regular file / directory / path exists |
| `&&` | Logical AND |
| `||` | Logical OR |
| `!` | Logical NOT |

## Key takeaway

`if-else` allows a shell script to make decisions based on values, files, directories, and command results.

It is widely used for service checks, disk monitoring, deployment validation, backup scripts, Jenkins jobs, and Linux automation.
