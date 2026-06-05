# 04 — Users & Permissions

Linux is a multi-user system to its core. Every file is owned by someone, every
process runs as someone, and what you're allowed to do is decided by *permissions*.
This chapter demystifies the `rwx` you've seen in `ls -l`, plus `chmod`, `chown`,
and the all-important `sudo`.

## Users, groups, and root

Three kinds of accounts exist:

- **Regular users** — people like you, with a home directory and limited powers.
- **System/service accounts** — owned by software (the web server runs as `www-data`,
  etc.), usually with no login shell.
- **root** — the superuser, UID 0. Root can do *anything*: read any file, kill any
  process, delete the whole system. With great power comes great ability to wreck
  things, which is why you don't browse the web or run day-to-day work as root.

Every user belongs to one or more **groups**. Groups let you grant permissions to a
set of people at once (e.g. everyone in the `developers` group can write to a shared
folder).

Useful identity commands:

```bash
whoami            # your username
id                # your UID, primary group, and all groups
id mark           # the same for another user
groups            # groups you belong to
who               # who is logged in right now
```

Where this information lives (you can read these files):

```bash
cat /etc/passwd   # one line per user account
cat /etc/group    # one line per group
# (password hashes live in /etc/shadow, readable only by root)
```

A line in `/etc/passwd` looks like:

```text
mark:x:1000:1000:Mark:/home/mark:/bin/bash
 │   │  │    │    │      │          └── login shell
 │   │  │    │    │      └── home directory
 │   │  │    │    └── comment / full name
 │   │  │    └── primary group ID (GID)
 │   │  └── user ID (UID); regular users usually start at 1000
 │   └── 'x' = password is in /etc/shadow
 └── username
```

## Reading permissions

Recall the start of an `ls -l` line:

```text
-rwxr-xr--
```

The first character is the **type** (`-` file, `d` directory, `l` symlink). The
remaining nine characters are three groups of three:

```text
 -    rwx      r-x      r--
type  owner    group    others
```

Each group has three slots: **r**ead, **w**rite, e**x**ecute. A letter means the
permission is granted; a `-` means it isn't.

| Symbol | On a file | On a directory |
|--------|-----------|----------------|
| `r` (read) | View its contents | List its entries (`ls`) |
| `w` (write) | Modify its contents | Create/delete/rename entries inside it |
| `x` (execute) | Run it as a program | Enter it / access things inside (`cd`) |

> **Directory permissions trip people up.** To `cd` into a directory you need `x`
> on it. To *list* its names you need `r`. To create or delete files inside it you
> need `w` **and** `x` on the directory — not write permission on the files
> themselves. A read-only file in a writable directory can still be deleted.

So `-rwxr-xr--` means: it's a file; the owner can read/write/execute; the group can
read and execute; others can only read.

## Permissions as numbers (octal)

The same permissions are often written as three digits. Each permission has a value:

| Permission | Value |
|------------|-------|
| read (`r`) | 4 |
| write (`w`) | 2 |
| execute (`x`) | 1 |

Add them up per group to get a digit (0–7):

| Digit | Means | Letters |
|-------|-------|---------|
| 7 | rwx | read + write + execute |
| 6 | rw- | read + write |
| 5 | r-x | read + execute |
| 4 | r-- | read only |
| 0 | --- | nothing |

So:

- `rwxr-xr--` → owner 7, group 5, others 4 → **754**
- `rw-r--r--` → **644** (a typical file)
- `rwxr-xr-x` → **755** (a typical program or directory)
- `rw-------` → **600** (private file, only you can read/write)
- `rwx------` → **700** (private directory)

## Changing permissions: `chmod`

There are two ways to use `chmod`: symbolic and numeric.

### Symbolic mode — adjust specific bits

Format: `who` + `operation` + `permissions`, where *who* is `u` (user/owner),
`g` (group), `o` (others), or `a` (all), and *operation* is `+` (add), `-` (remove),
or `=` (set exactly).

