# 07 — Process Management

Every running program is a **process**. Linux gives you fine control over them: you
can see what's running, how much CPU and memory each uses, pause and resume them,
change their priority, and stop them when they misbehave. We'll also meet
**systemd**, which manages the long-running *services* (daemons) that keep your
system going.

## What is a process?

When you launch a program, the kernel creates a process and gives it a **PID**
(process ID), a unique number. Processes have:

- a PID, and a **PPID** (the PID of the parent that started them),
- an owner (the user it runs as) — this decides what it's allowed to do,
- a state (running, sleeping, stopped, zombie),
- resources: CPU time, memory, open files.

Processes form a tree: your shell starts programs, which may start their own
children. The very first process (PID 1) is the init system, usually `systemd`.

## Viewing processes

### `ps` — a snapshot

`ps` prints processes at one instant. The most common incantation:

```bash
ps aux            # every process, with user, CPU%, MEM%, command
ps aux | less     # page through it
ps -ef            # another common format (System V style)
ps aux | grep firefox     # find a specific process
ps -u mark        # only processes owned by mark
```

Columns in `ps aux` you'll care about: `USER`, `PID`, `%CPU`, `%MEM`, `STAT` (state),
and `COMMAND`.

### `top` and `htop` — live and interactive

`top` updates continuously, showing the busiest processes. Press `q` to quit, `k` to
kill a process by PID, `M` to sort by memory, `P` to sort by CPU.

```bash
top
```

`htop` is a friendlier, colorful version with mouse support, scrolling, and easy
killing — well worth installing ([Chapter 08](08-package-management.md)):

```bash
htop
```

### `pgrep` — find PIDs by name

```bash
pgrep firefox        # PIDs of processes named firefox
pgrep -a sshd        # ...also showing the full command line
pgrep -u mark python # python processes owned by mark
```

## Signals and killing processes

You don't "force quit" a process directly; you send it a **signal** and let it
respond. The important ones:

| Signal | Number | Meaning |
|--------|--------|---------|
| `SIGTERM` | 15 | Politely ask to terminate (the default). It can clean up first. |
| `SIGINT` | 2 | Interrupt — what `Ctrl-C` sends. |
| `SIGKILL` | 9 | Force kill immediately. Cannot be caught or ignored. |
| `SIGHUP` | 1 | "Hang up" — often used to tell daemons to reload their config. |
| `SIGSTOP` | 19 | Pause the process (like `Ctrl-Z`). |
| `SIGCONT` | 18 | Resume a stopped process. |

### `kill` — send a signal to a PID

```bash
kill 1234            # send SIGTERM (15) — the polite default
kill -15 1234        # the same, explicitly
kill -9 1234         # SIGKILL — last resort when nothing else works
kill -HUP 1234       # tell a daemon to reload its config
```

> **Reach for `SIGTERM` first.** `kill -9` (SIGKILL) gives the process no chance to
> save files, flush buffers, or release locks — it just vanishes. Try a plain `kill`
> and give it a second before escalating to `-9`.

### `pkill` and `killall` — by name

```bash
pkill firefox        # signal all processes matching "firefox"
pkill -9 firefox     # ...forcefully
pkill -u mark        # signal all of mark's processes (careful!)
killall firefox      # similar; matches the exact process name
```

## Foreground, background, and jobs

A command normally runs in the **foreground**, tying up your terminal until it
finishes. You can detach it.

```bash
sleep 300 &          # the & runs it in the BACKGROUND; you get the prompt back
jobs                 # list background/stopped jobs in this shell
fg                    # bring the most recent job back to the foreground
fg %1                 # bring job number 1 to the foreground
bg %1                 # resume a stopped job, but in the background
```

Suspend the foreground process with **`Ctrl-Z`** (sends SIGSTOP), then `bg` to keep
it running in the background or `fg` to resume it in front.

```bash
# started a long task and want your prompt back without killing it:
# press Ctrl-Z   -> [1]+  Stopped    long_task
bg                  # now it keeps running, you keep working
```

