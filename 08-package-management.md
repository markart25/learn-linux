# 08 — Package Management

Installing software on Linux isn't usually about downloading a `.exe` and clicking
through an installer. Instead, a **package manager** fetches, installs, updates, and
removes software from curated **repositories**, handling dependencies for you
automatically. This is one of Linux's superpowers — and it's the main thing that
differs between distributions.

## The model: packages and repositories

- A **package** is a bundle containing a program (or library) plus metadata: its
  version, what it depends on, and where its files go.
- A **repository** ("repo") is a server hosting thousands of packages that your
  distro has tested to work together.
- The package manager reads a local list of what's available, resolves
  **dependencies** (the other packages something needs), and keeps everything
  consistent.

Because of this, the normal way to install almost anything is one command — and to
*update your entire system*, also one command.

Which package manager you have depends on your distro family:

| Family | Distros | Package manager | Package type |
|--------|---------|-----------------|--------------|
| Debian | Debian, Ubuntu, Mint, Pop!_OS | `apt` | `.deb` |
| Red Hat | Fedora, RHEL, CentOS, Rocky | `dnf` | `.rpm` |
| Arch | Arch, Manjaro, EndeavourOS | `pacman` | `.pkg.tar.zst` |
| SUSE | openSUSE | `zypper` | `.rpm` |

Find your distro if you're unsure:

```bash
cat /etc/os-release      # NAME, VERSION, ID — tells you what you're running
```

## Debian / Ubuntu — `apt`

`apt` is the modern front-end for Debian-based systems. Most commands need `sudo`
because they change the system.

```bash
sudo apt update                  # refresh the list of available packages
sudo apt upgrade                 # install available updates for installed packages
sudo apt full-upgrade            # upgrade, allowing removals if needed
sudo apt install htop            # install a package (and its dependencies)
sudo apt install htop neofetch   # install several at once
sudo apt remove htop             # remove a package (keep its config files)
sudo apt purge htop              # remove a package AND its config files
sudo apt autoremove              # clean up dependencies nothing needs anymore
```

Searching and inspecting (no `sudo` needed):

```bash
apt search "image editor"        # search package names and descriptions
apt show htop                    # details about a package
apt list --installed             # everything currently installed
dpkg -l | grep python            # another way to list installed packages
dpkg -L htop                     # which files did the htop package install?
```

> **Always `update` before `install` or `upgrade`.** `apt update` refreshes the
> catalog; `apt upgrade` then acts on it. Forgetting `update` can leave you fetching
> stale package versions or hitting "not found" errors.

