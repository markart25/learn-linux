# 10 — Shell Scripting

Everything you've learned so far you typed one line at a time. A **shell script** is
just those commands saved in a file so you can run them as a unit, with logic, loops,
and reusable functions added on top. This is where the command line turns into real
automation: backups, setup scripts, log analysis, repetitive chores — all done for you.

We'll write **Bash** scripts. By the end you'll be able to read most scripts you find
and write your own.

## Your first script

A script is a plain text file. Three steps: write it, make it executable, run it.

Create `hello.sh`:

```bash
#!/usr/bin/env bash

echo "Hello from a script!"
echo "Today is $(date)"
echo "You are $(whoami) on $(hostname)"
```

Make it executable and run it:

```bash
chmod +x hello.sh        # give it the execute permission (Chapter 04)
./hello.sh               # run it (the ./ says "in this directory")
```

### The shebang

The first line, `#!/usr/bin/env bash`, is the **shebang**. It tells the system which
interpreter should run the file. `#!/usr/bin/env bash` finds Bash wherever it lives on
the system, which is more portable than hardcoding `#!/bin/bash`. Without a shebang,
the file is just text.

> Lines starting with `#` (other than the shebang) are **comments** — ignored by the
> shell. Use them generously to explain *why* something is done.

## Variables in scripts

Same rules as the interactive shell ([Chapter 05](05-the-shell-and-bash.md)): no spaces
around `=`, and quote your expansions.

```bash
#!/usr/bin/env bash

name="Mark"
count=3
greeting="Hello, $name"

echo "$greeting"
echo "Count is $count"

# capture command output
file_count=$(ls | wc -l)
echo "There are $file_count items here"
```

### Reading input from the user

```bash
#!/usr/bin/env bash

read -p "What's your name? " name
echo "Hi, $name!"

read -s -p "Password: " pw     # -s hides what's typed
echo                            # print a newline after the hidden input
echo "Got a password of length ${#pw}"
```

`${#var}` gives the length of a variable — one of many handy *parameter expansions*.

## Script arguments

Values passed on the command line are available as numbered variables:

| Variable | Meaning |
|----------|---------|
| `$0` | the script's own name |
| `$1`, `$2`, … | the first, second, … argument |
| `$#` | how many arguments were given |
| `$@` | all arguments, as separate words |
| `$*` | all arguments, as one string |
| `$?` | exit status of the last command |
| `$$` | the script's process ID (PID) |

```bash
#!/usr/bin/env bash
# greet.sh — usage: ./greet.sh NAME [GREETING]

echo "Script: $0"
echo "Got $# argument(s)"
echo "First argument: $1"
echo "All arguments: $@"
```

```bash
./greet.sh Alice Hello
```

## Conditionals

