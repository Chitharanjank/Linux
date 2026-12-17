# Linux Shell Scripting: Variables

A **variable** is a named place to store a value so that a script can reuse it. Variables are useful for storing names, file paths, AWS regions, environment names, command results, and more.

## 1. Create and use a variable

Syntax:

```bash
variable_name="value"
```

Example:

```bash
name="Chitharanjan"
age=25
city="Mangalore"

echo "$name"
echo "$age"
echo "$city"
```

Output:

```text
Chitharanjan
25
Mangalore
```

- `name` is the variable name.
- `"Chitharanjan"` is the value.
- `$name` expands to the value stored in the variable.

### Important: no spaces around `=`

Correct:

```bash
name="John"
```

Incorrect:

```bash
name = "John"
```

Bash treats spaces as separators. Do not add spaces around the assignment operator.

## 2. Access a variable

Use `$` before the variable name to read its value:

```bash
tool="Docker"

echo "$tool"  # Prints Docker
echo tool     # Prints the literal word tool
```

For clarity and to avoid ambiguity, prefer braces when needed:

```bash
name="AWS"
echo "${name}_CLI"
```

Output:

```text
AWS_CLI
```

## 3. Single quotes vs double quotes

Double quotes allow variable expansion. Single quotes preserve the text literally.

```bash
name="DevOps"

echo "I am learning $name"
echo 'I am learning $name'
```

Output:

```text
I am learning DevOps
I am learning $name
```

| Quotes | Variable expansion |
|---|---|
| `" "` Double quotes | Yes |
| `' '` Single quotes | No |

In most scripts, use double quotes around variable expansions to prevent unwanted word splitting and pathname expansion.

## 4. Read input from a user

Use `read` to ask the person running the script to enter a value.

```bash
#!/bin/bash

read -p "Enter your name: " name
echo "Welcome, $name!"
```

Example run:

```text
Enter your name: Chitharanjan
Welcome, Chitharanjan!
```

- `read` reads input.
- `-p` displays a prompt.
- `name` stores the entered value.

## 5. Types of variables you commonly use

### A. User-defined variables

These are variables you create in your script:

```bash
APP_NAME="payment-service"
ENVIRONMENT="production"
AWS_REGION="ap-south-1"
INSTANCE_TYPE="t3.medium"
```

### B. Environment variables

Environment variables are passed to processes through their environment.

Some common examples:

```bash
echo "$HOME"
echo "$USER"
echo "$PATH"
echo "$SHELL"
```

| Variable | Meaning |
|---|---|
| `$HOME` | Current user's home directory |
| `$USER` | Current username |
| `$PATH` | Directories searched when locating commands |
| `$SHELL` | User's configured login shell |

To view environment variables:

```bash
env
```

### C. Export a variable

A normal shell variable is available in the current shell, but is not automatically passed to child processes.

Use `export` to make it part of the environment:

```bash
APP_NAME="payment-service"
export APP_NAME
```

Or assign and export in one command:

```bash
export APP_NAME="payment-service"
```

A child process can then read it:

```bash
bash -c 'echo "$APP_NAME"'
```

## 6. Special shell variables

These built-in variables are especially useful in scripts.

| Variable | Meaning |
|---|---|
| `$0` | Name/path used to invoke the script |
| `$1` | First positional argument |
| `$2` | Second positional argument |
| `$#` | Number of positional arguments |
| `$@` | All positional arguments as separate words when quoted |
| `$*` | All positional arguments; when quoted, expands as one word |
| `$?` | Exit status of the most recently completed command |
| `$$` | Process ID of the current shell |

### Example: command-line arguments

Create a file named `test.sh`:

```bash
#!/bin/bash

echo "Script name: $0"
echo "First argument: $1"
echo "Second argument: $2"
echo "Total arguments: $#"

echo "All arguments:"
printf ' - %s\n' "$@"
```

Run it:

```bash
bash test.sh AWS Docker
```

Example output:

```text
Script name: test.sh
First argument: AWS
Second argument: Docker
Total arguments: 2
All arguments:
 - AWS
 - Docker
```

Here, `AWS` is `$1` and `Docker` is `$2`.

### Example: check the previous command's exit status

```bash
ls /etc
echo "$?"
```

If `ls /etc` succeeds, the exit status is usually `0`.

Try a command that fails:

```bash
ls /directory-that-does-not-exist
echo "$?"
```

