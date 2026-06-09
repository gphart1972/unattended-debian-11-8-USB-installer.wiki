# preseed.cfg — Detailed Reference

The preseed file is the heart of this project. It is a plain text configuration file that pre-answers every question the Debian installer would normally ask interactively. When the installer boots, it reads this file and uses the answers to proceed without any human input.

This page explains every section, what each line does, what your options are, and which lines you are expected to change for your own environment.

---

## Section 1 — Locale & Keyboard

```
d-i debian-installer/locale               string  en_US.UTF-8
d-i keyboard-configuration/xkb-keymap    select  us
```

**What it does:** Sets the system language, character encoding, and keyboard layout used during installation and carried over to the installed system.

**Lines to change:**

| Key | What to change | Common values |
|---|---|---|
| `debian-installer/locale` | Language and encoding | `en_GB.UTF-8`, `de_DE.UTF-8`, `fr_FR.UTF-8` |
| `keyboard-configuration/xkb-keymap` | Keyboard layout | `gb`, `de`, `fr`, `es` |

---

## Section 2 — Network

```
d-i netcfg/choose_interface               select  auto
d-i netcfg/get_hostname                   string  debian-host
d-i netcfg/get_domain                     string  localdomain
d-i netcfg/wireless_wep                   string
```

**What it does:** Configures network settings during installation. The default uses DHCP on whichever network interface is detected first.

**Lines to change:**

| Key | What to change | Notes |
|---|---|---|
| `netcfg/get_hostname` | The machine's hostname | e.g. `myserver`, `lab-node-01` |
| `netcfg/get_domain` | The DNS domain | e.g. `home.lan`, `corp.local` |
| `netcfg/choose_interface` | Which NIC to use | `auto` works in almost all cases |

**Using a static IP instead of DHCP** — replace the network section with:

```
d-i netcfg/disable_dhcp              boolean true
d-i netcfg/get_ipaddress             string  192.168.1.100
d-i netcfg/get_netmask               string  255.255.255.0
d-i netcfg/get_gateway               string  192.168.1.1
d-i netcfg/get_nameservers           string  1.1.1.1 8.8.8.8
d-i netcfg/confirm_static            boolean true
d-i netcfg/get_hostname              string  myserver
d-i netcfg/get_domain                string  localdomain
```

---

## Section 3 — Mirror / APT Sources

```
d-i mirror/country                        string  US
d-i mirror/http/hostname                  string  deb.debian.org
d-i mirror/http/directory                 string  /debian
d-i mirror/http/proxy                     string
d-i mirror/suite                          string  bullseye
```

**What it does:** Tells the installer where to download packages from during installation. The target machine needs a working internet connection for this.

**Lines to change:**

| Key | What to change | Notes |
|---|---|---|
| `mirror/country` | Your country code | e.g. `GB`, `DE`, `AU` — selects a nearby mirror |
| `mirror/http/proxy` | Your proxy server | Leave blank if you do not use one |

> `deb.debian.org` is a GeoDNS address that automatically routes to the nearest Debian mirror. You generally do not need to change `mirror/http/hostname`.

---

## Section 4 — Clock & Time Zone

```
d-i clock-setup/utc                       boolean true
d-i time/zone                             string  America/Chicago
d-i clock-setup/ntp                       boolean true
```

**What it does:** Sets the system clock and timezone. NTP sync is enabled so the clock is accurate from first boot.

**Lines to change:**

| Key | What to change | Common values |
|---|---|---|
| `time/zone` | Your timezone | `America/New_York`, `America/Los_Angeles`, `Europe/London`, `Europe/Berlin`, `Australia/Sydney` |
| `clock-setup/utc` | Hardware clock mode | `true` for servers, `false` if dual-booting with Windows |

To find your exact timezone string, run on any Linux machine:

```bash
timedatectl list-timezones | grep America
```

---

## Section 5 — Partitioning

```
d-i partman-auto/disk                     string  /dev/sda
d-i partman-auto/method                   string  lvm
d-i partman-lvm/device_remove_lvm         boolean true
d-i partman-md/device_remove_md           boolean true
d-i partman-lvm/confirm                   boolean true
d-i partman-lvm/confirm_nooverwrite       boolean true
d-i partman-auto-lvm/guided_size          string  max
d-i partman-auto/choose_recipe            select  atomic
d-i partman-partitioning/confirm_write_new_label boolean true
d-i partman/choose_partition              select  finish
d-i partman/confirm                       boolean true
d-i partman/confirm_nooverwrite           boolean true
```

**What it does:** Tells the installer which disk to use and how to partition it. This configuration uses LVM with the `atomic` recipe — the entire disk is used for a single root partition plus a swap volume.

> **Warning:** This will completely erase the target disk. Make sure `partman-auto/disk` points to the correct device.

**Lines to change:**

| Key | What to change | Notes |
|---|---|---|
| `partman-auto/disk` | Target disk device | Check with `lsblk` on the target. Common values below. |

**Common disk device names:**

