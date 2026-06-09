# build_unattended_iso.sh — Full Breakdown

This script takes the official Debian 11.8 netinstall ISO and produces a new ISO that boots directly into an unattended installation using your `preseed.cfg`. It is the core of the project — without it you would need to manually mount, edit, and repack the ISO by hand.

Run from inside your `unattended/` directory with:

```bash
sudo bash build_unattended_iso.sh
```

---

## Variables

```bash
ISO_IN="debian-11.8.0-amd64-netinst.iso"
ISO_OUT="debian-11.8.0-unattended.iso"
WORKDIR="iso_work"
MNTDIR="iso_mnt"
```

| Variable | Purpose |
|---|---|
| `ISO_IN` | The original Debian ISO file downloaded with `wget` |
| `ISO_OUT` | The name of the finished unattended ISO the script produces |
| `WORKDIR` | Temporary directory where the ISO contents are unpacked and modified |
| `MNTDIR` | Mount point used to read the original ISO |

If you need to build for a different Debian version in the future, these are the only lines you would need to change.

---

## Step 1 — Clean Old Working Directories

```bash
sudo rm -rf "$WORKDIR" "$MNTDIR"
mkdir -p "$WORKDIR" "$MNTDIR"
```

**What it does:** Deletes any leftover `iso_work` and `iso_mnt` directories from a previous run, then recreates them fresh. This ensures the build always starts from a clean state and prevents stale files from a failed previous run contaminating the new ISO.

`sudo rm` is needed because the directories may contain files with root ownership from when the ISO was previously mounted.

---

## Step 2 — Mount the Original ISO

```bash
sudo mount -o loop "$ISO_IN" "$MNTDIR"
```

**What it does:** Mounts the original Debian netinstall ISO as a loopback device — treating it like a virtual optical disc. The contents become readable as a normal directory tree at `iso_mnt/`.

`-o loop` tells `mount` to use the loop device driver, which allows a regular file to be mounted as if it were a physical disk. The ISO is mounted read-only by default, which is why the next step copies the contents to a writable directory rather than editing in place.

---

## Step 3 — Copy ISO Contents

```bash
rsync -a "$MNTDIR/" "$WORKDIR/"
```

**What it does:** Copies everything from the mounted ISO into the writable `iso_work/` directory. `rsync` is used instead of `cp -r` because it preserves file permissions, timestamps, symlinks, and special files exactly — all of which matter for a bootable ISO.

`-a` (archive mode) is shorthand for recursive copy with full metadata preservation.

`rsync` comes pre-installed on Debian 11 and does not need to be installed separately.

---

## Step 4 — Unmount the Original ISO

```bash
sudo umount "$MNTDIR"
```

**What it does:** Unmounts the original ISO now that all its contents have been copied. The working directory `iso_work/` contains a complete, editable copy and the original ISO is no longer needed until the next run.

---

## Step 5 — Inject the Preseed

```bash
mkdir -p "$WORKDIR/preseed"
cp preseed.cfg "$WORKDIR/preseed/custom.cfg"
```

**What it does:** Creates a `preseed/` subdirectory inside the ISO working directory and copies your `preseed.cfg` into it as `custom.cfg`. This places it at the path `/cdrom/preseed/custom.cfg` inside the booted installer environment — which is exactly where the boot configuration in Steps 6 and 7 tells the installer to look for it.

---

## Step 6 — Patch the BIOS Boot Entry (isolinux)

```bash
sed -i 's@append .*@append auto=true priority=critical vga=788 initrd=/install.amd/initrd.gz preseed/file=/cdrom/preseed/custom.cfg ---@' \
    "$WORKDIR/isolinux/txt.cfg"
```

**What it does:** Modifies the BIOS boot configuration so that when the installer starts, it automatically loads the preseed file and runs non-interactively.

`isolinux` is the bootloader used when the machine boots in legacy BIOS mode. It reads its configuration from `isolinux/txt.cfg`.

**Key kernel parameters added:**

| Parameter | Effect |
|---|---|
| `auto=true` | Triggers automatic installation mode |
| `priority=critical` | Only shows prompts that are absolutely unavoidable |
| `vga=788` | Sets framebuffer resolution during install (800x600) |
| `preseed/file=/cdrom/preseed/custom.cfg` | Tells the installer where to find the preseed |
| `---` | Separator between kernel and initrd parameters |

---

## Step 7 — Patch the UEFI Boot Entry (GRUB)

```bash
sed -i 's@linux.*@linux /install.amd/vmlinuz auto=true priority=critical preseed/file=/cdrom/preseed/custom.cfg ---@' \
    "$WORKDIR/boot/grub/grub.cfg"
```

**What it does:** The same as Step 6 but for machines that boot in UEFI mode. UEFI systems use GRUB instead of isolinux, and GRUB reads its configuration from `boot/grub/grub.cfg`.

Both files are patched so the resulting ISO boots unattended regardless of whether the target machine uses BIOS or UEFI.

---

## Step 8 — Rebuild the ISO

```bash
xorriso -as mkisofs \
  -o "$ISO_OUT" \
  -isohybrid-mbr /usr/lib/ISOLINUX/isohdpfx.bin \
  -c isolinux/boot.cat \
  -b isolinux/isolinux.bin \
     -no-emul-boot -boot-load-size 4 -boot-info-table \
  -eltorito-alt-boot \
  -e boot/grub/efi.img \
     -no-emul-boot \
  "$WORKDIR"
```

**What it does:** Packs the modified `iso_work/` directory back into a new bootable ISO image. This is the most complex command in the script.

`xorriso -as mkisofs` runs `xorriso` in `mkisofs` compatibility mode, which is the standard method for creating bootable ISO 9660 images.

**Key options explained:**

| Option | Purpose |
|---|---|
| `-o "$ISO_OUT"` | Output filename for the finished ISO |
| `-isohybrid-mbr /usr/lib/ISOLINUX/isohdpfx.bin` | Embeds a Master Boot Record so the ISO is bootable from USB in BIOS mode. This file is provided by the `isolinux` package |
| `-c isolinux/boot.cat` | Boot catalogue file required by the El Torito boot specification |
| `-b isolinux/isolinux.bin` | Specifies the BIOS bootloader binary |
| `-no-emul-boot` | The bootloader does not use disk emulation |
| `-boot-load-size 4` | Number of 512-byte sectors to load at boot |
| `-boot-info-table` | Patches the bootloader binary with ISO geometry — required for isolinux to work correctly |
| `-eltorito-alt-boot` | Begins a second El Torito boot entry for UEFI |
| `-e boot/grub/efi.img` | The UEFI boot image — GRUB's EFI loader |
| `"$WORKDIR"` | The source directory to pack into the ISO |

The result is a **hybrid ISO** — a single file bootable from USB in both BIOS and UEFI modes.

---

## Tool Summary

| Tool | Package | Role in script |
|---|---|---|
| `mount` / `umount` | `util-linux` (pre-installed) | Mount and unmount the original ISO |
| `rsync` | Pre-installed on Debian 11 | Copy ISO contents preserving all metadata |
| `sed` | `sed` (pre-installed) | Patch boot configuration files in place |
| `xorriso` | `xorriso` | Repack the modified directory into a bootable ISO |
| `isohdpfx.bin` | `isolinux` | MBR bootstrap code embedded in the ISO for BIOS USB boot |
| `cp` / `mkdir` | `coreutils` (pre-installed) | File and directory operations |
