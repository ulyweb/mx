When you boot a remastered MX Linux ISO through Ventoy with Secure Boot enabled, the boot chain is:

$$\text{UEFI Firmware} \xrightarrow{\text{Ventoy MOK}} \text{Ventoy Shim/GRUB} \xrightarrow{\text{Chainload}} \text{Remaster Kernel } (\texttt{/antiX/vmlinuz}) \xrightarrow{\text{MOK Validation}} \text{Kernel Modules } (\texttt{zfs.ko})$$

Because Ventoy handoffs execution directly to your live kernel, your custom kernel and out-of-tree modules (like `zfs.ko`) must be signed by a Machine Owner Key (MOK) that your motherboard's NVRAM trusts.

You can sign the kernel directly inside the build VM before taking the snapshot with **MX Snapshot**, or sign the live kernel inside the extracted ISO.

---

### Step 1: Install Secure Boot Signing Tools in Your Build Environment

Inside your build environment (the disposable VM or the running system before snapshotting), install `sbsigntool` and verify OpenSSL:

```bash
sudo apt update
sudo apt install -y sbsigntool openssl mokutil

```

*Verification:* Run `which sbsign mokutil` to confirm both utilities are present.

---

### Step 2: Generate Your Custom Signing Keypair

If you do not already have a persistent MOK keypair in `/root/mok/` or `/var/lib/dkms/`, create a dedicated keypair:

```bash
sudo mkdir -p /root/custom-mok
cd /root/custom-mok

# Generate OpenSSL config for EFI Signing
cat << 'EOF' | sudo tee x509.conf > /dev/null
[ req ]
default_bits = 4096
distinguished_name = req_distinguished_name
prompt = no
string_mask = utf8only
x509_extensions = myexts

[ req_distinguished_name ]
O = Custom MX Linux Remaster
CN = Custom Remaster Kernel Signing Key

[ myexts ]
basicConstraints=critical,CA:FALSE
keyUsage=digitalSignature
subjectKeyIdentifier=hash
authorityKeyIdentifier=keyid
EOF

# Generate private key and DER/PEM certificates
sudo openssl req -x509 -new -nodes -utf8 -sha256 -days 36500 \
  -batch -config x509.conf \
  -outform DER -out custom_mok.der \
  -keyout custom_mok.priv

sudo openssl x509 -inform DER -in custom_mok.der -outform PEM -out custom_mok.pem

```

*Verification:* Confirm `/root/custom-mok/custom_mok.priv` and `custom_mok.der` exist and are readable only by root (`sudo chmod 600 custom_mok.priv`).

---

### Step 3: Sign Kernel Modules (ZFS DKMS)

Under Secure Boot Lockdown mode, unsigned `.ko` modules are rejected by the kernel. Sign your compiled ZFS modules using your private key:

```bash
# Locate active kernel version
KVER=$(uname -r)

# If modules are compressed (.ko.xz or .ko.zst), decompress first
sudo find "/lib/modules/${KVER}/updates/dkms" -name "*.ko.xz" -exec unxz {} + 2>/dev/null || true
sudo find "/lib/modules/${KVER}/updates/dkms" -name "*.ko.zst" -exec zstd -d --rm {} + 2>/dev/null || true

# Sign the uncompressed ZFS kernel modules
for mod in /lib/modules/${KVER}/updates/dkms/*.ko; do
  if [ -f "$mod" ]; then
    echo "Signing $mod..."
    sudo /usr/lib/linux-kbuild-*/scripts/sign-file sha256 \
      /root/custom-mok/custom_mok.priv \
      /root/custom-mok/custom_mok.der \
      "$mod"
    # Recompress if your system uses xz modules
    sudo xz -f "$mod"
  fi
done

sudo depmod -a "${KVER}"

```

*Verification:* Run `modinfo zfs | grep -E 'signer|sig_key'` to confirm your custom key CN is listed as the signer.

---

### Step 4: Sign the Kernel Binary (`vmlinuz`)

When MX Snapshot builds your ISO, it copies the active kernel into `/antiX/vmlinuz`. You must sign this EFI kernel binary using `sbsign`:

```bash
# Locate the installed kernel image in /boot
VMLINUZ="/boot/vmlinuz-${KVER}"

# Sign the kernel binary with your custom MOK
sudo sbsign --key /root/custom-mok/custom_mok.priv \
            --cert /root/custom-mok/custom_mok.pem \
            --output "${VMLINUZ}.signed" \
            "${VMLINUZ}"

# Replace the original kernel with the signed binary
sudo mv "${VMLINUZ}.signed" "${VMLINUZ}"

```

*Verification:* Run `sbverify --cert /root/custom-mok/custom_mok.pem "${VMLINUZ}"` — output must report `Signature Verification: OK`.

---

### Step 5: Export the Certificate and Run MX Snapshot

1. **Copy the Public Key for Motherboard Enrollment:**
Copy `custom_mok.der` to your Ventoy flash drive or export it to an accessible partition:
```bash
cp /root/custom-mok/custom_mok.der ~/custom_mok.cer

```


2. **Build Your ISO:**
Open **MX Tools $\rightarrow$ MX Snapshot**, configure your settings (e.g., *Preserve accounts* or *Reset accounts*), and generate your new custom `.iso` file.
Because `/boot/vmlinuz-...` is already signed, MX Snapshot packages the cryptographically signed kernel directly into `/antiX/vmlinuz`.

---

### Step 6: Enroll Your Certificate in MokManager via Ventoy

You only need to enroll this certificate **once per physical machine**:

1. Place `custom_mok.cer` on your Ventoy drive (either in root or inside the `VTOYEFI` partition).
2. Boot the PC from your Ventoy USB with **Secure Boot Enabled**.
3. If booting the ISO prompts with `Verification failed: (0x1A) Security Violation` or halts on kernel signature check:
* Press **Enter** to enter the blue **Shim UEFI Key Management (MokManager)** screen.
* Select **Enroll Key from disk** (or **Enroll MOK**).
* Navigate to your USB partition and select `custom_mok.cer`.
* Select **Continue** $\rightarrow$ **Yes** to confirm enrollment.
* If prompted for a password, enter the one set during import, or reboot if enrolled directly from disk.


4. Select your custom MX Linux ISO in the Ventoy menu.

*Verification:* The ISO will chainload without UEFI errors, boot into the live desktop, and `dmesg | grep -i secureboot` will report that the kernel is running with Secure Boot enabled while ZFS modules load cleanly.
