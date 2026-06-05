# 03 — File Management

Now that you can move around, let's actually *do* things: create files and folders,
copy and move them, delete them (safely), link them, and bundle them up into
archives. These are the commands you'll use dozens of times a day.

## Creating files and directories

### `touch` — create an empty file (or update its timestamp)

```bash
touch notes.txt              # create an empty file
touch a.txt b.txt c.txt      # create several at once
touch report.txt             # if it already exists, just update its modified time
```

### `mkdir` — make directories

```bash
mkdir projects               # one directory
mkdir docs images src        # several at once
mkdir -p a/b/c/d             # create the whole nested path, no errors if parts exist
```

> The `-p` ("parents") flag is the one you'll reach for most. Without it, `mkdir
> a/b/c` fails unless `a/b` already exists. With it, the whole chain is created.

## Viewing file contents

You don't always need an editor just to *read* a file:

```bash
cat notes.txt        # dump the whole file to the screen
cat -n notes.txt     # ...with line numbers
less notes.txt       # scroll through a long file (q to quit, / to search)
head notes.txt       # first 10 lines
head -n 20 notes.txt # first 20 lines
tail notes.txt       # last 10 lines
tail -n 50 notes.txt # last 50 lines
tail -f app.log      # follow a file live as new lines are appended
```

`tail -f` is invaluable for watching log files in real time. More text tools live in
[Chapter 06](06-text-processing.md).

## Copying: `cp`

```bash
cp file.txt backup.txt           # copy a file to a new name
cp file.txt ~/backups/           # copy into a directory (keeps the name)
cp a.txt b.txt c.txt ~/backups/  # copy several files into a directory
cp -r project/ project-copy/     # copy a directory and everything in it (-r recursive)
cp -i file.txt backup.txt        # interactive: ask before overwriting
cp -v file.txt backup.txt        # verbose: show what's happening
cp -p file.txt copy.txt          # preserve timestamps, ownership, permissions
cp -a source/ dest/              # archive mode: recursive + preserve everything
```

> **Gotcha:** Copying a directory needs `-r` (or `-a`). Plain `cp dir1 dir2` will
> refuse with "omitting directory".

## Moving and renaming: `mv`

`mv` both moves *and* renames — renaming is just moving to a new name in the same
directory:

```bash
mv old.txt new.txt           # rename a file
mv file.txt ~/Documents/     # move a file into a directory
mv *.jpg ~/Pictures/         # move all jpgs (the * is a glob — Chapter 05)
mv project/ ~/code/project/  # move (and/or rename) a directory
mv -i a.txt b.txt            # ask before overwriting
mv -v a.txt ~/archive/       # verbose
```

There's no separate "rename" command for the basics — `mv` is it. (A tool called
`rename` exists for bulk pattern renames, but `mv` covers everyday use.)

## Deleting: `rm` and `rmdir`

This is the one to respect. There is **no recycle bin** on the command line. When
you `rm` something, it's gone.

```bash
rm file.txt              # delete a file
rm a.txt b.txt           # delete several
rm -i file.txt           # ask for confirmation first
rm -r old-project/       # delete a directory and its contents (recursive)
rm -f file.txt           # force: no errors, no prompts (careful)
rm -rf old-project/      # recursive + force — the dangerous one
rmdir empty-dir/         # remove an EMPTY directory only (safer)
```

> **Safety rules for `rm`:**
> - Double-check the path before pressing Enter, especially with `-rf`.
> - **Never run `rm -rf /`** or `rm -rf /*`. They try to delete the entire system.
>   (Modern `rm` refuses `/` by default, but don't rely on it.)
> - Beware of a stray space: `rm -rf / home/mark/junk` deletes `/` *and*
>   `home/mark/junk`. The space after `/` is catastrophic.
> - When unsure, use `-i` to be prompted, or `ls` the same pattern first to see
>   exactly what would match.

A safer habit some people adopt is installing a "trash" tool (e.g. `trash-cli`) that
moves files to a recoverable trash folder instead of destroying them.

## Links: `ln`

A **link** lets one file be reachable from more than one name or path. There are two
kinds.

### Symbolic links (symlinks) — the common one

A symlink is a small pointer file that says "look over there." It can point at files
or directories, across filesystems, and the target can be anywhere.

```bash
ln -s /path/to/real/file shortcut      # create a symlink called "shortcut"
ln -s ~/code/project ~/project         # link a directory
ls -l shortcut                         # shows  shortcut -> /path/to/real/file
```

If the target is deleted or moved, the symlink becomes "dangling" (broken).

### Hard links — same data, two names

A hard link is a second name for the *exact same* underlying data. There's no
"original" — both names are equal, and the data exists until *all* names are removed.

```bash
ln file.txt alias.txt    # alias.txt and file.txt are the same data
```

Hard links can't span filesystems and can't link directories. For day-to-day use,
**you almost always want a symlink** (`ln -s`).

> Symlinks are how a lot of Linux is wired together — for example, managing
> "dotfiles" by symlinking config files from a git repo into `~/.config`, or how
> `/bin` is often just a symlink to `/usr/bin`.

## Archives and compression

### `tar` — bundle many files into one archive

`tar` ("tape archive") packages a directory tree into a single `.tar` file, usually
compressed at the same time. The flags look cryptic but are memorable once you know
them:

| Flag | Meaning |
|------|---------|
| `c` | **c**reate an archive |
| `x` | e**x**tract an archive |
| `t` | lis**t** contents without extracting |
| `f` | the **f**ilename comes next (almost always needed) |
| `v` | **v**erbose — show each file |
| `z` | compress/decompress with **gzip** (`.tar.gz`) |
| `j` | compress/decompress with **bzip2** (`.tar.bz2`) |
| `J` | compress/decompress with **xz** (`.tar.xz`) |

Create an archive:

```bash
tar czf backup.tar.gz project/      # create, gzip, file=backup.tar.gz, from project/
tar cJf backup.tar.xz project/      # same but xz (smaller, slower)
tar czvf backup.tar.gz project/     # add v to watch it work
```

Extract an archive:

```bash
tar xzf backup.tar.gz               # extract here
tar xzf backup.tar.gz -C ~/restore/ # extract into a specific directory
tar xf  backup.tar.xz               # modern tar auto-detects compression
```

List without extracting (always smart before extracting something you didn't make):

```bash
tar tzf backup.tar.gz
```

> **Mnemonics:** "**c**reate" vs "e**x**tract"; the **f** always points at the
> **f**ile. A common phrase for creating is "**c**ompress **z**ee **f**iles" → `czf`,
> and for extracting "e**x**tract **z**ee **f**iles" → `xzf`.

### Single-file compression

```bash
gzip big.log          # compresses to big.log.gz (removes the original)
gunzip big.log.gz     # decompresses back to big.log
zip -r site.zip site/ # create a .zip (cross-platform friendly)
unzip site.zip        # extract a .zip
unzip -l site.zip     # list a zip's contents
```

## Comparing and a few extras

```bash
diff a.txt b.txt        # show line-by-line differences between two files
diff -u a.txt b.txt     # unified format (the kind git uses)
wc -l notes.txt         # count lines (also -w words, -c bytes)
cp --backup=numbered f g# keep numbered backups when overwriting
```

## Exercises

1. Make a directory `~/sandbox`, then inside it create the nested path
   `a/b/c` with a single command.
2. Create three empty files in `~/sandbox/a`, copy them all into `~/sandbox/b`, then
   rename one of the copies.
3. Create a symlink in your home directory that points at `~/sandbox`. Confirm with
   `ls -l` that it shows the `->` arrow.
4. Archive `~/sandbox` into `sandbox.tar.gz`, then list its contents *without*
   extracting.
5. Carefully delete the `~/sandbox/a/b/c` directory and everything under it, then
   verify it's gone. (Use `ls` to double-check your target before any `rm -r`.)

---

[← Previous: The Filesystem & Navigation](02-filesystem-and-navigation.md) | [Home](README.md) | [Next: Users & Permissions →](04-users-and-permissions.md)