A non-zero exit status indicates failure. Always check `$?` immediately after the command whose status you need, because the next command changes it.

## 7. Combine variables (concatenation)

You can combine values to create a new variable:

```bash
first_name="Chitharanjan"
last_name="K"

full_name="${first_name} ${last_name}"

echo "$full_name"
```

Output:

```text
Chitharanjan K
```

Another example:

```bash
environment="production"
region="ap-south-1"

echo "Deploying to $environment in $region"
```

Output:

```text
Deploying to production in ap-south-1
```

## 8. Arithmetic operations

Bash supports integer arithmetic using `$(( ))`.

```bash
a=10
b=20

sum=$((a + b))

echo "$sum"
```

Output:

```text
30
```

Other operations:

```bash
echo $((a + b))  # Addition
echo $((a - b))  # Subtraction
echo $((a * b))  # Multiplication
echo $((a / b))  # Integer division
echo $((a % b))  # Remainder (modulus)
```

**Note:** Bash arithmetic uses integers by default. For decimal calculations, use a suitable tool such as `bc`.

## 9. Practical DevOps example: deployment configuration

Variables let you keep configuration in one place rather than repeating values throughout a script.

Create `deploy.sh`:

```bash
#!/bin/bash

APP_NAME="payment-service"
ENVIRONMENT="production"
AWS_REGION="ap-south-1"
INSTANCE_TYPE="t3.medium"

echo "Starting deployment..."
echo "Application: $APP_NAME"
echo "Environment: $ENVIRONMENT"
echo "AWS Region: $AWS_REGION"
echo "Instance Type: $INSTANCE_TYPE"
echo "Deployment preparation completed."
```

Run it:

```bash
chmod +x deploy.sh
./deploy.sh
```

If the target region changes, update `AWS_REGION` in one place.

This example prints configuration; it does not actually deploy an application.

## 10. Variable naming and safety best practices

1. Use meaningful names, such as `AWS_REGION` instead of `x`.
2. Use uppercase names by convention for configuration values; lowercase names are also valid.
3. Quote variable expansions: `"$name"`.
4. Do not put spaces around `=`.
5. Use `${variable}` when it makes the boundary of a variable name clearer.
6. Do not hardcode passwords, access keys, or other secrets in scripts or Git repositories.
7. Remember that variables are strings in normal shell use; use arithmetic syntax for integer calculations.
8. Use `readonly` for values that should not be reassigned:

```bash
readonly AWS_REGION="ap-south-1"
```

## 11. Hands-on practice

Create a file called `variables-practice.sh`:

```bash
#!/bin/bash

# 1. Define variables
name="Chitharanjan"
tool="Docker"
region="ap-south-1"

# 2. Print variable values
echo "Name: $name"
echo "Tool: $tool"
echo "AWS Region: $region"

# 3. Combine variables
message="Hello $name, you are learning $tool"
echo "$message"

# 4. Read user input
read -p "Enter your environment (dev/qa/prod): " environment
echo "Selected environment: $environment"

# 5. Perform arithmetic
a=10
b=20
sum=$((a + b))
echo "Sum: $sum"

# 6. Show number of script arguments
echo "Number of arguments: $#"
echo "First argument: ${1:-Not provided}"
```

Run it:

```bash
chmod +x variables-practice.sh
./variables-practice.sh AWS Docker
```

Try changing the values and running it again.

## 12. Quick knowledge check

1. How do you declare a variable named `city` with the value `Mangalore`?
2. How do you print the value of a variable named `city`?
3. What is the difference between single and double quotes?
4. What does `$1` represent inside a script?
5. What does `export` do?
6. What does `$?` represent?
7. What does `$#` represent?
8. How do you perform addition in Bash?
9. Why is `"$name"` generally safer than `$name`?
10. How can you make a variable read-only?

## Key takeaway

| Syntax | Meaning |
|---|---|
| `name="John"` | Assign a value |
| `echo "$name"` | Read/print a variable |
| `read name` | Take user input |
| `export NAME=value` | Export a variable to child processes |
| `$1`, `$2` | Positional arguments |
| `$#` | Number of arguments |
| `$@` | All arguments |
| `$?` | Previous command's exit status |
| `$$` | Current shell process ID |
| `$((a + b))` | Arithmetic |
| `readonly NAME=value` | Declare a read-only variable |

Variables are used throughout shell scripting, Linux administration, Jenkins pipelines, cron jobs, and DevOps automation.
