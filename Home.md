# Unattended Debian 11.8 USB Installer

## What Is This?

This project provides everything you need to build a fully automated, hands-off Debian 11.8 (Bullseye) USB installer. Once you boot a target machine from the USB drive, the entire operating system installation completes without any keyboard input, prompts, or supervision — and the machine reboots itself when it is done.

All the decision-making happens in advance, inside a configuration file called a **preseed**. You tell the installer what disk to use, what timezone to set, what username and password to create, what packages to install, and how to configure the network — all before the USB is ever plugged into a target machine.

---

## What Does It Do?

The project gives you three files that work together:

| File | Purpose |
|---|---|
| `preseed.cfg` | Answers every Debian installer question automatically |
| `build_unattended_iso.sh` | Takes the official Debian ISO and builds a new one with the preseed baked in |
| `write.sh` | Wipes, partitions, formats, and writes the finished ISO to a USB drive |

The result is a USB drive that, when booted on any compatible machine, installs a clean, configured Debian 11.8 system with no human interaction required.

---

## Why Would You Use This?

- **Deploying multiple machines** — build the USB once, install identical systems on as many machines as you want without touching a keyboard each time
- **Lab and test environments** — quickly rebuild test machines to a known clean state without sitting through a manual install
- **Homelab provisioning** — get new servers or mini PCs up and running consistently without going through the graphical installer each time
- **Learning and experimentation** — a practical introduction to Debian preseeding and automated Linux provisioning
- **Remote or unattended locations** — install on hardware that isn't convenient to sit in front of for a full interactive install

---

## How Does It Work at a High Level?

1. You edit `preseed.cfg` with your specific settings — hostname, username, password, timezone, disk, network
2. You run `build_unattended_iso.sh` on your Debian 11.8 build machine, which takes the official Debian netinstall ISO, injects your preseed into it, patches the boot configuration, and produces a new custom ISO
3. You run `write.sh` to write that ISO to a USB drive in a bootable way
4. You plug the USB into a target machine, select **Install** at the boot menu, and walk away — the system installs itself

---

## What Gets Installed by Default?

The default `preseed.cfg` installs a minimal Debian 11.8 system with:

- Standard system utilities
- OpenSSH server
- `curl`, `git`, `htop`, `net-tools`, `vim`, `ufw`, `unattended-upgrades`
- UFW firewall enabled and configured (deny inbound, allow SSH)
- Root login disabled
- A single sudo-capable admin user

Everything is customisable. See the [Preseed](Preseed) wiki page for a full breakdown of every option.

---

## Wiki Pages

| Page | Description |
|---|---|
| [Preseed](Preseed) | Detailed explanation of every section in `preseed.cfg` |
| [Build-Script](Build-Script) | Full breakdown of how `build_unattended_iso.sh` works |
| [Write-Script](Write-Script) | How `write.sh` prepares and writes the USB drive |
| [Usage-Examples](Usage-Examples) | Real-world scenarios this project is suited for |
| [Customisation-Reference](Customisation-Reference) | Quick-reference for all common customisation options |
| [Troubleshooting](Troubleshooting) | Common problems and how to fix them |
| [FAQ](FAQ) | Frequently asked questions |
