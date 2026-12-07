# Secure Boot configurations

The timing depends on which release of MX Linux you install, but the safest and most reliable point to re-enable Secure Boot is **after the complete install, package upgrade (`apt update && apt full-upgrade`), and MOK enrollment verification**—never right at the end of the initial installer wizard.

---

### The Short Answer

Do not turn Secure Boot back on immediately when the installer finishes.

1. **Finish the base installation** with Secure Boot off.
2. **Reboot into the newly installed MX Linux system** (still with Secure Boot off).
3. **Run your updates and full upgrades** (`sudo apt update && sudo apt full-upgrade`).
4. **Enroll your MOK (Machine Owner Key) if prompted** (especially crucial since you compile out-of-tree kernel modules like ZFS DKMS).
5. **Reboot into UEFI/BIOS settings and re-enable Secure Boot**.

---

### Why the Timing Matters

#### 1. Why Not Turn It On Immediately After the Installer Finishes?

If you go straight into BIOS right after the installer writes the disk:

* **Missing or Unregistered Shim:** If your installer did not automatically set up Debian's signed `shimx64.efi` as the first boot target, turning Secure Boot on immediately will cause UEFI to reject the bootloader with a `Security Violation` or throw you directly into BIOS.
* **Kernel Upgrades During First Setup:** When you run `apt full-upgrade`, MX Linux frequently downloads a newer kernel release or rebuilds your initramfs. Doing that first update under an active, unverified Secure Boot environment can lead to unbootable states if DKMS modules fail to sign cleanly.

#### 2. The Critical Factor: DKMS and Out-of-Tree Modules (ZFS)

Because your workflow involves custom modules such as `zfs-dkms`:

* Under Secure Boot, the Linux kernel enforces **Kernel Lockdown mode**. It refuses to load any kernel module (`.ko`) unless it is cryptographically signed by a key trusted by the system firmware or the **MOK (Machine Owner Key)** database.
* When DKMS builds modules on Debian/MX, it generates a local machine key (`/var/lib/dkms/mok.key` and `/var/lib/dkms/mok.pub`).
* If you enable Secure Boot before that key is enrolled into MOK, your system will boot into MX Linux, but ZFS and other DKMS drivers will fail with:
```text
modprobe: ERROR: could not insert 'zfs': Key was rejected by service

```



---

### Recommended Step-by-Step Procedure

1. **Complete Installation & Initial Boot:**
* Leave Secure Boot **Disabled** in your BIOS.
* Boot Ventoy, select your MX Linux ISO, and run the installer to completion.
* Remove the Ventoy USB and boot directly into your newly installed MX Linux drive.


2. **Run Full System Updates:**
* Open your terminal and bring all core packages, kernel versions, and tools up to date:
```bash
sudo apt update && sudo apt full-upgrade -y

```


* Let DKMS finish compiling and signing all modules for your active kernel.


3. **Verify Shim & Signed GRUB Installation:**
* Verify that the signed UEFI shim packages are installed:
```bash
sudo apt install -y shim-signed grub-efi-amd64-signed mokutil

```


* Check your Secure Boot compatibility status:
```bash
mokutil --sb-state

```


*(This will report that Secure Boot is currently disabled, which is expected.)*


4. **Enroll the DKMS MOK Key (If Using ZFS / Custom Modules):**
* If you use DKMS modules (such as ZFS), register the generated key with MOK:
```bash
sudo mokutil --import /var/lib/dkms/mok.pub

```


* It will prompt you to create a temporary password (e.g., `12345678`). Remember this password for the next reboot.


5. **Reboot, Complete Key Enrollment, and Turn Secure Boot ON:**
* Reboot your machine.
* If you imported a key in Step 4, a blue screen titled **Shim UEFI key management** (MokManager) will appear before GRUB:
* Select **Enroll MOK** $\rightarrow$ **Continue** $\rightarrow$ **Yes**.
* Enter the temporary password you just set.
* Select **Reboot**.


* On that restart, press your BIOS key (`Del`, `F2`, or `F12`), navigate to the **Security** or **Boot** tab, and toggle **Secure Boot** to **Enabled**.
* Save changes and exit (`F10`).


6. **Final Verification:**
* Once inside MX Linux, run:
```bash
mokutil --sb-state

```


*Verification:* Output should return `SecureBoot enabled`.
* If using ZFS, confirm modules loaded without rejection:
```bash
lsmod | grep zfs

```
