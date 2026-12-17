# Linux Input, Output, and Error Redirection

Linux commands use three standard communication channels called **standard input**, **standard output**, and **standard error**. Redirection lets you control where these channels get their data or send their results.

## 1. Standard streams: STDIN, STDOUT, and STDERR

Think of a command like a person doing a task:

- **STDIN**: the information you give the command.
- **STDOUT**: the normal result produced by the command.
- **STDERR**: error messages produced by the command.

Linux assigns each stream a file descriptor number:

| Stream | File descriptor | Purpose | Default |
|---|---:|---|---|
| STDIN | `0` | Input | Keyboard |
| STDOUT | `1` | Normal output | Terminal |
| STDERR | `2` | Error output | Terminal |

For example:

```bash
cat
```

`cat` reads from STDIN by default. Type some text and press `Ctrl+D` to finish; it prints the text back to STDOUT.

## 2. Output redirection: `>`

The `>` operator sends standard output to a file.

```bash
echo "Hello DevOps" > output.txt
```

This writes `Hello DevOps` into `output.txt` instead of displaying it on the terminal.

Check the file:

```bash
cat output.txt
```

**Important:** `>` creates the file if it does not exist. If it already exists, its previous contents are overwritten.

## 3. Append output: `>>`

The `>>` operator adds standard output to the end of a file without removing existing contents.

```bash
echo "Learning Linux" >> output.txt
```

Check the file:

```bash
cat output.txt
```

Example result:

```text
Hello DevOps
Learning Linux
```

**Remember:**
- `>` overwrites a file.
- `>>` appends to a file.

## 4. Redirect errors: `2>`

The number `2` represents STDERR. Use `2>` to send error messages to a file.

```bash
ls /this-directory-does-not-exist 2> error.log
```

The error message is saved in `error.log` instead of appearing on the terminal.

View it:

```bash
cat error.log
```

Normal output is not redirected by `2>`; only error output is.

## 5. Append errors: `2>>`

Use `2>>` to append error messages to an existing file.

```bash
ls /missing-directory 2>> error.log
```

This keeps previous errors in the file and adds the new error at the end.

## 6. Standard input redirection: `<`

The `<` operator takes input from a file and supplies it to a command.

```bash
wc -l < output.txt
```

`wc -l` counts lines. The file's contents are provided as the command's standard input.

Compare:

```bash
wc -l < output.txt
wc -l output.txt
```

Both count the lines in the file, but the first supplies the file through STDIN.

## 7. What is `/dev/null`?

`/dev/null` is a special Linux device that discards anything written to it. Think of it as a **dustbin**.

Discard normal output:

```bash
ls /etc > /dev/null
```

Discard error output:

```bash
ls /missing-directory 2> /dev/null
```

The command still runs; only the redirected output is discarded.

## 8. Redirect both STDOUT and STDERR: `2>&1`

Break down `2>&1`:

- `2` means STDERR.
- `1` means STDOUT.
- `&1` means the current destination of file descriptor 1.

It sends STDERR to the same destination as STDOUT.

```bash
ls /etc /missing-directory > result.log 2>&1
```

What happens?

1. `> result.log` sends STDOUT to `result.log`.
2. `2>&1` sends STDERR to the same destination.
3. Both normal output and errors are written to `result.log`.

### Order matters

These two commands are not equivalent:

```bash
command > output.log 2>&1
command 2>&1 > output.log
```

In the first command, both STDOUT and STDERR go to `output.log`.

In the second command, STDERR is first pointed to the original STDOUT destination (usually the terminal). Then STDOUT is redirected to the file. Therefore, STDERR may still appear on the terminal.

## 9. Redirect both streams to `/dev/null`

To discard both normal output and errors:

```bash
command > /dev/null 2>&1
```

Example:

```bash
ls /etc /missing-directory > /dev/null 2>&1
```

The command runs, but neither normal output nor error output is displayed.

Bash also supports this shorter form:

```bash
command &> /dev/null
```

`&>` redirects both STDOUT and STDERR in Bash.

## 10. Practical DevOps examples

### Example 1: Save deployment logs

```bash
./deploy.sh > deploy.log 2>&1
```

Saves both normal output and errors from the deployment script into `deploy.log`.

### Example 2: Keep only error logs

```bash
./deploy.sh 2> error.log
```

Saves errors in `error.log`; normal output continues to appear in the terminal.

### Example 3: Append deployment logs

```bash
./deploy.sh >> deploy.log 2>&1
```

Appends both normal output and errors to the existing log file.

### Example 4: Run a script in the background and save logs

```bash
./backup.sh > backup.log 2>&1 &
```

- `>` redirects normal output.
- `2>&1` sends errors to the same file.
- `&` starts the command in the background.

### Example 5: Run quietly

```bash
./backup.sh > /dev/null 2>&1
```

Discards both normal output and errors. Use this only when you intentionally do not need to inspect those messages.

## 11. Quick reference

| Operator | Meaning | Example |
|---|---|---|
| `>` | Redirect STDOUT; overwrite file | `echo hi > file.txt` |
| `>>` | Redirect STDOUT; append to file | `echo hi >> file.txt` |
| `<` | Read input from a file | `wc -l < file.txt` |
| `2>` | Redirect STDERR; overwrite file | `command 2> error.log` |
| `2>>` | Redirect STDERR; append to file | `command 2>> error.log` |
| `2>&1` | Send STDERR to STDOUT's current destination | `command > all.log 2>&1` |
| `&>` | Redirect both streams in Bash | `command &> all.log` |
| `/dev/null` | Discard redirected data | `command > /dev/null` |
| `&` | Run command in the background | `command &` |

## 12. Hands-on practice

Run these commands in a Linux terminal:

```bash
# Create a sample file
echo "Linux is useful for DevOps" > practice.txt

# Append another line
echo "Learning shell scripting" >> practice.txt

# Display file contents
cat practice.txt

# Count lines using standard input
wc -l < practice.txt

# Save normal output to a file
ls /etc > normal.log

# Save an error to a separate file
ls /directory-that-does-not-exist 2> errors.log

# Save both normal output and errors to one file
ls /etc /directory-that-does-not-exist > combined.log 2>&1

# Discard normal output
ls /etc > /dev/null

# Discard both normal output and errors
ls /etc /directory-that-does-not-exist > /dev/null 2>&1
```

Inspect the generated files with `cat`, for example:

```bash
cat normal.log
cat errors.log
cat combined.log
```

## 13. Quick knowledge check

1. What is the file descriptor number for STDIN?
2. What is the difference between `>` and `>>`?
3. What does `2>` redirect?
4. What is `/dev/null` used for?
5. What does `2>&1` mean?
6. What does `command > app.log 2>&1` do?
7. What is the purpose of `<`?

### Key takeaway

- `0` = STDIN (input)
- `1` = STDOUT (normal output)
- `2` = STDERR (errors)
- `>` = overwrite
- `>>` = append
- `<` = take input from a file
- `/dev/null` = discard output
- `2>&1` = send errors to STDOUT's current destination

These concepts are useful in Linux administration, shell scripting, Jenkins pipelines, cron jobs, and DevOps automation.
