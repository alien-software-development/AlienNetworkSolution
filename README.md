<p align="center">
  <img src="assets/pro_banner.png" alt="Alien Network Solution Pro v2.1.0 Banner" width="100%" />
</p>

<h1 align="center">Alien Network Solution Pro (v2.1.0)</h1>

<p align="center">
  <strong>Cross-Platform MAC Identity Suite • AI Stealth Studio • Modular Addons • Public IP Masking Tunnel</strong><br/>
  <em>100% Offline • Zero External Installs • Encrypted Local Vault • 1-Year Free Full Access</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v2.1.0%20PRO-00E5FF?style=for-the-badge" alt="Version v2.1.0 Pro"/>
  <img src="https://img.shields.io/badge/Windows-64--bit%20%26%2032--bit-0078D6?style=for-the-badge" alt="Windows 64/32-bit"/>
  <img src="https://img.shields.io/badge/macOS%20%26%20Linux-Cross--Platform-10B981?style=for-the-badge" alt="macOS and Linux"/>
  <img src="https://img.shields.io/badge/License-1--Year%20Free%20All%20Unlocked-F59E0B?style=for-the-badge" alt="1-Year Free All Unlocked"/>
</p>

---

## Official Downloads (v2.1.0 — 100% Offline, No Runtime Required)

