

# Linux Shell Scripting – Loops

## 1. What is a Loop?

A loop is used to execute a block of commands repeatedly until a particular condition is met.

**DevOps example:** Suppose you have 10 EC2 servers and want to check their status. Instead of writing the same command 10 times, you can use a loop.

There are three commonly used loops in Bash:

1. `for` loop
2. `while` loop
3. `until` loop

---

## 2. For Loop

A `for` loop executes commands for each item in a list.

### Syntax

```bash
for variable in value1 value2 value3
do
    # Commands
done
```

### Example 1: Print numbers

```bash
#!/bin/bash

for i in 1 2 3 4 5
do
    echo "Number: $i"
done
```

**Output:**

```text
Number: 1
Number: 2
Number: 3
Number: 4
Number: 5
```

### Example 2: Loop through multiple servers

```bash
#!/bin/bash

for server in web01 web02 web03
do
    echo "Checking server: $server"
done
```

### Example 3: Check multiple services

```bash
#!/bin/bash

for service in nginx docker ssh
do
    if systemctl is-active --quiet "$service"; then
        echo "$service is running"
    else
        echo "$service is not running"
    fi
done
```

### Example 4: C-style for loop

```bash
#!/bin/bash

for ((i=1; i<=5; i++))
do
    echo "Number: $i"
done
```

Explanation:

- `i=1` → Starting value.
- `i<=5` → Loop condition.
- `i++` → Increment by 1.

---

## 3. While Loop

A `while` loop executes commands as long as the condition is true.

### Syntax

```bash
while [ condition ]
do
    # Commands
done
```

### Example 1: Print numbers

```bash
#!/bin/bash

i=1

while [ "$i" -le 5 ]
do
    echo "Number: $i"
    i=$((i+1))
done
```

### Example 2: Wait for a service

```bash
#!/bin/bash

while ! systemctl is-active --quiet nginx
do
    echo "Waiting for Nginx..."
    sleep 5
done

echo "Nginx is running!"
```

This checks every 5 seconds until Nginx becomes active.

**Important:** This example waits indefinitely if Nginx never starts. In production, use a maximum retry count.

### Example 3: Read a file line by line

```bash
#!/bin/bash

while read -r line
do
    echo "Server: $line"
done < servers.txt
```

Suppose `servers.txt` contains:

```text
web01
web02
web03
```

**Output:**

```text
Server: web01
Server: web02
Server: web03
```

---

## 4. Until Loop

An `until` loop executes commands until the condition becomes true.

**Remember:**

- `while` → Runs while the condition is true.
- `until` → Runs while the condition is false.

### Syntax

```bash
until [ condition ]
do
    # Commands
done
```

### Example: Print numbers

```bash
#!/bin/bash

i=1

until [ "$i" -gt 5 ]
do
    echo "Number: $i"
    i=$((i+1))
done
```

**Output:**

```text
Number: 1
Number: 2
Number: 3
Number: 4
Number: 5
```

---

## 5. Break and Continue

### Break

`break` immediately terminates the loop.

```bash
#!/bin/bash

for i in 1 2 3 4 5
do
    if [ "$i" -eq 3 ]; then
        break
    fi

    echo "$i"
done
```

**Output:**

```text
1
2
```

### Continue

`continue` skips the current iteration and moves to the next iteration.

```bash
#!/bin/bash

for i in 1 2 3 4 5
do
    if [ "$i" -eq 3 ]; then
        continue
    fi

    echo "$i"
done
```

**Output:**

```text
1
2
4
5
```

---

## 6. Important Differences

| Loop | When does it execute? |
|---|---|
| `for` | For each item in a list or a defined range |
| `while` | While the condition is true |
| `until` | Until the condition becomes true |
| `break` | Terminates the loop |
| `continue` | Skips the current iteration |

---

## 7. Practical DevOps Use Cases

| Requirement | Loop |
|---|---|
| Check multiple services | `for` |
| Check multiple servers | `for` |
| Read server list from a file | `while` |
| Wait for an application to start | `while` |
| Retry an operation | `while` or `until` |
| Process multiple log files | `for` |

### Example: Retry a command up to 5 times

```bash
#!/bin/bash

attempt=1
max_attempts=5

while [ "$attempt" -le "$max_attempts" ]
do
    echo "Attempt $attempt"

    if curl -fsS https://example.com > /dev/null; then
        echo "Application is reachable!"
        exit 0
    fi

    echo "Connection failed. Retrying..."
    attempt=$((attempt+1))
    sleep 5
done

echo "Application is not reachable after 5 attempts."
exit 1
```

This is a useful pattern for health checks and deployment automation.

---

## 8. Interview Questions

1. What is a loop in shell scripting?
2. What is the difference between `for` and `while`?
3. What is the difference between `while` and `until`?
4. What is the purpose of `break`?
5. What is the purpose of `continue`?
6. How do you read a file line by line using a loop?
7. How would you check the status of multiple services using a loop?
8. What is an infinite loop? How can you prevent it?

---

## 9. Hands-on Practice

Try these exercises:

1. Print numbers from 1 to 10 using a `for` loop.
2. Print even numbers from 1 to 20.
3. Read server names from `servers.txt` and print each server name.
4. Check the status of Nginx, Docker and SSH using a loop.
5. Write a script that retries a failed command up to 5 times with a 5-second interval.

---

**Next topic:** Exit Status and Error Handling in Shell Scripting.

