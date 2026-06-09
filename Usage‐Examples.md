# Usage Examples

This page describes real-world scenarios where this project provides practical value.

---

## 1. Provisioning Multiple Identical Machines

**Scenario:** You have five mini PCs or servers that all need to run the same base Debian configuration — same packages, same user, same SSH setup.

**How to use this project:**

1. Configure `preseed.cfg` once with your standard settings
2. Build the USB once with `build_unattended_iso.sh` and `write.sh`
3. Boot each machine from the USB in sequence

Each machine installs identically with no further input. The only manual step per machine is plugging in the USB and selecting **Install** at the boot menu.

---

## 2. Homelab Server Provisioning

**Scenario:** You run a homelab and periodically rebuild servers — to try new configurations, recover from a broken setup, or repurpose hardware.

**How to use this project:**

- Keep a `preseed.cfg` per machine role — one for a NAS, one for a media server, one for a dev box — with different hostnames, users, and package lists
- Rebuild any machine in minutes by booting from the USB with no need to sit through the graphical installer every time

The `late_command` section in `preseed.cfg` can run post-install scripts, meaning you can automate the initial configuration of services too, not just the base OS install.

---

## 3. Rapid Build and Test Iteration

**Scenario:** You are experimenting with Debian configurations — testing different package combinations, partitioning schemes, or post-install scripts — and you want to try changes quickly without sitting through a manual install each time.

**How to use this project:**

1. Edit `preseed.cfg`
2. Run `sudo bash build_unattended_iso.sh` to rebuild the ISO
3. Run `sudo bash write.sh` to rewrite the USB
4. Boot the test machine and let it install

The full cycle from editing the preseed to having a freshly installed machine is just the time the build script takes plus the installation itself — no manual clicking through the installer on each iteration.

---

## 4. Remote or Unattended Location Installs

**Scenario:** You need to install Debian on hardware at a remote location — a client site, branch office, or colocation facility — and you cannot be there in person.

**How to use this project:**

- Configure `preseed.cfg` with the correct static IP, gateway, hostname, and SSH details for the remote network
- Ship the USB to the location or have someone on site plug it in and power the machine on
- The machine installs itself, comes up on the network, and is immediately accessible via SSH

This works particularly well combined with a static IP in the preseed so the machine's address is known before it even boots.

---

## 5. Standardised Team Development Environments

**Scenario:** A team of developers all need identical Debian base environments — same tools, same users, same SSH configuration.

**How to use this project:**

- The team maintains a shared `preseed.cfg` in version control
- Any team member can build a USB and provision a new dev machine in minutes
- Changes to the base environment are made to the preseed, rebuilt, and tracked in git

Because the preseed is a plain text file it is inherently version-controlled and auditable — every change to the base environment is recorded.

---

## 6. Deploying to Virtual Machines

**Scenario:** You want to use this project to provision virtual machines rather than physical hardware.

**How to use this project:**

- Create a VM in VirtualBox, QEMU/KVM, or VMware
- Attach `debian-11.8.0-unattended.iso` directly as a virtual optical drive — `write.sh` is not needed for VMs
- Boot the VM from the ISO

The installation runs unattended exactly as it does on physical hardware.

> **Note:** Set `partman-auto/disk` in `preseed.cfg` to match the virtual disk device name. This is typically `/dev/sda` for most hypervisors but may be `/dev/vda` for KVM/QEMU with VirtIO storage.

---

## 7. Learning Debian and Automated Provisioning

**Scenario:** You are learning Linux administration and want to understand what the Debian installer actually configures under the hood, without clicking through it repeatedly.

**How to use this project:**

- Read through `preseed.cfg` to see exactly what decisions the installer makes
- Experiment with different partition layouts, package selections, and `late_command` entries
- Rebuild and reinstall as many times as you like with no manual interaction each time

It is a hands-on way to learn both Debian internals and the basics of infrastructure automation.