| Platform / Edition | Package | Description | Download |
| :--- | :--- | :--- | :--- |
| **Windows 64-bit** | Pro Offline Installer GUI | Full Setup Wizard, Shortcuts & Uninstaller | [Download `AlienNetworkSolution_Setup_x64.exe`](https://github.com/alien-software-development/AlienNetworkSolution/releases/download/v2.1.0/AlienNetworkSolution_Setup_x64.exe) |
| **Windows 32-bit** | Pro Offline Installer GUI | 32-bit Setup Wizard, Shortcuts & Uninstaller | [Download `AlienNetworkSolution_Setup_x86.exe`](https://github.com/alien-software-development/AlienNetworkSolution/releases/download/v2.1.0/AlienNetworkSolution_Setup_x86.exe) |
| **Windows 64-bit** | Portable Single-File | Zero-install standalone executable | [Download `AlienNetworkSolution-Portable-win-x64.zip`](https://github.com/alien-software-development/AlienNetworkSolution/releases/download/v2.1.0/AlienNetworkSolution-Portable-win-x64.zip) |
| **Windows 32-bit** | Portable Single-File | Zero-install 32-bit portable archive | [Download `AlienNetworkSolution-Portable-win-x86.zip`](https://github.com/alien-software-development/AlienNetworkSolution/releases/download/v2.1.0/AlienNetworkSolution-Portable-win-x86.zip) |
| **Linux (x64)** | Cross-Platform CLI | Self-contained `AlienNetworkProCLI` binary | [Download `AlienNetworkProCLI-linux-x64.zip`](https://github.com/alien-software-development/AlienNetworkSolution/releases/download/v2.1.0/AlienNetworkProCLI-linux-x64.zip) |
| **macOS (Apple Silicon)** | Cross-Platform CLI | Self-contained `AlienNetworkProCLI` binary | [Download `AlienNetworkProCLI-osx-arm64.zip`](https://github.com/alien-software-development/AlienNetworkSolution/releases/download/v2.1.0/AlienNetworkProCLI-osx-arm64.zip) |

---

## Core & Pro Capabilities

- **MAC Randomizer & OUI Spoofing**:
  - Instant MAC randomization, factory hardware restore, adapter restart, DNS cache flush, ping latency test, and searchable 25+ vendor OUI directory.
  - Automatic `2/6/A/E` Locally Administered Address compliance for wireless adapters.
  - Maximizable, resizable Pro UI with **Cyber Dark**, **OLED Pitch Black**, and **Clean Light** live themes and sharp themed table headers.
- **AI Pro Stealth Studio**:
  - Real-time **0–100 Stealth Score**, risk diagnostics, **5 Smart Identity Presets**, **One-Click Auto-Optimize**, and an offline security assistant (with optional custom endpoint support).
- **Modular Addons & Plugins (Dynamic Sidebar Menu)**:
  - Open **🧩 Addons & Plugins** to install, enable, disable, remove, or import `.alienplugin` packages — active addons appear dynamically in the Sidebar:
    - **🛡️ Network Tunnel & Public IP Masker**: Chains local/system traffic through an upstream SOCKS5/HTTP relay or Tor gateway and verifies **Direct Public IP vs Tunneled Exit IP** live so you confirm your Public IP genuinely changed.
    - **📶 Per-SSID Wi-Fi Auto-Profiles**: Detects connected Wi-Fi SSIDs and automatically applies dedicated MAC identities per network.
    - **🚨 Live ARP & Rogue Gateway Guard**: Scans local ARP tables and flags duplicate gateway MAC collisions (ARP spoofing alerts).
    - **💻 Hostname & Identity Cloak**: Randomizes and applies machine hostnames across Windows, macOS, and Linux.
- **1-Year Free Full Access (No License Needed)**:
  - All Pro features and addons are unlocked automatically for **1 full year (365 days)** with no `.alien` license file required.
  - After 1 year (or for Pro/Enterprise extensions), official developer-issued `.alien` license files can be imported offline with anti-clock-rollback protection.
- **Automatic Release Updater**:
  - Checks official GitHub releases automatically when online and upgrades verified releases seamlessly.

---

## Quick Start (100% Offline — Zero External Installs)

- **Windows Pro Installer GUI**: Run **`AlienNetworkSolution_Setup_x64.exe`** (64-bit) or **`AlienNetworkSolution_Setup_x86.exe`** (32-bit) for a full Setup Wizard with Desktop/Start Menu shortcuts and Uninstaller.
- **Windows Portable Edition**: Double-click **`start.bat`** (automatically elevates to Administrator and launches `AlienNetworkSolution.exe`).

### How to Install & Run on Linux (Ubuntu, Debian, Kali, Fedora, Arch)

No `.NET` runtime or external installer is required — `AlienNetworkProCLI` is completely self-contained.

1. **Download & extract the Linux release:**
   ```bash
   mkdir -p ~/alien-network-pro && cd ~/alien-network-pro
   wget https://github.com/alien-software-development/AlienNetworkSolution/releases/download/v2.1.0/AlienNetworkProCLI-linux-x64.zip
   unzip AlienNetworkProCLI-linux-x64.zip
   chmod +x AlienNetworkProCLI
   ```
2. **Optional — Install globally as a system command (`alien-network-pro`):**
   ```bash
   sudo install -m 755 AlienNetworkProCLI /usr/local/bin/alien-network-pro
   sudo alien-network-pro
   ```
3. **Or run directly from the folder (requires `sudo` for MAC/hostname changes):**
   ```bash
   sudo ./AlienNetworkProCLI
   ```
   *(Quick status check without root: `./AlienNetworkProCLI --status`)*

4. **Uninstall on Linux:**
   ```bash
   sudo rm -f /usr/local/bin/alien-network-pro
   rm -rf ~/alien-network-pro
   ```

> **Note:** Uses standard Linux `ip` (`iproute2`) for MAC spoofing and `hostnamectl` / `arp`. For Wi-Fi SSID auto-detection, `wireless-tools` (`iwgetid`) or `NetworkManager` (`nmcli`) is used if installed.

### How to Run on macOS (Apple Silicon)

```bash
unzip AlienNetworkProCLI-osx-arm64.zip
chmod +x AlienNetworkProCLI
sudo ./AlienNetworkProCLI
```

---

## Developer Info & 24/7 Support

- **Developer**: Alien Software Development
- **GitHub**: https://github.com/alien-software-development
- **Public Releases**: https://github.com/alien-software-development/AlienNetworkSolution/releases
- **Official Website**: https://aliensoftwaredevelopment.com
- **WhatsApp Support & `.alien` License Inquiries (24/7)**: `+8801710978997` (`https://wa.me/8801710978997`)