### Keeping a process alive after you log out

Background jobs normally die when you close the terminal (they get SIGHUP). To survive
that:

```bash
nohup long_task &           # ignore HUP; output goes to nohup.out
setsid long_task            # detach into its own session
disown %1                   # remove a running job from the shell's job table
```

For anything you'll come back to over many sessions, a **terminal multiplexer** like
`tmux` or `screen` is the standard tool — you start work inside it, detach, log out,
and reattach later with everything still running.

```bash
tmux                 # start a session
# work here...  then press Ctrl-b then d  to detach
tmux attach          # reattach later
```

## Priority: `nice` and `renice`

Linux schedules CPU time by **niceness**, from `-20` (highest priority, "least nice
to others") to `19` (lowest priority). Normal processes start at `0`.

```bash
nice -n 10 ./heavy_job.sh    # start a job at lower priority (won't hog the CPU)
renice -n 5 -p 1234          # change a running process's niceness
```

Lowering a process's priority below 0 (more aggressive) requires `sudo`.

## Memory, uptime, and the kill-of-last-resort

```bash
free -h              # memory and swap usage, human-readable
uptime               # load averages and how long the system has run
vmstat 1             # system stats refreshed every second
```

The three numbers in `uptime`'s "load average" are the average number of processes
wanting CPU over the last 1, 5, and 15 minutes. As a rough guide, compare them to
your CPU core count: a load of `4.0` on a 4-core machine means it's fully busy.

## systemd — managing services

Background services (a web server, SSH, the network stack) are *daemons*. On most
modern distros they're managed by **systemd** through the `systemctl` command. A
managed service is called a **unit**.

```bash
systemctl status sshd            # is the SSH service running? recent logs?
sudo systemctl start  sshd       # start it now
sudo systemctl stop   sshd       # stop it now
sudo systemctl restart sshd      # stop then start
sudo systemctl reload sshd       # reload config without a full restart
sudo systemctl enable sshd       # start automatically at every boot
sudo systemctl disable sshd      # don't start at boot
sudo systemctl enable --now sshd # enable AND start in one go
systemctl is-enabled sshd        # will it start at boot?
systemctl list-units --type=service        # all active services
systemctl list-units --state=failed        # anything that failed
```

> **"start" vs "enable" is the classic confusion.** *start* affects the service
> right now, for this boot. *enable* sets whether it comes up automatically on future
> boots. You usually want both for a service you depend on — hence `enable --now`.

### Reading logs with `journalctl`

systemd captures service logs in its journal:

```bash
journalctl -u sshd               # all logs for the sshd unit
journalctl -u sshd -f            # follow live (like tail -f)
journalctl -u sshd --since today # only today's entries
journalctl -b                    # logs from the current boot
journalctl -p err                # only error-level messages and worse
journalctl -xe                   # recent logs with extra context (handy after a failure)
```

Older or minimal systems keep plain-text logs under `/var/log/` — e.g.
`/var/log/syslog`, `/var/log/messages`, `/var/log/auth.log` — which you read with the
text tools from [Chapter 06](06-text-processing.md):

```bash
sudo tail -f /var/log/syslog
sudo grep "Failed password" /var/log/auth.log
```

## Exercises

1. Run `ps aux | grep <something running>` to find a process and note its PID. Then
   find the same PID with `pgrep`.
2. Start `sleep 200 &` in the background, list it with `jobs`, bring it to the
   foreground with `fg`, suspend it with `Ctrl-Z`, then send it back to the
   background with `bg`. Finally, kill it.
3. Open `top` (or `htop`), sort by memory usage, and identify which program is using
   the most RAM. Quit without killing anything.
4. Check whether the SSH service is enabled and running on your machine with
   `systemctl status sshd` (or `ssh`).
5. Use `journalctl` to view the boot log of the current session, then filter it to
   only error-level messages.

---

[← Previous: Text Processing](06-text-processing.md) | [Home](README.md) | [Next: Package Management →](08-package-management.md)
