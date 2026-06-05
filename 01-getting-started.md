# 01 — Getting Started

This chapter answers the "what is this thing and how do I talk to it" questions:
what Linux actually is, how distributions differ, what the terminal and shell are,
and — most importantly — how to get help when you're stuck.

## What is Linux?

Strictly speaking, **Linux is a kernel**: the core program that talks to your
hardware, manages memory, schedules processes, and handles files. The kernel by
itself isn't usable. What people call "a Linux system" is the kernel bundled with
a large collection of software — a shell, core utilities, libraries, a package
manager, and usually a desktop environment.

That bundle is called a **distribution** (or *distro*). The kernel is the same idea
everywhere; the distro is the personality around it.

### The pieces of a typical system

| Layer | What it does | Examples |
|-------|--------------|----------|
| Kernel | Talks to hardware, manages resources | Linux |
| Core utilities | Basic commands (`ls`, `cp`, `cat`...) | GNU coreutils, busybox |
| Shell | Interprets your typed commands | bash, zsh, fish |
| Init / service manager | Boots the system, runs services | systemd, OpenRC, runit |
| Package manager | Installs and updates software | apt, dnf, pacman |
| Desktop (optional) | Graphical environment | GNOME, KDE, a tiling WM |

You can run Linux with no graphical desktop at all — that's normal for servers, and
it's where the command line really shines.

## Choosing a distribution

There's no single "best" distro; there's the one that fits how you want to work.

| Distro | Family | Good for |
|--------|--------|----------|
| **Ubuntu** | Debian | Beginners, huge community, lots of guides |
| **Debian** | Debian | Stability, servers, "it just keeps working" |
| **Linux Mint** | Debian/Ubuntu | A friendly desktop out of the box |
| **Fedora** | Red Hat | Recent software, sane defaults, developers |
| **Arch Linux** | Independent | Learning how everything fits together, full control |
| **openSUSE** | Independent | Polished tooling (`zypper`, YaST), Tumbleweed rolling release |

Two release models you'll hear about:

- **Fixed/point release** (Debian, Ubuntu LTS, Fedora): big versioned releases every
  so often. More predictable.
- **Rolling release** (Arch, openSUSE Tumbleweed): you continuously get the latest
  packages. More current, slightly more maintenance.

> **Tip:** If you're brand new and just want it to work, start with Ubuntu or Mint.
> If you want to *understand* Linux deeply, Arch's setup process and
> [wiki](https://wiki.archlinux.org/) are an incredible teacher — but expect to do
> more reading.

## The terminal and the shell

These two words get used interchangeably but they're different things:

- A **terminal** (or *terminal emulator*) is the window that shows text and accepts
  your keystrokes. Examples: GNOME Terminal, Konsole, Alacritty, kitty.
- A **shell** is the program running *inside* the terminal that reads what you type,
  runs it, and prints the result. The most common is **Bash**. Others include
  **Zsh** (very popular, lots of plugins) and **Fish** (user-friendly defaults).

When you open a terminal you'll see a **prompt**, something like:

```text
user@hostname:~$
```

Reading left to right: your username, the machine's hostname, your current directory
(`~` means your home directory), and a `$` indicating you're a normal user. If you
see `#` instead, you're running as **root** (the administrator) — be careful.

To find out which shell you're running:

```bash
echo "$SHELL"
```

## Your first commands

Type each of these and press Enter. Nothing here can hurt anything.

```bash
whoami        # print your username
hostname      # the name of this machine
date          # current date and time
pwd           # "print working directory" — where am I?
ls            # list files in the current directory
uname -a      # kernel name, version, architecture
uptime        # how long the system has been running
clear         # clear the screen (Ctrl-L does the same)
```

A command can take **options** (flags) and **arguments**:

```bash
ls -l -a /etc
#  │  │  │   └── argument: the directory to list
#  │  │  └────── option: include hidden files
#  │  └───────── option: long, detailed format
#  └──────────── the command
```

Short options can usually be combined: `ls -la` is the same as `ls -l -a`. Many
commands also have long options: `ls --all` instead of `ls -a`.

## Getting help — the most important skill

You will never memorize everything, and you don't need to. What you need is to be
good at *finding answers*. Linux ships its own documentation.

### `man` — the manual

Almost every command has a manual page:

```bash
man ls
```

Navigate with the arrow keys or `Space` (page down), `b` (page up), `/word` to
search, `n` for the next match, and `q` to quit. The pages are dense; the most
useful sections are usually **SYNOPSIS** (how to call it), the option list, and
**EXAMPLES** at the bottom.

Manuals are split into numbered sections. Section 1 is user commands, 5 is file
formats, 8 is admin commands. Sometimes a name exists in more than one:

```bash
man 5 passwd     # the /etc/passwd file format
man 1 passwd     # the passwd command
```

### `--help` — the quick version

Faster than `man` for a reminder of the options:

```bash
ls --help
grep --help
```

### `apropos` and `whatis`

Forgot the name of a command but know what it does? Search the manual descriptions:

```bash
apropos "copy files"
whatis ls
```

### `type` and `which` — what *is* this command?

```bash
type ls       # is it a builtin, alias, or program?
which python  # full path to the program that will run
```

### `tldr` — examples, not essays (optional but great)

Many people install `tldr`, a community project that gives you a handful of common
examples instead of a full manual. You'll usually install it via your package
manager (Chapter 08) or `npm`:

```bash
tldr tar
```

## Surviving the terminal

A few keystrokes that will save you constantly:

| Key | What it does |
|-----|--------------|
| `Tab` | Autocomplete a command or filename (press twice to list options) |
| `↑` / `↓` | Cycle through previous commands |
| `Ctrl-C` | Cancel the currently running command |
| `Ctrl-D` | Send end-of-input (also logs out of a shell) |
| `Ctrl-L` | Clear the screen |
| `Ctrl-A` / `Ctrl-E` | Jump to start / end of the line |
| `Ctrl-U` / `Ctrl-K` | Delete to start / end of the line |
| `Ctrl-R` | Search your command history as you type |

> **Tab completion is not optional.** Get in the habit of pressing `Tab` constantly.
> It's faster and prevents typos in long filenames and paths.

## Exercises

1. Open a terminal and identify your username, hostname, and current shell.
2. Use `man` to find out what the `-h` option does for `ls`. (Hint: human-readable.)
   Then run `ls -lh` somewhere with files in it.
3. Use `apropos` to find a command related to "disk usage".
4. Press `Ctrl-R` and type a few letters of a command you ran earlier. Watch it find it.
5. Run `uname -a` and identify your kernel version and CPU architecture.

---

[Home](README.md) | [Next: The Filesystem & Navigation →](02-filesystem-and-navigation.md)
