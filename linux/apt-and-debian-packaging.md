# apt and Debian Packaging
`apt` and `dpkg` install and query packages on Debian and Ubuntu; `debhelper` and `dpkg-buildpackage` build your own `.deb` files. To serve those packages as a repository see [Aptly](../tools/aptly.md).

Documentation: [apt(8)](https://manpages.debian.org/trixie/apt/apt.8.en.html) · [apt_preferences(5)](https://manpages.debian.org/trixie/apt/apt_preferences.5.en.html) · [Debian New Maintainers' Guide](https://www.debian.org/doc/manuals/maint-guide/)

> **Verification:** checked against the man pages and by running commands in Debian 13 (trixie) containers: apt 3.0, dpkg 1.22, Lintian 2.122. Ubuntu was not tested. systemd timers were read from their unit files, not run.

See also: [Debian](../distros/debian.md) · [Ubuntu](../distros/ubuntu.md) · [Linux](linux.md)

---
## Install, Upgrade and Remove
Use `apt` interactively and `apt-get` in scripts (`apt` warns that its command line is not stable).

COMMAND | DESCRIPTION
---|---
`sudo apt update` | Refresh package indexes
`sudo apt upgrade` | Upgrade; may install new packages, never removes
`sudo apt-get upgrade` | Upgrade; never installs or removes packages
`sudo apt-get upgrade --with-new-pkgs` | Also allow new packages
`sudo apt full-upgrade` | Upgrade, removing packages if needed (`apt-get dist-upgrade`)
`sudo apt install <PKG>` | Install
`sudo apt install <PKG>=<VERSION>` | Install an exact version
`sudo apt install -t trixie-backports <PKG>` | Prefer one release for this run
`sudo apt install ./<FILE>.deb` | Install a local file with its dependencies (the `./` is needed)
`sudo apt-get install --only-upgrade <PKG>` | Upgrade only if already installed
`sudo apt-get install --no-install-recommends <PKG>` | Skip recommended packages
`sudo apt-get reinstall <PKG>` | Reinstall
`sudo apt remove <PKG>` | Remove, keeping configuration files
`sudo apt purge <PKG>` | Remove and delete its configuration files
`sudo apt autoremove --purge` | Delete unused dependencies and their configuration
`sudo apt-get clean` / `autoclean` | Delete all cached `.deb` files / only those no longer downloadable
`apt-get -s <COMMAND>` | Simulate, change nothing (e.g. `apt-get -s full-upgrade`)

---
## Search and Inspect Packages
COMMAND | DESCRIPTION
---|---
`apt search <TERM>` | Search names and descriptions
`apt-cache search --names-only '<REGEX>'` | Search names only
`apt show <PKG>` | Details of a package
`apt list --installed` | Installed packages
`apt list --upgradable` | Packages with upgrades
`apt list -a <PKG>` | All available versions
`apt-cache policy <PKG>` | Installed and candidate versions, with priorities
`apt-cache madison <PKG>` | Versions and the repository of each
`apt-cache depends <PKG>` | What it depends on
`apt-cache rdepends --installed <PKG>` | Installed packages that depend on it
`apt-get download <PKG>` | Download the `.deb` to the current directory
`apt-get changelog <PKG>` | Show the Debian changelog
`apt-file search <PATH>` | Which package ships a file, installed or not (package `apt-file`; run `apt-file update` first)

---
## Holds and Auto/Manual Marks
A held package is not upgraded, installed or removed. With `-y`, `apt-get` aborts rather than change one.

COMMAND | DESCRIPTION
---|---
`sudo apt-mark hold <PKG>` | Hold at the current version
`sudo apt-mark unhold <PKG>` | Release the hold
`apt-mark showhold` | List holds
`apt-mark showmanual` / `showauto` | Packages installed on request / as dependencies
`sudo apt-mark manual <PKG>` | Protect from `autoremove`
`sudo apt-mark auto <PKG>` | Let `autoremove` delete it when nothing needs it

---
## Pinning
Priorities are set in `/etc/apt/preferences` or in files in `/etc/apt/preferences.d/` (no extension, or `.pref`). Records are separated by blank lines.

```text
Explanation: keep nginx on 1.26
Package: nginx nginx-*
Pin: version 1.26.*
Pin-Priority: 1001

Explanation: take named packages from backports
Package: <PKG>
Pin: release n=trixie-backports
Pin-Priority: 900

Explanation: low priority for a third-party repository
Package: *
Pin: origin "repo.example.com"
Pin-Priority: 100

Explanation: never install this package
Package: <PKG>
Pin: release *
Pin-Priority: -1
```

PRIORITY | EFFECT
---|---
`1000` or more | Install even if it is a downgrade
`990` to `999` | Install even from outside the target release, unless the installed version is newer
`500` to `989` | Install unless the target release has a version or the installed one is newer
`100` to `499` | Install unless another release has a version or the installed one is newer
`1` to `99` | Install only if no version is installed
negative | Never install

- Defaults: `100` for the installed version, `500` for other repositories, `990` for the target release, `100` for backports. `0` is undefined.
- `origin` matches the host name in the source; `o=` in `release` matches the `Origin:` field of the Release file.
- The first matching record that names a package wins over `Package: *` records.
- Check the result with `apt-cache policy <PKG>` (or `apt-cache policy` for every repository).

---
## Unattended Upgrades
```bash
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades   # answer yes to enable
```

`/etc/apt/apt.conf.d/20auto-upgrades` switches it on:

```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Settings are in `/etc/apt/apt.conf.d/50unattended-upgrades`. By default on Debian 13 it installs from the `trixie` and `trixie-security` repositories, not `trixie-updates`. Put local changes in a later file, such as `52unattended-upgrades-local`:

```text
// Holds back kernels, including their security fixes
Unattended-Upgrade::Package-Blacklist { "linux-"; };
Unattended-Upgrade::Remove-Unused-Dependencies "true";
// Reboots without asking
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "02:00";
Unattended-Upgrade::Mail "you@example.com";
Unattended-Upgrade::MailReport "only-on-error";
```

List settings such as `Origins-Pattern` are added to, not replaced: put `#clear Unattended-Upgrade::Origins-Pattern;` first to replace one. `Package-Blacklist` entries are Python regular expressions matched from the start of the name. Mail needs a working `mailx`.

COMMAND | DESCRIPTION
---|---
`sudo unattended-upgrade --dry-run --debug` | Show what would happen, install nothing
`apt-config dump Unattended-Upgrade` | Effective settings
`systemctl list-timers 'apt-daily*'` | Next download (`apt-daily`) and upgrade (`apt-daily-upgrade`) runs
`less /var/log/unattended-upgrades/unattended-upgrades.log` | What it did

---
## dpkg Queries
COMMAND | DESCRIPTION
---|---
`dpkg -l '<PATTERN>'` | List packages and their state
`dpkg -s <PKG>` | Status and control fields of an installed package
`dpkg -L <PKG>` | Files installed by a package
`dpkg -S /PATH/TO/FILE` | Which package owns a file
`dpkg -V <PKG>` | Report files that differ from the packaged checksums
`dpkg-query -W -f='${Package} ${Version}\n' <PKG>` | Custom output for scripts
`dpkg-query -W -f='${Installed-Size}\t${Package}\n' \| sort -n` | Packages by installed size (KiB)
`dpkg --compare-versions <VER1> lt <VER2>` | Exit 0 if true (`lt`, `le`, `eq`, `ne`, `ge`, `gt`)
`dpkg --get-selections` | Selection state of every package

In `dpkg -l`, `ii` is installed, `rc` removed with configuration left, `iU` unpacked but not configured, `hi` held.

---
## Inspect .deb Files
COMMAND | DESCRIPTION
---|---
`dpkg-deb --info <FILE>.deb` | Control information
`dpkg-deb --contents <FILE>.deb` | List the files
`dpkg-deb -f <FILE>.deb Package Version Depends` | Selected control fields
`dpkg-deb -x <FILE>.deb <DIR>` | Extract the files, without installing
`dpkg-deb -e <FILE>.deb <DIR>` | Extract the control files and maintainer scripts
`dpkg-deb -R <FILE>.deb <DIR>` | Extract both (control files in `<DIR>/DEBIAN`)
`dpkg-deb --root-owner-group -b <DIR> <FILE>.deb` | Build from a tree holding `DEBIAN/control`; files owned by root

---
## Build a Package
```bash
sudo apt install build-essential debhelper devscripts lintian
export DEBFULLNAME="Your Name" DEBEMAIL="you@example.com"
```

A minimal tree that ships one script, `hello-demo`:

```text
hello-demo-1.0/
  hello-demo          # the script (executable)
  debian/
    changelog
    control
    copyright
    install           # hello-demo usr/bin
    rules             # executable
    source/format     # 3.0 (quilt)
```

`debian/control`:

```text
Source: hello-demo
Section: utils
Priority: optional
Maintainer: Your Name <you@example.com>
Build-Depends: debhelper-compat (= 13)
Standards-Version: 4.7.2
Rules-Requires-Root: no

Package: hello-demo
Architecture: all
Depends: ${misc:Depends}
Description: print a greeting
 A tiny example package.
```

`debian/rules` (the recipe line starts with a tab):

```makefile
#!/usr/bin/make -f
%:
	dh $@
```

Create the changelog (the `debian/` directory must exist), make the upstream tarball that `3.0 (quilt)` expects, and build:

```bash
dch --create --package hello-demo --newversion 1.0-1 -D UNRELEASED "Initial release."
tar czf ../hello-demo_1.0.orig.tar.gz --exclude=debian -C .. hello-demo-1.0
dch -r ""                      # set distribution and date
dpkg-buildpackage -us -uc      # unsigned source and binary; results in ..
```

To change a step, add an `override_dh_<COMMAND>`, `execute_before_dh_<COMMAND>` or `execute_after_dh_<COMMAND>` target to `debian/rules`.

COMMAND | DESCRIPTION
---|---
`sudo apt-get build-dep ./` | Install the build dependencies of the source tree
`sudo mk-build-deps -i -r debian/control` | The same, as a removable metapackage (needs `equivs`)
`dpkg-checkbuilddeps` | List missing build dependencies
`dpkg-buildpackage -b -us -uc` | Binary packages only, unsigned
`dpkg-buildpackage -S -us -uc` | Source package only
`dpkg-buildpackage -nc -b -us -uc` | Rebuild without cleaning first
`debuild -us -uc -b` | Build, then run lintian
`debuild -- clean` | Clean the source tree
`dh binary --no-act` | Show the `dh` commands that would run

---
## Changelog with dch
The changelog sets the package version. `dch` is in `devscripts`.

COMMAND | DESCRIPTION
---|---
`dch -i "Message."` | New entry with an incremented version
`dch -a "Message."` | Add a line to the current entry
`dch -v <VERSION> "Message."` | New entry with a given version
`dch -r ""` | Finalise: replace `UNRELEASED` and update the date
`dch -D <DISTRIBUTION> "Message."` | Set the distribution
`dch --local +local "Message."` | Version suffix for a local build

---
## Lintian
COMMAND | DESCRIPTION
---|---
`lintian <FILE>.changes` | Check the build (or pass a `.deb` or `.dsc`)
`lintian -i -I --pedantic <FILE>.changes` | With explanations, info and pedantic tags
`lintian-explain-tags <TAG>` | Explain a tag
`lintian --fail-on warning,error <FILE>.changes` | Exit 2 on warnings too (default: errors only)

---
## Troubleshooting
SYMPTOM | FIX
---|---
`Could not get lock /var/lib/dpkg/lock-frontend` | Find the holder with `sudo fuser -v /var/lib/dpkg/lock-frontend` and let it finish (often an unattended upgrade); do not delete the lock
`dpkg was interrupted` | `sudo dpkg --configure -a`
Unmet dependencies, or `dpkg -i` left a package unconfigured | `sudo apt-get -f install` (check what it will remove first)
Packages "kept back" | `apt-cache policy <PKG>`; then `apt full-upgrade`, or check holds, pins and phased updates
Half-installed or unconfigured packages | `dpkg --audit`, then `sudo dpkg --configure -a`
Repository release information changed | Check why, then `sudo apt-get update --allow-releaseinfo-change`
`NO_PUBKEY` on update | Add the repository key and reference it with `Signed-By`; see [Aptly client setup](../tools/aptly.md#client-setup)
Unable to locate package | `sudo apt update`, then check the sources in `/etc/apt/sources.list.d/`
What changed, and when | `/var/log/apt/history.log` and `/var/log/dpkg.log`

---
## See Also
- [Aptly](../tools/aptly.md)
- [Debian](../distros/debian.md)
- [Ubuntu](../distros/ubuntu.md)
- [Linux](linux.md)
- [systemd](systemd.md)
