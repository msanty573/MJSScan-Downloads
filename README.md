# Download MJSScan

**MJSScan** by [MJS Applications](https://mjsapps.net) is a vulnerability scanner for small and medium networks. It installs as a
service on one computer (Linux, Windows or Mac) and is managed from a web page. This repository holds downloads only; the source
code is not here.

**Easiest:** <https://mjsapps.net/mjsscan/> has the downloads, the install steps and the user guide.

**All files:** <https://github.com/msanty573/MJSScan-Downloads/releases/tag/latest> (the release notes say which version they are).

| Computer | File |
|---|---|
| Windows 11 Pro / Windows 10 Pro / Windows Server (Intel or AMD), not Windows Home | [MJSScan-Setup-x64.exe](https://github.com/msanty573/MJSScan-Downloads/releases/download/latest/MJSScan-Setup-x64.exe) |
| Windows on ARM, not Windows Home | [MJSScan-Setup-arm64.exe](https://github.com/msanty573/MJSScan-Downloads/releases/download/latest/MJSScan-Setup-arm64.exe) |
| Mac with Apple silicon (macOS 12 or newer) | [MJSScan-macOS-arm64.pkg](https://github.com/msanty573/MJSScan-Downloads/releases/download/latest/MJSScan-macOS-arm64.pkg) |
| Mac with an Intel processor (macOS 12 or newer) | [MJSScan-macOS-x86_64.pkg](https://github.com/msanty573/MJSScan-Downloads/releases/download/latest/MJSScan-macOS-x86_64.pkg) |
| AlmaLinux, Rocky Linux, Red Hat, Fedora (any processor) | [MJSScan.noarch.rpm](https://github.com/msanty573/MJSScan-Downloads/releases/download/latest/MJSScan.noarch.rpm), or the dnf repository below |
| Ubuntu, Debian and the like (any processor) | [MJSScan.deb](https://github.com/msanty573/MJSScan-Downloads/releases/download/latest/MJSScan.deb), or the apt repository below |
| Any Linux with systemd and Python 3.10 or newer | [MJSScan.tar.gz](https://github.com/msanty573/MJSScan-Downloads/releases/download/latest/MJSScan.tar.gz) |
| Checksums (SHA-256) | [MJSScan-SHA256.txt](https://github.com/msanty573/MJSScan-Downloads/releases/download/latest/MJSScan-SHA256.txt) |

**Install**
- **Windows and Mac:** run the installer. Python is included. It starts MJSScan as a service and shows a one-time setup code.
  The Mac installers are signed and checked by Apple. The Windows installers are not signed yet, so Windows ("More info", "Run anyway") may warn the first time.
- **Linux**, as an administrator:

```
tar xzf MJSScan.tar.gz
cd mjsscan-*
sudo ./install.sh
```

**dnf (AlmaLinux, Rocky, Red Hat, Fedora)**, then MJSScan updates with the system:

```
sudo rpm --import https://msanty573.github.io/MJSScan-Downloads/RPM-GPG-KEY-mjsscan
sudo curl -o /etc/yum.repos.d/mjsscan.repo https://msanty573.github.io/MJSScan-Downloads/mjsscan.repo
sudo dnf install mjsscan
```

**apt (Ubuntu, Debian)**:

```
sudo curl -o /usr/share/keyrings/mjsscan-archive-keyring.gpg https://msanty573.github.io/MJSScan-Downloads/mjsscan-archive-keyring.gpg
sudo curl -o /etc/apt/sources.list.d/mjsscan.sources https://msanty573.github.io/MJSScan-Downloads/mjsscan.sources
sudo apt update && sudo apt install mjsscan
```

**System requirements:** about 1 CPU core, 2 GB of memory and 5 GB of disk. Only scan networks you own or have permission to scan.
The full guide, including installation for networks with no internet access, is <https://mjsapps.net/mjsscan/user-guide/>.

Questions: support@mjsapps.net
