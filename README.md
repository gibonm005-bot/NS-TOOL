<div align="center">

```
 ███╗   ██╗███████╗    ████████╗ ██████╗  ██████╗ ██╗     
 ████╗  ██║██╔════╝       ██╔══╝██╔═══██╗██╔═══██╗██║     
 ██╔██╗ ██║███████╗       ██║   ██║   ██║██║   ██║██║     
 ██║╚██╗██║╚════██║       ██║   ██║   ██║██║   ██║██║     
 ██║ ╚████║███████║       ██║   ╚██████╔╝╚██████╔╝███████╗
 ╚═╝  ╚═══╝╚══════╝       ╚═╝    ╚═════╝  ╚═════╝ ╚══════╝
```

**Advanced Account Utility — Premium Edition**

[![Python](https://img.shields.io/badge/Python-3.8+-blue?style=for-the-badge&logo=python)](https://python.org)
[![Platform](https://img.shields.io/badge/Platform-Termux%20%7C%20Linux-green?style=for-the-badge&logo=linux)](https://termux.dev)
[![License](https://img.shields.io/badge/License-Private-red?style=for-the-badge)](.)
[![Telegram](https://img.shields.io/badge/Owner-@deveyasin11-blue?style=for-the-badge&logo=telegram)](https://t.me/deveyasin11)

> ⚡ Version: **v3.0.0** &nbsp;|&nbsp; ⭐ Premium Tool &nbsp;|&nbsp; 📱 Termux Ready

</div>

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🆕 **Mode 1** | Register new accounts using phone numbers |
| 🔑 **Mode 2** | Trigger account recovery flow |
| 🤖 **Mode 3** | Smart detection — auto decide mode |
| 🔍 **Mode 4** | Scan numbers — find registered accounts |
| ✅ **Mode 5** | Submit OTP → extract session → save |
| 📊 **Mode 6** | CDR / SMS log converter to pairs |
| 🛡️ **Anti-Detect** | 3-level stealth (UA rotation, header spoof, delay) |
| 🌐 **Proxy** | File-based or auto-fetch free proxy list |
| 📱 **Multi-Endpoint** | 7 different app/web endpoints |
| 🔄 **Multi-Thread** | Up to 10 parallel threads |

---

## 📱 Requirements

- **Termux** (Android) or any **Linux / VPS**
- **Python 3.8+**
- Stable internet connection
- **Activation Key** → contact [@deveyasin11](https://t.me/deveyasin11)

---

## ⚙️ Setup — Termux (Android)

> Copy and paste each command **one by one**

**Step 1 — Update packages**
```bash
pkg update -y && pkg upgrade -y
```

**Step 2 — Install Python and Git**
```bash
pkg install python git -y
```

**Step 3 — Install required libraries**
```bash
pip install requests colorama fake_useragent
```

**Step 4 — Clone the repository**
```bash
git clone https://github.com/NS-TOOL/gibonm005-bot.git
```

```bash
cd NS-TOOL
```

**Step 6 — Run the tool**
```bash
python mr_ns_tools
```

---

## ⚙️ Setup — Linux / VPS / Kali

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install python3 python3-pip git -y
pip3 install requests colorama fake_useragent
git clone https://github.com/eyasintoolslav/eyasintoolslav.git
cd eyasintoolslav
python3 mr_ns_tools
```

---

## ▶️ Run Command

| Platform | Command |
|----------|---------|
| Termux / Android | `python mr_ns_tools` |
| Linux / VPS | `python3 mr_ns_tools` |
| Kali / Parrot | `python3 mr_ns_tools` |

---

## 🔐 Activation

When you run the tool it will ask for your **Activation Key**:

```
╔══════════════════════════════════════════════╗
║     🔐  NS TOOL — ACTIVATION REQUIRED       ║
╠══════════════════════════════════════════════╣
║  Format : MR-XXXX-XXXX-XXXX                 ║
║  Contact: @deveyasin11 on Telegram           ║
╚══════════════════════════════════════════════╝

  Enter Activation Key: _
```

> 📩 Get your key → Telegram: **[@deveyasin11](https://t.me/deveyasin11)**

---

## 📂 Input File Formats

**Number file (Mode 1–4)**
```
+8801XXXXXXXXX
+8801XXXXXXXXX
+8801XXXXXXXXX
```

**OTP Confirm file (Mode 5)**
```
+8801XXXXXXXXX|123456
+8801XXXXXXXXX|654321
```

**Proxy file (optional)**
```
192.168.1.1:8080
http://user:pass@proxy.example.com:3128
```

---

## 📤 Output Files

| File | Contents |
|------|----------|
| `NS_Created_*.txt` | `number\|password\|name` |
| `NS Tool_*.txt` | Valid numbers found |
| `NS Tool_Confirmed_*.txt` | `serial\|number\|cookie\|password` |
| `OTP_Converted_*.txt` | `number\|otp` pairs |

---

## 🛡️ Anti-Detection Levels

| Level | Name | Description |
|-------|------|-------------|
| `1` | Basic | Rotating UA + smart delay |
| `2` | Medium | UA + headers + session rotate |
| `3` | Max | Full stealth — slowest, safest |

---

## 🌐 Endpoints

| # | Type |
|---|------|
| 1 | Native Android API |
| 2 | Messenger API |
| 3 | Lite App API |
| 4 | iOS API |
| 5 | Mobile Web |
| 6 | m.Web |
| 7 | Desktop Web |

---

## ❓ FAQ

**Key not found?**
Check format: `MR-XXXX-XXXX-XXXX` — contact [@deveyasin11](https://t.me/deveyasin11)

**device_mismatch error?**
Key already used on another device. Contact admin to reset.

**ModuleNotFoundError?**
Run: `pip install requests colorama fake_useragent`

**Tool stops immediately?**
Make sure your number file exists and format is correct.

---

## 📞 Support

<div align="center">

| Platform | Link |
|----------|------|
| 📱 Telegram | [@deveyasin11](https://t.me/deveyasin11) |

</div>

---

<div align="center">

**Made with ❤️ by [@deveyasin11](https://t.me/deveyasin11)**

*This tool is for authorized and educational use only.*

</div>
