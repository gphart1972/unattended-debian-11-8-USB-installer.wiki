# Troubleshooting

---

## Installer shows interactive prompts instead of running unattended

**Cause:** The `sed` commands in `build_unattended_iso.sh` that patch the boot configuration are not working correctly, so the installer boots but does not know where to find the preseed file and falls back to interactive mode.

**Fix:** Open `build_unattended_iso.sh` and confirm the two `sed` lines read exactly as follows — they must be complete with no line truncation:

```bash
sed -i 's@append .*@append auto=true priority=critical vga=788 initrd=/install.amd/initrd.gz preseed/file=/cdrom/preseed/custom.cfg ---@' \
    "$WORKDIR/isolinux/txt.cfg"

sed -i 's@linux.*@linux /install.amd/vmlinuz auto=true priority=critical preseed/file=/cdrom/preseed/custom.cfg ---@' \
    "$WORKDIR/boot/grub/grub.cfg"
```

Then rebuild the ISO and rewrite the USB.

> **Note:** A common cause of truncated `sed` lines is copying the script from a terminal (such as PuTTY) that wraps long lines. Always verify the full line is present in the file after pasting.

---

## preseed file not found error during install

**Cause:** The preseed file was not copied into the ISO, or was copied to the wrong path.

**Fix:** Confirm that `build_unattended_iso.sh` contains these lines and that they ran without error:

```bash
mkdir -p "$WORKDIR/preseed"
cp preseed.cfg "$WORKDIR/preseed/custom.cfg"
```

Also confirm that `preseed.cfg` exists in the same directory as the script when you run it.

---

## Partitioning fails or errors during install

**Cause:** The `partman-auto/disk` value in `preseed.cfg` does not match the actual disk device on the target machine.

**Fix:** Boot the target machine from any live Linux environment and run:

```bash
lsblk
```

Note the device name of the disk you want to install to (e.g. `/dev/sda`, `/dev/nvme0n1`, `/dev/vda`) and update `preseed.cfg` accordingly. Rebuild the ISO and USB.

---

## Password is rejected after install

**Cause:** The password hash in `preseed.cfg` was generated incorrectly, contains whitespace, or is a plaintext password rather than a hash.

**Fix:** Regenerate the hash:

```bash
echo "YourPassword" | mkpasswd -s -m sha-512
```

Copy the entire `$6$...` output including the `$6$` prefix and paste it as the value of `passwd/user-password-crypted`. Make sure there are no trailing spaces or line breaks. Rebuild the ISO and USB.

---

## USB drive is not recognised when booting

**Cause 1:** The target machine's BIOS/UEFI is not set to boot from USB.

**Fix:** Enter the BIOS/UEFI setup (usually F2, F12, DEL, or ESC at startup) and move USB to the top of the boot order, or use the one-time boot menu.

**Cause 2:** `write.sh` did not complete successfully.

**Fix:** Run `write.sh` again and confirm it reaches the `Done. USB is ready` message without errors, then try again.

---

## Build script fails with "could not find any free loop device"

**Cause:** The system ran out of available loop devices, usually because a previous run of the script failed and left the ISO mounted.

**Fix:**

```bash
# Find any mounted loop devices
losetup -a

# Unmount the one pointing to your ISO
sudo umount ~/unattended/iso_mnt

# Re-run the build script
sudo bash build_unattended_iso.sh
```

---

## xorriso reports errors rebuilding the ISO

**Cause:** The `iso_work/` directory is missing expected files, usually because the `rsync` step failed partway through or the original ISO is corrupted.

**Fix:** Delete the working directories and run the script again:

```bash
sudo rm -rf ~/unattended/iso_work ~/unattended/iso_mnt
sudo bash build_unattended_iso.sh
```

If the problem persists, re-download the Debian ISO and verify its checksum:

```bash
wget https://cdimage.debian.org/cdimage/archive/11.8.0/amd64/iso-cd/SHA512SUMS
sha512sum -c SHA512SUMS --ignore-missing
```

---

## Network is not available after install

**Cause 1:** The machine is using DHCP (the default) but no DHCP server is available on the network.

**Fix:** Switch to a static IP in `preseed.cfg`. See the [Preseed](Preseed) wiki page, Section 2.

**Cause 2:** The wrong network interface is being used.

**Fix:** Set `netcfg/choose_interface` to the specific interface name rather than `auto`.

---

## Machine powers off instead of rebooting after install

This is expected behaviour. The default preseed halts the machine at the end of installation. Remove the USB drive and press the power button to boot into the new system.
