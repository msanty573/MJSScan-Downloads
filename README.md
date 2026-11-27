# Download MJSScan

**MJSScan** by [MJS Applications](https://mjsapps.net) is a vulnerability scanner for small and medium networks. It installs as a
service on one Linux server and is managed from a web page. This repository holds downloads only; the source code is not here.

**Easiest:** <https://mjsapps.net/mjsscan/> has the download, the install steps and the user guide.

| File | What it is |
|---|---|
| [MJSScan.tar.gz](https://github.com/msanty573/MJSScan-Downloads/releases/download/latest/MJSScan.tar.gz) | The installer, the program, the user guide and the offline data bundle tool |
| [MJSScan.tar.gz.sha256](https://github.com/msanty573/MJSScan-Downloads/releases/download/latest/MJSScan.tar.gz.sha256) | Its SHA-256 checksum (`sha256sum -c MJSScan.tar.gz.sha256`) |

The release notes at <https://github.com/msanty573/MJSScan-Downloads/releases/tag/latest> say which version the file is.

**Install** (on the Linux server, as an administrator):

```
tar xzf MJSScan.tar.gz
cd mjsscan-*
sudo ./install.sh
```

**System requirements:** a Linux server with systemd and Python 3.10 or newer (AlmaLinux, Rocky, Red Hat, Ubuntu, Debian), 1 CPU
core, 2 GB of memory, 5 GB of disk. Only scan networks you own or have permission to scan. The full guide, including
installation for networks with no internet access, is <https://mjsapps.net/mjsscan/user-guide/>.

Questions: support@mjsapps.net
