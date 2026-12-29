# HMS Token Display Releases

Public release channel for **HMS Token Display** (`hms-token-display_*.deb`) for Debian 12+ displays (PC & ARM).

## First-time install on Debian
```sh
wget -O hms-token-display.deb https://github.com/Devang-IO/hms-token-display-releases/releases/latest/download/hms-token-display_1.6.0_all.deb
sudo apt install ./hms-token-display.deb
```
*(Or download the latest `.deb` from [Releases](https://github.com/Devang-IO/hms-token-display-releases/releases/latest).)*

## Automatic & In-App Updates
From `1.6.0` onwards, installed screens automatically check this repository's latest release on startup and every 4 hours, verify the SHA-256 checksum, install via `apt-get`, and relaunch cleanly.
