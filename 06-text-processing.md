# 06 — Text Processing

On Linux, almost everything is text: config files, logs, command output, data. A
handful of small, sharp tools — `grep`, `sed`, `awk`, `cut`, `sort`, and friends —
let you search, filter, and reshape that text. Wired together with pipes
([Chapter 05](05-the-shell-and-bash.md)), they're astonishingly powerful.

We'll use a sample file in several examples. Create it so you can follow along:

```bash
cat > people.txt <<'EOF'
Alice,30,London,Engineer
Bob,25,Paris,Designer
Carol,35,London,Manager
Dave,28,Berlin,Engineer
Eve,42,Paris,Director
EOF
```

The `<<'EOF' ... EOF` is a *here-document* — everything between the markers is fed in
as input. More on those in [Chapter 10](10-shell-scripting.md).

## Viewing and counting

Quick refreshers from earlier chapters, plus a couple more:

```bash
cat people.txt          # whole file
head -n 2 people.txt    # first 2 lines
tail -n 2 people.txt    # last 2 lines
wc people.txt           # lines, words, bytes
wc -l people.txt        # just the line count
nl people.txt           # number the lines
tac people.txt          # print lines in reverse order
```

## `grep` — search for patterns

`grep` prints lines that match a pattern. It's probably the tool you'll use most.

```bash
grep "London" people.txt      # lines containing London
grep -i "alice" people.txt    # case-insensitive
grep -v "London" people.txt   # INVERT: lines NOT containing London
grep -c "Engineer" people.txt # count matching lines
grep -n "Paris" people.txt    # show line numbers
grep -w "Eve" people.txt      # match the whole word only
grep -o "London" people.txt   # print only the matching part
```

Searching across many files and directories:

```bash
grep -r "TODO" .                 # recursively search everything under here
grep -rn "password" /etc 2>/dev/null   # recursive + line numbers, hide errors
grep -rl "import torch" ~/code   # list only the FILE NAMES that match
```

In a pipe, `grep` filters another command's output:

```bash
ps aux | grep python             # processes mentioning python
ls -l | grep "^d"                # only directories (lines starting with d)
history | grep git               # past git commands
```

### Regular expressions

`grep`'s patterns are *regular expressions* (regex). With `-E` you get the extended
syntax, which is friendlier:

| Pattern | Matches |
|---------|---------|
| `^abc` | a line that *starts* with `abc` |
| `abc$` | a line that *ends* with `abc` |
| `.` | any single character |
| `a*` | zero or more `a`s |
| `a+` | one or more `a`s (needs `-E`) |
| `a?` | zero or one `a` (needs `-E`) |
| `[0-9]` | any digit |
| `(cat|dog)` | "cat" or "dog" (needs `-E`) |
| `\.` | a literal dot |

```bash
grep -E "^(Alice|Bob)" people.txt   # lines starting with Alice or Bob
grep -E "[0-9]{2}" people.txt       # lines containing two digits in a row
grep -E "Engineer$" people.txt      # lines ending in Engineer
```

> `egrep` is an old alias for `grep -E`. There's also `fgrep`/`grep -F` for fixed
> strings (no regex) when you want to match special characters literally and fast.

## `cut` — pull out columns

`cut` slices each line by a delimiter or by character position. Our file is
comma-separated:

```bash
cut -d',' -f1 people.txt        # field 1 (names): -d delimiter, -f field
cut -d',' -f1,3 people.txt      # fields 1 and 3 (name, city)
cut -d',' -f2- people.txt       # field 2 to the end
cut -c1-5 people.txt            # characters 1 through 5 of each line
```

## `sort` and `uniq` — order and deduplicate

```bash
sort people.txt                 # sort lines alphabetically
sort -r people.txt              # reverse order
sort -t',' -k2 -n people.txt    # sort by field 2 (age), numerically
sort -t',' -k3 people.txt       # sort by city (field 3)
```

`uniq` removes *adjacent* duplicate lines, so you almost always `sort` first:

```bash
cut -d',' -f3 people.txt | sort | uniq        # unique cities
cut -d',' -f3 people.txt | sort | uniq -c      # ...with counts
cut -d',' -f4 people.txt | sort | uniq -c | sort -rn   # roles by frequency
```

That last pipeline — *extract a column, sort, count uniques, sort by count* — is a
classic for answering "what are the most common X?" from any data or log.

## `tr` — translate or delete characters