```bash
chmod +x script.sh       # make executable (for everyone)
chmod u+x script.sh      # executable for the owner only
chmod g-w file.txt       # remove write from the group
chmod o-rwx secret.txt   # remove all access for others
chmod u=rw,go=r file.txt # owner rw, group & others r  (this is 644)
chmod a+r public.txt     # everyone can read
chmod -R u+w project/    # recurse into a directory tree
```

### Numeric mode — set everything at once

```bash
chmod 644 file.txt       # rw-r--r--  (normal file)
chmod 600 secret.txt     # rw-------  (private file)
chmod 755 script.sh      # rwxr-xr-x  (program or directory)
chmod 700 ~/.ssh         # rwx------  (private directory)
chmod -R 755 website/    # apply recursively
```

> **Tip:** `chmod +x` is what you run to turn a script into something you can launch
> with `./script.sh`. If you get "Permission denied" running your own script, this
> is almost always why.

## Changing ownership: `chown` and `chgrp`

Only root can give a file away to another user, so these usually need `sudo`.

```bash
sudo chown mark file.txt            # change the owner
sudo chown mark:developers file.txt # change owner AND group
sudo chgrp developers file.txt      # change only the group
sudo chown -R mark:mark ~/project   # recurse through a directory tree
```

## `umask` — default permissions for new files

When you create a file, it doesn't get `777`. The **umask** subtracts permissions
from the maximum. A typical umask of `022` means new directories are `755` and new
files `644` (files lose execute by default).

```bash
umask          # show the current mask, e.g. 0022
umask 077      # make new files private to you (600 / 700)
```

This is usually left at the distro default; it's good to know it exists.

## Special permission bits

Beyond `rwx`, three special bits show up occasionally:

- **setuid** (`s` in the owner's execute slot): a program runs with the file
  *owner's* privileges, not yours. `passwd` uses this so you can update your own
  password (stored in a root-only file) without being root. `chmod u+s` or a leading
  `4` (e.g. `4755`).
- **setgid** (`s` in the group slot): on a directory, new files inherit the
  directory's group — handy for shared project folders. `chmod g+s` or leading `2`.
- **sticky bit** (`t`): on a directory, users can only delete *their own* files even
  if the directory is world-writable. This is why `/tmp` is shared but you can't
  delete other people's temp files. `chmod +t` or leading `1`.

```bash
ls -ld /tmp        # note the trailing 't': drwxrwxrwt
chmod 2775 shared/ # setgid directory for a team
```

## `sudo` — doing admin tasks safely

Rather than logging in as root, you run individual commands with **`sudo`** ("super
user do"). It runs one command as root after checking you're allowed to (and usually
asking for *your* password):

```bash
sudo apt update                 # run a package update as root
sudo systemctl restart sshd     # restart a service
sudo nano /etc/hosts            # edit a protected file
sudo -i                         # start an interactive root shell (use sparingly)
sudo -u www-data whoami         # run a command as a *different* user
```

Who is allowed to use `sudo` is configured in `/etc/sudoers`. **Never edit that file
directly** — use `sudo visudo`, which checks your syntax before saving so you don't
lock yourself out.

> **Habits that keep you safe:**
> - Prefer `sudo <command>` over a full root shell. It limits the blast radius and
>   leaves a log of what you did.
> - Read the command before you run it with `sudo`, especially if you copied it from
>   the internet.
> - On many distros, membership in a group like `sudo` (Debian/Ubuntu) or `wheel`
>   (Fedora/Arch) is what grants the ability to use `sudo`.

## Exercises

1. Run `id` and list every group you belong to. Which one is your primary group?
2. Create a file, then use numeric `chmod` to make it `600`. Confirm with `ls -l`
   that it shows `rw-------`.
3. Write a one-line script (`echo 'echo hi' > hi.sh`), try to run it with `./hi.sh`
   (it should fail), then `chmod +x` it and run it successfully.
4. Run `ls -ld /tmp` and identify the sticky bit. Explain in your own words why it's
   there.
5. Look at `/etc/passwd` and find your own line. Identify your UID, home directory,
   and login shell.

---

[← Previous: File Management](03-file-management.md) | [Home](README.md) | [Next: The Shell & Bash →](05-the-shell-and-bash.md)
