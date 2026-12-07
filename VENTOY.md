Enrolling Ventoy’s Machine Owner Key (MOK) allows you to boot Ventoy directly with **Secure Boot enabled** without ever having to turn it off in the BIOS again.

Ventoy uses a standard signed UEFI boot shim. The very first time you boot the Ventoy drive with Secure Boot enabled, the system intercepts the unverified certificate and boots directly into the blue **MokManager** screen to let you authorize it.

You can enroll the key either by booting directly with Secure Boot turned on, or by manually importing it while booted into MX Linux.

---

### Method 1: The Direct Boot Method (Recommended & Simplest)

This method requires no terminal commands. You enroll the key at the firmware level during system boot.

1. **Verify Ventoy has Secure Boot Support Enabled:**
* Plug your Ventoy drive into your PC.
* Open the Ventoy GUI app (or run `VentoyGUI.x86_64` / `sudo ventoy -u /dev/sdX`).
* In the top menu under **Option**, make sure **Secure Boot Support** is checked (it is enabled by default in recent Ventoy releases).


2. **Turn On Secure Boot in BIOS/UEFI:**
* Reboot your PC and enter your BIOS/UEFI firmware settings (`Del`, `F2`, or `F12`).
* Turn **Secure Boot** back **ON** (Enabled), save changes (`F10`), and exit.


3. **Boot from the Ventoy USB:**
* Use your boot override key (e.g., `F12`, `F11`, or `F8`) to select the Ventoy UEFI partition.
* If the key is not yet enrolled, the screen will display:
```text
Verification failed: (0x1A) Security Violation

```


* Press **Enter** (or `OK`). The blue **Shim UEFI Key Management** (MokManager) screen will immediately appear.


4. **Enroll the Ventoy Key in MokManager:**
* Select **Enroll Key from disk** (or **Enroll MOK** $\rightarrow$ **Continue** $\rightarrow$ **Yes**).
* If you chose *Enroll Key from disk*, navigate to:
* **`VTOYEFI`** (the second, small EFI partition on your Ventoy USB).
* Select **`ENROLL_THIS_KEY_IN_MOKMANAGER.cer`**.


* When asked to view the key or confirm, select **Continue**, then choose **Yes** to enroll.
* If it prompts for a password, enter:
```text
ventoy

```


*(Note: All characters are lowercase).*


5. **Reboot:**
* Select **Reboot**.
* The machine restarts, Secure Boot remains **Enabled**, and your Ventoy menu will load seamlessly without security violation errors.



*Verification:* Select any ISO (such as your MX Linux KDE ISO) from the Ventoy menu. It will chainload without triggering UEFI security violations.

---

### Method 2: Manual Enrollment from Within MX Linux

If you are already inside your installed MX Linux environment and want to pre-authorize the Ventoy key before turning Secure Boot on in the BIOS, you can import it directly using `mokutil`.

1. **Plug in your Ventoy USB Drive.**
2. **Mount the `VTOYEFI` partition:**
* Ventoy splits the flash drive into two partitions: the large data partition (`exFAT` / `ext4`) where your ISOs live, and a hidden small EFI boot partition (usually labeled `VTOYEFI`).
* Run:
```bash
lsblk -o NAME,LABEL,SIZE,FSTYPE

```


* Locate the partition labeled `VTOYEFI` (e.g., `/dev/sdb2`) and mount it:
```bash
sudo mkdir -p /mnt/vtoyefi
sudo mount /dev/disk/by-label/VTOYEFI /mnt/vtoyefi

```




3. **Import the certificate into MOK:**
* Import the certificate located on that partition:
```bash
sudo mokutil --import /mnt/vtoyefi/ENROLL_THIS_KEY_IN_MOKMANAGER.cer

```


* The terminal will ask you to set a temporary one-time password (e.g., `12345678`).


4. **Clean up and reboot:**
```bash
sudo umount /mnt/vtoyefi
sudo reboot

```


5. **Confirm Enrollment in MokManager:**
* On reboot, before GRUB loads, the blue **Shim UEFI Key Management** screen will appear.
* Press any key within 10 seconds.
* Select **Enroll MOK** $\rightarrow$ **View key 0** (optional) $\rightarrow$ **Continue** $\rightarrow$ **Yes**.
* Enter the password you created in Step 3.
* Select **Reboot**.


6. **Enable Secure Boot in BIOS:**
* Enter your BIOS setup, turn **Secure Boot** to **Enabled**, save, and boot into your Ventoy USB.



---

### Key Notes for Ventoy & Distro ISOs

* **One-Time Action per Motherboard:** The MOK is stored in your computer's non-volatile motherboard NVRAM. You only need to enroll the Ventoy key **once per machine**. Updating ISO files on the USB later does not require re-enrolling.
* **ISO-Level Secure Boot:** Enrolling the Ventoy key guarantees that the Ventoy bootloader itself is trusted by your UEFI firmware. When you launch a distro ISO from Ventoy, that distro must also support Secure Boot (Debian and MX Linux official releases have signed shims and kernels). If you boot an unsigned custom kernel inside a live ISO, it may prompt for its own MOK or fail unless that specific kernel's key is also trusted.