Bash decides what to do based on the **exit status** of a command (0 = success/true).
For testing values and files you use `[[ ... ]]` (Bash's improved test).

```bash
#!/usr/bin/env bash

read -p "Enter a number: " n

if [[ "$n" -gt 10 ]]; then
    echo "Greater than 10"
elif [[ "$n" -eq 10 ]]; then
    echo "Exactly 10"
else
    echo "Less than 10"
fi
```

> **Mind the spaces.** It's `[[ "$n" -gt 10 ]]` with spaces inside the brackets. And
> `then` goes after a `;` or on its own line. These are the two most common beginner
> errors.

### Comparison operators

For **numbers**:

| Operator | True when |
|----------|-----------|
| `-eq` | equal |
| `-ne` | not equal |
| `-gt` / `-ge` | greater than / greater or equal |
| `-lt` / `-le` | less than / less or equal |

For **strings**:

| Operator | True when |
|----------|-----------|
| `=` or `==` | strings are equal |
| `!=` | strings differ |
| `-z "$s"` | string is empty |
| `-n "$s"` | string is non-empty |

For **files** — extremely useful in scripts:

| Test | True when |
|------|-----------|
| `-e path` | it exists |
| `-f path` | it exists and is a regular file |
| `-d path` | it exists and is a directory |
| `-r` / `-w` / `-x path` | it's readable / writable / executable |
| `-s path` | it exists and is not empty |

```bash
if [[ -f "$1" ]]; then
    echo "$1 is a file"
elif [[ -d "$1" ]]; then
    echo "$1 is a directory"
else
    echo "$1 doesn't exist"
fi
```

Combine conditions with `&&` (and), `||` (or), and `!` (not):

```bash
if [[ -f config.txt && -r config.txt ]]; then
    echo "config.txt exists and is readable"
fi
```

## Loops

### `for` — iterate over a list

```bash
# over a fixed list
for fruit in apple banana cherry; do
    echo "I like $fruit"
done

# over files (globs work great here)
for file in *.txt; do
    echo "Processing $file"
done

# over a numeric range
for i in {1..5}; do
    echo "Iteration $i"
done

# C-style
for ((i = 0; i < 5; i++)); do
    echo "i = $i"
done

# over command output
for user in $(cut -d: -f1 /etc/passwd); do
    echo "User: $user"
done
```

### `while` — loop while a condition holds

```bash
count=1
while [[ $count -le 5 ]]; do
    echo "Count: $count"
    ((count++))
done
```

A common, important pattern: read a file line by line.

```bash
while IFS= read -r line; do
    echo "Line: $line"
done < input.txt
```

> `IFS= read -r line` is the safe way to read lines: `-r` stops backslashes being
> mangled, and clearing `IFS` preserves leading/trailing whitespace. Use this exact
> form whenever you read files line by line.

### `case` — match against patterns

Cleaner than a long `if/elif` chain when checking one value against several options:

```bash
read -p "Continue? (yes/no) " answer

case "$answer" in
    yes|y|Y)
        echo "Continuing..."
        ;;
    no|n|N)
        echo "Stopping."
        exit 0
        ;;
    *)
        echo "Please answer yes or no."
        ;;
esac
```

## Functions

Group reusable logic into functions. They can take arguments (accessed as `$1`, `$2`,
… inside the function, just like a script) and return an exit status.

```bash
#!/usr/bin/env bash

greet() {
    echo "Hello, $1!"
}

log() {
    echo "[$(date '+%H:%M:%S')] $*"
}

# call them
greet "Mark"
log "Backup started"
```

Returning values: functions "return" small status codes with `return`, but to pass
back *data* you usually `echo` it and capture with `$(...)`:

```bash
add() {
    echo $(( $1 + $2 ))
}

result=$(add 3 4)
echo "3 + 4 = $result"
```

Bash arithmetic uses `$(( ... ))`:

```bash
x=5
y=3
echo $(( x + y ))      # 8
echo $(( x * y ))      # 15
echo $(( x % y ))      # 2  (remainder)
```

## Exit codes — for you and for callers

Your script should signal success or failure so *other* scripts and the shell can react
(remember `&&` and `||` from [Chapter 05](05-the-shell-and-bash.md)).

```bash
if [[ ! -f "$1" ]]; then
    echo "Error: file not found" >&2   # error messages go to stderr
    exit 1                              # non-zero = failure
fi

# ... do the work ...

exit 0   # success
```

By convention `0` means success and any non-zero number means a specific error.
Sending error text to stderr (`>&2`) keeps it separate from normal output.

## Writing scripts that don't bite you

Add this near the top of serious scripts — it turns silent failures into loud ones:

```bash
#!/usr/bin/env bash
set -euo pipefail
```

- **`-e`** — exit immediately if any command fails, instead of charging ahead.
- **`-u`** — error on use of an *unset* variable (catches typos like `$flie`).
- **`-o pipefail`** — a pipeline fails if *any* part fails, not just the last command.

A few more good habits:

- **Quote every expansion:** `"$var"`, `"$@"`, `"$(cmd)"`. Unquoted variables break on
  spaces and are the #1 source of script bugs.
- **Check before destroying:** verify a file/dir exists (and is what you think) before
  `rm`-ing or overwriting it.
- **Prefer `[[ ]]` over `[ ]`** in Bash — it's safer with empty variables and supports
  `&&`/`||` inside.
- **Run it through ShellCheck:** `shellcheck myscript.sh` (install it from your package
  manager) catches an enormous range of common mistakes. Treat it like a spell-checker
  for shell scripts.

## A complete example: a small backup script

Putting the whole chapter together — arguments, validation, a function, a loop, error
handling, and friendly output:

```bash
#!/usr/bin/env bash
#
# backup.sh — archive a directory into a timestamped .tar.gz
# Usage: ./backup.sh <source-directory> [destination-directory]

set -euo pipefail

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"
}

# --- validate arguments ---
if [[ $# -lt 1 ]]; then
    echo "Usage: $0 <source-directory> [destination-directory]" >&2
    exit 1
fi

source_dir="$1"
dest_dir="${2:-$HOME/backups}"     # default if $2 is unset/empty

if [[ ! -d "$source_dir" ]]; then
    echo "Error: '$source_dir' is not a directory" >&2
    exit 1
fi

# --- prepare ---
mkdir -p "$dest_dir"
timestamp="$(date '+%Y%m%d-%H%M%S')"
base="$(basename "$source_dir")"
archive="$dest_dir/${base}-${timestamp}.tar.gz"

# --- do the work ---
log "Backing up '$source_dir' -> '$archive'"
tar czf "$archive" -C "$(dirname "$source_dir")" "$base"

size="$(du -h "$archive" | cut -f1)"
log "Done. Archive size: $size"

# --- show recent backups ---
log "Recent backups in $dest_dir:"
ls -lht "$dest_dir" | head -n 6
```

Run it:

```bash
chmod +x backup.sh
./backup.sh ~/Documents
./backup.sh ~/Documents /mnt/external/backups
```

Notable techniques in there: `${2:-default}` supplies a fallback when an argument is
missing; `basename`/`dirname` split a path into its last component and its parent;
`tar -C` changes directory before archiving so the archive isn't full of long absolute
paths; and every variable is quoted so paths with spaces still work.

## Where to go next

You now have the whole toolkit. To keep growing:

- **Scheduling:** put scripts on a timer with `cron` (`crontab -e`) or systemd timers,
  so backups and chores run automatically.
- **Read other people's scripts** — your distro is full of them (look in `/usr/bin` for
  files that start with `#!/bin/sh`), and reading is how you pick up idioms.
- **ShellCheck everything**, and read its explanations — it teaches you *why*, not just
  what.
- **Know when to graduate to Python.** Shell is unbeatable for gluing commands
  together; once you're juggling real data structures, parsing, or complex logic, a
  language like Python is the better tool. Knowing both, and when to use which, is the
  mark of someone comfortable on Linux.

## Exercises

1. Write a script that takes a filename as `$1` and prints whether it exists, and if so
   whether it's a file or a directory.
2. Write a `for` loop that renames every `.txt` file in a directory by adding today's
   date to its name (test it in a sandbox first!).
3. Write a script with a `count_lines` function that takes a filename and echoes its
   line count, then call it on a few files.
4. Add `set -euo pipefail` to one of your scripts and deliberately reference an unset
   variable to see `-u` catch it.
5. Adapt the backup script above to also *delete* backups older than 7 days from the
   destination directory (hint: `find "$dest_dir" -name '*.tar.gz' -mtime +7 -delete`).
   Run `find ... -mtime +7` without `-delete` first to confirm what it matches.

---

[← Previous: Networking](09-networking.md) | [Home](README.md)
