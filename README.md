# 📡 Codnoz WiFi — Wireless Audit Tool

```
  ██████╗ ██████╗ ██████╗ ███╗   ██╗ ██████╗ ███████╗
 ██╔════╝██╔═══██╗██╔══██╗████╗  ██║██╔═══██╗╚══███╔╝
 ██║     ██║   ██║██║  ██║██╔██╗ ██║██║   ██║  ███╔╝
 ██║     ██║   ██║██║  ██║██║╚██╗██║██║   ██║ ███╔╝
 ╚██████╗╚██████╔╝██████╔╝██║ ╚████║╚██████╔╝███████╗
  ╚═════╝ ╚═════╝ ╚═════╝ ╚═╝  ╚═══╝ ╚═════╝ ╚══════╝
       C O D N O Z   W i F i   v1.0
```

> **By [@ethicalcodnoz](https://instagram.com/ethicalcodnoz)**

---

## ⚠️ DISCLAIMER

> **This tool is for EDUCATIONAL and AUTHORIZED security testing purposes ONLY.**
>
> - Only use on networks you **own** or have **explicit written permission** to test.
> - Unauthorized access to computer networks is **illegal** and punishable by law.
> - The author (@ethicalcodnoz) is **NOT responsible** for any misuse or damage caused.
> - By using this tool, you agree to comply with all applicable laws.

---

## ✨ Features

| Feature | Description |
|---|---|
| 📡 **Network Scanner** | Scans ALL WiFi networks in your local radius — SSID, BSSID, channel, signal strength, security type |
| 🔓 **Saved Password Dump** | Extracts passwords for every WiFi profile saved on your Windows machine |
| 💣 **Brute Force Attack** | Attempts WPA/WPA2 password cracking by injecting temporary profiles and testing real connections |
| 🎨 **Rich Terminal UI** | Color-coded tables, progress bars, signal strength visualizer — looks fire on screen |
| 📋 **Built-in Wordlist** | 160 most common WiFi passwords included, or load your own (rockyou.txt, etc.) |

---

## ⚡ How It Works

### Scan (Phase 1)
Uses `netsh wlan show networks mode=bssid` to detect **every wireless network in range** — not just ones you've connected to before.

### Brute Force (Phase 2)
For each candidate password from the wordlist:
1. Generates a WPA2 profile XML with the candidate key
2. Injects it via `netsh wlan add profile`
3. Attempts `netsh wlan connect`
4. Checks if the connection succeeded
5. If yes → password cracked. If no → next password.

> ⏱️ **Note:** Each attempt takes ~3 seconds (real connection handshake). This method is slow compared to offline cracking tools like `hashcat` or `aircrack-ng`, but requires **no special hardware** — works with any standard WiFi adapter on Windows.

### Dump (Phase 3)
Reads all saved WiFi profiles from the Windows credential store and displays their passwords in cleartext.

---

## 📦 Installation

```bash
git clone https://github.com/ethicalcodnoz/codnoz-wifi.git
cd codnoz-wifi
pip install -r requirements.txt
```

---

## 🚀 Usage

> ⚠️ **Must run as Administrator** — WiFi adapter access requires elevated privileges.

```bash
# Right-click terminal → Run as Administrator
python wifi_crack.py
```

### Menu Options
| Option | Action |
|---|---|
| `1` | Scan all nearby networks |
| `2` | Scan + pick target + brute force attack |
| `3` | Dump all saved WiFi passwords |
| `0` | Exit |

---

## 🗂️ Project Structure

```
codnoz-wifi/
├── wifi_crack.py      # Main tool
├── requirements.txt   # Dependencies (rich)
├── LICENSE            # MIT License
└── README.md          # This file
```

---

## 🧰 Requirements

- **OS:** Windows 10 / 11
- **Python:** 3.10+
- **Privileges:** Administrator
- **Dependencies:** [`rich`](https://github.com/Textualize/rich)

---

## 📄 License

MIT License — free to use, modify, and distribute with attribution.

---

## 👤 Author

**@ethicalcodnoz**
- Instagram: [@ethicalcodnoz](https://instagram.com/ethicalcodnoz)
- GitHub: [ethicalcodnoz](https://github.com/ethicalcodnoz)

> 📌 *Follow for more cybersecurity tools, reels, and open-source projects.*

---

*Made with 🔥 for the cybersecurity community. Use responsibly.*
