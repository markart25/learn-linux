# 09 — Networking

Linux runs most of the internet, so its networking tools are excellent. This chapter
covers checking your connection, looking up DNS, testing reachability, inspecting open
ports, fetching files, connecting to remote machines over SSH, copying files across the
network, and the basics of firewalls.

## A quick mental model

To talk to another machine you need:

- an **IP address** (e.g. `192.168.1.42` for IPv4, or an IPv6 address) — the machine's
  numeric address on a network,
- a **port** (e.g. 22 for SSH, 80 for HTTP, 443 for HTTPS) — which *service* on that
  machine,
- usually a **hostname** (`example.com`) that **DNS** translates into an IP for you,
- a route out: your machine sends traffic to a **gateway** (your router), which
  forwards it onward.

## Inspecting your own network: `ip`

The modern, do-everything tool is `ip` (it replaces the old `ifconfig`, `route`, and
`arp`).

```bash
ip addr                  # show all interfaces and their IP addresses (short: ip a)
ip -br addr              # a brief, readable summary
ip link                  # network interfaces and whether they're UP
ip route                 # the routing table; "default via ..." is your gateway
ip route get 1.1.1.1     # which interface/route would reach this address?
```

Reading `ip addr`: you'll typically see `lo` (loopback, always `127.0.0.1`) and one or
more real interfaces like `eth0`/`enp3s0` (wired) or `wlan0`/`wlp2s0` (Wi-Fi). The
`inet` line shows the IPv4 address and its subnet (e.g. `/24`).

Hostname and DNS settings:

```bash
hostname                 # this machine's name
hostnamectl              # detailed hostname/OS info (systemd systems)
cat /etc/resolv.conf     # which DNS servers your system uses
cat /etc/hosts           # static name→IP overrides, checked before DNS
```

> `/etc/hosts` is a local override file. Adding a line like `127.0.0.1 myapp.test`
> makes that name resolve locally — useful for development and testing.

## Is it reachable? `ping`, `traceroute`, `mtr`

```bash
ping example.com         # send packets and measure round-trip time (Ctrl-C to stop)
ping -c 4 example.com    # send exactly 4 and stop
ping 8.8.8.8             # ping an IP directly (tests routing without needing DNS)
```

> A classic diagnostic: if `ping 8.8.8.8` works but `ping example.com` fails, your
> *internet* is fine but **DNS** is broken — look at `/etc/resolv.conf`.

Trace the path packets take, hop by hop:

```bash
traceroute example.com   # each router along the way (may need installing)
mtr example.com          # live, continuously-updating traceroute + ping (great tool)
```

## DNS lookups: `dig` and `host`

```bash
dig example.com          # full DNS query/answer (from bind/dnsutils)
dig +short example.com   # just the answer
dig example.com MX       # mail server records
dig example.com AAAA     # IPv6 address
dig @1.1.1.1 example.com # query a specific DNS server
host example.com         # simpler, friendlier output
nslookup example.com     # the classic, still-around tool
```

## What's listening here? `ss`

`ss` ("socket statistics") shows network connections and listening ports. It replaces
the old `netstat`.

```bash
ss -tuln                 # listening TCP+UDP ports, numeric (don't resolve names)
#  │└┴┴┴── t=TCP u=UDP l=listening n=numeric
ss -tulpn                # ...also show which PROCESS owns each port (needs sudo)
ss -t state established  # current established TCP connections
ss -tn dst :443          # connections to port 443
```

This is how you answer "what's running a server on my machine?" and "is port 8080
actually open?"

## Fetching things: `curl` and `wget`

Both download from URLs; they have different strengths.

```bash
curl https://example.com               # print a page to stdout
curl -O https://example.com/file.zip   # save with its remote filename
curl -o out.zip https://.../file.zip   # save under a name you choose
curl -L https://example.com            # follow redirects
curl -I https://example.com            # headers only (HEAD request)
curl -s https://api.example.com/data   # silent (no progress bar) — good for scripts
```

`curl` is the go-to for talking to APIs:

```bash
curl -s https://api.github.com/users/torvalds | grep '"name"'
curl -X POST -d '{"key":"value"}' -H "Content-Type: application/json" https://api.example.com
```

`wget` is great for plain downloads, especially large or recursive ones:

```bash
wget https://example.com/file.iso      # download with a progress bar
wget -c https://example.com/big.iso    # CONTINUE a partial download
wget -r -np https://example.com/dir/   # recursively mirror a directory (-np: don't go up)
```

## Remote access: `ssh`

