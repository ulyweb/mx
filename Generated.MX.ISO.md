To sign `/antiX/vmlinuz` inside an existing MX Linux ISO without doing a complete reinstall or rebuild from a VM, you extract the ISO layout, sign the live kernel binary with `sbsign`, recalculate the ISO's internal checksums, and replay the boot catalog with `xorriso`.

Because MX Linux ISOs use a hybrid BIOS/UEFI layout (isolinux/syslinux for legacy boot and signed GRUB/shim for UEFI), using `xorriso -boot_image any replay` ensures all partition table pointers, EFI boot catalogs, and dual sysvinit/systemd boot configurations remain functional.

---

### Step 1: Install Required Tools

Ensure `xorriso`, `sbsigntool`, and `openssl` are installed on your host system:

```bash
sudo apt update
sudo apt install -y xorriso sbsigntool openssl

```

*Verification:* Run `which xorriso sbsign` to confirm both binary paths print without errors.

---

### Step 2: Extract the ISO Contents

Create a workspace with roughly 10–12 GB of free disk space and extract the read-only ISO structure to a writable directory using `xorriso`:

```bash
mkdir -p ~/mx-iso-mod/extracted
cd ~/mx-iso-mod

# Extract the entire ISO filesystem
xorriso -osirrox on -indev /path/to/MX-25.3_KDE_x64.iso -extract / extracted/

# Ensure all extracted files are writable
chmod -R u+w extracted/

```

*Verification:* Run `ls -lh extracted/antiX/` to confirm that `vmlinuz`, `initrd.gz`, and `linuxfs` are present.

---

### Step 3: Sign the Live Kernel (`/antiX/vmlinuz`)

MX Linux stores the live kernel directly at `/antiX/vmlinuz`. Sign this EFI PE32+ executable using your custom MOK keypair:

```bash
cd ~/mx-iso-mod

# Sign the kernel binary with your private key and certificate
sbsign --key /root/custom-mok/custom_mok.priv \
       --cert /root/custom-mok/custom_mok.pem \
       --output extracted/antiX/vmlinuz.signed \
       extracted/antiX/vmlinuz

# Replace the original kernel with the signed version
mv extracted/antiX/vmlinuz.signed extracted/antiX/vmlinuz

```

*Verification:* Check the cryptographic signature on the replaced binary:

```bash
sbverify --cert /root/custom-mok/custom_mok.pem extracted/antiX/vmlinuz

```

The output must report `Signature Verification: OK`.

---

### Step 4: Update Checksums

MX Linux verifies the integrity of files in `/antiX` during live startup. Recalculate MD5 sums if checksum files exist:

```bash
cd ~/mx-iso-mod/extracted/antiX

# If vmlinuz.md5 exists, update it
if [ -f vmlinuz.md5 ]; then
  md5sum vmlinuz > vmlinuz.md5
fi

# If a general md5sum.txt or checksums file exists in the ISO root, update it:
cd ~/mx-iso-mod/extracted
if [ -f md5sum.txt ]; then
  md5sum antiX/vmlinuz > antiX/vmlinuz.md5_temp
  sed -i '/antiX\/vmlinuz$/d' md5sum.txt
  cat antiX/vmlinuz.md5_temp >> md5sum.txt
  rm antiX/vmlinuz.md5_temp
fi

```

*Verification:* Run `md5sum -c antiX/vmlinuz.md5` (if present) and confirm it outputs `OK`.

---

### Step 5: Rebuild the Bootable Hybrid ISO with `xorriso`

To preserve the exact El Torito boot record, MBR partition table, and UEFI system partition without manually typing dozens of low-level hex geometry flags, tell `xorriso` to load the original ISO and replay its boot configuration onto the modified directory:

```bash
cd ~/mx-iso-mod

xorriso -indev /path/to/MX-25.3_KDE_x64.iso \
        -outdev ~/mx-iso-mod/MX-25.3_KDE_signed.iso \
        -boot_image any replay \
        -map extracted/antiX/vmlinuz /antiX/vmlinuz

```

If you also updated checksum files or any boot configs inside `extracted/`, sync the modified directory directly:

```bash
xorriso -indev /path/to/MX-25.3_KDE_x64.iso \
        -outdev ~/mx-iso-mod/MX-25.3_KDE_signed.iso \
        -boot_image any replay \
        -update_r extracted /

```

*Verification:* Check the boot catalog properties of the new ISO:

```bash
xorriso -indev ~/mx-iso-mod/MX-25.3_KDE_signed.iso -report_el_torito as_mkisofs

```

The output will list both the El Torito BIOS boot image (`isolinux.bin`) and the EFI boot image (`boot/grub/efi.img` or equivalent), confirming hybrid boot retention.

---

### Step 6: Test Under Secure Boot via Ventoy

1. Copy `MX-25.3_KDE_signed.iso` to your Ventoy USB drive.
2. Ensure your custom MOK certificate (`custom_mok.der` or `.cer`) is enrolled in your motherboard's MokManager NVRAM.
3. Boot the machine with **Secure Boot Enabled** in BIOS.
4. Launch the ISO from the Ventoy menu.

*Verification:* The kernel will execute without triggering a `Verification failed: (0x1A) Security Violation` error. Once at the desktop, running `dmesg | grep -i secure` will confirm that Secure Boot is active.
