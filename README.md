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
| Linux with systemd and Python 3.10 or newer | [MJSScan.tar.gz](https://github.com/msanty573/MJSScan-Downloads/releases/download/latest/MJSScan.tar.gz) |
| Checksums (SHA-256) | [MJSScan-SHA256.txt](https://github.com/msanty573/MJSScan-Downloads/releases/download/latest/MJSScan-SHA256.txt) |

**Install**
- **Windows and Mac:** run the installer. Python is included. It starts MJSScan as a service and shows a one-time setup code.
  The installers are not signed yet, so Windows ("More info", "Run anyway") and macOS ("Open Anyway" in Privacy & Security) warn the first time.
- **Linux**, as an administrator:

```
tar xzf MJSScan.tar.gz
cd mjsscan-*
sudo ./install.sh
```

**System requirements:** about 1 CPU core, 2 GB of memory and 5 GB of disk. Only scan networks you own or have permission to scan.
The full guide, including installation for networks with no internet access, is <https://mjsapps.net/mjsscan/user-guide/>.

Questions: support@mjsapps.net
