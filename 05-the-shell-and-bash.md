# 05 — The Shell & Bash

The shell is more than a place to type commands — it's a small programming
environment with variables, wildcards, and ways to wire commands together. Master
these and you stop using the computer one command at a time and start *composing*.
We'll use **Bash**, the most common shell, but most of this applies to Zsh too.

## What the shell does

When you press Enter, the shell:

1. **Expands** the line — replaces `~`, `*`, `$VAR`, `$(...)`, etc.
2. **Parses** it into a command, its options, and arguments.
3. **Runs** it — either a builtin (handled by the shell itself) or an external
   program found on your `PATH`.
4. **Reports** the result and shows you a fresh prompt.

Understanding that order explains a lot of "why did it do that?" surprises.

## Variables

Set a variable with `name=value` — **no spaces around the `=`**. Read it back with a
leading `$`:

```bash
name="Mark"
echo "Hello, $name"          # Hello, Mark
echo "Hello, ${name}!"       # braces let you glue text on: "Mark!"
greeting="Hi $name"          # variables can contain other variables' values
```

```bash
count=5
echo "$count items"
```

### Environment variables

A plain variable lives only in your current shell. To pass it to programs you launch,
**export** it into the environment:

```bash
export EDITOR=nano           # programs that respect $EDITOR will now use nano
export PATH="$HOME/.local/bin:$PATH"   # add a directory to your PATH
printenv                     # list all environment variables
echo "$HOME"                 # your home directory
echo "$USER"                 # your username
echo "$PATH"                 # the search path for commands
```

`PATH` is special: it's a colon-separated list of directories the shell searches for
programs. When you type `ls`, the shell looks through `PATH` until it finds an
executable called `ls`. That's why a freshly written `script.sh` needs `./script.sh`
(an explicit path) unless its directory is on your `PATH`.

### Command substitution

Capture the *output* of a command into a variable or onto a command line with
`$(...)`:

```bash
today=$(date +%Y-%m-%d)
echo "Today is $today"

files=$(ls | wc -l)
echo "There are $files items here"

echo "Kernel: $(uname -r)"
```

(You may also see backticks `` `...` `` for this — `$(...)` is preferred because it
nests cleanly.)

## Quoting — when and why

Quoting controls how the shell treats spaces and special characters.

- **Double quotes** `"..."` — keep text together as one argument, but still expand
  variables and `$(...)`:

  ```bash
  echo "Home is $HOME"     # Home is /home/mark
  rm "my notes.txt"        # one filename with a space, not two arguments
  ```

- **Single quotes** `'...'` — completely literal; *nothing* is expanded:

  ```bash
  echo '$HOME stays as text'   # $HOME stays as text
  ```

- **No quotes** — the shell splits on spaces and expands everything.

> **Rule of thumb:** Quote your variables. Writing `rm $file` breaks if `$file`
> contains a space; `rm "$file"` is safe. When in doubt, double-quote.

## Globbing (wildcards)

Before running a command, the shell expands wildcard patterns into matching
filenames. This is *globbing*, and it's done by the shell, not the command.

| Pattern | Matches |
|---------|---------|
| `*` | any number of characters (including none) |
| `?` | exactly one character |
| `[abc]` | one character: a, b, or c |
| `[a-z]` | one character in the range a–z |
| `[!abc]` | one character that is *not* a, b, or c |
| `{jpg,png}` | brace expansion: each listed option |

```bash
ls *.txt              # everything ending in .txt
ls report?.md         # report1.md, reportA.md, but not report10.md
ls [A-C]*             # files starting with A, B, or C
rm *.tmp              # delete all .tmp files (look before you leap!)
cp image.{jpg,png} ~/ # expands to: cp image.jpg image.png ~/
mkdir test{1,2,3}     # creates test1 test2 test3
echo {1..10}          # 1 2 3 4 5 6 7 8 9 10
echo file{01..03}.txt # file01.txt file02.txt file03.txt
```

> **Preview before destroying.** Before `rm *.tmp`, run `ls *.tmp` to see exactly
> what the glob matches. The shell expands it the same way both times.

## Redirection — controlling input and output

Every program has three default streams:

- **stdin** (0) — input
- **stdout** (1) — normal output
- **stderr** (2) — error messages

You can redirect them to and from files:

```bash
echo "hello" > file.txt       # write stdout to file.txt (OVERWRITES it)
echo "more"  >> file.txt      # APPEND stdout to file.txt
sort < names.txt              # feed file.txt to a program's stdin
command 2> errors.log         # send only errors to a file
command > out.log 2>&1        # send both stdout and stderr to out.log
command &> all.log            # shorthand for the same (Bash)
command 2>/dev/null           # discard error messages
command >/dev/null 2>&1       # discard everything (run silently)
```

`/dev/null` is the "black hole" — anything written to it disappears. It's how you
silence output you don't care about.

> **`>` clobbers.** `echo x > important.txt` replaces the file's entire contents
> instantly. Use `>>` to add to the end. (Bash has a `set -o noclobber` option that
> makes `>` refuse to overwrite an existing file, if you want a safety net.)

## Pipes — the heart of the command line

A **pipe** `|` connects one program's stdout to the next program's stdin. This lets
you build powerful one-liners by chaining simple tools — the Unix philosophy in
action.

```bash
ls -l | less                       # page through a long listing
cat access.log | grep "404"        # show only lines containing 404
ps aux | grep firefox              # find firefox processes
history | grep ssh                 # find past ssh commands
ls | wc -l                         # count items in a directory
cat names.txt | sort | uniq        # sort and de-duplicate
du -h * | sort -h | tail -5        # the 5 biggest items here
```

Read a pipeline left to right as "do this, then feed it to that, then to that." The
text-processing tools in [Chapter 06](06-text-processing.md) are designed to be the
links in these chains.

## Combining commands

```bash
cmd1 ; cmd2      # run cmd1, then cmd2 (regardless of success)
cmd1 && cmd2     # run cmd2 ONLY if cmd1 succeeded (exit code 0)
cmd1 || cmd2     # run cmd2 ONLY if cmd1 FAILED
cmd1 &           # run cmd1 in the background (see Chapter 07)
```

```bash
mkdir build && cd build          # only cd if the mkdir worked
ping -c1 host >/dev/null && echo "up" || echo "down"
```

The exit code of the last command is in `$?` — `0` means success, anything else is
an error:

```bash
ls /nonexistent
echo $?          # prints a non-zero number
```

## Command history

Bash remembers what you've typed, saved in `~/.bash_history`:

```bash
history             # numbered list of past commands
history 20          # last 20
!!                  # re-run the previous command
sudo !!             # re-run the previous command with sudo (very handy)
!123                # re-run command number 123 from history
!ssh                # re-run the most recent command starting with "ssh"
```

`Ctrl-R` does an interactive reverse search — start typing and it finds the most
recent match. Press `Ctrl-R` again to step back further.

## Aliases — shortcuts for commands you type a lot

```bash
alias ll='ls -lah'           # now `ll` runs `ls -lah`
alias gs='git status'
alias ..='cd ..'
alias grep='grep --color=auto'
alias                        # list all current aliases
unalias ll                   # remove an alias
```

Aliases defined at the prompt vanish when you close the shell. To keep them, add them
to your config file (below).

## Your shell config

When Bash starts an interactive session it reads startup files. The one you'll edit
most is **`~/.bashrc`**. Put your aliases, exports, and prompt tweaks there:

```bash
# ~/.bashrc
export EDITOR=nano
export PATH="$HOME/.local/bin:$PATH"

alias ll='ls -lah'
alias ..='cd ..'

# a simple custom prompt
PS1='\u@\h:\w\$ '
```

After editing, reload it without logging out:

```bash
source ~/.bashrc      # or: . ~/.bashrc
```

> Zsh users edit `~/.zshrc` instead; the syntax for variables, aliases, and exports
> is nearly identical. (The login-shell file `~/.bash_profile` / `~/.profile` is read
> once at login and is where you set things meant for the whole session.)

## Exercises

1. Set a variable `me="$(whoami)"` and echo a sentence that includes it.
2. Add a directory to your `PATH` for the current session with
   `export PATH="$HOME/bin:$PATH"`, then `echo $PATH` to confirm it's at the front.
3. Run `ls *.md | wc -l` in this repo's folder. Then build a pipeline that prints
   only the *names* of `.md` files sorted alphabetically.
4. Use redirection to save the output of `date` into a file, then *append* the output
   of `uname -a` to the same file. Check the result with `cat`.
5. Add an alias `ll='ls -lah'` to your `~/.bashrc`, reload it with `source`, and use
   it.

---

[← Previous: Users & Permissions](04-users-and-permissions.md) | [Home](README.md) | [Next: Text Processing →](06-text-processing.md)
