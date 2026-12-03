To make your own user account the default inside the custom ISO—alongside `virt-manager` (`virtiofs`), KeePassXC, VeraCrypt, Google Chrome, Brave, Microsoft Edge, and the latest Python—build the image inside a clean disposable VM using your real username, then choose **Preserve accounts (for personal backup)** in **MX Snapshot** instead of **Reset accounts**.

Using **Preserve accounts** keeps your user account, password, `sudo`/`libvirt`/`kvm` group memberships, KDE desktop customizations, and user-level tools (such as a newer Python installed via `uv`) baked directly into the live session and any future installations of that ISO. Because your `/home` directory is included in the image, keep the final ISO strictly private and do **not** sign into browsers, open KeePassXC vaults, or mount VeraCrypt containers inside the build VM before snapshotting.

---

## Step-by-Step Build Workflow (Disposable VM + MX Snapshot)

1. **Install `MX-25.3_KDE_x64.iso` into a disposable VM using your desired default username.**
Create a temporary VM (4+ vCPUs, 8 GB RAM, 35–40 GB virtual disk) and complete a normal installation with the exact username, password, and timezone you want baked into your custom ISO.
*Verification:* Reboot into the VM and run `whoami` in Konsole; it should print your chosen username rather than `demo`.
2. **Upgrade the base system and install KVM, `virtiofs`, KeePassXC, and Python base tools.**
Run a full upgrade and install the virtualization stack, KeePassXC, and Debian's Python tooling from the MX/Debian 13 repositories:
```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y virt-manager qemu-system-x86 libvirt-daemon-system libvirt-clients \
  virtiofsd bridge-utils ovmf swtpm swtpm-tools keepassxc \
  python3-full python3-venv python3-pip curl gpg ca-certificates

```


Add your default user to the virtualization groups and set the default libvirt NAT network to autostart:
```bash
sudo usermod -aG sudo,libvirt,kvm "$USER"
sudo virsh net-autostart default

```


If `apt full-upgrade` installed a newer Linux kernel, reboot the VM now so the new kernel is active before continuing.
*Verification:* Run `groups && which virt-manager virtiofsd keepassxc`; your output must include `libvirt` and `kvm`, and all three binary paths must resolve cleanly.
3. **Install VeraCrypt using the official Debian 13 package.**
VeraCrypt is not in Debian 13's default APT repositories, so download the official Debian 13 GUI `.deb` package (currently `veracrypt-1.26.31-Debian-13-amd64.deb`) from [veracrypt.io/en/Downloads.html](https://veracrypt.io/en/Downloads.html) into `~/Downloads`, then install it through `apt` so dependencies resolve automatically:
```bash
sudo apt install -y ~/Downloads/veracrypt-*-Debian-13-amd64.deb

```


*Verification:* Run `veracrypt --version` in Konsole; it should return the installed VeraCrypt release version without missing-library errors.
4. **Install Brave Browser and Microsoft Edge from their official APT repositories.**
Adding the official vendor repositories ensures every machine deployed from your ISO receives automatic browser security updates through normal `apt` upgrades.
* **Brave Browser (DEB822 repository):**
```bash
sudo curl -fsSLo /usr/share/keyrings/brave-browser-archive-keyring.gpg \
  https://brave-browser-apt-release.s3.brave.com/brave-browser-archive-keyring.gpg
sudo curl -fsSLo /etc/apt/sources.list.d/brave-browser-release.sources \
  https://brave-browser-apt-release.s3.brave.com/brave-browser.sources
sudo apt update && sudo apt install -y brave-browser

```


* **Microsoft Edge Stable:**
```bash
curl -fsSL https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor \
  | sudo tee /usr/share/keyrings/microsoft-edge.gpg > /dev/null
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/microsoft-edge.gpg] https://packages.microsoft.com/repos/edge stable main" \
  | sudo tee /etc/apt/sources.list.d/microsoft-edge.list > /dev/null
sudo apt update && sudo apt install -y microsoft-edge-stable

```




*Verification:* Run `brave-browser --version && microsoft-edge-stable --version`; both commands should print current release versions without launching browser windows.
5. **Install Google Chrome via MX Package Installer.**
Open **MX Tools → MX Package Installer**, stay on the **Popular Applications** tab, expand **Browser**, check **Google Chrome**, and click **Install**. Do **not** launch Chrome, Brave, Edge, or KeePassXC afterward so no profile caches or machine IDs are written to your home directory.
*Verification:* Run `google-chrome --version` and `sudo apt update`; Chrome should print its version and `apt update` should complete with zero duplicate-source or GPG key warnings.


6. **Install the latest Python (3.15) cleanly alongside Debian's system Python (3.13).**
Using `uv` installs a standalone Python 3.15 build inside your user profile (`~/.local`), giving you the latest stable Python release without touching `/usr/bin/python3`:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source "$HOME/.local/bin/env"
uv python install 3.15

```


When you want Python 3.15 on your deployed system, invoke `python3.15` directly or create isolated environments with `uv venv --python 3.15`.
*Verification:* Run `python3 --version && python3.15 --version`; `python3` must remain `3.13.x` (system safe) and `python3.15` should report `3.15.x`.
7. **Clean caches and downloaded installers before snapshotting.**
Remove APT caches and the temporary VeraCrypt installer so your ISO stays lean (do **not** delete `~/.local`, where `uv` and Python 3.15 live):
```bash
sudo apt autoremove -y && sudo apt clean
rm -f ~/Downloads/veracrypt-*.deb
history -c && rm -f ~/.bash_history

```


*Verification:* Run `ls /var/cache/apt/archives ~/Downloads`; no `.deb` installers should remain.
8. **Generate your personal custom ISO with MX Snapshot.**
Open **MX Tools → MX Snapshot**, choose an output directory (or leave `/home/snapshot` and transfer the file out afterward via `scp`/SFTP or a VM shared folder), and select **Preserve accounts (for personal backup)**.


* On the exclusions screen, you may exclude `Downloads`, `Documents`, `Pictures`, and `Videos` to keep the image clean, but leave your account dotfiles and `~/.local` included so KDE preferences and Python 3.15 are kept.
* Keep the default `zstd` compression for a fast, compact build.
*Verification:* Confirm MX Snapshot completes without errors and writes both your custom `.iso` and `.md5` checksum files (expect roughly 4–5 GB with three browsers, KVM/QEMU, and Python 3.15 bundled).


9. **Test the finished ISO in a separate VM before writing it to USB.**
Boot the generated `.iso` in a fresh diskless VM to confirm it logs into your personal user account automatically, lists `libvirt` and `kvm` in `groups`, launches **Virtual Machine Manager**, **KeePassXC**, **VeraCrypt**, **Chrome**, **Brave**, and **Edge**, and responds to `python3.15 --version`.
*Verification:* All applications open cleanly under your preserved username and `apt list --upgradable` shows zero pending updates.