**SSH** (Secure Shell) gives you an encrypted command-line session on another machine.
It's the backbone of remote Linux administration.

```bash
ssh user@server.example.com            # connect (asks for the remote password)
ssh user@192.168.1.50                  # connect by IP
ssh -p 2222 user@host                  # connect on a non-standard port
ssh user@host 'uptime'                 # run one command remotely and exit
```

### SSH keys — the better way to authenticate

Instead of typing a password each time (and to be much more secure), use a key pair: a
private key stays on your machine, the matching public key goes on the server.

```bash
ssh-keygen -t ed25519                  # generate a modern key pair (press Enter for defaults)
ssh-copy-id user@host                  # install your public key on the server
ssh user@host                          # now it logs in using the key, no password
```

Your keys live in `~/.ssh/`. Guard the private key — its permissions must be tight
(`chmod 600 ~/.ssh/id_ed25519`), or SSH will refuse to use it. A `~/.ssh/config` file
lets you save shortcuts:

```text
# ~/.ssh/config
Host myserver
    HostName 192.168.1.50
    User mark
    Port 2222
```

```bash
ssh myserver        # now this is all you need
```

## Copying files over the network: `scp` and `rsync`

`scp` copies files over SSH, with the same `user@host:path` syntax:

```bash
scp file.txt user@host:/home/user/         # local → remote
scp user@host:/home/user/file.txt .        # remote → local
scp -r project/ user@host:/home/user/       # copy a directory (-r)
```

`rsync` is smarter for anything non-trivial: it only transfers the *differences*, can
resume, and can mirror directories. It's the standard for backups and deployments:

```bash
rsync -avz project/ user@host:/srv/project/   # archive, verbose, compressed
rsync -avz --delete src/ dest/                # make dest an exact mirror of src
rsync -avz --progress big.iso user@host:~/     # show progress on a large transfer
```

> Note the trailing slash on `rsync` source paths: `src/` copies the *contents* of
> `src` into the destination, while `src` (no slash) copies the directory itself.

## Firewalls

A firewall controls which connections are allowed in and out. The kernel mechanism is
`netfilter`/`nftables`; you usually drive it through a friendlier front-end.

### `ufw` — Uncomplicated Firewall (Debian/Ubuntu)

```bash
sudo ufw status                  # is it on? what rules exist?
sudo ufw enable                  # turn the firewall on
sudo ufw allow 22                # allow SSH (by port)
sudo ufw allow ssh               # allow SSH (by service name)
sudo ufw allow 80/tcp            # allow HTTP
sudo ufw deny 23                 # block telnet
sudo ufw delete allow 80         # remove a rule
```

### `firewalld` (Fedora/RHEL)

```bash
sudo firewall-cmd --state
sudo firewall-cmd --list-all
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --add-port=8080/tcp --permanent
sudo firewall-cmd --reload
```

> **Don't lock yourself out.** If you're connected over SSH and enabling a firewall,
> make sure you **allow SSH (port 22) first**. Otherwise the moment the firewall comes
> up, your own connection can be cut and you can't get back in.

## Putting it together: diagnosing "the internet isn't working"

A reliable order to narrow down where a connection problem is:

```bash
ip addr                  # 1. Do I have an IP address at all?
ip route                 # 2. Do I have a default gateway?
ping <gateway-ip>        # 3. Can I reach my own router?
ping 8.8.8.8             # 4. Can I reach the wider internet by IP?
ping example.com         # 5. Does DNS resolve names?  (fails here = DNS issue)
curl -I https://example.com   # 6. Can I actually make a web request?
```

Each step rules out a layer: no IP → local/Wi-Fi problem; no gateway → routing; can
ping IPs but not names → DNS; everything pings but web fails → possibly a firewall,
proxy, or the remote service itself.

## Exercises

1. Find your machine's IPv4 address and its default gateway using `ip`.
2. Run `ping -c 4 8.8.8.8` and then `ping -c 4 example.com`. If both work, what does
   that tell you? If only the first works, what's broken?
3. Use `ss -tuln` to list the ports your machine is listening on. Pick one and figure
   out (with `ss -tulpn` and `sudo`) which program owns it.
4. Use `dig +short` to find the IP address of a website you use, then `curl -I` that
   site and read the response headers.
5. (If you have a second machine, VM, or Raspberry Pi) generate an SSH key with
   `ssh-keygen`, copy it over with `ssh-copy-id`, and confirm you can log in without a
   password.

---

[← Previous: Package Management](08-package-management.md) | [Home](README.md) | [Next: Shell Scripting →](10-shell-scripting.md)