```bash
echo "hello" | tr 'a-z' 'A-Z'       # HELLO  (uppercase)
echo "Hello World" | tr ' ' '_'     # Hello_World
echo "a1b2c3" | tr -d '0-9'         # abc  (delete digits)
cat people.txt | tr ',' '\t'        # turn commas into tabs
echo "too    many   spaces" | tr -s ' '   # squeeze repeats into one
```

## `sed` — the stream editor

`sed` transforms text as it streams through. Its bread and butter is
**substitution** with `s/pattern/replacement/`:

```bash
sed 's/London/LONDON/' people.txt       # replace first London on each line
sed 's/o/0/g' people.txt                # g = replace ALL on each line
sed 's/Engineer/Developer/g' people.txt # swap a word everywhere
echo "  trim me  " | sed 's/^ *//;s/ *$//'   # strip leading/trailing spaces
```

By default `sed` prints to stdout and leaves the file unchanged. To edit a file in
place, use `-i` (make a backup until you trust it):

```bash
sed -i.bak 's/London/LONDON/g' people.txt   # edits the file; keeps people.txt.bak
```

Other `sed` tricks:

```bash
sed -n '2,4p' people.txt        # print only lines 2–4 (-n = quiet)
sed '3d' people.txt             # delete line 3 from the output
sed '/Paris/d' people.txt       # delete every line matching Paris
sed -n '$=' people.txt          # print the line count (like wc -l)
```

> **Quote your `sed` scripts** in single quotes so the shell doesn't expand `$`, `*`,
> etc. before `sed` sees them.

## `awk` — a tiny language for columns

`awk` reads input line by line, splits each line into fields (`$1`, `$2`, …), and runs
your program for each line. It shines on columnar data.

```bash
awk -F',' '{print $1}' people.txt          # field 1 (-F sets the separator)
awk -F',' '{print $1, $3}' people.txt      # name and city, space-separated
awk -F',' '{print $4 ": " $1}' people.txt  # "Engineer: Alice"
```

`$0` is the whole line; `NF` is the number of fields; `NR` is the current line number:

```bash
awk -F',' '{print NR": "$0}' people.txt    # number each line
awk -F',' 'NF==4' people.txt               # only lines with exactly 4 fields
```

Filtering with conditions and doing math:

```bash
awk -F',' '$2 > 30' people.txt                 # people older than 30 (field 2)
awk -F',' '$3 == "London"' people.txt          # only Londoners
awk -F',' '{ sum += $2 } END { print sum }' people.txt   # total of all ages
awk -F',' '{ sum += $2 } END { print sum/NR }' people.txt # average age
awk -F',' '$2 > 30 { print $1 }' people.txt    # names of people over 30
```

The `END { ... }` block runs once after all lines — perfect for totals. There's a
matching `BEGIN { ... }` that runs before the first line (good for printing headers
or setting variables).

> **When to reach for which:** `grep` to *find* lines, `cut` to grab simple columns,
> `sort`/`uniq` to order and tally, `sed` to *edit* text, and `awk` when you need
> per-column logic or arithmetic. Most real tasks combine several with pipes.

## `find ... -exec` and `xargs` — act on search results

Tie searching to action. To run a command on every file `find` turns up:

```bash
find . -name "*.tmp" -exec rm {} \;        # delete each match ({} = the file)
find . -name "*.log" -exec gzip {} \;      # compress each log
find . -name "*.py" -exec grep -l "main" {} \;  # which .py files mention main
```

`xargs` does the same idea by building command lines from piped input, and is often
faster because it batches arguments:

```bash
find . -name "*.tmp" | xargs rm
grep -rl "TODO" . | xargs wc -l            # count lines in all files with TODOs
```

When filenames might contain spaces or newlines, make both sides null-delimited:

```bash
find . -name "*.tmp" -print0 | xargs -0 rm
```

## A realistic example

"What are the five most common IP addresses hitting my web server, with counts?"

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -5
```

Reading it: grab the first field (the IP) from each log line, sort so identical IPs
group together, count each unique IP (`uniq -c`), sort those counts highest-first
(`sort -rn`), and keep the top five. No script, no extra software — just composed
tools.

## Exercises

Using `people.txt` from the top of this chapter:

1. Print only the names of everyone in London.
2. Count how many distinct cities appear, and how many people are in each.
3. Use `awk` to print the average age of everyone in the file.
4. Use `sed` to change every occurrence of "Engineer" to "Developer", writing the
   result to a new file `people2.txt` (don't modify the original).
5. Build one pipeline that prints job roles sorted from most common to least common,
   each with its count.

---

[← Previous: The Shell & Bash](05-the-shell-and-bash.md) | [Home](README.md) | [Next: Process Management →](07-process-management.md)