Installing a downloaded `.deb` file (e.g. from a vendor's site) — let `apt` handle
its dependencies:

```bash
sudo apt install ./some-program.deb
```

## Fedora / RHEL — `dnf`

```bash
sudo dnf check-update            # see what updates are available
sudo dnf upgrade                 # apply updates (this also refreshes metadata)
sudo dnf install htop            # install
sudo dnf remove htop             # remove
sudo dnf autoremove              # remove unneeded dependencies
dnf search "image editor"        # search
dnf info htop                    # package details
dnf list installed               # installed packages
sudo dnf install ./program.rpm   # install a local .rpm with dependency handling
```

`dnf` keeps a history you can roll back, which is great when an update breaks
something:

```bash
dnf history                      # list past transactions
sudo dnf history undo <ID>       # undo a specific transaction
```

## Arch Linux — `pacman` (and the AUR)

Arch uses `pacman`. Its flags are terse: `-S` sync/install, `-R` remove, `-Q` query,
`-U` install a local file.

```bash
sudo pacman -Syu                 # SYNC + refresh + Upgrade everything (the update)
sudo pacman -S htop              # install
sudo pacman -S htop neofetch     # install several
sudo pacman -Rns htop            # remove + its now-unused deps + config files
pacman -Ss "image editor"        # search remote repos
pacman -Si htop                  # remote package info
pacman -Qs python                # search INSTALLED packages
pacman -Qi htop                  # info on an installed package
pacman -Ql htop                  # files installed by a package
pacman -Qe                       # list packages you explicitly installed
sudo pacman -U ./program.pkg.tar.zst   # install a local package file
```

> On Arch, **don't pick and choose** partial upgrades. Always do a full `pacman -Syu`.
> Upgrading one package against an out-of-date system (a "partial upgrade") can break
> things because Arch is a rolling release and packages are built against current
> libraries.

### The AUR (Arch User Repository)

The **AUR** is a community collection of build recipes (`PKGBUILD`s) for software not
in the official repos. You don't install from it with `pacman` directly; you either
build manually with `makepkg`, or use an **AUR helper** like `yay` or `paru` that
wraps both official repos and the AUR:

```bash
yay -S some-aur-package          # search + build + install from the AUR
yay -Syu                         # update official packages AND AUR packages
```

Building manually (what helpers automate):

```bash
git clone https://aur.archlinux.org/some-package.git
cd some-package
makepkg -si                      # build and install (-s grabs deps, -i installs)
```

> **AUR packages aren't vetted by Arch.** Read the `PKGBUILD` before building so you
> know what it's downloading and running. Helpers like `yay` will offer to show it.

## openSUSE — `zypper`

```bash
sudo zypper refresh              # refresh repositories
sudo zypper update               # apply updates
sudo zypper install htop         # install
sudo zypper remove htop          # remove
zypper search "image editor"     # search
zypper info htop                 # details
```

## Universal / cross-distro packaging

Some tools ship in formats that work on *any* distro, sandboxed and bundling their own
dependencies. Handy when something isn't in your distro's repos.

### Flatpak

```bash
flatpak install flathub org.gimp.GIMP   # install from the Flathub repo
flatpak list                            # installed flatpaks
flatpak update                          # update all
flatpak run org.gimp.GIMP               # launch
```

### Snap

```bash
sudo snap install code --classic        # install (some apps need --classic)
snap list                               # installed snaps
sudo snap refresh                       # update all
```

### AppImage

A single executable file you download, mark runnable, and launch — no installation:

```bash
chmod +x SomeApp.AppImage
./SomeApp.AppImage
```

## Language-specific package managers

Beyond your OS packages, each ecosystem has its own. These install libraries for
*development*, not system software:

```bash
pip install --user requests      # Python packages (prefer a virtualenv, below)
python -m venv .venv && source .venv/bin/activate   # isolated Python environment
npm install -g some-cli          # global Node.js tool
cargo install ripgrep            # build & install a Rust program from crates.io
```

> **Keep system and language packages separate.** Installing Python libraries
> system-wide with `sudo pip` can clash with packages your OS installed and break
> system tools. Use a **virtual environment** (`python -m venv`) per project, or your
> distro's `python-*` packages, instead.

## When installs fail

A few common situations and fixes:

- **"Unable to locate package" / "target not found":** run the update/refresh command
  first (`sudo apt update`, `sudo pacman -Sy`, `sudo dnf check-update`), and check the
  spelling with a search.
- **Held back / dependency conflicts:** try the full-upgrade variant
  (`apt full-upgrade`) or read the message carefully — it usually names the conflict.
- **A repo server is blocked or slow:** on restricted networks (school/work), repo
  servers, mirrors, or AUR/Flathub hosts may be filtered. A different network or a
  mirror change can be needed; the package manager's error usually points at the URL
  it couldn't reach.
- **Locked database:** if you see "could not lock database," another package
  operation (or an update applet) is already running — wait for it to finish.

## Exercises

1. Identify your distro and package manager with `cat /etc/os-release`.
2. Refresh your package list and install `htop` (or, if you have it, search for and
   install `neofetch`/`fastfetch`). Run it, then remove it again.
3. Find out which files a package installed on your system (`dpkg -L`, `pacman -Ql`,
   or `dnf repoquery -l`).
4. Search your repositories for a text editor and read the description of one result
   with the `show`/`info`/`-Si` command for your package manager.
5. List the packages you've *explicitly* installed (as opposed to dependencies) — for
   example `pacman -Qe`, `apt-mark showmanual`, or `dnf history userinstalled`.

---

[← Previous: Process Management](07-process-management.md) | [Home](README.md) | [Next: Networking →](09-networking.md)
