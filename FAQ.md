# Frequently Asked Questions

---

## Does the target machine need an internet connection?

Yes. This project uses the Debian **netinstall** ISO, which only contains the base installer. All packages — including the ones listed in `pkgsel/include` — are downloaded from the Debian package mirror during installation. The target machine must have a working internet connection when the installer runs.

---

## Can I use this on a machine that is already running Debian?

Yes, with the important caveat that `preseed.cfg` will completely erase the target disk and install a fresh system. There is no upgrade path or preservation of existing data. If the machine you are installing on is the same one you built the USB on, back up anything you need first.

---

## Can I install a desktop environment?

Yes. Add `desktop` to the `tasksel/first` line in `preseed.cfg`:

```
tasksel tasksel/first   multiselect   standard, ssh-server, desktop
```

For a specific desktop:

```
tasksel tasksel/first   multiselect   standard, ssh-server, xfce-desktop
```

Available options include `gnome-desktop`, `kde-desktop`, `xfce-desktop`, `lxde-desktop`, and `mate-desktop`.

---

## Can I use this to install on a virtual machine?

Yes — attach `debian-11.8.0-unattended.iso` as a virtual optical drive and boot the VM from it. You do not need `write.sh` for VMs. Make sure `partman-auto/disk` in `preseed.cfg` matches the VM's virtual disk device, which is typically `/dev/sda` or `/dev/vda` depending on the hypervisor.

---

## The machine is not booting from the USB — what do I check?

1. Confirm `write.sh` completed successfully and printed `Done. USB is ready`
2. Try a different USB port — preferably USB 2.0 if the machine is older
3. Enter the BIOS/UEFI and confirm USB is set as the first boot device
4. On some machines you need to disable Secure Boot to boot from a custom ISO

---

## Can I bake an SSH public key into the install?

Yes, via the `late_command` section. First add a line to `build_unattended_iso.sh` to copy your public key file into the ISO before it is repacked:

```bash
cp authorized_keys "$WORKDIR/authorized_keys"
```

Then in `preseed.cfg`, add to the `late_command` section:

```
in-target mkdir -p /home/adminuser/.ssh ; \
in-target cp /cdrom/authorized_keys /home/adminuser/.ssh/ ; \
in-target chown -R adminuser:adminuser /home/adminuser/.ssh ; \
in-target chmod 700 /home/adminuser/.ssh ; \
in-target chmod 600 /home/adminuser/.ssh/authorized_keys
```

---

## Why does the installer still show prompts even though I used the preseed?

Almost certainly the boot configuration patch in `build_unattended_iso.sh` is not working. The two `sed` lines that patch `isolinux/txt.cfg` and `grub.cfg` must be complete and untruncated. See the [Troubleshooting](Troubleshooting) page for the full correct lines.

---

## Can I use this for a different version of Debian?

The scripts are written for Debian 11.8. Adapting to another version requires:

- Updating `ISO_IN` and `ISO_OUT` in `build_unattended_iso.sh`
- Changing `mirror/suite` in `preseed.cfg` to the target version codename (e.g. `bookworm` for Debian 12)
- Verifying the kernel and initrd paths in the `sed` commands still match the new ISO's directory structure

---

## Is the preseed file safe to commit to a public GitHub repo?

Only if you are using a hashed password and not a plaintext one. The `passwd/user-password-crypted` field should always contain a `$6$...` SHA-512 hash. Even so, a weak password can be cracked from its hash offline, so use a strong password and consider making the repo private if the preseed contains sensitive network details such as static IPs or internal hostnames.

---

## The machine powers off at the end instead of rebooting — is that normal?

Yes, that is expected. The default preseed halts the machine at the end of installation. Remove the USB drive and press the power button to boot into the new system.

---

## Do I need to run write.sh every time I change preseed.cfg?

Yes. Any change to `preseed.cfg` requires rebuilding the ISO and rewriting the USB before the change takes effect on a new install:

```bash
sudo bash build_unattended_iso.sh
sudo bash write.sh
```
