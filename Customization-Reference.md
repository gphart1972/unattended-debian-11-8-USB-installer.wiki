# Customization Reference

Quick reference for the most common changes to `preseed.cfg`. For a full explanation of every section see the [Preseed](Preseed) wiki page.

---

## Identity & Network

| What to change | Key in preseed.cfg | Example value |
|---|---|---|
| Hostname | `netcfg/get_hostname` | `myserver` |
| Domain | `netcfg/get_domain` | `home.lan` |
| Timezone | `time/zone` | `America/Chicago` |
| Locale | `debian-installer/locale` | `en_US.UTF-8` |
| Keyboard | `keyboard-configuration/xkb-keymap` | `us` |

---

## Static IP

Replace the DHCP block in Section 2 with:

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

## User Account

| What to change | Key in preseed.cfg | Notes |
|---|---|---|
| Full name | `passwd/user-fullname` | Display name only |
| Username | `passwd/username` | Login name |
| Password | `passwd/user-password-crypted` | SHA-512 hash — never plaintext |
| UID | `passwd/user-uid` | Default `1000` is fine for a single user |
| Groups | `passwd/user-default-groups` | Always keep `sudo` |

**Generate a password hash:**

```bash
echo "YourPassword" | mkpasswd -s -m sha-512
```

Copy the full `$6$...` result and paste it as the password value.

---

## Target Disk

```
d-i partman-auto/disk    string   /dev/sda
```

Common values:

| Device | Hardware type |
|---|---|
| `/dev/sda` | SATA or SAS drive |
| `/dev/nvme0n1` | NVMe SSD |
| `/dev/vda` | KVM/QEMU virtual disk |
| `/dev/xvda` | Xen virtual disk |

---

## Partition Layout

```
d-i partman-auto/choose_recipe   select   atomic
```

| Recipe | Layout |
|---|---|
| `atomic` | Everything in `/` — single root volume |
| `home` | Separate `/home` LVM volume |
| `multi` | Separate `/var`, `/tmp`, and `/home` volumes |

---

## Packages

Add packages to the `pkgsel/include` block, one per line with a backslash continuation:

```
d-i pkgsel/include   string   \
    curl             \
    git              \
    htop             \
    vim              \
    tmux             \
    fail2ban
```

To add a desktop environment, update `tasksel/first`:

```
tasksel tasksel/first   multiselect   standard, ssh-server, xfce-desktop
```

Desktop options: `gnome-desktop`, `kde-desktop`, `xfce-desktop`, `lxde-desktop`, `mate-desktop`

---

## Post-Install Commands (late_command)

Each command is separated by ` ; \` and prefixed with `in-target` to run inside the installed system:

```
d-i preseed/late_command string \
    in-target apt-get install -y mypackage ; \
    in-target systemctl enable myservice ; \
    in-target mkdir -p /opt/myapp
```

---

## Rebuilding After Changes

Any time you edit `preseed.cfg`, rebuild the ISO and rewrite the USB before testing:

```bash
sudo bash build_unattended_iso.sh
sudo bash write.sh
```