| Device | Hardware type |
|---|---|
| `/dev/sda` | SATA or SAS drive |
| `/dev/nvme0n1` | NVMe SSD |
| `/dev/vda` | KVM/QEMU virtual disk |
| `/dev/xvda` | Xen virtual disk |

**Partition recipe options:**

| Recipe | What it creates |
|---|---|
| `atomic` | Everything in `/` — single root volume |
| `home` | Separate `/home` LVM volume |
| `multi` | Separate `/var`, `/tmp`, and `/home` volumes |

---

## Section 6 — Users & Root Account

```
d-i passwd/root-login                     boolean false
d-i passwd/user-fullname                  string  Admin User
d-i passwd/username                       string  adminuser
d-i passwd/user-password-crypted          password $6$YOUR_HASH_HERE
d-i passwd/user-uid                       string  1000
d-i passwd/user-default-groups            string  sudo audio video plugdev netdev
```

**What it does:** Creates the primary user account. Root login is disabled — the admin user gets `sudo` access instead.

**Lines to change:**

| Key | What to change | Notes |
|---|---|---|
| `passwd/user-fullname` | Display name | e.g. `Greg Hart` |
| `passwd/username` | Login username | e.g. `greg`, `admin`, `deploy` |
| `passwd/user-password-crypted` | SHA-512 password hash | Never use a plaintext password here |
| `passwd/user-default-groups` | Groups the user belongs to | Always keep `sudo` |

**Generating the password hash:**

```bash
echo "YourDesiredPassword" | mkpasswd -s -m sha-512
```

Copy the full `$6$...` output and paste it as the value of `passwd/user-password-crypted`.

---

## Section 7 — Package Selection

```
tasksel tasksel/first                     multiselect  standard, ssh-server

d-i pkgsel/include                        string  \
    curl \
    git \
    htop \
    net-tools \
    unattended-upgrades \
    ufw \
    vim

d-i pkgsel/upgrade                        select  full-upgrade
popularity-contest popularity-contest/participate boolean false
```

**What it does:** Selects which package groups and individual packages get installed. `standard` installs a minimal but usable base system. `ssh-server` installs OpenSSH so you can connect remotely immediately after the install completes.

**Lines to change:**

| Key | What to change | Notes |
|---|---|---|
| `tasksel/first` | Task groups to install | Options: `standard`, `ssh-server`, `desktop`, `web-server`, `gnome-desktop`, `xfce-desktop` |
| `pkgsel/include` | Individual packages | Add any package available in Debian repos |
| `pkgsel/upgrade` | Upgrade behaviour | `full-upgrade` upgrades everything; `none` skips |

To add more packages, append them to the `pkgsel/include` block with a backslash continuation:

```
d-i pkgsel/include                        string  \
    curl \
    git \
    htop \
    net-tools \
    unattended-upgrades \
    ufw \
    vim \
    tmux \
    rsync \
    fail2ban
```

---

## Section 8 — Boot Loader (GRUB)

```
d-i grub-installer/only_debian            boolean true
d-i grub-installer/bootdev                string  default
d-i grub-installer/with_other_os          boolean false
```

**What it does:** Installs the GRUB bootloader to the target disk. `bootdev default` lets the installer determine the correct target automatically.

You generally do not need to change this section. If you are installing alongside another OS (dual-boot), set `with_other_os` to `true`.

---

## Section 9 — Late Commands

```
d-i preseed/late_command string \
    in-target systemctl enable ssh ; \
    in-target ufw default deny incoming ; \
    in-target ufw default allow outgoing ; \
    in-target ufw allow ssh ; \
    in-target ufw --force enable ; \
    in-target sed -i 's/^#PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config ; \
    in-target sed -i 's/^#PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config
```

**What it does:** Runs shell commands inside the newly installed system at the very end of installation, just before reboot. `in-target` means the command runs in a chroot of the installed system.

The default commands:

- Enable SSH at boot
- Set UFW to deny all inbound traffic by default
- Allow all outbound traffic
- Open port 22 through the firewall
- Enable the firewall
- Disable root SSH login
- Enable password-based SSH authentication

This is the most powerful section for customisation. You can run any command here that you would run on a freshly installed system. To add more commands, append them separated by ` ; \`:

```
d-i preseed/late_command string \
    in-target systemctl enable ssh ; \
    in-target ufw --force enable ; \
    in-target mkdir -p /opt/myapp ; \
    in-target hostnamectl set-hostname myserver
```

---

## Section 10 — Finish & Reboot

```
d-i finish-install/reboot_in_progress     note
d-i cdrom-detect/eject                    boolean true
```

**What it does:** Suppresses the final confirmation screen and ejects the installation media before rebooting. You do not need to change this section.

---

## Quick Reference — Lines You Must Change

| Section | Key | What to set |
|---|---|---|
| 2 | `netcfg/get_hostname` | Your machine's hostname |
| 4 | `time/zone` | Your timezone |
| 5 | `partman-auto/disk` | Target disk device |
| 6 | `passwd/user-fullname` | Your full name |
| 6 | `passwd/username` | Your login username |
| 6 | `passwd/user-password-crypted` | SHA-512 hash of your password |
